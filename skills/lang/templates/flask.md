# CLAUDE.md — Flask

## Project context
_Small Flask service. Describe what it does._

## Stack
- Python 3.12+
- **uv** for env + deps
- Flask 3
- SQLAlchemy 2.0 + Flask-SQLAlchemy
- Flask-Migrate (Alembic wrapper)
- pydantic v2 for request validation (or marshmallow)
- pytest
- ruff, mypy
- gunicorn for prod

## Setup
```bash
uv sync
uv run flask db upgrade
```

## Common tasks
```bash
uv run flask --app app run --debug         # dev server
uv run flask --app app db migrate -m "msg"
uv run flask --app app db upgrade
uv run pytest
uv run ruff check . && uv run ruff format .
```

## Conventions
- **Application factory pattern** — `create_app()` in `app/__init__.py`. No module-level Flask instance.
- **Blueprints per feature.** Each blueprint has its own routes and (optionally) error handlers.
- **Validate request bodies** with Pydantic models — call `Model.model_validate(request.get_json())`. Don't trust `request.json` directly.
- **Use `flask.g` for per-request state**, not module globals.
- **Config via `Config` classes** loaded from env. Different configs for dev / test / prod.
- **Extensions initialized in factory** — `db.init_app(app)`, not at import time.

## Where things live
- `app/__init__.py` — `create_app()`.
- `app/blueprints/<name>/` — routes per feature.
- `app/models.py` — SQLAlchemy models.
- `app/extensions.py` — `db = SQLAlchemy()` etc., initialized lazily.
- `config.py` — Config classes.
- `migrations/` — Alembic.
- `tests/`

## Gotchas
- Circular imports are common — import inside `create_app()` or inside view functions.
- `db.session` is request-scoped; don't pass sessions across requests.
- Use `gunicorn` (not `flask run`) in prod. Worker count ≈ `2 * CPU + 1`.
- `before_first_request` was removed in Flask 3 — use `with app.app_context():` in `create_app`.
- `jsonify({...})` for JSON responses; returning a raw dict works in Flask 2.2+ but `jsonify` makes status code overrides explicit.
