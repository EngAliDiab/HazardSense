# HazardSense — SQLite → PostgreSQL Migration & Docker Compose Integration

**Technical report**  
**Date:** 2026-12-12  
**Scope:** Database engine migration, SQLAlchemy/psycopg configuration, Alembic schema ownership, SQLite data migration, Docker Compose packaging, tests, and documentation.  
**Status:** Complete and verified (backend, frontend, PostgreSQL, and Docker Compose).

---

## 1. Executive Summary & Comparison (Before → After → Why)

HazardSense originally ran on a file-based SQLite database with the FastAPI
process started directly on the host. That was ideal for zero-setup demos but
provided weak type/constraint enforcement, no real concurrent-writer model, no
server-side operational story, and no trustworthy schema-versioning workflow.

The project now supports and recommends **PostgreSQL 16** through
**SQLAlchemy 2.0 + psycopg 3**, with **Alembic** as the sole owner of the
PostgreSQL schema and a **Docker Compose** stack (`db` + `backend`) that waits
for database readiness, runs `alembic upgrade head`, and then starts FastAPI.
The bundled SQLite database remains as a zero-configuration fallback and as the
source for a one-way data migration script. Existing features, ports, demo
mode, camera-scoped zones/alerts, and the Vite sign-in path were preserved and
re-verified.

### 1.1 Architecture comparison

| Dimension | Before | After | Engineering / operational rationale |
|---|---|---|---|
| **Primary datastore** | File-based SQLite (`backend/hazardsense.db`) | PostgreSQL 16 (local server or Compose service) | Concurrent writers, real transactions, enforced foreign keys, production-grade operations. |
| **Driver / URL** | SQLite built-in driver; implicit `sqlite:///...` | `postgresql+psycopg://...`; `postgres://` and `postgresql://` normalized to psycopg 3; `pg8000` fallback | Removes ambiguity between psycopg2/psycopg3, supports restricted Windows hosts, keeps one URL contract. |
| **Configuration** | SQLite-centric default; no pool or normalization logic | Env-driven `DATABASE_URL`, pool size/overflow/recycle settings, driver normalization | Same code runs on SQLite or PostgreSQL without edits; pool behavior is tunable per environment. |
| **Schema lifecycle** | `Base.metadata.create_all()` at startup plus ad-hoc SQLite `ALTER TABLE` compatibility code | Alembic revisions on PostgreSQL; SQLite keeps `create_all()` + additive compatibility upgrade | Versioned, reviewable, repeatable schema changes; PostgreSQL startup fails fast if migrations were skipped. |
| **Local runtime** | Host Python + uvicorn, database created in place | Optional `docker compose up` (Postgres + API), plus host execution still supported | Reproducible environment, health-gated startup, no “works on my machine” drift. |
| **Data continuity** | Data lived only in the SQLite file | `migrate_sqlite_to_postgres.py` copies all rows FK-safely and verifies counts | A safe, repeatable cutover path instead of ad-hoc exports or manual inserts. |
| **Persistence / restarts** | Single local file; process lifecycle coupled to the host shell | Named volume `pgdata`; `restart: unless-stopped`; `pg_isready` healthcheck | Database survives container restarts/removals; outages recover automatically. |
| **Environment parity** | Dev behavior could diverge from staging/production | Same PostgreSQL engine in Compose and production; same Alembic path | Fewer dialect-specific surprises; tests can run on the real engine. |
| **Type & constraint fidelity** | SQLite’s loose typing, limited `ALTER`, optional FK enforcement | `timestamptz`, `JSON`, booleans, real FKs, indexes, unique constraints | Data integrity is enforced by the database, not only by application code. |
| **Testing matrix** | SQLite-only backend suite | Same 36 tests on SQLite **and** PostgreSQL via `TEST_DATABASE_URL` | Confirms dialect parity and catches migration drift. |
| **Deployment readiness** | Implicit schema creation; unclear production path | `alembic upgrade head` as deploy step; schema-ownership error is explicit | Predictable releases, no silent schema mutation in production. |

### 1.2 Why this shift matters

- **Correctness:** PostgreSQL rejects forward foreign keys, so the schema had to
  be ordered correctly; the migration exposed and fixed that. Real FKs and
  timezone-aware timestamps now enforce invariants that SQLite only loosely
  modeled.
- **Reliability:** `pool_pre_ping` plus pool recycling handles database
  restarts and network blips; Compose health checks prevent the API from
  starting against an unready database.
