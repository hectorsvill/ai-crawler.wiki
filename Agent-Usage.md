# Agent Usage

This page is the public version of the in-repo [`AGENTS.md`](https://github.com/hectorsvill/ai-crawler/blob/main/AGENTS.md), which remains in the repository so agents can find it after a clone. Run every command from the repo root, non-interactively. Prefer `.venv/bin/python` once the virtualenv exists.

## Setup (once)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt      # full stack (LLM workflows, dashboard)
pip install pytest pytest-asyncio    # tests
python main.py doctor --json         # readiness report
```

`doctor` exits 0 when the radar crawler is usable. Check `llm_crawl_ready` before using `crawl` or `research` (they need Ollama plus the models in `default_config.yaml`).

## Contract

- **stdout = data, stderr = humans.** With `--json`, stdout holds exactly one JSON document (or JSONL for `radar export --format jsonl`). Progress, logs, and tables go to stderr.
- **Errors with `--json`** print `{"error": "...", "exit_code": N}` on stdout.
- **Exit codes** are documented in [CLI Reference](CLI-Reference): 0 success, 1 runtime failure, 2 usage, 3 missing dependency / unreachable service, 4 not found, 5 `radar crawl --strict` only.
- **`--dry-run`** on `radar crawl`, `crawl`, and `research`: validates inputs and prints the plan; no page fetches, no DB writes.
- **Config** via flags, then env: `CRAWLER_RADAR_DB`, `CRAWLER_RADAR_UA`, and `CRAWLER_<SECTION>__<KEY>` for the LLM crawler (for example `CRAWLER_OLLAMA__BASE_URL`, `CRAWLER_STORAGE__DB_PATH`).
- **Politeness** is documented in [Politeness & User-Agent](Politeness-and-User-Agent).

## Radar (no LLM)

```bash
python main.py radar crawl --dry-run --json
python main.py radar crawl --max-pages 200 --max-depth 1 --json > /tmp/run.json
python main.py radar crawl --topic ai-security --topic chips-export-controls --json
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

Schema, counters, and topic rules: [Radar Crawler](Radar-Crawler).

## LLM crawler (needs Ollama)

```bash
python main.py crawl --goal "..." -u https://example.com --workflow simple --dry-run --json
python main.py crawl --goal "..." -u https://example.com --workflow simple --max-pages 20 --json
python main.py list-sessions --json
python main.py export <session-id> --format json -o -
python main.py export <session-id> --format markdown -o pages.md
python main.py resume <session-id>
python main.py research --goal "..." -u "https://arxiv.org/list/cs.CR/new" --dry-run
python main.py research-search "prompt injection" --json
python main.py research-list --json
python main.py research-show 1 --json
```

LLM data lives in `crawl_data.db`, separate from the radar DB. The `web` dashboard is for humans; agents should use the CLI.

## Tests

```bash
python -m pytest tests/ -q    # offline: no network, no Ollama
```

See [Testing](Testing).
