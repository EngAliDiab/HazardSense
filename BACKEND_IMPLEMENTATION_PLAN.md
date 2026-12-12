# HazardSense — Backend Implementation Plan

## 1. Existing Frontend Architecture

- **Framework:** React 19 + TypeScript, Vite 8, Tailwind CSS 4, `react-router-dom` 7, `lucide-react`, `motion`.
- **Entry:** `src/main.tsx` → `src/App.tsx` (single `App` component owns all state and routes).
- **Routing:** Client-side routes under one authenticated shell (`AppShell`); unauthenticated users see `LoginView` only.
- **State:** `App.tsx` holds all domain state (`alerts`, `incidents`, `rules`, `zones`, `clips`, `snapshots`, `chatMessages`, `settings`, `user`) in React state persisted to `localStorage` via `usePersistentState`.
- **i18n:** `src/i18n.ts` (`en`/`ar`, RTL support). No backend localization needed.
- **Media:** `CameraFeedPanel` renders live (static image), webcam (`getUserMedia`), or uploaded `<video>`; canvas-based snapshot/record capture in `src/utils/mediaCapture.ts`.
- **Tests:** Vitest + Testing Library; tests rely on `localStorage` seeding and client-side demo login.

## 2. Pages / Views and Functionalities

| Route | Component | Functionality |
|---|---|---|
| `/login` | `LoginView` | Demo credential form, quick-role buttons, reset-password modal (mock). |
| `/dashboard` | `DashboardView` | KPIs, camera feed, alert feed, source mode switching, video upload, "simulate violation". |
| `/live-view` | `LiveView` | Live feed overlays (zones, detections), snapshot/record, threshold slider, rule status. |
| `/alerts` | `AlertsView` | Alert list, severity/status filters, acknowledge/resolve/escalate, snapshot modal. |
| `/incidents` | `IncidentsView` | Incident list, status change, notes editing, create-incident modal. |
| `/video-analysis` | `VideoAnalysisView` | Clip library, snapshot gallery, findings timeline, upload clip. |
| `/conference` | `ConferenceView` | Shared feed, chat messages, participant list (partially hardcoded). |
| `/zones-rules` | `ZonesRulesView` | Polygon zone editor (drag/keyboard), rule toggles, threshold & severity editors. |
| `/analytics` | `AnalyticsView` | Compliance charts fed by hardcoded `COMPLIANCE_*_DATA` constants; client-side CSV export. |
| `/settings` | `SettingsView` | RTSP URL, FPS, sound/auto-snapshot toggles, theme/lang, reset workspace. |

## 3. Static Data Requiring Replacement

- `INITIAL_ALERTS`, `INITIAL_INCIDENTS`, `INITIAL_RULES`, `INITIAL_ZONES`, `INITIAL_CLIPS`, `INITIAL_SNAPSHOTS`, `INITIAL_CONFERENCE_CHAT`, `COMPLIANCE_WEEKLY_DATA`, `COMPLIANCE_30D_DATA`, `DEMO_USERS`, `LIVE_DETECTIONS` in `src/data/initialData.ts`.
- Demo auth in `LoginView` (email-substring matching).
- Hardcoded KPI offsets in `DashboardView`.
- Hardcoded conference participants.
- `ASSETS.liveWarehouseFeed` used as the "live" camera image.

## 4. Backend Architecture

FastAPI application under `backend/`:

- `app/main.py` — app factory, CORS, router mounting, startup (DB init, WS manager).
- `app/core/` — `config.py` (pydantic-settings), `database.py` (SQLAlchemy engine/session), `security.py` (JWT, password hashing), `dependencies.py` (auth deps, pagination), `permissions.py` (RBAC).
- `app/models/` — SQLAlchemy 2.0 declarative models.
- `app/schemas/` — Pydantic v2 request/response schemas.
- `app/api/v1/endpoints/` — REST routers + `ws.py` WebSocket endpoint.
- `app/services/` — business logic layer (auth, incidents, cameras, rules, zones, analytics, notifications, audit, storage, conferences).
- `app/ai/` — `detector_interface.py`, `inference_service.py`, `model_registry.py` (pluggable; returns `model_not_configured` when no weights).
- `app/websocket/` — connection manager + event helpers.
- `app/utils/` — pagination, exceptions.
- `migrations/` — Alembic. `tests/` — pytest + httpx.
- `uploads/` — local file storage (snapshots, videos) served via authorized endpoints.