- **Reproducibility:** A clean Docker build is now the reference environment.
  It surfaced a genuinely missing dependency (`email-validator`), which was
  fixed.
- **Operability:** Named volumes, restart policy, documented stop/cleanup
  commands, and a fail-fast migration check replace file-copy guesswork.
- **Upgrade safety:** Alembic provides a reviewable revision history and a
  downgrade path, while SQLite retains its convenience path for demos/tests.

---

## 2. Detailed Inventory of Created and Modified Files

Status values: **New**, **Modified**, **Reviewed (unchanged)**.  
“Before” describes the previous behavior relevant to this migration, not every
historical state of the file.

### 2.1 Connection settings and engine configuration

#### `backend/app/core/config.py` — **Modified**
- **Before:** Exposed `DATABASE_URL` with a SQLite-oriented default and no
  PostgreSQL URL normalization or connection-pool settings.
- **After:**
  - `BASE_DIR` anchors SQLite/file paths so they do not depend on the process
    working directory.
  - `normalize_database_url()` rewrites `postgres://` and `postgresql://` to
    `postgresql+psycopg://`, matching the installed psycopg 3 driver.
  - A Pydantic `field_validator` applies normalization to `DATABASE_URL`.
  - New `DB_POOL_SIZE=10`, `DB_MAX_OVERFLOW=20`,
    `DB_POOL_RECYCLE_SECONDS=1800`.
  - SQLite remains the code-level default:
    `sqlite:///<backend>/hazardsense.db`.
  - `seed_admin_password` remains a setting and is now actually consumed (see
    `seed.py`).
- **Why:** One URL contract works for both engines, passwords/URL spellings do
  not silently select an uninstalled driver, and pool behavior is configurable
  without code changes.

#### `backend/app/core/database.py` — **Modified**
- **Before:** The engine was created with SQLite-specific
  `connect_args={"check_same_thread": False}` regardless of dialect, and
  `init_db()` performed `create_all()` plus compatibility `ALTER TABLE` logic
  for every backend.
- **After:**
  - Parses the URL with `make_url()` and computes `IS_SQLITE`.
  - Always enables `pool_pre_ping=True`; adds `pool_size`, `max_overflow`, and
    `pool_recycle` only for non-SQLite engines; adds `check_same_thread=False`
    only for SQLite.
  - `_apply_compat_migrations()` returns immediately unless the dialect is
    SQLite and only adds the camera/zone/alert columns and indexes to
    pre-existing SQLite `alerts` tables.
  - `init_db()`:
    - **SQLite:** `create_all()` + compatibility upgrade (zero-setup dev/test).
    - **PostgreSQL:** inspects `Base.metadata` tables and raises an actionable
      `RuntimeError` listing missing tables with the instruction to run
      `alembic upgrade head`.
- **Why:** SQLite-only arguments are invalid/inappropriate for PostgreSQL,
  pool tuning improves resilience, and PostgreSQL schema ownership must belong
  to Alembic rather than a hidden startup mutation.

#### `backend/alembic.ini` — **Modified**
- **Before:** Relied on a database URL stored in the Alembic ini, separate from
  the application settings.
- **After:** `sqlalchemy.url` is intentionally empty, with a comment directing
  readers to `migrations/env.py` / `DATABASE_URL`.
- **Why:** Eliminates duplicated configuration and prevents Alembic from
  migrating a different database than the API uses.

#### `backend/migrations/env.py` — **Modified**
- **Before:** Standard Alembic URL handling through ini interpolation; did not
  share the application’s settings/metadata wiring.
- **After:**
  - Imports `get_settings()`, `Base`, and `app.models` (to register every
    table).
  - Builds the URL directly from application settings and creates the engine
    manually.
  - Enables `compare_type=True` for both offline and online migration modes.
- **Why:** Alembic and FastAPI now resolve the same `DATABASE_URL`; direct
  engine creation avoids `%`-interpolation problems for passwords containing
  percent signs; type comparison catches column-type drift.

### 2.2 Models and Alembic revisions

#### `backend/app/models/*` — **Reviewed (unchanged)**
- **Before / After:** No model code changes were required.
- **Verified:** Models already use portable SQLAlchemy constructs:
  `DateTime(timezone=True)` (including the `TimestampMixin`), `JSON`,
  `Boolean`, `String` prefixed IDs, and mapped `ForeignKey` columns.
  `Alert` already declares `camera_id`, `zone_id`, and `alert_type` with
  indexes/FKs; `SafetyZone` already declares `camera_id`/`site_id` and JSON
  polygon storage.
