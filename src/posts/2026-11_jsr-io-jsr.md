---
date: 2026-11-30
repo: jsr-io/jsr
period: monthly
slug: 2026-11
period_label: "November 2026"
size: L
title: "JSR shifts to Cloudflare Workers and hardens the API"
excerpt: "A major internal rewrite moved the API to Workers, split tasks into new crates, and added WAF, stability, and source-rendering fixes."
commits: 12
---

### **API and deployment were re-architected around Cloudflare Workers**
The registry API moved off Cloud Run and now runs as a Cloudflare Worker behind service bindings, while background jobs stayed on a separate tasks service. To support that split, the monorepo was reorganized into distinct shared, API, and tasks crates, with CI/build plumbing updated to match.

### **Database access was migrated away from sqlx**
The API switched from `sqlx` to `tokio-postgres` plus `deadpool-postgres` to avoid named prepared statement issues through Cloudflare Hyperdrive. The migration included query fixes, regenerated metadata, and test coverage so the new path can be landed safely without schema changes.

### **Production hardening improved bot defenses and worker stability**
Terraform now manages Cloudflare firewall rules for suspicious HTML traffic, with verified bots and known clients exempted and a bypass path added for e2e tests. The API worker also got several reliability fixes: isolates no longer get stuck panicking after overload, JS exceptions in tracing no longer crash request handling, and worker environment handling was tightened to avoid unsafe borrow patterns.

### **Source rendering and metadata lookups were made safer and faster**
Large `/source` responses now cap output and skip tree-sitter highlighting on huge files to avoid worker OOMs, returning truncated content instead. Dependency graph metadata fetches were parallelized on wasm, and docs resolution was improved so double re-exports are followed correctly with better error spans.

### Other misc changes
- Removed a false-positive firewall rule that was challenging legitimate module downloads
- Upsized the production Postgres instance during the Terraform rollout
- Updated docs, schema, tests, and repo housekeeping for the new worker/crate layout
