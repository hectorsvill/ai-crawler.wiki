# CLI Reference

Entry point: `python main.py` (or `.venv/bin/python main.py`). Every command is non-interactive.

## Contract for agents and scripts

- **stdout = data, stderr = humans.** With `--json`, stdout holds exactly one JSON document (or JSONL for `radar export --format jsonl`). Progress, logs, and tables go to stderr.
- **Errors with `--json`** print `{"error": "...", "exit_code": N}` on stdout, then exit with `N`.
- **`--dry-run`** is on every live crawl command (`radar crawl`, `crawl`, `research`): it validates inputs and prints the plan. It does not fetch pages or write to a database.
- The web dashboard (`main.py web`) is for humans. Agents should use the CLI.

## Exit codes

From `utils/exit_codes.py`:

| Code | Name | Meaning |
|------|------|---------|
| 0 | `OK` | Success (a crawl may still list per-page failures in its JSON) |
| 1 | `ERROR` | Runtime failure (for example a crawl stored nothing) |
| 2 | `USAGE` | Bad flag or value, including an invalid FTS query |
| 3 | `DEPENDENCY` | Missing dependency or unreachable service (Ollama, seeds file, package) |
| 4 | `NOT_FOUND` | Session, page, or paper does not exist |
| 5 | `PARTIAL` | `radar crawl --strict` only: the run finished but some pages failed |

`crawl --dry-run` exits 0 if Ollama is reachable, or 3 if it is not, even though no crawl ran. `doctor` exits 0 when radar is usable, or 3 if a core dependency is missing; it does not fail just because Ollama is down.

## `doctor`

```bash
python main.py doctor --json
```

Reports Python version, core and optional deps, Ollama reachability and installed/missing models, and both database paths. Fields `radar_ready` and `llm_crawl_ready` say which half of the tool can run.

## LLM crawler

Needs Ollama unless you only pass `--dry-run` (dry-run still reports `ollama_reachable`).

### `crawl`

```bash
python main.py crawl -g "..." -u https://example.com --workflow simple --max-pages 20 --json
python main.py crawl -g "..." -u https://example.com --dry-run --json
python main.py crawl -g "..." -u https://example.com --resume
```

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--goal` | `-g` | required | Natural-language crawl goal |
| `--start-url` | `-u` | required (repeatable) | Seed URL(s) |
| `--workflow` | `-w` | `auto` | `auto`, `simple`, `langgraph`, or `crewai` |
| `--resume` | | false | Resume the most recent session with pending URLs |
| `--max-pages` | | config | Override the session page cap |
| `--max-depth` | | config | Override link depth |
| `--model` | | config | Override the extractor model |
| `--config` | `-c` | — | Custom YAML config |
| `--verbose` | `-v` | false | DEBUG logging |
| `--dry-run` | | false | Validate inputs, config, and Ollama; print the plan; do not crawl |
| `--json` | | false | JSON result on stdout |

`--json` after a real crawl emits `{session_id, db_path, summary}`.

### `list-sessions`

```bash
python main.py list-sessions --limit 10 --json
```

### `resume`

```bash
python main.py resume <session-id> --max-pages 20
```

Resumes a specific session by ID. This command has no `--json` flag.

### `export`

```bash
python main.py export <session-id> --format json -o results.json
python main.py export <session-id> --format markdown -o pages.md
python main.py export <session-id> --format json -o -    # stdout
```

`--format` is `json` (LLM extractions, default) or `markdown` (one section per crawled page). There is no `--json` flag; use `-o -` for stdout.

### `research`

Crawls academic sources and stores papers (deduplicated by DOI or arXiv ID) in the LLM database.

```bash
python main.py research -g "..." -u "https://arxiv.org/list/cs.CR/new" --dry-run
python main.py research -g "..." -u "https://arxiv.org/list/cs.CR/new" --max-pages 20
```

`--dry-run` always writes a JSON plan to stdout (there is no separate `--json` flag on `research` itself).

### `research-search`, `research-list`, `research-show`

```bash
python main.py research-search "prompt injection" --json
python main.py research-list --year 2026 --limit 50 --json
python main.py research-show 1 --json
```

### `web`

```bash
python main.py web --port 8420
```

Binds the dashboard at `http://localhost:8420` (default host `0.0.0.0`). `--reload` enables auto-reload. For humans, not agents.

## Radar (`main.py radar ...`)

No LLM. Full reference: [Radar Crawler](Radar-Crawler).

```bash
python main.py radar crawl --dry-run --json
python main.py radar crawl --max-pages 200 --max-depth 1 --json
python main.py radar crawl --topic ai-security --topic chips-export-controls --json
python main.py radar crawl --url https://www.securityweek.com/feed/ --kind feed --topic ai-security --max-items 10 --json
python main.py radar pages --since 2026-11-12 --until 2026-11-14 --json
python main.py radar show 42 --json
python main.py radar runs --json
python main.py radar stats --json
python main.py radar topics --json
python main.py radar export --format jsonl --since 2026-11-12 > pages.jsonl
```

`radar crawl` also accepts `--seeds`, `--concurrency`, `--delay`, `--recent-days`, `--user-agent`, `--strict`, `--verbose`, and `--db`.
