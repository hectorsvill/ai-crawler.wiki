# Architecture

Moved from `docs/architecture.md` and updated against `main` at `e81ddcb`.

ai-crawler is two pipelines that share a repository and little else:

- **Radar** — no LLM, own SQLite file, own politeness rules. See [Radar Crawler](Radar-Crawler).
- **LLM crawler** — the goal-driven pipeline documented below. Data lives in `crawl_data.db`.

## High-level LLM pipeline

```
User (CLI / Python API)
         │
         ▼
      main.py  ─── parses CLI args; crawl/research health-check Ollama
         │
         ▼
  WorkflowRouter  ─── one LLM call to classify goal → simple | langgraph | crewai
         │
         ▼
  ┌──────┴───────────────────────┐
  │                              │
SimpleWorkflow          LangGraphFlow / CrewAIFlow
  │                       (research.py is a separate paper-oriented flow)
  └──────────────┬───────────────┘
                 │  (these workflows share the components below)
                 ▼
        ┌─── RespectfulCrawler ──────────────────────────────────────┐
        │   robots.txt check → rate limiter → domain filter → depth  │
        └───────────────────────────────────────────────────────────┘
                 │
                 ▼
           CrawlEngine.fetch()
           ┌────────────────────────────────────┐
           │  1. crawl4ai (if installed)         │
           │  2. aiohttp  (static HTML)          │
           │  3. Playwright (JS-heavy / thin)    │
           └────────────────────────────────────┘
                 │  PageContent (markdown, links, hash)
                 ▼
        NavigatorAgent.decide()
        ── LLM call (navigator_model) ──
        ── returns NavigatorDecision ────
              relevance_score: 0.0–1.0
              links_to_follow: list[LinkPriority]
              action: deepen | backtrack | complete
                 │
                 ├─── if relevance >= 0.2 ──►  ExtractorAgent.extract()
                 │                             ── LLM call (extractor_model) ──
                 │                             ── returns ExtractionResult ─────
                 ▼
           storage/db.py  (SQLite via SQLAlchemy async)
           ┌────────────────────────────────────┐
           │  urls             (queue)           │
           │  visited_pages    (content + hash)  │
           │  extracted_data   (JSON results)    │
           │  crawl_sessions   (metadata)        │
           └────────────────────────────────────┘
```

## Module responsibilities

### `main.py`

CLI entry point (Typer). Commands: `crawl`, `resume`, `list-sessions`, `export`, `research`, `research-search`, `research-list`, `research-show`, `doctor`, `web`, and the `radar` sub-app. Data commands support `--json`; live crawls support `--dry-run`. `KeyboardInterrupt` marks a session interrupted so it can be resumed.

### `config.py`

Pydantic models for the configuration tree. `Settings()` / `load_config()` deep-merges `default_config.yaml` with an optional user YAML, then applies `CRAWLER_*` environment variable overrides.

Sub-models: `OllamaConfig`, `LLMConfig`, `CrawlConfig`, `StorageConfig`, `WorkflowConfig`. Shipped model names and timeout come from the YAML, not from the looser fallbacks on the Pydantic class. See [Configuration](Configuration).

### `llm/`

On current `main` the LLM layer is a provider abstraction. See [LLM Providers](LLM-Providers).

- **`llm/providers.py`** — one class per provider (`ollama`, `gemini`, `anthropic`, `openai`, `deepseek`) over plain HTTP.
- **`llm/client.py`** — `ChatClient` (still importable as `OllamaClient`) delegates to a provider; `LLMClient` remains the high-level façade (`generate()`, `generate_json()`, `check_health()`, `count_tokens()`, `chunk_text()`). `make_llm_client()` and `resolve_models()` wire workflows and agents.
- **`llm/models.py`** — live model lists (cached ~10 min) and `-m` validation.
- **`llm/usage.py`** — persistent `llm_usage` table in the sessions database.

A module-level `token_usage` singleton still accumulates prompt/completion tokens for the human summary; each call is also recorded in `llm_usage`.

### `crawler/engine.py`

Three fetch strategies, tried in order:

