# Camera-Scoped Zones & Alerts — Implementation Summary

Additive implementation on top of the existing HazardSense app. No existing
routes, components, styles, or features were removed or renamed.

## Backend

### Models (`backend/app/models/incident.py`)
- `Alert` gained `camera_id` (FK → `cameras.id`, indexed), `zone_id`
  (FK → `safety_zones.id`, indexed) and `alert_type` (indexed).
- `Alert.camera` / `Alert.zone` relationships added.
- Existing alerts stay valid with `camera_id`/`zone_id` = `NULL`.

### Schemas (`backend/app/schemas/__init__.py`)
- `AlertOut` now returns `camera_id`, `zone_id`, `alert_type`.
- `ZoneBase` / `ZoneCreate` / `ZoneUpdate` validate `polygon_coordinates`:
  ordered `{x, y}` (or `[x, y]`) vertices, minimum 3, numeric coordinates.
- `AlertCreate` (in `alerts.py`) accepts `camera_id`, `zone_id`, `alert_type`.

### Routers
- `GET /api/v1/alerts` — new `camera_id`, `zone_id`, `alert_type` filters.
- `POST /api/v1/alerts` — persists camera/zone scope, validates FKs, infers
  camera from the zone when only `zone_id` is supplied.
- `PATCH /api/v1/alerts/{id}/escalate` — incident inherits `camera_id`,
  `location`, `location_ar`.
- `GET /api/v1/zones/{zone_id}` — single-zone read added.
- `POST` / `PUT /api/v1/zones` — validates `camera_id` exists and polygon has
  ≥ 3 vertices; ordering and coordinates are persisted unchanged.
- `DELETE /api/v1/zones/{zone_id}` — detaches historical alerts (`zone_id`
  set to `NULL`) instead of deleting them.
- WebSocket `alert.created` / `alert.updated` payloads include `camera_id`,
  `zone_id`, `alert_type`, `confidence`.

### Rule engine (`backend/app/services/rule_engine.py`)
- Automatically raised alerts now store `camera_id`, `alert_type`, and the
  matching active `zone_id` for zone-intrusion rules.

### Persistence / migrations
- `backend/migrations/versions/a1b2c3d4e5f6_add_alert_camera_zone_scope.py`
  (down_revision `e6070364c1bd`).
- `init_db()` applies an idempotent SQLite compatibility upgrade so the
  bundled `hazardsense.db` gains the new alert columns/indexes without a
  manual Alembic run.
- Seed assigns the default zone to the first camera and backfills legacy
  zones with a `NULL` `camera_id`.

## Frontend

### Types & API (`src/types.ts`, `src/lib/api.ts`, `src/lib/mappers.ts`)
- `AlertItem` gained `cameraId`, `zoneId`, `alertType`.
- `SafetyZone` gained `cameraId`; new `CameraOption` type.
- `BackendAlert` and `/zones/{id}` typed; mappers carry camera/zone fields.

### Shared component
- `src/components/CameraSelector.tsx` — one camera picker reused by Live View,
  Alerts, and Zones & Rules.

### Zones & Rules (`src/components/ZonesRulesView.tsx`)
- Camera selector + per-camera zone list, create, rename/save, toggle, delete.
- 3+ vertex polygons; shows every vertex.
- Midpoint handles on each edge insert a new vertex; **Add Vertex** splits the
  longest edge; **Remove Vertex** is disabled at 3 vertices (Delete/Backspace
  on a focused handle also respects the minimum).
- Smooth drag: local draft while dragging, persisted on pointer-up.
- Arrow-key nudge (Shift = 10px) retained.

### Live View & Alerts
- Camera selector added to both views.
- Visible alerts are scoped to the selected camera plus legacy unscoped
  alerts; the shell active-alert counter follows the selection.
- Selecting a camera triggers `GET /alerts?camera_id=...` and merges the
  persisted history into the feed, so a page refresh or camera switch shows
  stored alerts immediately.

## Verification

Automated backend test:

```powershell
cd backend
python -m pytest tests/test_camera_scoped_zones_alerts.py -q
```

Full suites:

```powershell
cd backend; python -m pytest -q
cd ..; npm run lint; npm test
```

Manual/curl-style verification against a running API:

```powershell
cd backend
python verify_camera_scope.py --base-url http://localhost:8000
```

The script logs in, creates a 5-vertex zone on a real camera, creates an alert
for that camera/zone, reads it back through `?camera_id=`, confirms the other
camera cannot see it, and checks that a 2-vertex polygon is rejected with 422.

Minimal curl flow:

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@hazardsense.io","password":"HazardSense2026!"}' | jq -r .access_token)

# pick a camera id
curl -s http://localhost:8000/api/v1/cameras -H "Authorization: Bearer $TOKEN" | jq

curl -s -X POST http://localhost:8000/api/v1/zones \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"name":"Five Vertex","camera_id":"CAM-...",
       "polygon_coordinates":[{"x":100,"y":100},{"x":300,"y":90},{"x":340,"y":260},{"x":220,"y":320},{"x":90,"y":240}]}'

curl -s -X POST http://localhost:8000/api/v1/alerts \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"title":"Zone Intrusion","category":"zone_intrusion","alert_type":"zone_intrusion",
       "severity":"critical","confidence":96,"camera_id":"CAM-...","zone_id":"ZONE-..."}'

curl -s "http://localhost:8000/api/v1/alerts?camera_id=CAM-..." \
  -H "Authorization: Bearer $TOKEN"
```

Open **Zones & Rules** and switch cameras to create/edit/remove vertices, then
open **Alerts** and switch to the same camera to see the persisted alert.
