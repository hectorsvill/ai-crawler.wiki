# Usage

Moved from `docs/usage.md` and updated against `main` at `e81ddcb`. For flags, exit codes, `--json`, `--dry-run`, and `doctor`, see [CLI Reference](CLI-Reference). For setup, see [Installation & Config](Installation-and-Config).

## 1. Quick start

```bash
git clone https://github.com/hectorsvill/ai-crawler.git
cd ai-crawler
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium
pip install pytest pytest-asyncio
pytest tests/ -q            # 255 collected tests on e81ddcb; no Ollama, network, or API keys needed
python main.py doctor --json
```

For a local Ollama crawl, pull the shipped models: `qwen3:8b`, `qwen2.5:7b`, and `llama3.2:3b`. For Gemini, Claude, ChatGPT, or DeepSeek, set the provider's API key instead. See [Installation & Config](Installation-and-Config) and [LLM Providers](LLM-Providers).

Radar (no Ollama):

```bash
python main.py radar crawl --dry-run --json
python main.py radar crawl --max-pages 50 --max-depth 1 --json
```

LLM crawl:

```bash
python main.py crawl \
  --goal "Get the top 5 stories from Hacker News with titles and scores" \
  --start-url "https://news.ycombinator.com" \
  --workflow simple \
  --max-pages 3
```

Results are printed to the terminal (stderr) and stored in `crawl_data.db`. Add `--json` when a script needs a machine-readable result.

Web dashboard (humans only):

```bash
python main.py web
# Open http://localhost:8420
```

## 2. Core concepts

### Goal

A natural-language description of **what you want to extract**. It drives which links the navigator follows, what the extractor returns, and when the crawl stops.

Good goals are specific:

- Yes: `"Extract company name, funding amount, and investor names from TechCrunch articles about Series B rounds"`
- No: `"Get info from the web"`

Radar has no goal. It uses seeds and keyword topics instead.

### Workflow

Three LLM execution modes exist (see below). The router picks one automatically, or you force it with `--workflow`. `langgraph` and `crewai` fall back silently to `simple` if their packages are not installed.

### Session

Every LLM crawl creates a session with a UUID, persisted in SQLite so you can resume or export later. Radar uses a `runs` table in a different database.

### Agents

Two LLM-powered agents run inside every LLM workflow. Shipped defaults from `default_config.yaml`:

| Agent | Model (default) | Role |
|-------|-----------------|------|
| Navigator | `qwen3:8b` | Scores page relevance, selects which links to follow |
| Extractor | `qwen2.5:7b` | Pulls structured JSON from page markdown |

(Older docs listed `qwen2.5:7b` for both.)

## 3. Workflow modes

### `simple`

Best for single pages, price checks, contact lookups, or a known URL.

```
fetch → navigate → extract → store → (repeat until max_pages or queue empty)
```

Single async loop. Use `--max-pages 1` for one-shot extraction.

### `langgraph`

Best for knowledge-base building, documentation crawling, multi-hop research.

```
StateGraph: fetch → navigate → [extract?] → store → decide_next → fetch → …
```

SQLite checkpointing; conditional edges skip extraction for low-relevance pages.

### `crewai`

Best for competitive analysis, lead generation, or cross-domain synthesis.

```
Navigator Agent → Extractor Agent → Researcher Agent → Summarizer Agent
```

Four-agent crew. Falls back to `simple` if CrewAI is not installed.

### `auto`

One LLM call classifies the goal:

| Goal characteristics | Selected workflow |
|----------------------|-------------------|
| Single URL, one fact to extract | `simple` |
| Multi-page research, "knowledge base", "all articles" | `langgraph` |
| "leads", "outreach", "competitive analysis", synthesis | `crewai` |

## 4. Agents (Python)

### NavigatorAgent

```python
from agents.navigator import NavigatorAgent

nav = NavigatorAgent()
decision = await nav.decide(
    url="https://example.com/blog",
    markdown=page_content,
    goal="Find solar energy startup funding rounds",
    links=["https://example.com/post/1", "https://example.com/about"],
    history_summary="Visited homepage and about page.",
)

print(decision.relevance_score)    # float 0–1
print(decision.action)             # "deepen" | "backtrack" | "complete"
for link in decision.links_to_follow:
    print(link.url, link.priority)
```

### ExtractorAgent

