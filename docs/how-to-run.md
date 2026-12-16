# How to run Hamzaban locally

## Requirements
Git, Docker Desktop, uv, Python 3.13.

## First time
1. Copy the example settings: `cp .env.example .env`
2. Open `.env` and replace every `change-me...` value with a long random value.
3. Start everything: `docker compose up -d --build`
4. Create the database tables: `docker compose exec backend python manage.py migrate`
5. Open http://localhost:8000/api/health/ (it must answer {"status": "ok"}).

## Daily use
- Start: `docker compose up -d`
- Stop: `docker compose down` (data is kept in the mysql_data volume)
- Logs: `docker compose logs -f backend`

## Tests and code style (without Docker)
    cd backend
    uv run ruff check .
    uv run ruff format .
    uv run pytest

## Environments
- local: config.settings.local (Docker Compose on your machine)
- test: config.settings.test (pytest and GitHub Actions)
- production: config.settings.production (server, Sprint 14)

## Rules
- Never commit `.env`.
- Every change goes through a branch and a Pull Request.