- **Why:** The model layer was PostgreSQL-compatible already; the gaps were in
  migrations, engine configuration, and operational tooling.

#### `backend/migrations/versions/e6070364c1bd_initial_schema.py` — **Modified**
- **Before:** Autogenerated table order that only worked on SQLite, which
  tolerates foreign keys pointing at tables that do not exist yet; the
  `audit_logs` table was missing; circular incident FKs were declared inline.
- **After:**
  - Tables are created in dependency order: `roles` → `sites` → `cameras` →
    `users` → `audit_logs` → `uploaded_videos` → `safety_rules` →
    `safety_zones` → `incidents` → `detections` → `alerts` → `comments` →
    `conferences` → `notifications` → `refresh_tokens` →
    `conference_messages` → `conference_participants`.
  - `audit_logs` is now part of the initial schema, with indexes on `action`,
    `resource_id`, and `user_id`.
  - `incidents.alert_id` and `incidents.detection_id` are nullable during
    table creation; their foreign keys to `alerts`/`detections` are added
    afterwards via `batch_alter_table`, which also works on SQLite.
  - All timestamps are `DateTime(timezone=True)`; JSON/boolean columns and
    indexes are explicit.
  - The downgrade path removes the circular constraints first and then drops
    tables in reverse order.
- **Why:** PostgreSQL rejects `CREATE TABLE` statements whose FKs reference
  not-yet-created tables; this revision makes the same schema valid on both
  engines and closes the missing `audit_logs` gap.

#### `backend/migrations/versions/a1b2c3d4e5f6_add_alert_camera_zone_scope.py` — **Modified**
- **Before:** Alerts had no `camera_id`, `zone_id`, or `alert_type` columns in
  the Alembic-managed schema (SQLite’s compatibility helper patched old files
  only).
- **After:** Additive revision on top of `e6070364c1bd`:
  - Adds nullable `camera_id`, `zone_id`, `alert_type`.
  - Adds real foreign keys `alerts.camera_id → cameras.id` and
    `alerts.zone_id → safety_zones.id`.
  - Adds indexes on all three columns.
  - Historical alerts keep `NULL` camera/zone values and remain valid.
- **Why:** Camera- and zone-scoped alerts are a core feature; real FKs enforce
  integrity on PostgreSQL, and nullable columns preserve existing data.

### 2.3 Data migration tooling

#### `backend/migrate_sqlite_to_postgres.py` — **New**
- **Before:** No supported way to move the bundled SQLite dataset into
  PostgreSQL; operators would have needed manual dumps/inserts with no FK
  ordering or verification.
- **After:** A standalone, re-runnable migration utility that:
  - Validates that the target is PostgreSQL and the target schema already
    exists.
  - Copies 17 application tables in FK-safe order.
  - Coerces SQLite values: ISO/`Z`/timestamp/epoch → timezone-aware
    datetimes; `0/1`/strings → booleans; JSON text → dict/list; numeric
    strings → numbers.
  - Uses `INSERT ... ON CONFLICT DO NOTHING` for idempotent re-runs and
    configurable batching (default 500 rows).
  - Defers `incidents.alert_id` / `incidents.detection_id`, then patches them
    after `alerts`/`detections` exist; dangling links are reported and nulled.
  - Supports `--truncate` (reverse-order `TRUNCATE ... CASCADE`),
    `--dry-run`, and `--batch-size`.
  - Advances identity/serial sequences where present; reports “none” for the
    current string-ID schema.
  - Verifies source/target row counts and exits non-zero on mismatch.
- **Why:** Converts a risky manual cutover into a deterministic, auditable,
  and repeatable operation that handles circular FKs and dialect type
  differences correctly.

### 2.4 Docker setup and dependencies

#### `docker-compose.yml` — **Modified**
- **Before:** A minimal `db` + `backend` pair with hard-coded database
  credentials, no `restart` policy for the database, partial environment
  coverage, and no documented port override.
- **After:**
  - `db`: `postgres:16-alpine`, `restart: unless-stopped`,
    `POSTGRES_DB/USER/PASSWORD` sourced from env with development defaults,
    `POSTGRES_PORT` host-port override, named `pgdata` volume, and a
    `pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB` healthcheck with a
    10-second start period.
  - `backend`: builds `./backend`, waits on
    `depends_on: db: condition: service_healthy`, receives a
    `postgresql+psycopg://...@db:5432/...` URL, and runs
    `alembic upgrade head && uvicorn ...` on every start.
  - Backend env now mirrors `.env.example`: pool settings, JWT timings,
    CORS origins, upload limits, AI settings, rate limit, seed credentials,
    and `DEBUG`.
  - Ports stay `8000` (API) and `5432` (Postgres); `uploads` and `pgdata` are
    named volumes; `./backend:/app` remains the development bind mount.
