# LLM Providers

On current `main` ([`d781373`](https://github.com/hectorsvill/ai-crawler/commit/d781373f1da186ca46753921d1f3c4fdcc19d683)) the LLM crawler talks only to **Ollama**.

`llm/client.py` exposes `OllamaClient` (the low-level async wrapper) and `LLMClient` (the façade used by scripts and tests). Models, the base URL, timeout, and retry count live under the `ollama:` section of `default_config.yaml`. There is no provider switch, no cloud API key, and no `llm-ping` or `usage` command on `main`.

Token usage for a crawl is tracked in-process by the module-level `token_usage` singleton and printed in the human summary. It is not persisted to a usage table.

## Shipped Ollama defaults

From `default_config.yaml`:

- Base URL: `http://localhost:11434`
- Navigator: `qwen3:8b`
- Extractor: `qwen2.5:7b`
- Router: `llama3.2:3b`
- Timeout: 180 seconds
- Retries: 3, with a fallback from the extractor model to the navigator model if all retries fail

Override with `--model` (extractor), `--config`, or `CRAWLER_OLLAMA__BASE_URL` / `CRAWLER_OLLAMA__EXTRACTOR_MODEL` / and so on.

## Multi-provider work (not merged)

Open [PR #2](https://github.com/hectorsvill/ai-crawler/pull/2) (`multi-llm-providers`, based on current `main`) adds a provider abstraction so the LLM crawler can also run on **Google Gemini, Anthropic Claude, OpenAI ChatGPT, or DeepSeek**, plus persistent per-call token usage tracking.

That work is **not on `main` yet**. It is waiting on a live Gemini test. Do not assume `-P gemini`, `llm-ping`, `usage`, or `CRAWLER_LLM__PROVIDER` exist until that PR is merged.

When it lands, keys are intended to come from environment variables only (never from the repo or from URLs). Do not commit API keys, and do not put them in YAML.

Radar never uses an LLM, regardless of provider.