## 5. Database Entities (PostgreSQL; SQLite-compatible for dev/tests)

`users`, `roles`, `sites`, `cameras`, `incidents`, `alerts`, `detections`, `safety_rules`, `safety_zones`, `comments`, `audit_logs`, `conferences`, `conference_participants`, `notifications`, `uploaded_videos`.

Key relationships: incidents → camera/site/user(assignee); alerts → incident/recipient; detections → camera/incident; zones/rules → site/camera; comments → incident/user; conferences → incident/host + participants; notifications → user (+ optional incident).

## 6. API Surface (all under `/api/v1`)

- `auth`: login, refresh, logout, me, change-password.
- `users`: CRUD (admin only for mutations).
- `cameras`: CRUD, status, test-connection.
- `incidents`: list (filters/search/sort/pagination), detail, status, assign, comments, history, export CSV, evidence.
- `alerts`: list, acknowledge, resolve, escalate.
- `detections`: list by camera/time.
- `rules`, `zones`: CRUD.
- `analytics`: overview, incidents, trends, severity, detection-types, response-times, cameras.
- `notifications`: list, mark read, read-all.
- `uploads`: video upload, metadata, authorized file serving.
- `audit-logs`: read-only (admin/auditor).
- `conferences`: create/join/end + chat messages.
- `ws/alerts`: authenticated WebSocket event stream.

## 7. Authentication & Authorization

- bcrypt password hashing (passlib), JWT access tokens (short-lived) + refresh tokens (rotating, stored hashed).
- Authorization via `Authorization: Bearer` header; refresh token in httpOnly-compatible JSON body flow for SPA.
- Six roles seeded: System Administrator, Safety Manager, Supervisor/Safety Officer, Executive/Site Manager, Auditor, AI/ML Engineer. Permissions enforced server-side in `permissions.py`; auditors read-only; evidence/audit endpoints restricted.
- Token invalidation: refresh-token denylist + `token_version` on user for access-token revocation.

## 8. Integration Plan (frontend)

- New `src/lib/api.ts`: base URL (`VITE_API_URL`), fetch wrapper with auth header, token refresh, typed endpoints, error normalization.
- New `src/lib/ws.ts`: authenticated WebSocket client with reconnect.
- `App.tsx`: on login → `POST /auth/login`; hydrate alerts/incidents/rules/zones from API; mutations call API then update local state; WebSocket pushes `alert.created`/`incident.updated` into state. When `VITE_API_URL` is unset or unreachable, app falls back to the existing local demo data so the UI/tests remain functional offline.
- `AnalyticsView`: accept optional `data` prop; when backend present fetch `/analytics/trends`; otherwise keep existing constants.
- `LoginView`: pass credentials through `onLogin` (signature extended, UI unchanged) so real auth can occur; demo fallback preserved.

## 9. Development Phases

1. Plan (this document). 2. Backend foundation + models + Alembic. 3. Auth/users/RBAC. 4. Core business APIs. 5. Real-time + AI architecture + uploads/analytics. 6. Frontend integration. 7. Tests + docs + Docker.

## 10. Known Limitations

- No trained detection weights ship in the repo → inference service returns `model_not_configured`; video upload still performs real OpenCV frame extraction and persists metadata. Documented requirements for adding weights (YOLO-family, see `app/ai/README` notes in INTEGRATION_STATUS.md).
- No external WebRTC provider configured → conference endpoints manage session metadata/participants/chat; media requires an external provider (documented).
- Local Docker/PostgreSQL unavailable in this environment → default dev `DATABASE_URL` is SQLite; PostgreSQL fully supported via env var + `docker-compose.yml`.