- **Why:** Credentials are not baked arbitrarily into the file, the database
  recovers from restarts, the API cannot race an unready database, schema
  creation is explicit through Alembic, and host-port conflicts are easy to
  avoid.

#### `backend/Dockerfile` — **Reviewed (unchanged)**
- **Before / After:** `python:3.12-slim`, installs `requirements.txt`, copies
  the app, creates upload directories, exposes `8000`, and uses
  `CMD ["sh", "-c", "alembic upgrade head && uvicorn ..."]`.
- **Why:** The image already followed the correct deploy pattern; the missing
  runtime dependency was fixed in `requirements.txt` instead.

#### `backend/.dockerignore` — **New**
- **Before:** No ignore file; the build context could include `.venv`,
  caches, local `.env`, SQLite data, and uploads.
- **After:** Excludes `__pycache__`, compiled Python files, `.pytest_cache`,
  `.venv`/`venv`, `.env`, `*.db`, `uploads/`, coverage output.
- **Why:** Faster, smaller, more reproducible builds; avoids baking local
  secrets or machine-specific binaries/data into the image.

#### `backend/requirements.txt` — **Modified**
- **Before:** The dependency set targeted the SQLite-era application; no
  PostgreSQL driver was guaranteed, and a clean container lacked
  `email-validator`.
- **After:** Adds:
  - `psycopg[binary]>=3.1` — primary PostgreSQL driver (works in Linux/Docker).
  - `pg8000>=1.31` — pure-Python fallback for restricted hosts where the
    psycopg binary DLL is blocked.
  - `email-validator>=2.1` — required by Pydantic `EmailStr` in
    `app/schemas/__init__.py`; absent from the clean image, which caused the
    first Compose startup to fail until added.
- **Why:** The image must be able to import the full application and connect
  to PostgreSQL with no preinstalled host packages.

### 2.5 Environment files and documentation

#### `backend/.env` — **Modified (local, gitignored)**
- **Before:** SQLite-oriented development configuration.
- **After:** Points at PostgreSQL via
  `postgresql+pg8000://hazardsense:hazardsense@localhost:5432/hazardsense`,
  documents the psycopg alternative, and includes pool, CORS, upload, AI,
  rate-limit, and seed settings.
- **Why:** On this Windows host, the psycopg binary DLL is blocked by
  Application Control, so the verified local driver is `pg8000`. The file is
  environment-specific and not part of the Docker path (Compose overrides the
  URL).

#### `backend/.env.example` — **Modified**
- **Before:** SQLite-first example with limited PostgreSQL guidance.
- **After:** PostgreSQL-first guidance using
  `postgresql+psycopg://...`; documents the `pg8000` fallback, SQLite
  fallback, URL normalization, pool settings, Alembic requirement, and that
  Compose overrides `DATABASE_URL` with the internal `db` address.
- **Why:** Gives new developers a correct production-like default while
  preserving zero-setup options.

#### `.env.example` (repository root) — **Modified**
- **Before:** Frontend Vite settings plus commented backend variables only.
- **After:** Adds the Compose variables `POSTGRES_DB`, `POSTGRES_USER`,
  `POSTGRES_PASSWORD`, `POSTGRES_PORT`, and commented `SECRET_KEY` /
  `SEED_ADMIN_PASSWORD`, with an explanation that Compose reads this file.
- **Why:** One obvious place to configure the Compose stack; defaults still
  work without creating the file.

#### `README.md` — **Modified**
- **Before:** SQLite-oriented quick start, minimal Docker mention, stale test
  count (35).
- **After:**
  - PostgreSQL is documented as the recommended default; SQLite as fallback.
  - Host workflow: create DB, set `DATABASE_URL`, run
    `alembic upgrade head`, start uvicorn.
  - `pg8000` fallback documented for locked-down Windows hosts.
  - SQLite → PostgreSQL migration command and script behavior documented.
  - PostgreSQL test command via `TEST_DATABASE_URL`.
  - Full Docker Compose guide: start, health/status, logs, manual Alembic,
    port-conflict override, in-container data migration, in-container tests,
    stop/down/down `-v` semantics, and named-volume persistence.
  - Backend test count corrected to 36.
