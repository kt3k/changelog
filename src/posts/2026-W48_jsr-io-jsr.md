---
date: 2026-11-29
repo: jsr-io/jsr
period: weekly
slug: 2026-W48
period_label: "Nov 23–29, 2026"
size: L
title: "JSR splits its API out and hardens the worker runtime"
excerpt: "JSR moved the registry API into a Cloudflare Worker, split tasks into a separate crate, and fixed overload, WAF, and source-rendering issues."
commits: 11
---

### Major platform split and new deployment model
**API and background jobs were separated into distinct crates** — The monorepo now cleanly divides shared code, HTTP API logic, and task processing, with `shared/` for common storage/client/database pieces and `tasks/` for publishing, npm tarballs, email, and scheduled jobs.
**Registry API now runs on Cloudflare Workers** — The API was rebuilt for `wasm32-unknown-emscripten` and deployed behind Cloudflare service bindings, replacing Cloud Run for request traffic while keeping background work on the tasks service.

### Reliability and protection improvements
**Bot defenses were added at the edge** — Production Terraform now manages Cloudflare WAF rules for jsr.io, challenging suspicious HTML traffic while exempting verified bots and known non-browser clients; staging/prod deploys also gained an e2e bypass token.
**Worker panic and exception handling improved** — The API now avoids a post-overload panic loop, and tracing/span calls are wrapped so JavaScript exceptions do not unwind through wasm and crash request handling.

### API performance and correctness fixes
**Large source renders now stay memory-safe** — `/source` rendering no longer highlights huge files and returns truncated content/links with a `truncated` flag, preventing worker OOMs on oversized generated files.
**Dependency graph lookups were sped up on wasm** — `GET /dependencies/graph` now fetches metadata in parallel instead of serially, reducing R2 round trips.
**Docs resolution handles re-export chains better** — The docs generator now follows double re-exports correctly, avoids revisiting targets, and improves error span attribution.

### Other misc changes
- CI/workflow updates for the new workspace layout and worker build/test plumbing
- License/config path and ignore-list housekeeping
- Removal of a mistaken Southeast Asia scrape WAF rule
- Production Postgres was upsized during the Terraform rollout
- Badge docs clarification plus assorted API/docs/test refactors
