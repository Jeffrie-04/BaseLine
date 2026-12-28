# BaseLine — API Contract, Slice 1 (v0.1)

> Status: draft · Phase 1, Day 4
> Scope: **Slice 1 only**: Fitbit sync, sleep (B1), steps (B2), settings, ops (A1, G1).
> Lifting, recovery and strain endpoints get added when those slices start.
> FastAPI generates an OpenAPI spec from the code at `/docs`. **This document is the agreement the code has to match**, and tests check it.

---

## 1. Conventions

| Topic | Rule |
|---|---|
| Base path | `/api/v1` (except `/health`) |
| Format | JSON, UTF-8 |
| Auth | Every `/api/v1` request needs `Authorization: Bearer <BASELINE_API_KEY>`. Missing or wrong key → `401`. Network access is limited to Tailscale on top of this (defense in depth, ADR-0003 context). |
| Moments in time | ISO 8601 with offset, e.g. `2026-12-23T06:42:00-05:00` (the record's local offset) |
| Calendar days | `YYYY-MM-DD`, meaning the local day as lived (sleep uses the **wake** date) |
| Durations | Integer minutes, field names end in `_min` |
| Errors | RFC 9457 Problem Details (`application/problem+json`), see §6 |
| Naming | `snake_case` JSON fields, plural nouns for collections |

---

## 2. Health

### `GET /health`
No auth (used by Docker and uptime checks). Already built in Phase 0.

**200**
```json
{ "status": "ok", "db": "ok", "version": "0.1.0" }
```
If the database is unreachable → **503** with `"db": "error"`.

---

## 3. Google connection (OAuth)

### `GET /api/v1/auth/google/start`
Redirects (**302**) to Google's consent screen.

### `GET /api/v1/auth/google/callback?code=...&state=...`
Google sends the browser back here. The server exchanges the code for tokens and writes them to `secrets/google_token.json` (data model Q5), then redirects to the app's settings page.
- Wrong or missing `state` → **400** (protects against forged callbacks)

### `GET /api/v1/auth/google/status`
**200**
```json
{ "connected": true, "needs_reconnect": false, "connected_at": "2026-12-20T21:10:00-05:00" }
```
`needs_reconnect: true` when the refresh token was rejected. The UI shows the "Reconnect" message (A1).

---

## 4. Sync (A1)

### `POST /api/v1/sync/fitbit`
"Sync now" button. Starts a sync in the background and returns immediately.

**202 Accepted**
```json
{ "job_id": "7f3c…", "status": "running", "range_start": "2026-12-22T09:00:00Z" }
```
- A sync is already running → **409 Conflict** with that job's `job_id` in the error body
- Google not connected → **409** with `type: …/google-not-connected`

### `GET /api/v1/sync/status`
What the dashboard needs: last success, current state, last error.

**200**
```json
{
  "running": false,
  "last_success_at": "2026-12-23T06:58:12-05:00",
  "last_run": {
    "job_id": "7f3c…",
    "trigger": "schedule",
    "status": "success",
    "started_at": "2026-12-23T06:57:40-05:00",
    "finished_at": "2026-12-23T06:58:12-05:00",
    "records_fetched": 1490,
    "records_inserted": 1402,
    "records_updated": 88,
    "error": null
  }
}
```

### `GET /api/v1/jobs?name=fitbit_sync&limit=20`
Job history for validation (`job_runs`). `name` is optional (`fitbit_sync`, `nightly_metrics`, `backup`). `limit` defaults to 20, max 100. Newest first.

**200**: `{ "items": [ …same shape as last_run… ] }`

### `GET /api/v1/jobs/{job_id}`
**200**: one job. Unknown ID → **404**.

---

## 5. Data endpoints

### `GET /api/v1/sleep/{date}` (B1)
`date` = the **wake-up** date. `GET /sleep/2026-12-23` returns the night of Dec 22 → 23.

**200**
```json
{
  "date": "2026-12-23",
  "start": "2026-12-22T23:41:00-05:00",
  "end": "2026-12-23T06:52:00-05:00",
  "in_bed_min": 431,
  "asleep_min": 398,
  "efficiency": 0.92,
  "goal_min": 465,
  "goal_pct": 0.86,
  "stages": { "deep_min": 62, "light_min": 214, "rem_min": 88, "awake_min": 33, "confidence": "low" },
  "edited_fields": [],
  "source": "fitbit"
}
```
- Values come through `effective_value()`, so manual overrides are applied. `edited_fields` lists which ones (e.g. `["sleep_duration"]`) so the UI can show the "edited" marker.
- No sleep session for that date → **404** with `type: …/no-data`. The UI shows "No sleep data yet. Last sync: …" (B1).

### `GET /api/v1/sleep?start=2026-12-17&end=2026-12-23` (B1, 7-day chart)
Inclusive range, max 92 days. **200**: `{ "items": [ …same shape, without stages… ] }`. Missing nights are left out, not zero-filled.

### `GET /api/v1/steps/daily?start=2026-12-17&end=2026-12-23` (B2)
Inclusive range, max 92 days. One item per local day, including days with no data (so the 7 small rings line up).

**200**
```json
{
  "items": [
    { "date": "2026-12-23", "steps": 6240, "goal": 10000, "pct": 0.62, "goal_met": false, "has_data": true },
    { "date": "2026-12-22", "steps": 12310, "goal": 10000, "pct": 1.23, "goal_met": true, "has_data": true }
  ]
}
```
`pct` can go above `1.0`. The UI uses it for the darker second lap.

### `GET /api/v1/steps/summary?weeks=2` (B2)
`weeks` 1–12, default 2. Only counts days that have data.

**200**
```json
{ "weeks": 2, "days_with_data": 14, "avg_daily_steps": 9120, "current_goal": 10000, "avg_pct_of_goal": 0.91 }
```

---

## 6. Settings

### `GET /api/v1/settings`
**200**
```json
{
  "daily_step_goal": 10000,
  "sleep_goal_min": 465,
  "sleep_merge_gap_min": 60,
  "home_timezone": "America/New_York",
  "units": "lb"
}
```
(Recovery/strain settings like `hr_max` get added in Slice 3.)

### `PATCH /api/v1/settings`
Send only the fields to change. **200** returns the full updated settings.
- `daily_step_goal`: integer 1,000–100,000. Applies from today forward (B2)
- `sleep_goal_min`: integer 240–720
- `sleep_merge_gap_min`: integer 0–180. Gaps shorter than this join two sleep sessions into one night. Changing it recomputes recent nights on the next metrics run
- `home_timezone`: valid IANA name (e.g. `America/New_York`)
- Invalid value → **422** (see §7)

---

## 7. Errors (RFC 9457 Problem Details)

Every error uses one shape, `Content-Type: application/problem+json`:

```json
{
  "type": "https://baseline.local/errors/sync-in-progress",
  "title": "A sync is already running",
  "status": 409,
  "detail": "Fitbit sync 7f3c… started at 06:57 and hasn't finished.",
  "instance": "/api/v1/sync/fitbit",
  "job_id": "7f3c…"
}
```

| Status | When | `type` suffix |
|---|---|---|
| 400 | Malformed request, bad OAuth `state` | `bad-request` |
| 401 | Missing or wrong API key | `unauthorized` |
| 404 | Unknown resource, or no data for that date | `not-found` / `no-data` |
| 409 | Sync already running / Google not connected | `sync-in-progress` / `google-not-connected` |
| 422 | Validation failed (FastAPI default, mapped to this format with an `errors` list of fields) | `validation-error` |
| 500 | Unexpected server error. Never includes stack traces or secrets in `detail` | `internal` |
| 502 | Google's API failed or timed out during a request | `upstream-error` |
| 503 | Database unreachable | `unavailable` |

---

## 8. Background jobs (not HTTP, listed so the contract is complete)

| Job | Schedule | Writes |
|---|---|---|
| `fitbit_sync` | Hourly, plus on demand (`POST /sync/fitbit`) | raw tables, `job_runs` |
| `nightly_metrics` | After the morning sleep sync (and nightly as a fallback) | `daily_metrics` (`steps_total`, `step_goal`; recovery/strain from Slice 3), `job_runs` |
| `backup` | Nightly | backup file on a separate disk, `job_runs` |

## 9. Open questions
1. Daily step totals: computed when `/steps/daily` is called, or stored in `daily_metrics` by the job? (The data model stores them, so `goal` is kept per day. Confirm the job also refreshes **today** after each sync, or today's ring lags.)
2. Exact OAuth scopes needed for sleep, heart rate, HRV, steps and respiratory rate. *(spike)*
