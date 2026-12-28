# ADR-0001: Fitbit Air (via Google Health) as the v1 data source

- **Status:** Accepted
- **Date:** 2026-12-22

## Context
BaseLine needs heart rate, HRV, respiratory rate, sleep and steps every day. Two options: the Fitbit Air through Google's API, or Apple Health through Health Auto Export (the original metrics spec assumed Apple Health).

## Decision
Use the **Fitbit Air through Google Health** as the only data source for v1. I wear the Fitbit Air every day as my main fitness tracker, so that's where most of my data already is.

## Consequences
- BaseLine **pulls** data on a schedule (instead of the phone pushing it), so it needs OAuth, token refresh, rate-limit handling and a scheduled sync job.
- If the server is down, the next sync backfills from the last success (up to 7 days), so no data is lost.
- BaseLine can't control the delay between the watch syncing to Google and BaseLine fetching it.
- Every record is tagged `source = 'fitbit'` so Apple Health can be added later without mixing measurements (e.g. HRV types).
- Metrics spec §1 and §7 need updating to match.

## Alternatives considered
- **Apple Health via Health Auto Export:** push-based and simpler to receive, but it isn't where my data lives. Moved to OUT (later).
