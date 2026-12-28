# ADR-0004: Store manual corrections in a separate `manual_overrides` table

- **Status:** Accepted
- **Date:** 2026-12-22

## Context
Story A2 lets me correct or exclude bad values (resting HR, HRV, sleep times). Two processes could overwrite a correction: the **sync** re-fetching raw data from Google, and the **nightly job** recomputing `daily_metrics`.

## Decision
Keep corrections in their own table, `manual_overrides`, keyed by `(date, metric)`. Raw tables and `daily_metrics` stay machine-generated. All reads of an editable value go through one function, `effective_value(date, metric)`.

Having overrides separate means I can recover if I enter an invalid value, and I can always go back to the value that was originally synced.

## Consequences
- Sync and the nightly job never write to `manual_overrides`, so neither can overwrite an edit. No "skip if edited" special cases.
- Revert = delete one row. The original synced value was never changed.
- Every read path must use `effective_value()`. Missing it in one place means an edit is silently ignored, so it needs a test.
- Only the latest edit per `(date, metric)` is kept, not full edit history.

## Alternatives considered
- **Extra columns on each row** (`value`, `original_value`, `edited`): simpler reads, but needs skip logic in both the sync and the nightly job, plus extra columns for every editable field.
