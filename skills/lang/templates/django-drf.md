# CLAUDE.md — Django + DRF

## Project context
_Django REST API. Describe what it serves._

## Stack
- Python 3.12+
- **uv** for env + deps
- Django 5
- Django REST Framework
- PostgreSQL
- Celery + Redis for background jobs
- pytest-django
- ruff (lint + format), mypy + django-stubs
- gunicorn + uvicorn worker for ASGI

## Setup
```bash
uv sync
uv run python manage.py migrate
```

## Common tasks
```bash
uv run python manage.py runserver
uv run python manage.py makemigrations
uv run python manage.py migrate
uv run python manage.py createsuperuser
uv run pytest
uv run ruff check . && uv run ruff format .
uv run mypy .
```

## Conventions
- **Apps are bounded contexts.** Keep each app under `apps/<name>/` with its own models, serializers, views, urls.
- **Fat models, thin views.** Business logic in model methods or `services.py`; views just orchestrate.
- **Serializers do validation.** Don't validate in views.
- **ViewSets + routers** for CRUD; `APIView` for one-off endpoints.
- **Permissions** — DRF `permission_classes` per view. Default to `IsAuthenticated` and opt in to public.
- **Migrations are checked in.** Always run `makemigrations` after model changes.
- **Settings split** — `settings/base.py`, `settings/dev.py`, `settings/prod.py`. Load via `DJANGO_SETTINGS_MODULE`.
- **Secrets via env** — `django-environ` or `pydantic-settings`. Never commit `.env`.

## Where things live
- `apps/<name>/models.py` — ORM models.
- `apps/<name>/serializers.py` — DRF serializers.
- `apps/<name>/views.py` — viewsets / api views.
- `apps/<name>/urls.py` — app-level routes.
- `config/urls.py` — root URLconf.
- `config/settings/` — environment-specific settings.
- `tests/` or `apps/<name>/tests/` — pytest tests.

## Gotchas
- N+1 queries are easy to write — use `select_related` / `prefetch_related`. Verify with `django-debug-toolbar`.
- `Model.save()` doesn't run validators; call `full_clean()` if you bypass serializers.
- Don't catch `DoesNotExist` broadly — let DRF's 404 handler do it via `get_object_or_404`.
- Test DB is recreated per session — heavy migrations slow tests. Use `--reuse-db` locally.
- `ModelSerializer` writes all writable fields by default; explicitly list `fields` to avoid mass-assignment surprises.
