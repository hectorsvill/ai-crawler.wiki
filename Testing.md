# Testing

The pytest suite is offline: no network access and no Ollama process are required.

```bash
pip install pytest pytest-asyncio   # one-time; not in requirements.txt
.venv/bin/python -m pytest tests/ -q
.venv/bin/python -m pytest tests/test_radar.py -v
.venv/bin/python -m pytest tests/ --cov=. --cov-report=term-missing   # needs pytest-cov
```

`pytest.ini` sets `asyncio_mode = auto` and `testpaths = tests`.

As of `main` at [`d781373`](https://github.com/hectorsvill/ai-crawler/commit/d781373f1da186ca46753921d1f3c4fdcc19d683) the suite contains **177** test functions:

| File | Tests | Covers |
|------|------:|--------|
| `test_agents.py` | 12 | Link filtering, history summarization, extraction merging |
| `test_cli_agent.py` | 11 | Agent-facing CLI: `--json`, `--dry-run`, exit codes, `doctor` |
| `test_crawler_engine.py` | 17 | Link extraction, title parsing, HTML→Markdown |
| `test_llm_client.py` | 17 | Token counting, chunking, JSON fence stripping, LLM cache |
| `test_markdown_export.py` | 19 | Session markdown export |
| `test_models.py` | 17 | Score clamping, action validation, Pydantic validators |
| `test_radar.py` | 23 | Radar crawler, DB, robots policy, CLI |
| `test_respectful.py` | 19 | Domain filter, rate limiter, Playwright detector |
| `test_storage.py` | 5 | Content hash determinism |
| `test_url_utils.py` | 16 | URL normalization |
| `test_use_cases.py` | 21 | Public API surface (`LLMClient`, `CrawlEngine`, `WorkflowRouter`) |

The in-repo README and `docs/usage.md` still said “expect 143 passed” before this wiki was written; that number predates the radar and agent-CLI tests. The 177 figure is a count of `def test_*` / `async def test_*` functions on `d781373`. This environment did not re-run the suite.

Older in-repo docs also omitted `test_cli_agent.py`, `test_radar.py`, and `test_markdown_export.py` from their coverage tables.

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
