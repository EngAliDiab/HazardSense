# HazardSense API — Endpoint Reference

Base URL: `http://localhost:8000/api/v1` (prefix configurable via `API_PREFIX`).
Interactive docs: `http://localhost:8000/docs` (Swagger) and `/redoc`.

All endpoints except `/auth/login`, `/auth/refresh`, `/health` require
`Authorization: Bearer <access_token>`. Permissions are enforced server-side
per role (see `backend/app/core/permissions.py`).

Pagination: list endpoints accept `page` (1-based) and `page_size` and return
`{ items, total, page, page_size, pages }`.

## Health

| Method | Path | Description |
|---|---|---|
| GET | `/health`, `/api/v1/health` | Liveness probe |

## Auth

| Method | Path | Description |
|---|---|---|
| POST | `/auth/login` | `{email, password}` → access + refresh tokens, user |
| POST | `/auth/refresh` | `{refresh_token}` → rotated token pair |
| POST | `/auth/logout` | `{refresh_token}` → revokes refresh token |
| GET | `/auth/me` | Current user profile |
| POST | `/auth/change-password` | `{current_password, new_password}` |

Rate limited: `AUTH_RATE_LIMIT_PER_MINUTE` (default 10/min per IP on login).

## Users & Roles

| Method | Path | Description |
|---|---|---|
| GET | `/users` | List users (filter: `role_id`, `site_id`, `is_active`, `q`) |
| POST | `/users` | Create user (admin) |
| GET | `/users/{id}` | User detail |
| PUT | `/users/{id}` | Update user / role / site (admin) |
| DELETE | `/users/{id}` | Deactivate user (admin) |
| GET | `/users/roles` | List the six BRD roles |

## Sites

| Method | Path | Description |
|---|---|---|
| GET | `/sites` | List sites |
| POST | `/sites` | Create site (admin/manager) |
| GET | `/sites/{id}` | Site detail |

## Cameras

| Method | Path | Description |
|---|---|---|
| GET | `/cameras` | List cameras (`status`, `site_id`, `camera_type` filters) |
| POST | `/cameras` | Register camera (admin) |
| GET | `/cameras/{id}` | Camera detail |
| PUT | `/cameras/{id}` | Update camera config (admin) |
| DELETE | `/cameras/{id}` | Delete camera (admin) |
| GET | `/cameras/{id}/status` | Live connection check (OpenCV probe; never fakes "online") |
| POST | `/cameras/{id}/test-connection` | Test RTSP/local stream connectivity |
| GET | `/cameras/{id}/admin` | Admin-only stream URL (credentials redacted for others) |

## Incidents

| Method | Path | Description |
|---|---|---|
| GET | `/incidents` | List — filters: `severity`, `status`, `camera_id`, `site_id`, `incident_type`, `assigned_to`, `date_from`, `date_to`, `q`, sort via `sort`/`order` |
| POST | `/incidents` | Create (manual or AI-sourced) |
| GET | `/incidents/{id}` | Detail incl. camera/site/assignee names |
| PATCH | `/incidents/{id}` | Update fields (description, severity, …) |
| PATCH | `/incidents/{id}/status` | `{status}`: new → acknowledged → under_review → resolved / false_positive |
| PATCH | `/incidents/{id}/assign` | `{user_id}` assign/reassign |
| POST | `/incidents/{id}/comments` | `{comment}` |
| GET | `/incidents/{id}/comments` | Comment thread |
| GET | `/incidents/{id}/history` | Audit-trail status/assignment history |
| GET | `/incidents/{id}/alerts` | Alerts linked to incident |
| GET | `/incidents/{id}/evidence` | Snapshot/clip/detection evidence manifest |
| GET | `/incidents/export` | CSV export (same filters as list) |

Every mutation writes an `audit_logs` row.

## Alerts

| Method | Path | Description |
|---|---|---|
| GET | `/alerts` | List alerts — filters: `camera_id`, `zone_id`, `alert_type`, `status`, `severity`, `category` |
| POST | `/alerts` | Create alert (accepts `camera_id`, `zone_id`, `alert_type`) |
| PATCH | `/alerts/{id}/acknowledge` | Mark acknowledged |
| PATCH | `/alerts/{id}/resolve` | Mark resolved |
| POST | `/alerts/{id}/escalate` | Create linked incident from alert (inherits `camera_id`) |

Example: `GET /api/v1/alerts?camera_id=CAM-...` returns only alerts raised on that
camera. Alert changes are broadcast over WebSocket (`alert.created`,
`alert.updated`) with `camera_id`, `zone_id` and `alert_type` in the payload.