| Strategy | When used | Notes |
|----------|-----------|-------|
| `fetch_with_crawl4ai` | Always first, if installed | Returns markdown directly; skipped if the result is under 500 characters |
| `fetch_static` (aiohttp) | Default | Raises on non-HTML MIME types |
| `fetch_with_playwright` | Auto-upgrade when static yield is under 500 characters, or forced via `use_playwright_for` | Waits for `networkidle`, then extracts HTML |

`html_to_markdown()` tries trafilatura first (with h1 re-injection), then BeautifulSoup. `extract_links()` resolves relative URLs, strips fragments, deduplicates, and drops non-http(s) schemes.

### `crawler/robots.py` and `crawler/respectful.py`

The LLM crawler's robots cache has a 1-hour TTL and is **fail-open** (a fetch error allows the URL). Radar has a stricter policy. See [Politeness & User-Agent](Politeness-and-User-Agent).

`RespectfulCrawler.check_and_wait()` composes four guards: depth limit, domain allow/deny (glob; `*.example.com` also matches `example.com`), robots.txt, and a per-domain token-bucket plus `delay_range` jitter. The default User-Agent is the honest `ai-crawler/1.0 (...)` string.

### Agents and storage

- `agents/navigator.py` — scores relevance, returns up to 10 links, action `deepen` | `backtrack` | `complete`. Default navigator model on `main` is `qwen3:8b`.
- `agents/extractor.py` — structured JSON; `extract_chunks()` splits long pages and merges results.
- `agents/research_extractor.py` — paper-oriented extraction used by the research workflow.
- `storage/models.py` — Pydantic models (`PageContent`, `NavigatorDecision`, `ExtractionResult`, `URLItem`, `SessionStats`) plus SQLAlchemy ORM rows.
- `storage/db.py` — `enqueue_url()` normalizes and skips duplicates; `dequeue_next_url()` is atomic; `save_page()` deduplicates by SHA-256 content hash; `resume_session()` resets stale `in_progress` rows to `pending`.
- `storage/research.py` — research-paper store used by `research*` commands.

### Workflows and utilities

| File | Notes |
|------|-------|
| `workflows/router.py` | One LLM call; rule-based fast path for obviously simple goals |
| `workflows/simple.py` | Single async loop |
| `workflows/langgraph_flow.py` | `StateGraph` with SQLite checkpointing; falls back to simple if LangGraph is missing |
| `workflows/crewai_flow.py` | 4-agent crew; falls back to simple if CrewAI is missing |
| `workflows/research.py` | Academic/P2P research crawl |
| `utils/url.py` | Canonical URLs before enqueue |
| `utils/progress.py` | Rich live panel and summary |
| `utils/exit_codes.py` | Shared process exit codes |
| `web/` | FastAPI dashboard (`main.py web`) |

## Data flow (URL lifecycle)

```
discovered link
      │
  normalize_url()          ← utils/url.py
      │
  enqueue_url()            ← unique constraint on urls.url
      │
  dequeue_next_url()       ← highest priority pending, marks in_progress
      │
  check_and_wait()         ← depth, domain, robots, rate limit
      │
  CrawlEngine.fetch()      ← PageContent
      │
  NavigatorAgent.decide()  ← NavigatorDecision
      │
  save_page()              ← dedup by content_hash
      │
  mark_url_done()
      │
  ExtractorAgent.extract() ← if relevance >= 0.2
      │
  save_extraction()
```

LLM `structured_call()` injects the schema, chunks at `MAX_CONTENT_TOKENS` (7168), checks an in-memory cache keyed by `(content_hash:schema_name, goal, model)`, retries with backoff, strips fences, and can fall back to the navigator model.

## Concurrency and resume

The LLM crawl loop is a single async coroutine: pages are fetched one at a time by default. The rate limiter uses `asyncio.sleep()`. Playwright runs inside `asyncio.wait_for()` so a stuck browser cannot block the loop forever.

On `--resume`, the most recent `running` or `paused` session with pending URLs is selected, stale `in_progress` rows become `pending`, and the loop continues. LangGraph also checkpoints graph state in SQLite so it can resume from the last completed node.

Radar is different: it uses a small global concurrency semaphore (default 2) and a per-domain delay, and it does not use this session table.
