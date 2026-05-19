# CLAUDE.md — FastAPI + PostgreSQL

## Project context
_HTTP API service backed by Postgres. Describe what it serves._

## Stack
- Python 3.12+
- **uv** for environment + dependency management
- FastAPI
- SQLAlchemy 2.0 (async) + asyncpg
- Alembic for migrations
- Pydantic v2 for validation
- pytest + pytest-asyncio + httpx for tests
- ruff (lint + format), mypy (strict)

## Setup
```bash
uv sync                                # install deps from uv.lock
uv run alembic upgrade head            # apply migrations
```

## Common tasks
```bash
uv run fastapi dev app/main.py             # dev server with reload, :8000
uv run pytest                              # tests
uv run pytest --cov=app                    # with coverage
uv run ruff check . && uv run ruff format .
uv run mypy app
uv run alembic revision --autogenerate -m "msg"
uv run alembic upgrade head
```

## Conventions
- **Async everywhere** — async routes, async SQLAlchemy session, asyncpg driver.
- **Pydantic v2** — `BaseModel` for request / response schemas, separate from ORM models.
- **Layering** — `routers/` (HTTP), `services/` (business logic), `repositories/` (DB queries), `models/` (SQLAlchemy), `schemas/` (Pydantic).
- **Dependencies** — `Depends(...)` for DB sessions, auth, current_user. Keep them small and composable.
- **Migrations are mandatory** — never edit `models/` without an Alembic revision.
- **Tests use a real Postgres** (test container or schema), not SQLite. Sync mocks at the boundary, not the DB layer.
- **Settings** — `pydantic-settings` reading from env / `.env`. Never hardcode.

## Where things live
- `app/main.py` — FastAPI app + router includes.
- `app/routers/` — HTTP endpoints.
- `app/services/` — business logic.
- `app/repositories/` — DB access.
- `app/models/` — SQLAlchemy models.
- `app/schemas/` — Pydantic request / response.
- `alembic/` — migrations.
- `tests/` — pytest.
- `pyproject.toml` — single source of truth for deps + tool config.

## Gotchas
- Don't mix sync and async SQLAlchemy sessions — pick async and stay there.
- `AsyncSession` is per-request; don't share across coroutines.
- `Depends(get_db)` must yield (not return) for cleanup to run.
- Long-running DB calls block the event loop — push CPU-heavy work to a worker (`asyncio.to_thread`, Celery, RQ).
- `Body(...)` for raw JSON bodies; for forms use `Form(...)`. Mixing fails silently.
