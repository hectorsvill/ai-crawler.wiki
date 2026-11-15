# LLM Providers

On current `main` ([`e81ddcb`](https://github.com/hectorsvill/ai-crawler/commit/e81ddcbc0a9268b849cea6fb051ed7f13e63cd71), which includes the squash-merge of [PR #2](https://github.com/hectorsvill/ai-crawler/pull/2) as `e287cba`) the LLM crawler can run on **Ollama** (default, local) or on **Google Gemini, Anthropic Claude, OpenAI ChatGPT, or DeepSeek**.

`llm/providers.py` has one small class per provider over plain HTTP (aiohttp, no extra dependencies). `llm/client.py` exposes `ChatClient` (still importable as `OllamaClient`) and `LLMClient`. Build a client with `make_llm_client()`; `resolve_models()` fills per-role names. Radar never uses an LLM, regardless of provider.

## Choosing a provider and model

Pick a provider with `--provider` / `-P`, `CRAWLER_LLM__PROVIDER`, or `llm.provider` in YAML. Pick a model with `--model` / `-m` or `CRAWLER_LLM__MODEL`. Defaults when no model is given:

| Provider | Default model | Role override |
|----------|---------------|---------------|
| `ollama` | models in the `ollama:` YAML section | `--model` overrides only the extractor |
| `gemini` | `gemini-3.5-flash-lite` | extractor role: `gemini-3.5-flash` |
| `anthropic` | `claude-haiku-4-5` | — |
| `openai` | `gpt-4.1-mini` | — |
| `deepseek` | `deepseek-chat` | — |

**`gemini-3.5-flash-lite` is the Gemini default.** `gemini-2.5-flash-lite` is retired: a model can still appear in a provider's live list and return HTTP 404 for a given key. Confirm with `llm-ping -m`. Do not document or default to `gemini-2.5-flash-lite`.

The `crewai` workflow still talks to Ollama directly (CrewAI's own LLM wrapper), even if you pass `-P gemini`.

## API keys

Keys come from **environment variables only** — never from YAML, flags, the repo, or URLs. They are sent only in request headers and are redacted from error messages. `doctor` and `models` report names and `configured: true/false`, never values.

| Provider | Env var(s), checked in order |
|----------|------------------------------|
| gemini | `GEMINI_API_KEY`, `GOOGLE_API_KEY` |
| anthropic | `ANTHROPIC_API_KEY` |
| openai | `OPENAI_API_KEY` |
| deepseek | `DEEPSEEK_API_KEY` |

An optional key file is loaded automatically without overriding the real environment: `~/.config/ai-crawler/env` (override the path with `CRAWLER_ENV_FILE`). Keep it mode `600`.

A missing key or unreachable Ollama exits **3** before any crawling.

## Live model lists and `-m` validation

```bash
python main.py models --json                 # every provider: configured, default, models
python main.py models -P gemini --json       # one provider (live API list, cached ~10 min)
python main.py models -P gemini --refresh --json
```

Each provider entry includes `provider`, `configured`, `env_var`, `models` (`id` / `name`), `default_model`, `role_defaults`, `default_model_listed`, `active`, `error`, and `cached`. A missing key is `configured: false` (exit 0), never an error.

Lists come from the provider APIs: Gemini `ListModels` (only `generateContent` models), OpenAI `/v1/models`, Anthropic `/v1/models`, DeepSeek `/models`, Ollama `/api/tags`.

`-P` / `--provider` and `-m` / `--model` work the same on every LLM command (`crawl`, `research`, `resume`, `llm-ping`). Before any live call, `-m` is checked against the live list. An unknown name exits **2** with the closest matches:

```json
{"error": "Unknown model 'gemini-3.5-flsh' for provider 'gemini'. Closest: gemini-3.5-flash, ...",
 "exit_code": 2, "provider": "gemini", "model": "gemini-3.5-flsh", "suggestions": ["gemini-3.5-flash"]}
```

Skip the check with `--no-validate` (for a model the list does not show yet). If the list cannot be fetched (no key, provider down), nothing is decided there; the readiness check then exits 3.

## Token usage

Every LLM call is recorded in table `llm_usage`, in the same SQLite file as sessions (`storage.db_path`, default `crawl_data.db`, or `llm.usage_db_path`). Token counts come from each provider's usage fields (Ollama `prompt_eval_count` / `eval_count`, OpenAI and DeepSeek `usage`, Anthropic `usage.input_tokens` / `output_tokens`, Gemini `usageMetadata`, with thinking tokens counted as output). If a provider omits usage, a tiktoken estimate is stored with `estimated = 1`.

```
llm_usage(id, ts UTC, run_id, provider, model, purpose, prompt_tokens, completion_tokens,
          total_tokens, estimated, cost_usd, latency_ms, ok, error)
```

`run_id` joins to `crawl_sessions.id` (or a label such as `llm-ping`). `cost_usd` is filled only for models in the optional `llm.prices` table (USD per 1M tokens, `{model: {input: x, output: y}}`, prefix match); otherwise it is null.

```bash
python main.py usage --json
python main.py usage --provider gemini --since 2026-11-01 --group-by day --json
python main.py usage --run <session-id> --calls 20 --json
```

`--group-by` is one of `provider`, `model`, `run`, `day`, `purpose`, or `none`.

`crawl --json` includes `provider` and `llm_usage` (token totals for that session).

## Web dashboard

`main.py web --port 8420` is for humans; agents should use the CLI. The UI has a provider dropdown (only configured providers are selectable; others show "no key"), a model dropdown filled from the live list, a Research workflow option, and a token-usage panel.

JSON endpoints (keys are never sent to the browser):

- `GET /api/models` — provider status
- `GET /api/models?provider=gemini` — live list for one provider
- `GET /api/usage?run_id=&provider=&model=&since=&group_by=model`
- `POST /api/crawl` with `{goal, start_url, workflow, provider, model, no_validate}` — an unknown model returns 400 plus `suggestions`; the response includes `usage_url` for per-run tokens

## Config

The `llm:` section of `default_config.yaml` holds `provider` (default `ollama`), `model` (empty = provider default), `timeout` (120), `max_retries` (3), `prices`, and optionally `usage_db_path`. Ollama connection and local model names stay under `ollama:`. See [Configuration](Configuration).
