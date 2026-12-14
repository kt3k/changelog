---
date: 2026-12-13
repo: jsr-io/jsr
period: weekly
slug: 2026-W50
period_label: "Dec 7–13, 2026"
size: M
title: "Tarball specifier rewrites and deploy setup overhaul"
excerpt: "Packed npm output now rewrites dynamic imports and JSX pragmas correctly, while deploys moved DB setup inline with tighter release gating."
commits: 2
---

### Packaging fixes for npm tarballs
**Template imports and JSX pragmas are now rewritten correctly** — `jsr pack` now handles static prefixes inside dynamic template imports when they can be resolved, while leaving purely relative template imports alone. It also rewrites `@jsxImportSource` and `@jsxImportSourceTypes` pragmas across source, type declarations, and emitted JS so packed artifacts point to valid npm specifiers instead of broken `npm:`/`jsr:` references.

### Deploy flow now performs database setup inline
**Release deployment now runs `registry_api setup` directly on the deploy machine** — The old Cloud Run job path was removed in favor of invoking setup during `terraform apply`, covering migrations and the service-account token upsert as part of the deployment itself. The deploy now waits on this step with explicit lock and statement timeouts, keeping releases gated on schema readiness.

**DB connection and TLS plumbing was extended for deploy-time setup** — The setup config now accepts the database server CA, and shared DB/TLS code was updated to support the direct connection path required by the new deploy flow.

**CI and Terraform were reworked around the new orchestration** — Release workflows now extract the `registry_api` binary as an artifact for setup runs, and staging/prod deploy jobs download and execute it before proceeding. Terraform wiring was updated to remove the old job-based setup path and track the new orchestration and results.

### Other misc changes
- Staging and production GitHub Actions runners moved to Ubuntu 24.04, with 60-minute timeouts added.
- Added artifact handling, log/result ignore rules, and minor Terraform/provider updates.
- Updated DB TLS test fixtures, comments/docs, and a few internal API/shared DB refactors.
