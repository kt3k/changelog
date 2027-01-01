---
date: 2026-12-31
repo: jsr-io/jsr
period: monthly
slug: 2026-12
period_label: "December 2026"
size: L
title: "JSR overhauls infra, packaging, and publish reliability"
excerpt: "December brought major infrastructure migration, npm tarball fixes, better publish reliability, caching, and security/process updates."
commits: 32
---

### Platform and infrastructure migration
**Cloudflare becomes the main runtime and ops backbone** — Background tasks and cron moved off Cloud Tasks/Cloud Scheduler/Cloud Run to Cloudflare queues and a dedicated worker, while the frontend load balancer dropped per-IP rate limits. Terraform was also simplified: Cloudflare DNS is now managed directly, obsolete GCP resources were removed, and CI moved onto a newer Terraform toolchain.

**Deploy and local dev now run closer to production** — Production deploys now run `registry_api setup` inline with explicit DB timeouts and CA handling, and local development switched to `wrangler dev` with the API, LB, and tasks workers running together against local services.

### Packaging and npm compatibility
**Tarball generation was extracted and hardened** — The npm tarball generator moved into its own crate for reuse, then gained fixes for dynamic template imports, JSX pragmas, and safer retry accounting so OOM/crash loops stop exhausting workers forever.

**Compatibility tarballs gained broader npm interoperability** — JSR now serves tarballs at standard npm-style paths, emits `bin` entries for shebang exports, and improves support for tools that reconstruct tarball URLs or expect CLI packages to expose executables.

### Publish pipeline and developer workflows
**Large publishes and provenance verification improved** — A memory fix drops parsed ASTs earlier during publish, reducing OOMs on huge packages. Provenance handling also now accepts repository info from reusable workflows, and prerelease-only packages can surface their newest prerelease as latest.

**New performance and data plumbing for publish/ticket flows** — A publish perf harness landed with CI comparison support, ticket timelines now read from a dedicated events table, and package download counts are cached to cut database load.

### Security, access control, and policy
**Security reporting and admin access tightened** — JSR now uses private GitHub advisories for vulnerability reports, and restricted tokens are no longer allowed to reach admin endpoints.

### UI and UX polish
**Frontend caching and editing flows were refined** — Anonymous pages and static assets are cacheable again, the dead Cloud Run `/og` stub was removed, package compat settings got a segmented control editor, and the first H1 styling bug was fixed.

### Other misc changes
- SPDX license data synced upstream.
- PR title validation moved to safe `pull_request` triggers.
- Email delivery shifted from Postmark to Cloudflare Email Service.
- Docs, tests, and assorted dependency/config updates across the registry.