- **Why:** Operators and contributors can reproduce the environment without
  rediscovering the migration or Compose details.

#### `DATABASE_SCHEMA.md` — **Modified**
- **Before:** SQLite-first schema description; alerts did not document
  camera/zone scope.
- **After:** Documents PostgreSQL/Alembic as the production path, the
  initial revision and migration script, alert `camera_id`/`zone_id`/
  `alert_type` with FKs/indexes, and integrity notes for portable JSON and
  timezone-aware timestamps.
- **Why:** Schema documentation now matches the actual Alembic-managed
  PostgreSQL schema.

### 2.6 Tests and seed behavior

#### `backend/tests/conftest.py` — **Modified**
- **Before:** Every test run forced a temporary SQLite database; no
  PostgreSQL preparation path.
- **After:**
  - Uses `TEST_DATABASE_URL` when provided; otherwise a throwaway SQLite file.
  - Detects PostgreSQL and, once per session, drops/recreates the `public`
    schema in the scratch database and runs `alembic upgrade head`.
  - Sets isolated test env values (`SECRET_KEY`, `DEBUG=false`, effectively
    disabled rate limiting), seeds the database, and shares a `TestClient`.
- **Why:** The exact same 36 tests can validate both engines; the schema reset
  guarantees a clean, migration-derived PostgreSQL test database.

#### `backend/app/services/seed.py` — **Modified**
- **Before:** `DEV_PASSWORD` was hard-coded to `HazardSense2026!`, silently
  ignoring `SEED_ADMIN_PASSWORD`.
- **After:** Imports `get_settings()` and sets
  `DEV_PASSWORD = settings.seed_admin_password` (default remains the
  documented development password; tests still import the exported constant).
- **Why:** Environment-based password overrides now work for all seeded
  accounts, which is required before any non-demo deployment.

#### `backend/app/main.py` — **Reviewed (unchanged)**
- **Before / After:** Lifespan calls `init_db()`, ensures upload directories,
  then runs the idempotent seed.
- **Why:** The behavior is correct once `init_db()` became dialect-aware;
  PostgreSQL now fails fast if migrations were missed instead of attempting
  to create the schema.

### 2.7 Related frontend/API-mode changes (retained from the sign-in fix)

These were completed in the earlier “Failed to fetch” investigation and were
re-verified during this migration; they are not database-engine changes.

| File | Status | Before | After | Why |
|---|---|---|---|---|
| `vite.config.ts` | Modified (earlier) | `__dirname` usage and cross-origin API assumptions | `import.meta.dirname`; `/api` dev/preview proxy (with WebSocket support) to `VITE_PROXY_TARGET`, default `http://127.0.0.1:8000` | Removes the ESM `__dirname` failure and keeps browser calls same-origin, avoiding CORS/localhost-vs-127.0.0.1 issues. |
| `src/lib/api.ts` | Modified (earlier) | Absolute backend URL assumptions | `VITE_API_URL=/` enables backend mode with an empty base, producing same-origin `/api/v1`; empty value keeps demo mode | Sign-in and REST calls work through the proxy without CORS problems. |
| `src/lib/ws.ts` | Modified (earlier) | WebSocket URL derived without same-origin handling | Derives the WS base consistently and connects to `/api/v1/ws/alerts` | Alert streaming works through the same proxy/origin. |
| `.env.test` | Modified (earlier) | Tests could attempt a live backend | `VITE_API_URL=` forces bundled demo mode under Vitest | Deterministic frontend tests with no network dependency. |

---

## 3. Data Migration & Alembic Schema Workflow

### 3.1 Revision graph

```
(none) ──▶ e6070364c1bd  initial schema
              └──▶ a1b2c3d4e5f6  add camera/zone scope to alerts  (head)
```

- **`e6070364c1bd` — initial schema:** creates all 17 application tables in
  dependency order, adds `audit_logs`, and closes the circular
  `incidents ↔ alerts/detections` references after the target tables exist.
  The downgrade path removes those constraints first.
- **`a1b2c3d4e5f6` — alert scope:** adds `alerts.camera_id`,
  `alerts.zone_id`, `alerts.alert_type`, their foreign keys, and indexes.

### 3.2 `alembic upgrade head` / `alembic check`

- `python -m alembic upgrade head` was executed against:
  - a temporary SQLite database (with downgrade verified), and
  - PostgreSQL 16 (both a verification container and the persistent Compose
    database).
