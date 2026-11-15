# Installation & Config

## Prerequisites

- **Python 3.10+** (3.12 recommended). `crewai` requires Python ≤3.13; on 3.14+ it fails to install and the crawler falls back from `crewai` mode to `simple`.
- **Ollama** only if you plan to use the LLM crawler (`crawl`, `research`): [https://ollama.ai/download](https://ollama.ai/download). Radar does not need it.
- **ROCm** is optional, for AMD GPU acceleration. Ollama handles this on Linux when it is present.

## Install

```bash
git clone https://github.com/hectorsvill/ai-crawler.git
cd ai-crawler
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium   # only needed for JS-heavy sites
pip install pytest pytest-asyncio
python main.py doctor --json
```

If `python3 -m venv` fails with `ensurepip is not available` and you cannot install `python3-venv`:

```bash
python3 -m venv --without-pip .venv
curl -sSL https://bootstrap.pypa.io/get-pip.py | .venv/bin/python
.venv/bin/pip install -r requirements.txt
```

`doctor` exits 0 when the radar crawler is usable (`radar_ready`). Check `llm_crawl_ready` and `providers` before running `crawl` or `research`. `llm_crawl_ready` is true when the active provider is ready (Ollama reachable with its models, or the provider's API key set). Doctor reports key names only, never values.

## Ollama models (LLM crawler)

Shipped defaults are in `default_config.yaml` (these win over the looser fallbacks in `config.py`):

| Role | Model | Timeout |
|------|-------|---------|
| Navigator | `qwen3:8b` | 180s |
| Extractor | `qwen2.5:7b` | 180s |
| Router | `llama3.2:3b` | 180s |

```bash
ollama serve &
ollama pull qwen3:8b
ollama pull qwen2.5:7b
ollama pull llama3.2:3b
ollama list
```

You can point at other models with `--model` (extractor only), a custom YAML passed as `--config`, or `CRAWLER_OLLAMA__*` environment variables. See [Configuration](Configuration).

## Config merge order

Later sources win:

1. `default_config.yaml`
2. A file passed as `--config` / `-c`
3. Environment variables `CRAWLER_<SECTION>__<KEY>`

```bash
export CRAWLER_OLLAMA__BASE_URL="http://remote-server:11434"
export CRAWLER_CRAWL__MAX_PAGES=1000
export CRAWLER_STORAGE__DB_PATH="/data/crawl.db"
```

Radar has its own knobs, not the YAML tree:

- `CRAWLER_RADAR_DB` — SQLite path (default `data/crawler.db`)
- `CRAWLER_RADAR_UA` — User-Agent override
- `--db`, `--user-agent`, and the other `radar crawl` flags

API-provider keys (`GEMINI_API_KEY` or `GOOGLE_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `DEEPSEEK_API_KEY`) stay in the environment or in `~/.config/ai-crawler/env`. Do not put keys in YAML. Select a provider with `CRAWLER_LLM__PROVIDER` or `--provider` / `-P`. See [LLM Providers](LLM-Providers).

## Two databases

| Store | Default path | Used by |
|-------|----------------|---------|
| LLM sessions, pages, extractions | `crawl_data.db` (`storage.db_path`) | `crawl`, `research`, `export`, `list-sessions`, the web dashboard |
| Radar pages and runs | `data/crawler.db` | `main.py radar ...` |

Both are gitignored. Do not mix them.

The full field list is on [Configuration](Configuration). User-Agent and robots.txt rules are on [Politeness & User-Agent](Politeness-and-User-Agent).
