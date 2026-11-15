# Agent Usage

This page is the public version of the in-repo [`AGENTS.md`](https://github.com/hectorsvill/ai-crawler/blob/main/AGENTS.md), which remains in the repository so agents can find it after a clone. Run every command from the repo root, non-interactively. Prefer `.venv/bin/python` once the virtualenv exists. Host-specific paths from a particular machine do not belong here.

## Setup (once)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt      # full stack (LLM workflows, dashboard)
pip install pytest pytest-asyncio    # tests
python main.py doctor --json         # readiness report
```

`doctor` exits 0 when the radar crawler is usable. Check `llm_crawl_ready` before using `crawl` or `research` (the active provider must be ready: Ollama reachable with its models, or the provider's API key set). `providers` lists which keys are configured (names only).

## Contract

- **stdout = data, stderr = humans.** With `--json`, stdout holds exactly one JSON document (or JSONL for `radar export --format jsonl`). Progress, logs, and tables go to stderr.
- **Errors with `--json`** print `{"error": "...", "exit_code": N}` on stdout.
- **Exit codes** are documented in [CLI Reference](CLI-Reference): 0 success, 1 runtime failure, 2 usage (including an unknown `-m` model), 3 missing dependency / unreachable service (Ollama, API key, seeds file, package), 4 not found, 5 `radar crawl --strict` only.
- **`--dry-run`** on `radar crawl`, `crawl`, `research`, and `llm-ping`: validates inputs and prints the plan; no page fetches, no DB writes, no live LLM call.
- **Config** via flags, then env: `CRAWLER_RADAR_DB`, `CRAWLER_RADAR_UA`, and `CRAWLER_<SECTION>__<KEY>` for the LLM crawler (for example `CRAWLER_LLM__PROVIDER`, `CRAWLER_OLLAMA__BASE_URL`, `CRAWLER_STORAGE__DB_PATH`).
- **Politeness** is documented in [Politeness & User-Agent](Politeness-and-User-Agent). Radar honours `Crawl-delay` (above 30 s: only one request to that domain per run; seeds may set `feed_only: true`).

## Radar (no LLM)

```bash
python main.py radar crawl --dry-run --json
python main.py radar crawl --max-pages 200 --max-depth 1 --json > /tmp/run.json
python main.py radar crawl --topic ai-security --topic chips-export-controls --json
python main.py radar crawl --topic war-drones --json
python main.py radar crawl --url https://www.securityweek.com/feed/ --kind feed --topic ai-security --max-items 10 --json
python main.py radar pages --since 2026-11-12 --until 2026-11-14 --json
python main.py radar pages --q '"export controls" AND nvidia' --json
python main.py radar show 42 --json
python main.py radar runs --json
python main.py radar stats --json
python main.py radar topics --json
python main.py radar export --format jsonl --since 2026-11-12 > pages.jsonl
python main.py radar export --format markdown --no-text --limit 50
```

Schema, counters, topic rules (including `war-drones`), and `feed_only` seeds: [Radar Crawler](Radar-Crawler).

## LLM crawler (Ollama or an API provider)

Providers: `ollama` (default, local), `gemini`, `anthropic`, `openai`, `deepseek`. Keys are environment variables only. Full detail: [LLM Providers](LLM-Providers).

```bash
python main.py models --json
python main.py models -P gemini --json
python main.py llm-ping --provider gemini --model gemini-3.5-flash-lite --dry-run --json
python main.py llm-ping --provider gemini --model gemini-3.5-flash-lite --json
python main.py crawl --goal "..." -u https://example.com --workflow simple -P gemini --max-pages 5 --dry-run --json
python main.py crawl --goal "..." -u https://example.com --workflow simple -P gemini --max-pages 5 --json
python main.py list-sessions --json
python main.py export <session-id> --format json -o -
python main.py export <session-id> --format markdown -o pages.md
python main.py resume <session-id> -P openai
python main.py research --goal "..." -u "https://arxiv.org/list/cs.CR/new" -P anthropic --dry-run
python main.py research-search "prompt injection" --json
python main.py research-list --json
python main.py research-show 1 --json
python main.py usage --json
python main.py usage --provider gemini --since 2026-11-01 --group-by day --json
python main.py usage --run <session-id> --calls 20 --json
```

`crawl --json` includes `provider` and `llm_usage`. A missing key or unreachable Ollama exits 3; an unknown `-m` exits 2 (`--no-validate` skips the list check). LLM data lives in `crawl_data.db`, separate from the radar DB. The `web` dashboard is for humans; agents should use the CLI.

## Tests

```bash
python -m pytest tests/ -q    # offline: no network, no Ollama, no API keys
```

See [Testing](Testing) (255 collected tests on current `main`).