- `alembic current` on PostgreSQL reports `a1b2c3d4e5f6 (head)`.
- `alembic check` reports **“No new upgrade operations detected”**, confirming
  that the models and migration history agree.
- Known warning: Alembic autogenerate’s topological sort emits a warning about
  the intentional `alerts`/`detections`/`incidents` cycle. It does not block
  `upgrade` or `check`; it is a future-maintenance note (a naming convention or
  `include_object` filter could silence it later).

### 3.3 SQLite → PostgreSQL data migration flow

**Preconditions:** the target schema exists (`alembic upgrade head`) and
`DATABASE_URL`/`--target` points at PostgreSQL.

1. **Validate:** reject non-PostgreSQL targets; confirm every source table
   exists in the target; exit with an actionable message if the schema is
   missing.
2. **Read/plan:** discover source tables, print the target URL with the
   password masked, and print counts (or stop after this with `--dry-run`).
3. **Optional truncate:** `TRUNCATE TABLE ... CASCADE` in reverse dependency
   order.
4. **Copy in FK-safe order:**
   `roles`, `sites`, `cameras`, `users`, `audit_logs`, `uploaded_videos`,
   `safety_rules`, `safety_zones`, `incidents`, `detections`, `alerts`,
   `comments`, `conferences`, `notifications`, `refresh_tokens`,
   `conference_messages`, `conference_participants`.
5. **Normalize values per model column type:** datetimes (including trailing
   `Z` and epoch numbers), booleans, JSON text, and numeric strings.
6. **Insert idempotently:** `pg_insert(...).on_conflict_do_nothing()` in
   configurable batches inside a target transaction.
7. **Patch circular links:** insert `incidents` with `alert_id`/`detection_id`
   as `NULL`, then update them after `alerts`/`detections` exist. If SQLite
   contains a dangling link (SQLite does not enforce FKs), the script reports
   it and stores `NULL` instead of failing the entire migration.
8. **Sequence handling:** query `information_schema` for identity/`nextval`
   columns and `setval` each sequence to `MAX(column)`. HazardSense uses
   prefixed string primary keys (`USR-…`, `CAM-…`, `ALT-…`), so the verified
   result is **“Sequences advanced: none (string primary keys)”**; the logic
   remains correct if integer surrogate keys are added later.
9. **Verify:** compare source and target counts per table; exit non-zero on
   any shortfall.

**Actual migrated dataset (bundled `backend/hazardsense.db`):**

| Table | Rows | Table | Rows |
|---|---:|---|---:|
| roles | 6 | detections | 0 |
| sites | 1 | alerts | 1 |
| cameras | 3 | comments | 2 |
| users | 6 | conferences | 4 |
| audit_logs | 75 | notifications | 0 |
| uploaded_videos | 3 | refresh_tokens | 18 |
| safety_rules | 5 | conference_messages | 4 |
| safety_zones | 1 | conference_participants | 4 |
| incidents | 1 | **Total** | **134** |

All 17 tables and all 134 rows matched. The script is safe to re-run, and
`--truncate` makes a full refresh deterministic.

### 3.4 Preserved relationships and camera/zone scoping

- **Foreign keys:** Roles → users; sites → cameras/users/rules/zones/
  incidents/uploads; cameras → zones/detections/incidents/alerts; users →
  audit logs/uploads/incidents/comments/conferences/notifications/refresh
  tokens; uploaded videos → detections; conferences → participants/messages.
- **Circular links:** `incidents.alert_id` and `incidents.detection_id` are
  deferred and restored without violating PostgreSQL constraints.
- **Camera/zone/alert scope:** `alerts.camera_id`, `alerts.zone_id`, and
  `alerts.alert_type` are preserved by the copy, enforced by new FKs, and
  indexed. `safety_zones.camera_id` keeps polygons camera-relative.
- **Verification:** a live zoned alert created through the API appeared when
  filtering camera A’s feed and did not appear for camera B; zone creation with
  a five-vertex polygon and alert creation both persisted to PostgreSQL.

---

## 4. Test & Verification Results

### 4.1 Automated checks

