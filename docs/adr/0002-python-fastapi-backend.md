# ADR-0002: Python + FastAPI for the backend

- **Status:** Accepted
- **Date:** 2026-12-22

## Context
The backend serves a JSON API to the web app (and later an iPhone app), runs scheduled sync and metrics jobs, and does the math in the metrics spec (TRIMP, z-scores, EWMAs, normal CDF).

## Decision
Use **Python with FastAPI**. It's the stack I find easiest to work in, and it's still powerful enough for everything BaseLine needs.

## Consequences
- Request and response shapes are defined once (Pydantic models), and FastAPI generates the OpenAPI docs from them, which helps keep the API contract and the code in sync.
- Python's math and data libraries (e.g. numpy/scipy for the normal CDF) cover the metrics spec without writing that math from scratch.
- Python is slower than Go or Java, which doesn't matter for one user.
- Already set up in Phase 0 (tooling, ruff, the `/health` endpoint).

## Alternatives considered
- **Java / Spring Boot:** I know Java and Spring Boot, but it's heavier to set up for a single-user app.
- **Node / Express:** would share a language with the frontend, but Python is stronger for the metrics math.