## Detections

| Method | Path | Description |
|---|---|---|
| GET | `/detections` | List — filters: `camera_id`, `incident_id`, `upload_id`, `detection_type`, `date_from`, `date_to` |

## Safety Rules

| Method | Path | Description |
|---|---|---|
| GET | `/rules` | List rules (`is_active`, `site_id`, `camera_id`) |
| POST | `/rules` | Create rule |
| PUT | `/rules/{id}` | Update rule (thresholds, severity, cooldown, frames) |
| DELETE | `/rules/{id}` | Delete rule |

## Safety Zones

| Method | Path | Description |
|---|---|---|
| GET | `/zones` | List zones (`camera_id`, `site_id`, `is_active`) |
| GET | `/zones/{id}` | Fetch a single zone |
| POST | `/zones` | Create zone (`polygon_coordinates`: ordered `[{x,y},…]`, min 3 vertices) |
| PUT | `/zones/{id}` | Update zone (same polygon validation) |
| DELETE | `/zones/{id}` | Delete zone (historical alerts are detached, not deleted) |

Zone coordinates use the frontend's pixel convention over a `1000 x 562`
viewBox (not normalized 0–1). A polygon with fewer than 3 vertices returns `422`.

## Notifications

| Method | Path | Description |
|---|---|---|
| GET | `/notifications` | Current user's notifications (`unread_only`) |
| PATCH | `/notifications/{id}/read` | Mark read |
| PATCH | `/notifications/read-all` | Mark all read |
| GET | `/notifications/preferences` | `{email, in_app, critical_only}` |
| PUT | `/notifications/preferences` | Update preferences |

## Audit Logs

| Method | Path | Description |
|---|---|---|
| GET | `/audit-logs` | Read-only trail (admin/auditor). Filters: `user_id`, `action`, `resource_type`, `resource_id`, `date_from`, `date_to` |

## Video Uploads & Evidence

| Method | Path | Description |
|---|---|---|
| POST | `/uploads/videos` | Multipart `file` + optional `camera_id`, `site_id`, `run_analysis`. Validates ext/MIME/size (`MAX_UPLOAD_SIZE_MB`). Processing runs in background. |
| GET | `/uploads` | List uploads with status (`uploaded/processing/completed/failed/model_not_configured`) |
| GET | `/uploads/{id}` | Upload detail |
| POST | `/uploads/{id}/process` | Re-run inference on stored video |
| GET | `/uploads/{id}/file` | Authorized download of stored video |
| POST | `/files/snapshots` | Multipart snapshot image → returns storage path |
| GET | `/files/{path}` | Authorized file access (snapshots, clips, evidence frames). Token may be passed as `?token=` for `<img>`/`<video>` tags. |

Upload statuses are honest: when `AI_MODEL_PATH` is unset the status is
`model_not_configured` — no synthetic detections are produced.

## Analytics

| Method | Path | Description |
|---|---|---|
| GET | `/analytics/overview?days=30` | KPI counts, severity/type breakdowns, response times |
| GET | `/analytics/incidents?days=` | Incident aggregates |
| GET | `/analytics/trends?days=` | Daily series `{date, incidents, by_type, ppe_compliance_pct}` |
| GET | `/analytics/severity` | Counts by severity |
| GET | `/analytics/detection-types` | Counts by detection type |
| GET | `/analytics/response-times` | Avg ack / resolution times, false-positive rate |
| GET | `/analytics/cameras` | Per-camera incident counts / uptime |

All figures are computed from real DB rows; empty datasets return zeros/`null`,
never invented metrics.

## Conferences

Provider abstraction (`conference_provider`); `builtin` creates a room id only —
no WebRTC media server is included (see INTEGRATION_STATUS.md).

| Method | Path | Description |
|---|---|---|
| POST | `/conferences` | `{incident_id?, participant_ids?, provider?}` → room |
| GET | `/conferences/{id}` | Detail + participants |
| POST | `/conferences/{id}/join` | Join active conference |
| POST | `/conferences/{id}/end` | End (host or admin) |
| GET | `/conferences/{id}/messages` | Chat history |
| POST | `/conferences/{id}/messages` | `{text}` send message |

## WebSocket

`WS /api/v1/ws/alerts?token=<access_token>`

Authenticate with the JWT in the query string (browser WS cannot set headers).
Events: `alert.created`, `alert.updated`, `incident.created`,
`incident.updated`, `camera.status_changed`, `notification.created`.
Conference chat is REST-based (no WS event yet). Server pings every 30 s;
clients should reconnect with backoff (frontend `src/lib/ws.ts` does this
automatically).
