# HazardSense — AI-Powered Industrial Safety Monitoring

Real-time computer-vision safety monitoring for industrial workspaces:
missing PPE, restricted-zone intrusion, falls, fire/smoke detection,
incident management, live alerts, audits, and safety analytics.

- **Frontend:** React 19 + TypeScript + Vite + Tailwind (existing SPA, preserved)
- **Backend:** Python 3.12+ / FastAPI / SQLAlchemy 2.0 / Alembic / JWT+RBAC
- **Database:** PostgreSQL (dev default: SQLite)
- **AI:** Pluggable detector interface (YOLO-family); OpenCV video pipeline
- **Realtime:** FastAPI WebSockets for alert/incident/camera events

## Repository layout

```
src/                  React frontend (pages under src/components)
backend/              FastAPI application
  app/api/v1/         REST + WebSocket endpoints
  app/models/         SQLAlchemy models
  app/services/       Auth, rule engine, analytics, storage, seed
  app/ai/             Detector interface + inference pipeline
  migrations/         Alembic migrations
  tests/              pytest suite
docker-compose.yml    Postgres + API
```

## Quick start — full stack

**Prerequisites:** Node.js 20+, Python 3.12+.

```bash
# 1. PostgreSQL (Docker is the quickest option)
docker run -d --name hazardsense-pg \
  -e POSTGRES_USER=hazardsense \
  -e POSTGRES_PASSWORD=hazardsense \
  -e POSTGRES_DB=hazardsense \
  -p 5432:5432 -v hazardsense-pgdata:/var/lib/postgresql/data \
  postgres:16-alpine

# 2. Backend
cd backend
python -m venv .venv
.venv/Scripts/activate          # Windows (use .venv/bin/activate elsewhere)
pip install -r requirements.txt
cp .env.example .env            # PostgreSQL URL; see the SQLite fallback below
alembic upgrade head            # create/upgrade the schema
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
# API: http://localhost:8000  ·  Docs: http://localhost:8000/docs

# 3. Frontend (new terminal — keep the backend running)
cd ..
npm install
npm run dev                     # http://localhost:3000
```

The bundled `.env` sets `VITE_API_URL=/`, so the browser calls `/api/v1/...`
on port 3000 and Vite proxies those requests (and the WebSocket) to
`VITE_PROXY_TARGET` (default `http://127.0.0.1:8000`). That keeps requests
same-origin, so CORS and `localhost` vs `127.0.0.1` differences cannot break
sign-in. Set `VITE_API_URL=http://localhost:8000` to bypass the proxy and call
the API directly (the backend's `FRONTEND_URL` CORS list allows both
`http://localhost:3000` and `http://127.0.0.1:3000`).

Without `VITE_API_URL` the app runs in demo mode (localStorage, bundled sample
data) — useful for UI work.

### PostgreSQL (recommended)

PostgreSQL is the opinionated default in `backend/.env.example`; SQLite remains
the code-level zero-configuration fallback (omit `DATABASE_URL` or set it to
`sqlite:///./hazardsense.db`). The API prefers the psycopg 3 driver
(`postgresql+psycopg://`); bare `postgres://` / `postgresql://` URLs are
normalised automatically.

If the psycopg binary DLL is blocked (for example by Windows Application
Control), use the pure-Python driver that is also installed from
`requirements.txt`:

```bash
DATABASE_URL=postgresql+pg8000://hazardsense:hazardsense@localhost:5432/hazardsense
```

```bash
# 1. Create the database and role (once)
psql -U postgres -c "CREATE USER hazardsense WITH PASSWORD 'hazardsense';"
psql -U postgres -c "CREATE DATABASE hazardsense OWNER hazardsense;"

# 2. Point the backend at PostgreSQL (backend/.env)
DATABASE_URL=postgresql+psycopg://hazardsense:hazardsense@localhost:5432/hazardsense
DB_POOL_SIZE=10
DB_MAX_OVERFLOW=20
DB_POOL_RECYCLE_SECONDS=1800

# 3. Create/upgrade the schema (required before the API starts)
cd backend
alembic upgrade head

# 4. Start the API
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

On PostgreSQL, `init_db()` deliberately refuses to create tables: schema
ownership belongs to Alembic, and startup fails with an actionable message if
`alembic upgrade head` was skipped. SQLite keeps the automatic
`create_all()` + compatibility-upgrade path for zero-setup development.

#### Migrate existing SQLite data

The bundled `backend/hazardsense.db` can be copied into PostgreSQL after the
schema exists:

```bash
cd backend
alembic upgrade head        # target schema must exist

