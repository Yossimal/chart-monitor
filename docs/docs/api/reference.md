# API Reference

The Chart-Monitor REST API is served at `/api/v1/`. An interactive Swagger UI is available at [/api/docs](/api/docs) when the server is running.

All endpoints return JSON. There is no authentication requirement for the read-only endpoints.

---

## GET /api/v1/dashboards

List all registered dashboards.

**Request**

```bash
curl http://localhost:8000/api/v1/dashboards
```

**Response** `200 OK`

```json
[
  {
    "id": "PodsDashboard",
    "name": "PodsDashboard",
    "scrape_interval_seconds": 15,
    "dashboard_name": "All Pods"
  },
  {
    "id": "GitHubPRDashboard",
    "name": "GitHubPRDashboard",
    "scrape_interval_seconds": 60,
    "dashboard_name": null
  }
]
```

**Response fields**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier for the dashboard (Python class name) |
| `name` | string | Same as `id` |
| `scrape_interval_seconds` | integer | How often (seconds) the frontend should poll for fresh data |
| `dashboard_name` | string \| null | Human-readable name from `set_name()`, or `null` if not implemented |

---

## GET /api/v1/dashboards/{dashboard_id}/data

Execute the full pipeline for a dashboard and return styled table data.

**Path parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dashboard_id` | string | The dashboard `id` from the list endpoint |

**Request**

```bash
curl http://localhost:8000/api/v1/dashboards/PodsDashboard/data
```

**Response** `200 OK`

```json
{
  "dashboard_id": "PodsDashboard",
  "dashboard_name": "All Pods",
  "columns": ["Namespace", "Pod Name", "Status", "Restarts"],
  "rows": [
    {
      "Namespace": {
        "value": "default",
        "display": null,
        "style": "color: #818cf8; font-family: monospace;"
      },
      "Pod Name": {
        "value": "nginx-pod-7d6b9f8c5",
        "display": null,
        "style": "font-weight: 500; font-family: monospace;"
      },
      "Status": {
        "value": "Running",
        "display": null,
        "style": "color: #10b981; font-weight: 600;"
      },
      "Restarts": {
        "value": "0",
        "display": null,
        "style": "color: #71717a;"
      }
    }
  ],
  "scrape_interval_seconds": 15,
  "error": null
}
```

**Cell object fields**

| Field | Type | Description |
|-------|------|-------------|
| `value` | any | Raw value used for sorting and filtering in the browser |
| `display` | string \| null | Override for what is shown in the cell; `value` is shown when `null` |
| `style` | string | Inline CSS applied to the `<td>` element |

**Error response** `404 Not Found`

```json
{
  "detail": "Dashboard 'NoSuchDashboard' not found."
}
```

**Pipeline error** (dashboard found but collector failed)

The response status is still `200`; the `error` field is non-null and `rows` is empty:

```json
{
  "dashboard_id": "PodsDashboard",
  "dashboard_name": "All Pods",
  "columns": [],
  "rows": [],
  "scrape_interval_seconds": 15,
  "error": "Secret 'K8S_TOKEN' not found in environment."
}
```

---

## GET /api/v1/git/status

Check whether GitOps mode is active (all four required environment variables are set).

**Request**

```bash
curl http://localhost:8000/api/v1/git/status
```

**Response** `200 OK` — GitOps configured

```json
{ "enabled": true }
```

**Response** `200 OK` — GitOps not configured

```json
{ "enabled": false }
```

The frontend calls this endpoint on startup to decide whether to show the main app or the GitOps setup guide.

---

## POST /api/v1/git/sync

Trigger a manual Git sync — clones or pulls the configured repository into `GIT_TARGET_PATH`, validates the scripts, and reloads the store.

**Headers**

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | ✅ | Must be `Bearer <SYNC_SECRET>` |

**Request**

```bash
curl -X POST http://localhost:8000/api/v1/git/sync \
  -H "Authorization: Bearer your-sync-secret"
```

**Response** `200 OK` — Success

```json
{
  "success": true,
  "message": "Sync completed successfully.",
  "details": "Pulled latest changes from git@github.com:org/repo.git"
}
```

**Response** `200 OK` — Sync failed (git error or syntax error in scripts)

```json
{
  "success": false,
  "message": "Sync failed.",
  "details": "SyntaxError in bad_collector.py: invalid syntax (line 12)"
}
```

On a syntax error the sync automatically rolls back to the previous commit — the store remains in its last known-good state.

**Error responses**

| Status | Condition |
|--------|-----------|
| `401 Unauthorized` | Missing or incorrect `SYNC_SECRET` |
| `503 Service Unavailable` | GitOps is not configured on the server |

```bash
# 401 example
curl -X POST http://localhost:8000/api/v1/git/sync \
  -H "Authorization: Bearer wrong-secret"
# → {"detail": "Invalid or missing SYNC_SECRET."}
```

---

## OpenAPI Schema

The machine-readable OpenAPI 3.0 schema is available at [/api/openapi.json](/api/openapi.json).
