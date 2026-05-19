# CLAUDE.md — Django + HTMX

## Project context
_Server-rendered Django app with HTMX for interactivity. HTML over the wire._

## Stack
- Python 3.12+, uv
- Django 5
- htmx 2 (via `django-htmx` for helpers)
- Alpine.js for small client-side sprinkles
- Tailwind via `django-tailwind` or CDN
- PostgreSQL
- pytest-django
- ruff, mypy + django-stubs

## Setup
```bash
uv sync
uv run python manage.py migrate
```

## Common tasks
```bash
uv run python manage.py runserver
uv run python manage.py makemigrations && uv run python manage.py migrate
uv run pytest
uv run ruff check . && uv run ruff format .
```

## Conventions
- **Server renders HTML, HTMX swaps it.** No JSON APIs unless something demands them.
- **Return partials for HTMX requests.** Detect with `request.htmx` (from `django-htmx`); render a fragment template, not the full page.
- **One template = one URL most of the time.** Use template includes (`{% include %}`) for shared partials.
- **Hyperscript / Alpine** for behavior that's purely client-side (toggles, dropdowns). Avoid hand-rolled JS.
- **CSRF** — `hx-headers` includes the token automatically with `django-htmx`'s middleware. Don't disable CSRF.
- **Out-of-band swaps** for updating multiple regions from one response (`hx-swap-oob`).
- **Forms** — Django forms render to HTML; on validation error, return the form template with errors and HTTP 422 so HTMX re-renders it.

## Where things live
- `apps/<name>/views.py` — view functions returning HTML (full or partial).
- `apps/<name>/templates/<name>/` — templates.
- `apps/<name>/templates/<name>/partials/` — HTMX fragments.
- `apps/<name>/urls.py`.
- `templates/base.html` — root layout.
- `static/` — CSS / JS assets.

## Gotchas
- Returning a full page when HTMX expected a partial bloats the swap. Always check `request.htmx`.
- Don't return JSON — HTMX expects HTML. Use the `HX-Trigger` response header to fire client events instead.
- htmx doesn't follow redirects with their original method by default; configure `HX-Redirect` for full-page redirects.
- `{% csrf_token %}` must be in any form, even those submitted by HTMX.
- Cache `select_related` your querysets; SSR amplifies N+1 because every request renders the full template.
