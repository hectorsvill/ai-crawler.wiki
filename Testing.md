# Testing

The pytest suite is offline: no network access and no Ollama process or API keys are required.

```bash
pip install pytest pytest-asyncio   # one-time; not in requirements.txt
.venv/bin/python -m pytest tests/ -q
.venv/bin/python -m pytest tests/test_radar.py -v
.venv/bin/python -m pytest tests/ --cov=. --cov-report=term-missing   # needs pytest-cov
```

`pytest.ini` sets `asyncio_mode = auto` and `testpaths = tests`.

As of `main` at [`e81ddcb`](https://github.com/hectorsvill/ai-crawler/commit/e81ddcbc0a9268b849cea6fb051ed7f13e63cd71) the suite has **237** test functions, which expand to **255** collected tests once `@pytest.mark.parametrize` cases are counted (Scout reported 255 passing). The extra 18 cases come from provider/model parametrization and the `war-drones` headline fixtures. This environment counted the functions and expansions from the tree; it did not re-run pytest.

| File | Functions | Collected | Covers |
|------|----------:|----------:|--------|
| `test_agents.py` | 12 | 12 | Link filtering, history summarization, extraction merging |
| `test_citation_meta.py` | 3 | 3 | Citation metadata helpers |
| `test_cli_agent.py` | 11 | 11 | Agent-facing CLI: `--json`, `--dry-run`, exit codes, `doctor` |
| `test_crawler_engine.py` | 17 | 17 | Link extraction, title parsing, HTML→Markdown |
| `test_llm_client.py` | 17 | 17 | Token counting, chunking, JSON fence stripping, LLM cache |
| `test_llm_models.py` | 31 | 33 | Live model lists, `-m` validation (exit 2), `models --json`, web `/api/models` |
| `test_llm_providers.py` | 21 | 28 | Provider HTTP shapes, usage parsing, missing-key handling, key redaction |
| `test_markdown_export.py` | 19 | 19 | Session markdown export |
| `test_models.py` | 17 | 17 | Score clamping, action validation, Pydantic validators |
| `test_radar.py` | 27 | 36 | Radar crawler, DB, robots policy, CLI, `war-drones`, `feed_only` |
| `test_respectful.py` | 19 | 19 | Domain filter, rate limiter, Playwright detector |
| `test_storage.py` | 5 | 5 | Content hash determinism |
| `test_url_utils.py` | 16 | 16 | URL normalization |
| `test_use_cases.py` | 21 | 21 | Public API surface (`LLMClient`, `CrawlEngine`, `WorkflowRouter`) |
| `test_workflow_simple.py` | 1 | 1 | Simple workflow |
| **Total** | **237** | **255** | |

## Writing a new test

Tests live in `tests/`. Use pytest conventions; async tests can rely on `asyncio_mode = auto` or `@pytest.mark.asyncio`.

```python
# tests/test_my_feature.py
import pytest
from my_module import my_function

class TestMyFeature:
    def test_basic_case(self):
        assert my_function("input") == "expected"

    @pytest.mark.asyncio
    async def test_async_case(self):
        result = await async_function()
        assert result is not None
```

## Historical manual runs

[Test Results](Test-Results) is a point-in-time log of ten real-world manual checks (Wikipedia, robots.txt, resume, LangGraph, and so on). It is not the automated suite and is not a current pass/fail status.
