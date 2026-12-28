# BaseLine — Data Model (v0.1)

> Status: decisions confirmed by owner · Phase 1, Day 3
> Scope: only what the IN stories in `01-user-stories.md` need.
> ✅ **DECIDED** marks a judgment call the owner reviewed and confirmed.

---

## Q1. Stories → tables

### 1a. What each IN story reads and writes

| Story | Writes to | Reads from |
|---|---|---|
| A1 Fitbit sync | `hr_samples`, `hrv_samples`, `resp_samples`, `steps`, `sleep_sessions`, `workouts`, `job_runs` | `job_runs` (when was the last successful sync? → backfill start) |
| A2 Manual corrections | `manual_overrides` | `manual_overrides`, `daily_metrics`, `sleep_sessions` (to show the current value) |
| B1 Sleep summary | — | `sleep_sessions`, `manual_overrides`, `user_settings` (sleep goal), `job_runs` ("Last sync: <time>") |
| B2 Daily step ring | `daily_metrics` (`steps_total`, `step_goal` via the metrics job) | `steps`, `daily_metrics`, `user_settings` (`daily_step_goal`) |
| C1 Log a set | `sets` | `sets` (last-set prefill), `exercises` |
| C2 Workout session | `workouts`, `exercises` (custom exercises) | `workouts`, `sets`, `exercises` (last session) |
| D1 Recovery score | `daily_metrics` (via nightly job) | `hrv_samples`, `hr_samples` (overnight RHR), `resp_samples`, `sleep_sessions`, `daily_metrics` (30-day baselines), `manual_overrides`, `user_settings` |
| D2 Daily strain | `daily_metrics` (via the metrics job) | `hr_samples`, `workouts` (session RPE, duration), `daily_metrics` (RHR baseline), `user_settings` |
| E1 Strength trend | — (computed when the page loads) | `sets`, `workouts` (for dates), `exercises` |
| G1 Backups | `job_runs` (backup success/failure) | None directly (dumps the whole DB) |
| G2 Tailscale | — | — (network only) |

### 1b. Spec §6 tables: keep or cut for v1?

| Table (spec §6) | v1? | Needed by / reason it's cut |
|---|---|---|
| hr_samples | ✅ | A1, D1, D2 |
| hrv_samples | ✅ | A1, D1 |
| resp_samples | ✅ | A1, D1 |
| steps | ✅ | A1, B2 (daily step ring toward a 10K goal). ✅ **DECIDED** |
| sleep_sessions | ✅ | A1, B1, D1 |
| workouts | ✅ | A1, C2, D2, E1 |
| exercises | ✅ | C1, C2, E1 |
| sets | ✅ | C1, C2, E1 |
| body_metrics | ❌ | v2: manual weight entry plus progress photos. Photos are files, not rows, so they'll need a storage and backup plan of their own. |
| daily_metrics | ✅ | B2, D1, D2 |
| lift_progress | ❌ | ✅ **DECIDED:** E1 computes the e1RM trend from `sets` when the page loads. With one user, that's a few thousand rows, so it's fast. Add this table only if the query actually gets slow. (Rule: don't cache until you've measured a problem.) |
| run_metrics | ❌ | v2: running metrics |
| user_settings | ✅ | B1, B2, D1, D2 (hr_max, sex, base_sleep_need, wake_time, units, home_timezone, daily_step_goal, sleep_merge_gap_min, active_formula_version) |

### 1c. New tables the stories need that §6 doesn't have

| Table | Needed by | Purpose |
|---|---|---|
| `job_runs` | A1, G1, (D1/D2 nightly job) | One row per run of a background job (Fitbit sync, nightly metrics, backup). See Q4. |
| `manual_overrides` | A2 | My corrections, kept separate from synced data. See Q3. |

### 1d. New columns from B2

`daily_metrics` gains `steps_total` and `step_goal`. Each day stores the goal that was set **on that day**. If I change my goal from 10K to 12K, last week still shows whether I hit 10K back then.

---

## Q2. Unique keys

Rule: identify a record by **what it is**, not by **what it measured**.

