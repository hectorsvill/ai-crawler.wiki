# Radar Crawler

`main.py radar ...` is a polite, deterministic topic crawler. It does **not** call an LLM. There is no goal prompt, no Ollama dependency, and no navigator/extractor loop. It fetches feeds and HTML, extracts title, date, and Markdown with ordinary parsing, tags pages with keyword rules, and upserts rows into its own SQLite database.

Use it when you want a repeatable, agent-friendly crawl you can inspect and query later. Use the [LLM crawler](Usage) when you need a natural-language goal and structured extraction.

## Why it needs no LLM

- Seeds come from `radar/seeds.yaml` or from `--url` on the command line, not from a model.
- Article links are collected from RSS/Atom feeds or HTML index pages.
- Text is extracted deterministically (`radar/extract.py`).
- Topics are regex keyword matches in `radar/topics.py`, not judgments. Verify tags before reporting anything.
- Re-crawls are idempotent: rows upsert on `url`; identical content under a new URL is recorded as `duplicate_content` without storing the text twice.

## Database

Default path: `data/crawler.db` (gitignored). Override with `--db` or `CRAWLER_RADAR_DB`. This is a separate file from the LLM crawler's `crawl_data.db`.

Schema (`radar/db.py`):

```
runs(id, started_at, ended_at, status, params JSON, pages_fetched, pages_stored,
     pages_failed, pages_skipped, errors JSON)
pages(id, url UNIQUE, canonical_url, domain, title, description, published_at, fetched_at,
      http_status, content_hash, text_md, source_seed, first_run_id, last_run_id, times_seen)
tags(id, name UNIQUE)
page_tags(page_id, tag_id)           -- PK(page_id, tag_id)
pages_fts                            -- FTS5 over (title, text_md), kept in sync by triggers
```

`runs.status` is `running`, `completed`, `failed`, or `partial`. FTS5 is created when the SQLite build supports it; if it does not, queries with `--q` will not work.

Direct SQL is fine for reads:

```bash
sqlite3 data/crawler.db 'SELECT title, url FROM pages ORDER BY published_at DESC LIMIT 10'
```

## Pipeline

1. Load seeds (YAML, or ad-hoc `--url`). Each seed is an RSS/Atom feed or an HTML index. Seeds with `require_match: true` drop feed items whose title/description do not match a topic, so off-topic articles are never fetched.
2. Check robots.txt for the real User-Agent, then fetch each seed and collect candidate article URLs. Feed items older than `--recent-days` (default 7; `0` keeps all) are skipped. Seeds may set `feed_only: true` to store feed entries without fetching article pages.
3. Fetch candidates breadth-first up to `--max-depth` (1–3, default 1) and `--max-pages` (default 200; this cap does not count robots.txt fetches).
4. Extract metadata and Markdown, apply topic tags (seed topics plus keyword matches), and upsert into the DB.

If an article URL fails (for example HTTP 403) but its feed entry was readable, radar stores the feed's title, date, and summary with `http_status` set to the error code and `text_md` left null (`feed_only`).

## Commands

All of these accept `--json` except `radar export`, which writes the export itself to stdout (or to `--output`, with a JSON receipt on stderr). `--db` / `CRAWLER_RADAR_DB` works on the commands that touch the database.

```bash
python main.py radar crawl --dry-run --json
python main.py radar crawl --max-pages 200 --max-depth 1 --json
python main.py radar crawl --topic ai-security --topic chips-export-controls --json
python main.py radar crawl --url https://www.securityweek.com/feed/ --kind feed --topic ai-security --max-items 10 --json
python main.py radar pages --since 2026-11-12 --until 2026-11-14 --json
python main.py radar pages --q '"export controls" AND nvidia' --json   # FTS5 syntax
python main.py radar show 42 --json          # or: radar show --url https://...
python main.py radar runs --json
python main.py radar stats --json
python main.py radar topics --json
python main.py radar export --format jsonl --since 2026-11-12 > pages.jsonl
python main.py radar export --format markdown --no-text --limit 50
```

`radar crawl --json` result:

```
{run_id, status: completed|partial|failed, db_path, elapsed_s,
 counters: {fetched, stored, failed, skipped, feed_only, inserted, updated, unchanged, duplicate_content},
 domains, errors: [{url, error}], skips: [{url, reason}]}
```

Page objects:

```
{id, url, canonical_url, domain, title, description, published_at, fetched_at,
 http_status, content_hash, source_seed, first_run_id, last_run_id, times_seen, tags[, text_md]}
```

`radar crawl` flags worth knowing: `--seeds`, `--concurrency` (default 2, max 8), `--delay` (default 2.0 seconds per domain), `--recent-days`, `--user-agent` / `CRAWLER_RADAR_UA`, `--strict` (exit 5 if any page failed), `--verbose`.

## Topics

Built-in tags, with patterns in `radar/topics.py`:

`frontier-labs`, `open-weights`, `agents-mcp-coding`, `chips-export-controls`, `ai-security`, `war-ukraine-russia`, `war-iran-gulf`, `taiwan-pla`, `war-drones`, `shtf`.

`war-drones` matches military UAV / FPV / Shahed / loitering-munition / USV / C-UAS language, not civilian drone-delivery or camera-drone headlines. Seeds for that topic include Defense Scoop, Breaking Defense, The War Zone, and Defense News's unmanned feed (`radar/seeds.yaml`). A militarnyi.com feed seed is marked `feed_only: true` because its `robots.txt` sets `Crawl-delay: 100`.

A headline match is enough to apply a tag; body text needs two distinct pattern hits so a passing mention does not tag the page. List the patterns with `radar topics --json`.

## Politeness

Radar identifies itself as `ai-crawler-radar/1.0 (+https://github.com/hectorsvill/ai-crawler)`, honors robots.txt (including `Crawl-delay`), waits at least 2 seconds plus jitter between requests to the same domain, caps concurrency at 2, and caps responses at 3 MB. If `Crawl-delay` is above 30 seconds, radar makes only one request to that domain per run; use `feed_only: true` on the seed to store the feed and never fetch articles. Details and the contrast with the LLM crawler are on [Politeness & User-Agent](Politeness-and-User-Agent).
