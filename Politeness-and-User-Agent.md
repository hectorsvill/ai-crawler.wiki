# Politeness & User-Agent

ai-crawler identifies itself. It does not pretend to be a web browser by default.

## Defaults

| Crawler | Default User-Agent | How to override |
|---------|--------------------|-----------------|
| LLM crawler (`crawl`, `research`) | `ai-crawler/1.0 (+https://github.com/hectorsvill/ai-crawler)` | `crawl.user_agents` in YAML (a list; the engine picks one at random per `UserAgentRotator` call). The shipped list has this single honest string. |
| Radar | `ai-crawler-radar/1.0 (+https://github.com/hectorsvill/ai-crawler)` | `radar crawl --user-agent` or `CRAWLER_RADAR_UA` |

The LLM crawler also sends that same honest UA when it fetches `robots.txt` (`ROBOTS_FETCH_UA` in `crawler/robots.py`). Radar evaluates robots.txt and subsequent fetches with the same real UA.

## robots.txt

The two crawlers do **not** treat a failed robots.txt fetch the same way.

**Radar** follows RFC 9309:

- HTTP 4xx (including 404) → no restrictions (allow)
- HTTP 5xx or a network error → **disallow** everything on that origin
- A successful `robots.txt` is parsed and checked for the real User-Agent
- `Crawl-delay` is honoured (the per-domain wait is `max(delay, crawl_delay)` plus 0–0.5s of jitter)

**LLM crawler** (`crawler/robots.py`) is **fail-open**:

- HTTP 200 → parse and enforce
- HTTP 404, any other non-200 status, or a network error → treat as allow-all
- Exceptions during `can_fetch` also return allowed

Older docs said the LLM crawler “fails open” without contrasting it with radar. Both behaviours are intentional today; do not assume they match.

## Rate limits and caps

**Radar** (defaults):

- At least 2 seconds between requests to the same domain, plus up to 0.5s jitter
- Global concurrency 2 (flag `--concurrency`, max 8)
- 3 MB response cap
- Hard `--max-pages` budget (robots.txt fetches are not counted)
- `Crawl-delay` from robots.txt is honoured; if it is above 30 seconds, radar makes only one request to that domain per run
- Seeds may set `feed_only: true` to store feed entries without fetching article pages (used when a site's `Crawl-delay` is too large to follow articles politely)

**LLM crawler** (from `default_config.yaml`):

- Token-bucket rate limit: `rate_limit_per_domain` (default 2 requests/second)
- Additional random delay from `delay_range` (default 1.0–3.0 seconds) on the same domain
- `max_pages` / `max_depth` caps
- Domain allowlist and denylist (glob patterns; `*.example.com` also matches `example.com`)

## Browser User-Agents

An **opt-in browser-UA mode for critical research is planned but not built yet**. There is no flag today that restores a rotating Chrome or Firefox identity.

What exists now:

- The LLM crawler still has a `user_agents` list and a rotator. The default list is the single honest UA above. You can add other strings to that list in a local config if a site's terms allow it, but that is a manual config change, not a supported “browser mode.”
- Radar accepts only a single UA override (`--user-agent` / `CRAWLER_RADAR_UA`). It does not rotate identities.

Earlier versions shipped a pool of browser User-Agents. That default was removed in the agent-ready work now on `main`.
