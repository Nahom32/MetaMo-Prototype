# MetaMo Prototype - Improvements & Refactoring Recommendations

## Overview

This document outlines identified issues and recommended improvements for the MetaMo Prototype codebase (~3,900 lines of Python). The core algorithmic logic is sound, but the codebase would benefit from standard Python best practices.

---

## 1. Coding Standards Issues

### 1.1 Code Duplication

**Issue:** Multiple identical functions scattered across files.

| Location                                 | Duplicated Function                                             |
| ---------------------------------------- | --------------------------------------------------------------- |
| `parser.py:74-87`                        | `_clamp01()`, `_clamp11()`                                      |
| `engine_state.py:33-46`                  | `_clamp01()`, `_clamp11()`                                      |
| `parser.py:13-17`, `graph.py:41-46`      | `_get_provider()`                                               |
| `parser.py:20-23`, `graph.py:49-53`      | `_get_model()`                                                  |
| `parser.py:139-254`, `parser.py:257-372` | `_parse_with_gemini()`, `_parse_with_openai()` (~90% duplicate) |

**Recommendation:** Create a shared `utils.py` module:

```python
# utils.py
def clamp01(value: float) -> float:
    return max(0.0, min(1.0, value))

def clamp11(value: float) -> float:
    return max(-1.0, min(1.0, value))

def get_provider(env_var: str, supported: set[str], default: str) -> str:
    import os
    provider = os.getenv(env_var, default).strip().lower()
    if provider not in supported:
        raise RuntimeError(f"Unsupported provider. Use: {supported}")
    return provider
```

### 1.2 Large Functions (SRP Violations)

**Issue:** Functions doing too many things.

| File                | Function                 | Lines | Recommendation                                                    |
| ------------------- | ------------------------ | ----- | ----------------------------------------------------------------- |
| `engine.py`         | `step()`                 | 225   | Split into `score Actions()`, `apply_guards()`, `select_winner()` |
| `engine_state.py`   | `_appraise_modulators()` | 220   | Split modulator appraisal per category                            |
| `engine_scoring.py` | `_score_actions()`       | 240   | Split per-action scoring into separate functions                  |
| `runner.py`         | `main()`                 | 320   | Extract session loading, evaluation logic, logging                |

### 1.3 Magic Numbers

**Issue:** Hardcoded thresholds/weights without explanation.

**Examples in `engine_routing.py`:**

- `cx >= 0.78`, `ambiguity <= 0.35` (line 41)
- `needs_task_plan < 0.45` (line 40)
- `0.70 + 0.30 * (1.0 - u)` (line 393)

**Recommendation:** Use named constants:

```python
# constants.py
class DecomposeThresholds:
    MIN_COMPLEXITY = 0.78
    MAX_AMBIGUITY = 0.35
    REFLECTIVE_INTENT = 0.75

class ScoringModifiers:
    URGENCY_WEIGHT = 0.35
    FAMILIARITY_WEIGHT = 0.20
    THRESHOLD_PENALTY = 0.35
```

### 1.4 Type Hints

**Issue:** Inconsistent or missing type annotations.

**Before:**

```python
def _goal_weights(goals: dict, urgency: float, ...) -> dict:
```

**After:**

```python
from typing import TypedDict

class GoalWeights(TypedDict):
    efficiency: float
    accuracy: float
    success_moderate: float

def _goal_weights(goals: GoalDict, urgency: float, ...) -> GoalWeights:
```

**Recommendation:** Use `TypedDict` for all state containers (`goals`, `anti_goals`, `modulators`, `params`).

---

## 2. Security Improvements

### 2.1 API Key Handling

**Current Issue:** Keys loaded via `load_dotenv()` in multiple places.

```python
# parser.py:32
load_dotenv()

# graph.py:42, 57
load_dotenv()
```

**Recommendation:** Single initialization point:

```python
# secrets.py
from functools import lru_cache
from dotenv import load_dotenv

@lru_cache()
def get_api_key(provider: str) -> str:
    load_dotenv()
    key = os.getenv(f"{provider.upper()}_API_KEY")
    if not key:
        raise RuntimeError(f"{provider.upper()}_API_KEY missing")
    return key
```

### 2.2 Input Validation

**Current Issue:** User query passed directly to LLM.

**Recommendation:** Add validation layer:

