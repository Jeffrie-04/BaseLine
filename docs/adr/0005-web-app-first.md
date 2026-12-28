# ADR-0005: Build a web app first, iPhone app later

- **Status:** Accepted
- **Date:** 2026-12-22

## Context
BaseLine has to work on my phone at the gym. Options: a mobile-friendly web app, or a native iPhone app in Swift.

## Decision
Build a **mobile-friendly web app first.** It's the quickest way to a finished product I can use every day.

## Consequences
- Faster to build and deploy: one Docker deployment on the homelab, reached over Tailscale, no App Store or Xcode setup.
- The **API** is what carries over to the iPhone app later, not the web UI code. A native app would be a new frontend calling the same `/api/v1` endpoints. So the API contract has to be clean and complete, not shaped around web-only shortcuts.
- No HealthKit background delivery or native notifications in v1 (not needed, since data comes from Google).
- Push alerts (A1) go through a separate channel (ntfy/Discord/email) instead of iOS notifications.

## Alternatives considered
- **Native Swift app first:** better phone experience and HealthKit access, but much slower to a usable v1 and a new language to learn at the same time.
