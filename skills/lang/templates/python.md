# CLAUDE.md — Python Client / Library

## Project context
_Python package — typically an API client / SDK for some service, or a general-purpose library. Describe what it wraps or what it does._

## Stack
- Python 3.10+ (support back to the oldest version your users need)
- **uv** for env + deps; published to PyPI as a wheel
- HTTP: **httpx** (sync + async with the same client interface)
- Models / validation: **Pydantic v2**
- Retries: `tenacity` (or `httpx`'s transport retries for simple cases)
- Tests: **pytest** + `pytest-asyncio` + `respx` (httpx mock) + `pytest-cov`
- Linting / formatting: **ruff** (single tool for both)
- Type checking: **mypy** strict; ship a `py.typed` marker for downstream
- Docs: `mkdocs-material` (optional)

## Setup
```bash
uv sync                       # install deps + dev deps from uv.lock
uv run pytest                 # sanity check
```

## Common tasks
```bash
uv run pytest                          # tests
uv run pytest --cov=<package>          # with coverage
uv run ruff check . && uv run ruff format .
uv run mypy src
uv build                               # wheel + sdist to dist/
uv publish                             # to PyPI (requires UV_PUBLISH_TOKEN)
uv add <package>                       # add a runtime dep
uv add --dev <package>                 # add a dev dep
```

## Conventions
- **`src/` layout.** Code lives in `src/<package>/`, not at the repo root — prevents accidentally importing the working copy instead of the installed wheel during tests.
- **One client class is the public entry point.** Typically `Client` (sync) and `AsyncClient` (async). Both wrap the same `httpx` transport.
- **Pydantic v2 models for request / response.** Export them from `__init__.py`. Don't return raw dicts — users want autocomplete.
- **Typed exception hierarchy.** Define a base `ClientError` and specific subclasses (`AuthError`, `RateLimitError`, `NotFoundError`). Map HTTP statuses to them in one place.
- **Public API in `__init__.py`** — explicit `__all__`. Anything not in `__all__` is internal and may change without a major bump.
- **`py.typed` marker file** in the package so consumers' type checkers see your annotations.
- **Configuration via constructor args**, with optional env-var fallbacks (`API_TOKEN` etc.). Document precedence.
- **Timeouts and retries are explicit**, with sane defaults (e.g., 30s total timeout, 3 retries on 5xx / network errors with exponential backoff).
- **No print statements.** Use `logging.getLogger(__name__)`; let the consuming app configure log handlers.
- **Pin major versions of deps** (`httpx >=0.27,<1.0`), not exact versions — users may have their own constraints.
- **Tests mock the network**, not the client. `respx` intercepts httpx requests so you test the real client code paths.

## Where things live
- `src/<package>/__init__.py` — public API: `Client`, `AsyncClient`, models, exceptions.
- `src/<package>/client.py` — sync client.
- `src/<package>/_async_client.py` — async client (or single client with both interfaces).
- `src/<package>/models.py` — Pydantic models.
- `src/<package>/exceptions.py` — typed exception hierarchy.
- `src/<package>/_http.py` — shared httpx transport / retry config (underscore-prefixed = internal).
- `src/<package>/py.typed` — empty marker file.
- `tests/` — pytest tests.
- `pyproject.toml` — package metadata, deps, tool config (ruff, mypy, pytest).
- `README.md` — quickstart, install, link to docs.

## Gotchas
- Forgetting `py.typed` means downstream `mypy` ignores your types — silent loss of UX.
- Pydantic v2's `model_dump()` returns a dict; `model_dump_json()` returns a string. Don't mix them up at API boundaries.
- `httpx.Client` and `httpx.AsyncClient` must be closed — use them as context managers in the SDK, and document the recommended pattern for users.
- A long-lived module-level `Client()` works but leaks connections at interpreter exit if you don't close it; prefer per-request or app-scoped clients.
- Pinning httpx too loosely (`httpx`) breaks users when httpx releases a major version. Pin `<1.0`.
- `from <package> import *` is a hint that `__all__` is wrong; keep it tight.
- Test against the real Pydantic version your users have — `from pydantic import BaseModel` behaves differently in v1 vs v2. Don't support both unless you must.
