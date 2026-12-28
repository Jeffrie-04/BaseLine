# ADR-0003: Postgres + TimescaleDB for storage

- **Status:** Accepted
- **Date:** 2026-12-22

## Context
Most of BaseLine's data is time series: heart-rate samples arrive constantly from the Fitbit, plus HRV, respiratory rate and steps, all stored with timestamps. The app also has ordinary relational data (workouts → sets → exercises, settings, overrides) and needs to roll samples up into daily values.

## Decision
Use **PostgreSQL with the TimescaleDB extension.** Time-series tables (`hr_samples`, `hrv_samples`, `resp_samples`, `steps`) become hypertables. Everything else is a normal Postgres table.

## Consequences
- Hypertables split samples into time-based chunks, so "last night's heart rate" queries stay fast as data piles up over years.
- **Native compression** of older chunks keeps raw data small, so it can be kept indefinitely instead of deleted (data model Q7). That keeps `formula_version` recomputes possible over all history.
- `time_bucket()` makes daily and hourly rollups simple to write.
- It's still Postgres: normal SQL, foreign keys, transactions and `pg_dump` backups. Time zones are handled by Postgres's `timestamptz` either way.
- One more extension to install and upgrade (use the official TimescaleDB Docker image).

## Alternatives considered
- **Plain Postgres:** would work at this size, but no built-in compression or time-bucketing.
- **SQLite:** simplest to run, but weaker for concurrent writes from the sync job and has no time-series features.