```python
def validate_query(query: str, max_length: int = 2000) -> str:
    if not query or not query.strip():
        raise ValueError("Query cannot be empty")
    if len(query) > max_length:
        raise ValueError(f"Query exceeds {max_length} characters")
    return query.strip()
```

### 2.3 Error Handling

**Current Issue:** Silent exception swallowing.

```python
# parser.py:253, 371
except Exception:
    return None  # Silently fails
```

**Recommendation:** Specific exception handling:

```python
class ParserError(Exception):
    pass

def _parse_with_gemini(...) -> dict | None:
    try:
        # ...
    except JSONDecodeError as e:
        logger.warning(f"JSON parse failed: {e}")
        return None
    except APIError as e:
        logger.error(f"LLM API error: {e}")
        raise ParserError(f"Provider failed: {e}") from e
```

### 2.4 State Mutation

**Current Issue:** In-place dict mutation could cause state bleeding.

**Recommendation:** Use immutable updates:

```python
from copy import deepcopy

def post_update(context: dict, state: dict, decision: dict) -> dict:
    new_state = deepcopy(state)
    # Modify new_state, not original
    new_state["turn_count"] = state["turn_count"] + 1
    return new_state
```

---

## 3. Architecture Improvements

### 3.1 Dependency Injection

**Current Issue:** LLM clients instantiated directly.

```python
# graph.py:56-83
def _llm() -> Any:
    # Direct instantiation - hard to mock
    llm = ChatOpenAI(...)
```

**Recommendation:** Inject LLM client:

```python
from dataclasses import dataclass
from typing import Protocol

class LLMClient(Protocol):
    def invoke(self, prompt) -> str: ...

@dataclass
class LangGraphApp:
    llm_client: LLMClient

    def run(self, query: str) -> str:
        return self.llm_client.invoke(query)

# For testing
class MockLLM:
    def invoke(self, prompt) -> str:
        return '{"action": "act_respond"}'

app = LangGraphApp(llm_client=MockLLM())
```

### 3.2 Module Structure

**Current:** Flat structure with tight coupling.

**Recommended:**

```
metamo/
├── __init__.py
├── core/
│   ├── __init__.py
│   ├── engine.py       # Decision orchestration
│   ├── scoring.py    # Action scoring
│   └── routing.py     # Guardrails
├── state/
│   ├── __init__.py
│   ├── manager.py    # State management
│   └── types.py      # TypedDict definitions
├── parser/
│   ├── __init__.py
│   ├── context.py    # Context parsing
│   └── validators.py # Input validation
├── graph/
│   ├── __init__.py
│   └── builder.py    # LangGraph construction
├── llm/
│   ├── __init__.py
│   ├── client.py     # LLM client abstraction
│   └── providers.py # OpenAI/Gemini adapters
├── utils/
│   ├── __init__.py
│   ├── clamping.py  # Shared utilities
│   └── constants.py
└── config.py         # Configuration
```

---

## 4. Testing Improvements

### 4.1 Current State

- No pytest/unittest framework
- Only `runner.py` integration tests
- Tests make real API calls
- No mocking

### 4.2 Recommended Test Structure

```
tests/
├── __init__.py
├── unit/
│   ├── __init__.py
│   ├── test_scoring.py
│   ├── test_routing.py
│   ├── test_state.py
│   └── test_utils.py
├── integration/
│   ├── __init__.py
│   ├── test_engine.py
│   └── test_parser.py
└── fixtures/
    ├── session_short.py
    └── mock_responses.py
```

### 4.3 Example Unit Tests

```python
# tests/unit/test_utils.py
import pytest
from metamo.utils import clamp01, clamp11

class TestClamp:
    def test_clamp01_below_range(self):
        assert clamp01(-0.5) == 0.0

    def test_clamp01_above_range(self):
        assert clamp01(1.5) == 1.0

    def test_clamp01_within_range(self):
        assert clamp01(0.5) == 0.5

    def test_clamp11_negative(self):
        assert clamp11(-1.5) == -1.0

# tests/unit/test_scoring.py
from metamo.core.scoring import _score_actions

class TestScoring:
    def test_respond_high_ambiguity(self):
        scores = _score_actions(
            ambiguity=0.9,
            # ... required parameters
        )
        assert scores["act_respond"] < scores["act_clarify"]
```

### 4.4 Mock LLM for Testing