python migrate_sqlite_to_postgres.py \
  --source hazardsense.db \
  --target postgresql+psycopg://hazardsense:hazardsense@localhost:5432/hazardsense

# Useful flags:
#   --truncate    clear target tables first
#   --dry-run     print row counts only
```

The script inserts tables in foreign-key order, normalises SQLite datetimes /
booleans / JSON text, fills the circular `incidents.alert_id` /
`incidents.detection_id` links after their targets exist, advances any
identity sequences, and verifies source/target row counts. It is safe to
re-run (`ON CONFLICT DO NOTHING`).

#### Test against PostgreSQL

The suite defaults to an isolated SQLite temp database. To run the same tests
on a scratch PostgreSQL database (it is dropped and recreated):

```bash
cd backend
TEST_DATABASE_URL=postgresql+psycopg://hazardsense:hazardsense@localhost:5432/hazardsense_test pytest
```

### Docker Compose (Postgres + API)

`docker-compose.yml` defines a PostgreSQL 16 `db` service (named volume,
`pg_isready` healthcheck, `restart: unless-stopped`) and the FastAPI `backend`
service, which waits for the database to become healthy and runs
`alembic upgrade head` before starting uvicorn.

```bash
# Optional: copy the example env and adjust POSTGRES_*/SECRET_KEY
cp .env.example .env

# Build and start both services (API :8000, Postgres :5432)
docker compose up --build -d

# Check readiness; db should be healthy and api up
docker compose ps
docker compose logs -f backend

# API: http://localhost:8000  ·  Docs: http://localhost:8000/docs
```

Compose passes `DATABASE_URL=postgresql+psycopg://...@db:5432/...` to the
backend container, so no host-side Alembic step is needed. To run migrations
manually:

```bash
docker compose exec backend alembic upgrade head
```

If port 5432 is already used by a local PostgreSQL, set `POSTGRES_PORT=55432`
in `.env`; the API still reaches the database over the internal network.

#### Migrate the bundled SQLite data into the Compose database

```bash
docker compose exec backend python migrate_sqlite_to_postgres.py \
  --source hazardsense.db --truncate
# --target defaults to the container's DATABASE_URL
```

#### Run backend tests against the Compose database

```bash
# One-time (idempotent): create the scratch database used by the test suite
docker compose exec db sh -c 'createdb -U "$POSTGRES_USER" hazardsense_test 2>/dev/null || true'

docker compose exec \
  -e TEST_DATABASE_URL=postgresql+psycopg://hazardsense:hazardsense@db:5432/hazardsense_test \
  backend pytest
```

The suite resets the `public` schema in `hazardsense_test`; never point
`TEST_DATABASE_URL` at the main database. Adjust the URL if you changed
`POSTGRES_USER`/`POSTGRES_PASSWORD`.

#### Stop and clean up

```bash
docker compose stop        # stop containers, keep data
docker compose down        # remove containers, keep named volumes
docker compose down -v     # remove containers AND database data
```

`pgdata` (PostgreSQL) and `uploads` (stored media) are named volumes and
survive `docker compose down`.

## Development accounts (seeded, dev only)

Password for all: `HazardSense2026!`

| Email | Role |
|---|---|
| admin@hazardsense.io | System Administrator |
| manager@hazardsense.io | Safety Manager |
| supervisor@hazardsense.io | Supervisor / Safety Officer |
| executive@hazardsense.io | Executive / Site Manager |
| auditor@hazardsense.io | Auditor (read-only) |
| ai@hazardsense.io | AI / ML Engineer |

## AI model setup

No trained weights ship with the repo. To enable real detection:

```bash
# backend/.env
AI_MODEL_PATH=/path/to/weights.pt
AI_MODEL_TYPE=yolo
AI_CONFIDENCE_THRESHOLD=0.5
```

Until then, uploads are stored and probed (duration/frames via OpenCV) but
report status `model_not_configured` — no fake detections are generated.
See `INTEGRATION_STATUS.md` for the detector interface contract.

## Testing

```bash
cd backend && pytest          # 36 backend tests
cd .. && npm test             # frontend vitest
npm run lint                  # tsc --noEmit
```

## Documentation

- `BACKEND_IMPLEMENTATION_PLAN.md` — architecture & phased plan
- `API_ENDPOINTS.md` — full REST/WS reference
- `DATABASE_SCHEMA.md` — entity/relationship reference
- `POSTGRES_MIGRATION_REPORT.md` — SQLite → PostgreSQL migration and Docker Compose integration report
- `INTEGRATION_STATUS.md` — what is wired, what is pending, limitations
- `backend/.env.example` — backend configuration reference
