# ai-crawler

An intelligent web crawler with two independent modes:

1. **Radar** — a polite, deterministic topic crawler. It needs no LLM and no Ollama, and it stores pages in its own SQLite database (`data/crawler.db`).
2. **LLM crawler** — a goal-driven crawler powered by local models through [Ollama](https://ollama.ai). It has three workflow modes: `simple`, `langgraph`, and `crewai`.

This wiki is the project documentation, checked against `main` at [`d781373`](https://github.com/hectorsvill/ai-crawler/commit/d781373f1da186ca46753921d1f3c4fdcc19d683) (the agent-ready merge). The in-repo files `README.md`, `AGENTS.md`, and `CLAUDE.md` stay in the repository so agents and a fresh clone still have them.

## Quick start

```bash
git clone https://github.com/hectorsvill/ai-crawler.git
cd ai-crawler
python3.12 -m venv .venv   # preferred; python3 works, but crewai needs Python ≤3.13
source .venv/bin/activate
pip install -r requirements.txt
pip install pytest pytest-asyncio
python main.py doctor --json
```

Radar is usable as soon as the core Python dependencies are installed:

```bash
python main.py radar crawl --dry-run --json
python main.py radar crawl --max-pages 50 --max-depth 1 --json
```

The LLM crawler also needs a running Ollama server and the models named in `default_config.yaml`. Look at `llm_crawl_ready` in the `doctor` report before calling `crawl` or `research`.

```bash
python main.py crawl \
  -g "Get the top 5 stories with titles and scores" \
  -u "https://news.ycombinator.com" \
  --workflow simple --max-pages 3 --dry-run --json
```

## Documentation

- [Installation & Config](Installation-and-Config) — setup, Ollama, environment overrides
- [CLI Reference](CLI-Reference) — commands, `--json`, exit codes, `--dry-run`, `doctor`
- [Radar Crawler](Radar-Crawler) — no-LLM topic crawler and its SQLite database
- [LLM Providers](LLM-Providers) — Ollama today; multi-provider work is in open PR #2
- [Agent Usage](Agent-Usage) — copy-pasteable commands for AI agents
- [Politeness & User-Agent](Politeness-and-User-Agent) — honest UA and robots.txt
- [Testing](Testing) — offline pytest suite
- [Architecture](Architecture) — LLM crawl pipeline
- [Configuration](Configuration) — every shipped config field
- [Usage](Usage) — workflows, Python API, examples, troubleshooting
- [Development](Development) — extending, testing, and maintaining the code

`use_cases/` and `workflows/` in the repository are Python modules, not documentation. Runnable examples live in `use_cases/`.