| Record | Unique key | Why |
|---|---|---|
| HR / HRV / resp sample | `(source, timestamp)` per table | Decided in A1. Each metric has its own table, so `metric_type` is already implied by the table. |
| Steps | `(source, ts_start)` | Each step bucket starts at a known time |
| Sleep session | `(source, external_id)` | Fitbit gives each sleep log its own ID. Using it (not the start time) means a session whose start time Fitbit later adjusts is still recognized as the **same** session. Naps are separate sessions with their own IDs. |
| Workout (synced from Fitbit) | `(source, external_id)` | Same reasoning as sleep |
| Workout (logged in BaseLine) | `id` (UUID), `source = 'manual'` | ✅ **DECIDED:** no outside ID exists, so the **browser generates the UUID** when you start the workout. If you double-tap "Start" or the request retries, the server sees the same UUID twice and doesn't create a duplicate. This is called an **idempotency key**. |
| Set | `(workout_id, exercise_id, set_no)` | The 1st and 3rd set of bench in one workout differ only by `set_no`. The set itself also gets a UUID from the browser, for the same double-tap protection. |
| Exercise | `lower(name)` | Single user: one "Bench Press," however it's capitalized |
| Daily metrics row | `(date, formula_version)` | ✅ **DECIDED:** keep every formula version side by side so changes can be compared over time (e.g. while calibrating against Bevel). **Read rule:** the app shows only rows where `formula_version = user_settings.active_formula_version`; older versions are for comparison only. |

**When a re-fetched record matches an existing key:** update the value. Manual edits are never affected, because they live in `manual_overrides`, a table sync never writes to (see Q3).

---

## Q3. Manual edits (story A2)

Most of the values A2 lets me edit (resting HR, HRV, sleep duration) are **daily values that the nightly job computes**, not raw samples. So **two** things could overwrite an edit: **sync** re-fetching raw data, and **the nightly job** recomputing `daily_metrics`.

### Option A: extra columns on the same row
e.g. on `daily_metrics`: `rhr`, `rhr_original`, `rhr_edited` (… repeated for every editable field)

| | |
|---|---|
| Pro | Simple. The value is right there, no extra lookup. |
| Con | The nightly job overwrites `daily_metrics` every night, so it would need special code to skip every edited field. Also needs 2–3 extra columns for every editable field on every table. |

### Option B: separate `manual_overrides` table
```
manual_overrides (
  date        date,
  metric      text,        -- 'rhr', 'hrv', 'sleep_duration', 'sleep_start', 'sleep_end'
  value       numeric,     -- null when only excluding
  exclude     boolean,     -- "exclude from baselines"
  note        text,
  created_at  timestamptz,
  updated_at  timestamptz,
  PRIMARY KEY (date, metric)
)
```

| | |
|---|---|
| Pro | Raw tables and `daily_metrics` stay purely machine-generated. Sync and the nightly job never touch my edits, so **both** conflicts disappear by design instead of being handled with special cases. |
| Con | Every calculation has to check for an override before using a value. If I forget that check anywhere, the edit is silently ignored. (Fix: put that check in **one** function, `effective_value(date, metric)`, and use it everywhere.) |

### Testing each option against these situations

| Situation | Option A | Option B |
|---|---|---|
| I edit the same value twice | Second edit overwrites the first; `*_original` still holds the synced value | Upsert on `(date, metric)`; the latest edit wins, and the synced value was never touched |
| I click "revert" | Copy `*_original` back and clear the flag (for each field) | Delete one row |
| Nightly job needs the "real" value | Must check the edited flag on every field, and must not overwrite edited fields | Computes from raw data as usual, then applies overrides through `effective_value()` |
| Sync re-fetches an edited record | Needs a "skip if edited" check in the sync code | Nothing to check. Sync never writes to `manual_overrides` |

### Decision
✅ **DECIDED: Option B** (see ADR-0004).

**What I'm giving up:** simple reads. Every place that shows or uses an editable value has to go through `effective_value()`. And keying by `(date, metric)` only keeps the **latest** edit, not a full history of every edit (fine for one user).

---

## Q4. Job tracking (`job_runs`)

✅ **DECIDED:** track record counts as well as status, so data loss can be spotted (a sync that "succeeds" but pulls 0 HR samples for a whole night is a problem).

```
job_runs (
  id                uuid PRIMARY KEY,
  job_name          text,          -- 'fitbit_sync', 'nightly_metrics', 'backup'
  trigger           text,          -- 'schedule' | 'manual' (Sync now button)
  started_at        timestamptz,
  finished_at       timestamptz,   -- null while running
  status            text,          -- 'running' | 'success' | 'failed'
  range_start       timestamptz,   -- data window requested (sync only)
  range_end         timestamptz,
  records_fetched   integer,       -- returned by Google
  records_inserted  integer,       -- new rows
  records_updated   integer,       -- existing rows changed
  error             text
)
```

- **Last successful sync** = latest `finished_at` where `job_name = 'fitbit_sync' AND status = 'success'`. That's also where the backfill starts.
- **Validation check:** `records_fetched = records_inserted + records_updated + unchanged`. If a successful overnight sync fetched 0 HR samples, flag it.
- **Only one sync at a time:** if a `fitbit_sync` row has `status = 'running'`, the "Sync now" button is rejected (see the API contract).

---

## Q5. Secrets

✅ **DECIDED: Option (b), a file on the server, outside the database and git.**