| Check | Command / context | Result |
|---|---|---|
| Backend tests — SQLite | `pytest -q` (temp SQLite) | **36 passed** |
| Backend tests — PostgreSQL (host) | `TEST_DATABASE_URL=postgresql+pg8000://... pytest -q` | **36 passed** |
| Backend tests — PostgreSQL (Docker) | `docker compose exec -e TEST_DATABASE_URL=postgresql+psycopg://... backend pytest` | **36 passed** |
| Frontend type/lint | `npm run lint` (`tsc --noEmit`) | **exit 0** |
| Frontend unit tests | `npm test` (`vitest run`) | **6 passed** |
| Frontend production build | `npm run build` | **success** |
| Compose syntax | `docker compose config --quiet` | **exit 0** |
| Compose health | `docker compose ps` | `db` **healthy**, `api` **up** |
| API health | `GET http://localhost:8000/health` | `{"status":"ok","app":"HazardSense API"}` |
| Alembic state | `alembic current` / `alembic check` | `a1b2c3d4e5f6 (head)` / **no new operations** |
| Settings wiring | print `get_settings().database_url` in container | `postgresql+psycopg://...@db:5432/hazardsense` |
| Engine wiring | print dialect/pool | `postgresql`, `QueuePool`, `pre_ping=True` |
| DB healthcheck | `pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"` | **accepting connections** |
| Restart policy | `docker inspect hazardsense-db` | `unless-stopped`, `healthy` |

### 4.2 End-to-end verification

- **Vite proxy sign-in:** `POST http://localhost:3000/api/v1/auth/login` with
  `admin@hazardsense.io` returned the System Administrator role.
- **Zone/alert/camera reads after migration:** zones `1`, alerts `1`,
  cameras `3`.
- **Created data:** a new alert created through the proxy was confirmed in
  PostgreSQL by direct `psql` query and then cleaned up.
- **Migration inside Compose:** the documented
  `docker compose exec backend python migrate_sqlite_to_postgres.py
  --source hazardsense.db --truncate` completed with all counts matching, and
  the API immediately served the migrated zone/alert/camera data.
- **Idempotent test-database setup:** the README’s `createdb ... || true`
  command succeeds on both first and subsequent runs.
- **Defect found and fixed:** the first clean Docker build/start failed with
  `ImportError: email-validator is not installed`; adding
  `email-validator>=2.1` to `requirements.txt` resolved it and the stack then
  became healthy.

### 4.3 Notes on test isolation

- The default suite uses a throwaway SQLite file, so local runs cannot damage
  the developer database.
- PostgreSQL test runs drop and recreate the `public` schema of the scratch
  database before applying migrations; never point `TEST_DATABASE_URL` at the
  main database.
- The test JWT secret is intentionally short and triggers a key-length warning;
  this is test-only and not a production configuration.

---

## 5. Runtime Notes & Production Readiness

### 5.1 Local/dev vs Docker runtime

| Context | Driver / URL | Database endpoint | Notes |
|---|---|---|---|
| Windows host, direct uvicorn | `postgresql+pg8000://...` | `localhost:5432` | psycopg binary import is blocked on this machine by Windows Application Control (`DLL load failed while importing pq`); `pg8000` is the verified pure-Python fallback. |
| Docker Compose backend | `postgresql+psycopg://...` | `db:5432` (internal network) | psycopg works normally in the Linux image; no host driver issue. |
| Code default (no env) | `sqlite:///.../hazardsense.db` | Local file | Zero-configuration fallback for demos/quick tests. |
| Default test run | Temporary SQLite file | Local temp | Fast, isolated; PostgreSQL suite is opt-in via `TEST_DATABASE_URL`. |

**Development bind mount:** Compose mounts `./backend:/app`, so code changes
are live without rebuilding. This also exposes the local `backend/.env` inside
the container, but Compose’s environment variables take precedence in
Pydantic settings (verified: the container reports the `@db` URL, not the
host’s `pg8000` URL). Dependency changes still require
`docker compose up --build -d` because site-packages come from the image.

**Ports and CORS:** API stays on `8000`, Vite on `3000`, PostgreSQL on `5432`
(configurable via `POSTGRES_PORT`). `FRONTEND_URL` allows both
`http://localhost:3000` and `http://127.0.0.1:3000`, and the Vite proxy keeps
browser requests same-origin.

**Compose lifecycle:** `pgdata` and `uploads` are named volumes that survive
`docker compose down`; `docker compose down -v` deletes database and upload
data. The database container uses `restart: unless-stopped`; the API waits for
its healthcheck before starting.

### 5.2 Production checklist

- [ ] **Replace `SECRET_KEY`** — the default is a placeholder and is not safe
      for JWT signing. Use a long random value from a secret manager.
- [ ] **Set `SEED_ADMIN_PASSWORD`** — seeding now honors it. The default
      development password (`HazardSense2026!`) and the six demo accounts must
      not be used as-is in production; consider disabling demo seeding
      entirely for real deployments.
