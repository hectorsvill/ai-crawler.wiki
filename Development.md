# Development

Moved from `docs/development.md` and updated against `main` at `e81ddcb`.

## Project layout

```
ai-crawler/
├── main.py                 CLI entry point (Typer)
├── config.py               Pydantic settings + YAML loader
├── default_config.yaml     Shipped defaults
├── requirements.txt
├── AGENTS.md               In-repo agent guide (kept in the repo)
├── CLAUDE.md               In-repo Claude Code guide (kept in the repo)
├── pytest.ini
│
├── llm/
│   ├── client.py           ChatClient (alias OllamaClient) + LLMClient
│   ├── providers.py        ollama, gemini, anthropic, openai, deepseek
│   ├── models.py           live model lists and -m validation
│   └── usage.py            llm_usage table
│
├── crawler/
│   ├── engine.py           CrawlEngine — aiohttp + Playwright + crawl4ai
│   ├── robots.py           RobotsCache — fail-open robots.txt cache
│   └── respectful.py       Rate limiter, UA list, domain filter
│
├── radar/
│   ├── cli.py              `main.py radar ...` subcommands
│   ├── crawler.py          No-LLM topic crawler + RFC 9309 robots
│   ├── db.py               SQLite store (data/crawler.db)
│   ├── extract.py          Feed/HTML extraction
│   ├── topics.py           Keyword topic tags
│   └── seeds.yaml
│
├── agents/
│   ├── navigator.py        Link scoring + action
│   ├── extractor.py        Structured JSON extraction
│   └── research_extractor.py
│
├── workflows/
│   ├── router.py           Goal → mode classification
│   ├── simple.py
│   ├── langgraph_flow.py
│   ├── crewai_flow.py
│   └── research.py
│
├── storage/
│   ├── models.py           SQLAlchemy ORM + Pydantic data models
│   ├── db.py               Async database helpers
│   └── research.py         Research-paper store
│
├── utils/
│   ├── url.py
│   ├── progress.py
│   └── exit_codes.py
│
├── web/                    FastAPI dashboard
├── tests/
└── use_cases/              Runnable example scripts
```

Human documentation now lives in this wiki. A follow-up PR on the repo will delete `docs/*.md` and point the README here. `AGENTS.md` and `CLAUDE.md` stay in the repo.

## Tests

See [Testing](Testing) for the full table (255 collected tests on `e81ddcb`) and how to run them.

## Adding a new workflow

1. Create `workflows/my_workflow.py` with an import guard for any optional dependency, and fall back to `run_simple` when the package is missing.
2. Register the mode in `workflows/router.py` (`WorkflowMode` and the router prompt).
3. Add dispatch in `main.py`'s `crawl` command and to the `--workflow` choices.

## Adding a new agent

Agents are async classes that call `OllamaClient.structured_call()`. Define a Pydantic response model, put prompts in module-level constants, and mock the LLM in tests. See `agents/navigator.py` for the pattern.

## Modifying LLM prompts

- Navigator: `agents/navigator.py` → `NAVIGATOR_SYSTEM_PROMPT`, `NAVIGATOR_USER_TEMPLATE`
- Extractor: `agents/extractor.py` → `EXTRACTOR_SYSTEM_PROMPT`, `EXTRACTOR_USER_TEMPLATE`
- Router: `workflows/router.py` → `ROUTER_SYSTEM_PROMPT`, `ROUTER_USER_TEMPLATE`

End system prompts with `Respond ONLY with valid JSON matching this schema:` to reduce prose leakage.

## Extending the LLM database schema

1. Add columns to the ORM model in `storage/models.py`
2. Update `storage/db.py`
3. Delete `crawl_data.db` locally (or write an Alembic migration for production)
4. Update affected tests

`init_db()` calls `Base.metadata.create_all()` at startup, which adds new tables but does not alter existing ones. The radar DB is a separate sqlite3 schema in `radar/db.py` with its own file.

## Adding a CLI command

Commands are Typer functions on `app` in `main.py`. Data-returning commands should accept `--json` (stdout = data, stderr = humans) and use `utils/exit_codes.py`. Live crawls should accept `--dry-run`.

## Code style

- Type hints on function signatures
- Async throughout the crawl path (no `time.sleep()`, no blocking I/O)
- Pydantic models for inter-component data — no raw dicts across module boundaries
- Module-level docstrings and prompt constants
- Optional imports with try/except for `playwright`, `crawl4ai`, `langgraph`, `crewai`
- Radar robots.txt is conservative on errors; the LLM crawler's robots cache is fail-open — do not “unify” them casually

## Debugging

```bash
python main.py crawl --goal "..." --start-url "..." --verbose --dry-run --json
python main.py doctor --json
sqlite3 crawl_data.db "SELECT id, goal, status FROM crawl_sessions ORDER BY started_at DESC"
sqlite3 data/crawler.db "SELECT title, url FROM pages ORDER BY fetched_at DESC LIMIT 10"
```

`--verbose` sets the root logger to DEBUG.

### Test the LLM client in isolation

```python
import asyncio
from config import load_config
from llm.client import LLMClient

async def main():
    cfg = load_config()
    client = LLMClient(cfg.ollama)
    print(await client.check_health())
    print(await client.generate("Say hello."))

asyncio.run(main())
```
