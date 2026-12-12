# HazardSense — Frontend ↔ Backend Integration Status

The React SPA (`src/`) connects to the FastAPI backend when `VITE_API_URL`
is set; otherwise it falls back to the original localStorage demo mode
(`src/data/initialData.ts`). Both modes share the same UI.

## How it works

- `src/lib/api.ts` — fetch wrapper: base URL, JWT attach, single-flight
  refresh-token rotation, `ApiError`, typed endpoint helpers.
- `src/lib/mappers.ts` — backend DTO ↔ frontend view-model mappers
  (statuses, severities, zone polygons, user roles).
- `src/lib/ws.ts` — authenticated WebSocket client with auto-reconnect.
- `src/App.tsx` — owns all state; when API mode is on it hydrates
  alerts/incidents/rules/zones/uploads/trends from the backend, restores
  the session from stored tokens, and routes every mutation through the API.
- Tokens live in `localStorage` (`hs_access_token`, `hs_refresh_token`).

## Page-by-page status

| Page | Backend integration | Status |
|---|---|---|
| Login | `POST /auth/login`, session restore via `GET /auth/me`, logout via `POST /auth/logout` | ✅ Real auth (demo fallback without backend) |
| Dashboard | Alerts/incidents/rules/zones hydrated from API; KPIs computed from live collections; `GET /analytics/trends` feeds charts | ✅ Real data |
| Live View | Camera list/status from API; zones from API; **no live RTSP frames** — shows uploaded video, webcam, or static feed | ⚠️ Partial (see below) |
| Alerts | `GET /alerts`, acknowledge/resolve/escalate endpoints; live updates via WS `alert.*` events | ✅ Real |
| Incidents | `GET/POST /incidents`, status transitions, notes→description, assignee lookup via `/users`, create form | ✅ Real |
| Video Analysis | `POST /uploads/videos` (real OpenCV processing), clip library from `/uploads`, "Re-run Scan" → `POST /uploads/{id}/process` + `GET /detections?upload_id=` | ✅ Real pipeline; findings empty until a model is configured |
| Conference | Creates real conference room (`POST /conferences`), chat persisted via `/conferences/{id}/messages`, ends on leave | ⚠️ Chat/metadata real; **no A/V media** (see below) |
| Zones & Rules | Full CRUD via `/zones`, `/rules`; polygon edits and toggles PUT to backend | ✅ Real |
| Analytics | `/analytics/trends` (30-day) drives the compliance chart; remaining charts still use bundled demo aggregates | ⚠️ Partial |
| Settings | `soundAlerts`/`autoSnapshot`/`rtspUrl`/`fps` remain per-browser UI prefs (localStorage); notification prefs API exists but is not surfaced in this UI | ⚠️ Client-side only |

## Intentionally honest limitations

1. **No trained AI model ships.** `AI_MODEL_PATH` is empty, so video uploads
   complete with status `model_not_configured` and zero detections. The
   detector interface (`backend/app/ai/`) accepts any YOLO-family weights —
   see "Adding a model" below.
2. **No live RTSP streaming in the browser.** Camera `status`/`test-connection`
   really probe the stream with OpenCV, but pixels are not proxied to the
   frontend (would need HLS/WS relay — not implemented). Live View uses
   uploaded files, webcam, or the bundled demo feed.
3. **Conferences are signaling + chat only.** `conference_provider=builtin`
   creates a room record; there is no WebRTC SFU. To add real A/V, point
   `provider` at an external service (LiveKit, mediasoup, Jitsi) and implement
   the provider adapter — the REST surface is already provider-agnostic.
4. **Password reset / email / SMS / push are not implemented.** Notification
   prefs are stored, but delivery channels require external credentials;
   nothing reports undelivered messages as sent.
5. **Camera "online" status is probe-based.** `GET /cameras/{id}/status`
   performs a real OpenCV connect attempt; `unknown` is the honest default.

## Adding a trained model

1. Train/obtain YOLO-family weights (e.g. `.pt`).
2. Set `AI_MODEL_PATH=/abs/path/model.pt` and `AI_MODEL_TYPE=yolo` in
   `backend/.env`.
3. Restart the API. Uploads will then run `InferenceService` → detections
   persisted → `rule_engine.evaluate_detection` → alerts/incidents with
   cooldown dedup and evidence frames.
4. Custom detector: implement `DetectorInterface` (`predict(frame) ->
   list[DetectionResult]`) and register it in `app/ai/model_registry.py`.

## Running full-stack locally

```bash
# terminal 1 — backend (SQLite dev default)
cd backend
python -m venv .venv && .venv/Scripts/activate   # Windows
pip install -r requirements.txt
cp .env.example .env
python -m alembic upgrade head    # or just start; init_db creates tables
python -m uvicorn app.main:app --port 8000

# terminal 2 — frontend
cd ..
npm install
# create .env.local or .env with:
#   VITE_API_URL=http://localhost:8000
npm run dev    # http://localhost:3000
```

Or with Docker (Postgres + API):

```bash
docker compose up --build   # API on :8000, Postgres on :5432
```

Seed accounts (dev only, password `HazardSense2026!`):
`admin@hazardsense.io` (System Administrator), `manager@hazardsense.io`
(Safety Manager), plus supervisor/executive/auditor/ml-engineer accounts —
see `backend/app/services/seed.py`.

## Test coverage

- Backend: `cd backend && pytest` — 35 tests (auth, RBAC, CRUD, uploads,
  analytics, WS auth, audit).
- Frontend: `npm test` — vitest suite; `npm run lint` (`tsc --noEmit`) clean.