```python
from agents.extractor import ExtractorAgent

ext = ExtractorAgent()
result = await ext.extract(
    url="https://example.com/startup",
    markdown=page_content,
    goal="Extract company name, funding amount, and investors",
)

print(result.data)
print(result.confidence)
print(result.schema_used)
```

For long pages, use `extract_chunks` so content spread across several context windows is merged:

```python
result = await ext.extract_chunks(url, markdown, goal)
```

## 5. Python API

### LLMClient

```python
import asyncio
from config import Settings
from llm.client import LLMClient
from pydantic import BaseModel

class Company(BaseModel):
    name: str
    founded: int
    is_public: bool

async def main():
    client = LLMClient(Settings().ollama)
    assert await client.check_health()
    text = await client.generate("Summarize AI safety in 2 sentences.")
    company = await client.generate_json(
        "Company: OpenAI. Return name, founding year, and whether it's public.",
        response_model=Company,
    )
    n = client.count_tokens("some text")
    chunks = client.chunk_text(long_text, max_tokens=500)

asyncio.run(main())
```

By default this talks to Ollama. See [LLM Providers](LLM-Providers) for `make_llm_client()` and API providers.

### CrawlEngine

```python
from config import Settings
from crawler.engine import CrawlEngine

async with CrawlEngine(Settings().crawl) as engine:
    page = await engine.fetch("https://example.com")
    print(page.markdown)
    print(page.links)
    print(page.content_hash)
    allowed = await engine.is_allowed("https://example.com/path")
```

The engine uses the configured User-Agent list. The shipped default is the honest `ai-crawler/1.0` identity, not a rotating browser UA.

### WorkflowRouter

```python
from workflows.router import WorkflowRouter

async def main():
    router = WorkflowRouter()
    decision = await router.select("Build a knowledge base on AI safety")
    print(decision.workflow)
    print(decision.reasoning)
    print(decision.complexity)   # "low" | "medium" | "high"

asyncio.run(main())
```

### Database helpers

```python
from storage.db import init_db, get_all_extractions

async def main():
    await init_db("crawl_data.db")
    records = await get_all_extractions("your-session-id")
    for r in records:
        print(r["data"], r["confidence"])

asyncio.run(main())
```

## 6. Runnable examples

See [`use_cases/`](https://github.com/hectorsvill/ai-crawler/tree/main/use_cases) for scripts:

| Use case | Script | Workflow |
|----------|--------|----------|
| Wikipedia research assistant | `use_cases/wikipedia_research.py` | langgraph |
| GitHub trending repos | `use_cases/github_trending.py` | simple |
| Hacker News top stories | `use_cases/hackernews_digest.py` | simple |

```bash
python use_cases/hackernews_digest.py
python use_cases/wikipedia_research.py "machine learning" --pages 5
python use_cases/github_trending.py --language python --period weekly
```

## 7. Output and export

After an LLM crawl the terminal shows a live progress panel, a token-usage summary, and up to three sample extractions (on stderr).

```bash
python main.py export <SESSION_ID> --format json --output results.json
python main.py export <SESSION_ID> --format markdown --output pages.md
python main.py export <SESSION_ID> --format json -o -
```

JSON is one record per extraction (`data`, `confidence`, `schema`). Markdown is one section per crawled page, suitable for RAG pipelines.

Radar has its own export (`radar export --format json|jsonl|markdown`).

## 8. Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `Cannot reach Ollama` / exit 3 | Ollama not started | `ollama serve`; `python main.py doctor --json` |
| `llm_crawl_ready` is false | Missing models or core deps | Pull the models named in the doctor report |
| `Queue empty` on resume | No pending URLs in that session | Start a new session |
| Extraction confidence 0.0 | LLM returned malformed JSON | `--verbose`; try a larger extractor model |
| Playwright not found | Browser not installed | `playwright install chromium` |
| Very slow crawl | LLM timeout per page | Lower `max_pages` or use a smaller model |
| LangGraph / CrewAI missing | Optional packages not installed | `pip install langgraph crewai[tools]`; or stay on `simple` |
| `crewai` fails to install on Python 3.14+ | `crewai>=0.80` requires ≤3.13 | Recreate the venv with Python 3.12 |
| Radar `--q` fails | SQLite build has no FTS5 | Use other filters (`--topic`, `--domain`, `--since`) |

More install troubleshooting is on [Installation & Config](Installation-and-Config).