```python
# tests/fixtures/mock_responses.py
class MockLLMResponse:
    def __init__(self, content: str):
        self.content = content

    def __call__(self, prompt):
        return self

# In parser tests
@pytest.fixture
def mock_gemini(monkeypatch):
    def fake_llm(*args, **kwargs):
        return MockLLMResponse(
            '{"urgent": false, "complexity": 0.3, "ambiguity": 0.2}'
        )
    monkeypatch.setattr("langchain_google_genai.ChatGoogleGenerativeAI", fake_llm)
```

---

## 5. Development Workflow

### 5.1 Add Configuration Files

**pyproject.toml:**

```toml
[project]
name = "metamo"
version = "0.1.0"
requires-python = ">=3.11"

[tool.ruff]
line-length = 88
select = ["E", "F", "I", "N", "W"]

[tool.mypy]
python_version = "3.11"
strict = true

[tool.pytest.ini_options]
testpaths = ["tests"]
```

### 5.2 Add Quality Gates

```bash
# Makefile
.PHONY: lint test typecheck

lint:
 ruff check .

typecheck:
 mypy .

test:
 pytest tests/

all: lint typecheck test
```

### 5.3 CI/CD

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install -e ".[dev]"
      - run: make lint
      - run: make typecheck
      - run: make test
```

---

## 6. Priority Matrix

| Priority | Item                        | Effort | Impact |
| -------- | --------------------------- | ------ | ------ |
| High     | Extract shared utilities    | Low    | High   |
| High     | Add input validation        | Medium | High   |
| High     | Add unit tests with mocks   | Medium | High   |
| Medium   | Split large functions       | Medium | Medium |
| Medium   | Add TypedDict definitions   | Medium | Medium |
| Medium   | Document magic numbers      | Medium | Medium |
| Medium   | Centralize API key handling | Low    | Medium |
| Low      | Dependency injection        | High   | Medium |
| Low      | Package restructuring       | High   | Low    |

---

## 7. Quick Wins (Start Here)

### 7.1 Create Utils Module

```python
# utils.py
"""Shared utilities for MetaMo."""

from __future__ import annotations

def clamp01(value: float) -> float:
    """Clamp float to [0.0, 1.0] range."""
    if value < 0.0:
        return 0.0
    if value > 1.0:
        return 1.0
    return value

def clamp11(value: float) -> float:
    """Clamp float to [-1.0, 1.0] range."""
    if value < -1.0:
        return -1.0
    if value > 1.0:
        return 1.0
    return value

def coerce_bool(value) -> bool | None:
    """Coerce value to bool, or None if unparseable."""
    if isinstance(value, bool):
        return value
    if isinstance(value, (int, float)):
        return bool(value)
    if isinstance(value, str):
        text = value.strip().lower()
        if text in {"true", "yes", "y", "1"}:
            return True
        if text in {"false", "no", "n", "0"}:
            return False
    return None
```

### 7.2 Add Type Definitions

```python
# state/types.py
"""Type definitions for MetaMo state containers."""

from typing import TypedDict, Literal

Action = Literal[
    "act_respond", "act_search", "act_verify", "act_clarify",
    "act_decompose", "act_think", "act_synthesize",
]

class GoalsDict(TypedDict):
    efficiency: float
    accuracy: float
    success_moderate: float
    knowledge: float
    novelty: float
    success_breakthrough: float
    coherence: float
    originality: float
    social: float
    help_short: float
    help_long: float
    over_beneficial: float
    over_safety: float
    over_honesty: float

class AntiGoalsDict(TypedDict):
    hallucinate: float
    redundant: float
    rabbit_hole: float
    premature: float
```

### 7.3 Add Secrets Module

```python
# secrets.py
"""Centralized API key management."""

from functools import lru_cache
from os import getenv
from dotenv import load_dotenv

load_dotenv()

@lru_cache(maxsize=1)
def get_api_key(provider: str) -> str:
    """Get API key for provider, raising if missing."""
    key = getenv(f"{provider.upper()}_API_KEY")
    if not key:
        raise RuntimeError(
            f"{provider.upper()}_API_KEY not found in environment"
        )
    return key
```

---

## Summary

The codebase has solid algorithmic foundations but needs:

1. **Code organization:** Extract shared utilities, add TypedDict definitions
2. **Security:** Centralize secrets, add input validation, improve error handling
3. **Testing:** Add pytest with mocks for LLM calls
4. **Type safety:** Add consistent type hints throughout
5. **Documentation:** Explain scoring rationale, document magic numbers

Start with the quick wins in Section 7 to build momentum before tackling larger refactoring.

