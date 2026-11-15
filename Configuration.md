# Configuration

Moved from `docs/configuration.md` and updated against `main` at `e81ddcb`.

All LLM-crawler settings live in `default_config.yaml`. Override any value by:

1. Providing a custom YAML file via `--config my_config.yaml`
2. Setting `CRAWLER_*` environment variables

Merge order: **defaults → custom YAML → env vars** (later wins).

Radar does not use this YAML. It is configured with flags and `CRAWLER_RADAR_DB` / `CRAWLER_RADAR_UA`. See [Radar Crawler](Radar-Crawler).

## Shipped `default_config.yaml`

```yaml
# ── Ollama / LLM settings ──────────────────────────────────────────────────

ollama:
  base_url: "http://localhost:11434"
  # Fast-ish navigation model. The Pydantic class default is qwen2.5:1.5b;
  # the shipped YAML (which actually loads) is qwen3:8b.
  navigator_model: "qwen3:8b"
  extractor_model: "qwen2.5:7b"
  router_model: "llama3.2:3b"
  timeout: 180
  max_retries: 3

# ── API providers (optional; default remains local Ollama) ───────────────────

llm:
  # ollama | gemini | anthropic | openai | deepseek   (env: CRAWLER_LLM__PROVIDER)
  provider: "ollama"
  # Empty = provider default (gemini-3.5-flash-lite, claude-haiku-4-5, gpt-4.1-mini, deepseek-chat)
  model: null
  timeout: 120
  max_retries: 3
  prices: {}    # optional {model: {input: $/1M, output: $/1M}} for cost_usd
  # API keys: env vars only, or ~/.config/ai-crawler/env (chmod 600). Never put keys in YAML.

# ── Crawl behaviour ─────────────────────────────────────────────────────────

crawl:
  max_depth: 5
  max_pages: 500
  rate_limit_per_domain: 2  # token-bucket requests/sec per domain
  delay_range: [1.0, 3.0]   # extra random delay on the same domain, seconds

  # Honest, identifiable UA. robots.txt is evaluated against it.
  # The list still supports more than one string (a rotator picks at random),
  # but the shipped default is this single UA. There is no browser-UA mode yet.
  user_agents:
    - "ai-crawler/1.0 (+https://github.com/hectorsvill/ai-crawler)"

  domain_allowlist: []      # empty = no restriction; *.example.com matches example.com
  domain_denylist: []       # takes precedence over the allowlist if both match
  use_playwright_for: []    # force JS rendering; otherwise auto-upgrade if static < 500 chars

  # Declared in YAML and config.py, but not read by the crawl engine as of e81ddcb.
  # Do not expect these to change behaviour until they are wired up.
  sitemap_enabled: true
  sitemap_max_urls: 10000
  sitemap_priority_boost: 0.1
  priority_depth_decay: 0.15
  priority_url_heuristics: true
  backoff_base: 2.0
  backoff_max: 120.0
  rate_recovery_factor: 1.2
  rate_success_window: 5
  max_retries_per_url: 3
  incremental_crawl: false
  incremental_older_than_days: 7
  conditional_requests: true

storage:
  db_path: "crawl_data.db"

workflow:
  default: "auto"   # or simple | langgraph | crewai
```

Older docs listed rotating Mozilla browser User-Agents, `navigator_model: qwen2.5:7b`, `router_model: qwen2.5:7b`, and `timeout: 120`. Those were stale relative to the shipped YAML.

## Environment variable overrides

Pattern: `CRAWLER_<SECTION>__<KEY>=value`

```bash
export CRAWLER_OLLAMA__BASE_URL="http://gpu-server:11434"
export CRAWLER_OLLAMA__EXTRACTOR_MODEL="mistral:7b"
export CRAWLER_OLLAMA__TIMEOUT=180
export CRAWLER_CRAWL__MAX_PAGES=1000
export CRAWLER_CRAWL__MAX_DEPTH=3
export CRAWLER_CRAWL__RATE_LIMIT_PER_DOMAIN=1
export CRAWLER_STORAGE__DB_PATH="/data/crawl.db"
export CRAWLER_WORKFLOW__DEFAULT="simple"

# API provider (keys stay in GEMINI_API_KEY etc., not in these overrides)
export CRAWLER_LLM__PROVIDER="gemini"
export CRAWLER_LLM__MODEL="gemini-3.5-flash-lite"
```

## Model recommendations

| Model | Best used as | Notes |
|-------|-------------|-------|
| `qwen3:8b` | navigator (shipped default) | Current YAML default |
| `qwen2.5:7b` | extractor (shipped default) | Strong JSON instruction-following |
| `llama3.2:3b` | router (shipped default) | Small classification model |
| `qwen2.5:1.5b` | navigator | Still a reasonable smaller alternative |
| `qwen2.5:14b` | extractor | Higher quality, slower |
| `mistral:7b` | extractor | Good alternative if qwen is unavailable |
| `phi4-mini` | navigator | Fast on CPU |
| `deepseek-r1:8b` | extractor | Better reasoning for ambiguous schemas |

These are Ollama tags. API providers (`gemini`, `anthropic`, `openai`, `deepseek`) use the defaults and live lists documented on [LLM Providers](LLM-Providers). The Gemini default is `gemini-3.5-flash-lite`; `gemini-2.5-flash-lite` is retired and can 404 even if a list still shows it.

## Per-run CLI overrides

```bash
python main.py crawl --goal "..." --start-url "..." --model mistral:7b
python main.py crawl --goal "..." --start-url "..." --max-pages 10 --max-depth 2
python main.py crawl --goal "..." --start-url "..." --workflow simple
python main.py crawl --goal "..." --start-url "..." --config production.yaml
```

## Example configs

### Fast, polite single-page extraction

```yaml
crawl:
  max_depth: 0
  max_pages: 1
  rate_limit_per_domain: 1.0
  delay_range: [2.0, 4.0]
ollama:
  extractor_model: "qwen2.5:7b"
  timeout: 60
```

### Deep research crawl on a single site

```yaml
crawl:
  max_depth: 5
  max_pages: 500
  rate_limit_per_domain: 1.0
  delay_range: [2.0, 5.0]
  domain_allowlist:
    - "*.docs.python.org"
ollama:
  navigator_model: "qwen3:8b"
  extractor_model: "qwen2.5:7b"
  timeout: 180
workflow:
  default: "langgraph"
```