| Secret | Where | Why |
|---|---|---|
| Google OAuth tokens (refresh + access) | `secrets/google_token.json` on the server, permissions `600`, mounted into the container as a Docker volume, listed in `.gitignore` | The app has to **rewrite** this file whenever the access token refreshes, so an environment variable can't hold it. Keeping it out of the database means **database backups don't contain my Google access**. |
| BaseLine API key | `.env` → environment variable `BASELINE_API_KEY` | Never changes at runtime, so an env var is fine |
| DB password | `.env` → environment variable | Same |

- `secrets/google_token.json` is **not backed up.** If it's lost, I click "Connect Google" again. Losing it is cheap; leaking it isn't.
- `.env.example` (with fake values) is committed so a fresh clone knows which variables are needed. `.env` itself never is.
- The existing `detect private key` pre-commit hook is a second line of defense.

---

## Q6. Time and time zones

✅ **DECIDED:** I travel sometimes, so time zones are handled properly from the start.

| Kind of value | Column type | Examples |
|---|---|---|
| A moment in time | `timestamptz` (stored in UTC) | every sample `timestamp`, sleep `start`/`end`, workout `start`/`end`, `job_runs` times |
| A calendar day as I lived it | `date` | `daily_metrics.date`, `manual_overrides.date`, `sleep_sessions.wake_date` |
| The time zone I was in | `utc_offset_min` (integer) | on `sleep_sessions`, `steps`, `workouts` |

**Rules:**
- **Sleep date:** ✅ **DECIDED:** a night belongs to the **day I wake up**. Tuesday night's sleep shows on Wednesday morning and feeds Wednesday's recovery. Stored as `sleep_sessions.wake_date`, the local date at wake-up.
- **What counts as "last night"** (built by the nightly job from raw `sleep_sessions`; raw sessions are never changed):
  1. Take all sessions with this `wake_date`.
  2. **Merge** sessions where the gap between them is **under 60 minutes** into one night. The gap counts as awake time, so a bathroom trip at 2 AM doesn't split the night or inflate total sleep. ✅ **DECIDED:** 60 min, changeable in settings (`user_settings.sleep_merge_gap_min`).
  3. If Fitbit marks a session as main sleep, use it.
  4. Otherwise pick the **longest** night. If two are within 30 minutes of each other, pick the one that overlaps the night window (9 PM–10 AM local) more. These are starting defaults, tunable later.
  5. Everything else is stored as a **nap**, not counted as "last night." There is always a main sleep whenever any sleep exists, even on a bad night.
- **Daily step totals** use the local day where I actually was (from `utc_offset_min`), not New York time. Walking around Tokyo counts toward Tokyo's day.
- **Display:** the app shows times in the local time zone of the record. If that's missing, it falls back to `user_settings.home_timezone` (`America/New_York`).
- Fitbit reports each log's local offset. Check its exact field name during the Google API spike.

---

## Q7. Raw vs derived data, and retention

| Raw (source of truth) | Derived (recomputable, tagged `formula_version`) |
|---|---|
| `hr_samples`, `hrv_samples`, `resp_samples`, `steps`, `sleep_sessions`, `workouts`, `sets`, `exercises`, `manual_overrides` | `daily_metrics` |

**Why the separation matters:** when I change the strain formula, the nightly job reruns the new `formula_version` over **raw** history, and the old version's rows stay for comparison. That only works if the raw data is still there.

### Retention
✅ **DECIDED: keep all data.** Keeping as much history as possible lets the formulas be tailored to me over time and makes the advice better.

- **Compress** `hr_samples`, `hrv_samples`, `resp_samples`, `steps` chunks older than **30 days** (TimescaleDB native compression). Compressed data **stays queryable with normal SQL**, so nothing has to be "unpacked" by hand to read it later.
- 30 days is safely past the 7-day sync backfill window, so sync never needs to update a compressed chunk.
- **Delete nothing.** Monitor disk usage (alongside backups, G1) and revisit only if it becomes a real problem.

Rough size: one HR sample per minute is ~525K rows per year, which is small for Postgres even before compression. Check the real sampling rate during the spike.

---

## Open questions from this doc
1. Fitbit provides its own daily resting HR. Use it, or compute "lowest 5-min average overnight" from `hr_samples` like spec §2.3 says? (Computing it is consistent and explainable. Using Fitbit's is simpler.)
2. Is the Fitbit sleep `external_id` stable when Fitbit reprocesses a night? *(spike)*
3. What's the real HR sampling rate, and which field gives the local UTC offset? *(spike)*
4. Does Fitbit send a main-sleep flag, and does a mid-night wake-up come through as one session or two? *(spike)*
5. Old `daily_metrics` versions: keep forever, or delete versions older than N once a new one is confirmed? (Each version is one row per day, so storage is small.)