- [ ] **Use non-default DB credentials** — Compose defaults
      (`hazardsense`/`hazardsense`) are development-only. URL-encode special
      characters in the password because it is embedded in `DATABASE_URL`.
- [ ] **Run `alembic upgrade head` as the deploy step** (already done by the
      Dockerfile/Compose command). Do not rely on `create_all()`; on
      PostgreSQL `init_db()` intentionally fails fast if tables are missing.
- [ ] **Use `postgresql+psycopg://`** in production. `pg8000` is a compatibility
      fallback for restricted hosts, not the primary target.
- [ ] **Use an immutable image without the dev bind mount** — the
      `./backend:/app` mount is for local development only.
- [ ] **Restrict CORS** to the deployed frontend origin(s) rather than the
      localhost defaults.
- [ ] **Set `DEBUG=false`** in production.
- [ ] **Back up the PostgreSQL volume** and test restores; never run
      `docker compose down -v` against data you need.
- [ ] **Monitor the healthcheck** (`pg_isready`) and container restart policy;
      connection pools already use `pool_pre_ping` and recycling.
- [ ] **Keep test databases separate** — the PostgreSQL test bootstrap drops
      and recreates the `public` schema.

### 5.3 Known limitations / follow-ups

- Alembic’s autogenerate warns about the intentional circular
  `alerts`/`detections`/`incidents` foreign keys; migrations remain valid.
  A naming convention plus a targeted `include_object` filter would remove the
  warning in the future.
- SQLite’s compatibility `ALTER TABLE` helper is intentionally retained only
  for old SQLite files; it is dead code on PostgreSQL and should eventually
  be removed when bundled SQLite support is retired.
- The API seeds demo accounts idempotently on startup. Production deployments
  should decide explicitly whether demo seeding is acceptable and set strong
  credentials if it is.

---

## Appendix A — Operations Quick Reference

```bash
# Compose: start / rebuild
docker compose up --build -d

# Status and logs
docker compose ps
docker compose logs -f backend

# Health
curl http://localhost:8000/health
docker compose exec db sh -c 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"'

# Schema (automatic on container start; manual equivalent)
docker compose exec backend alembic upgrade head
docker compose exec backend alembic current
docker compose exec backend alembic check

# Copy bundled SQLite data into the Compose database
docker compose exec backend python migrate_sqlite_to_postgres.py \
  --source hazardsense.db --truncate
# preview only: add --dry-run

# PostgreSQL-backed tests
docker compose exec db sh -c 'createdb -U "$POSTGRES_USER" hazardsense_test 2>/dev/null || true'
docker compose exec -e TEST_DATABASE_URL=postgresql+psycopg://hazardsense:hazardsense@db:5432/hazardsense_test \
  backend pytest

# Stop / clean up (down -v deletes data)
docker compose stop
docker compose down
docker compose down -v
```

## Appendix B — Key Environment Variables

| Variable | Default / example | Purpose |
|---|---|---|
| `DATABASE_URL` | `postgresql+psycopg://hazardsense:hazardsense@localhost:5432/hazardsense` | Backend/Alembic connection URL; SQLite URL or omitted for fallback. Compose overrides it with `db:5432`. |
| `DB_POOL_SIZE` | `10` | SQLAlchemy pool size (PostgreSQL only). |
| `DB_MAX_OVERFLOW` | `20` | Extra pooled connections above `pool_size`. |
| `DB_POOL_RECYCLE_SECONDS` | `1800` | Recycle connections older than 30 minutes. |
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | `hazardsense` | Compose database initialization; also composed into the backend URL. |
| `POSTGRES_PORT` | `5432` | Host port published for PostgreSQL; change if already in use. |
| `SECRET_KEY` | placeholder | JWT signing key; must be replaced in production. |
| `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` | `admin@hazardsense.io` / `HazardSense2026!` | Development seed account and shared demo password; password is now honored by `seed.py`. |
| `FRONTEND_URL` | `http://localhost:3000,http://127.0.0.1:3000` | CORS allow-list. |
| `UPLOAD_DIR` / `MAX_UPLOAD_SIZE_MB` | `/app/uploads` in Docker / `200` | Stored media location and upload limit. |
| `DEBUG` | `false` in Compose | Enables debug logging/behavior. |
| `TEST_DATABASE_URL` | unset (SQLite temp) | Opt-in PostgreSQL test database; schema is dropped/recreated. |

---

*End of report.*
