---
date: 2026-11-30
repo: pnpm/pnpm
period: monthly
slug: 2026-11
period_label: "November 2026"
size: L
title: "pnpm’s November: lockfiles, pnpr, and Rust tools"
excerpt: "Major lockfile and install correctness work landed alongside pnpr storage/auth overhauls, new Rust package support, and a security patch."
commits: 890
---

### **Install, lockfile, and workspace correctness got a major sweep**
November’s biggest pnpm work was a long run of correctness fixes across install, fetch, deploy, and lockfile handling. Repeat installs became more trustworthy by recording more state, honoring runtime and engine policy changes, and skipping unnecessary rereads. Frozen and filtered installs were tightened around link targets, override/catalog resolution, workspace filters, missing projects, and manifest inputs, while lockfile v13 gained multiple round-trip and formatting fixes. Deploy and publish flows also picked up several path, peer, and published-name fixes.

### **Peer resolution, hoisting, and store behavior were hardened**
pnpm spent much of the month stabilizing peer and hoist logic: deduplication, cyclic peer providers, optional peers, injected/workspace peers, and hoisted layouts all saw fixes to prevent false reuse, duplicate dependency instances, and wrong removals. Store and fetch paths were similarly tightened with better pruning, safer tarball handling, more accurate cache keys, and performance work such as fewer syscalls, concurrent archive hashing, and better hot-store reuse. Windows-specific link behavior, mapped-drive paths, and `packageImportMethod: auto` also got multiple corrections.

### **pnpr evolved into a much larger registry backend**
pnpr saw the most dramatic architectural change of the month. Storage moved from simple document handling toward SQL-backed metadata with SQLite/libSQL first, then PostgreSQL and MySQL support, plus shared migrations and schema cleanup. Registry state expanded to cover owners, teams, grants, auth, staged publishes, release records, transparency logs, audit data, and routing metadata. The server also gained tighter validation, better error normalization, safer cache/replay behavior, more explicit startup checks, and concurrency limits for resolve/verify flows.

### **Rust, Python, and global tooling support expanded**
pnpm broadened its ecosystem support with global crate installs and `pnx crate:<name>` execution, plus Rust toolchain handling that works with pnpm-managed shims and updates `rust-toolchain.toml` on `update --latest`. Python support also matured: direct URL requirements, markers, wheel metadata, core-metadata sidecars, and workspace update flows were improved. Other notable user-facing additions included `pnpm fund`, `pnpm why --ranges`, `pnpm catalog migrate`, `pnpm runtime unset`, and `pnpm pack` accepting package specs.

### **Security and trust hardening**
The month included a concrete security patch for picomatch ReDoS, stricter registry URL and auth handling, safer dependency source coverage in audit, and multiple pnpr authorization fixes. pnpm also tightened trust-policy and release-age handling, improved provenance and registry verification, and removed an AI-based issue triage workflow that had an unnecessary credentials exposure surface.

### **Other misc changes**
- CLI/output polish: shorter install summaries, better JSON/parseable output, improved shell completion, and clearer diagnostics.
- Config/setup fixes: nested YAML config writes, `pnpm setup` PowerShell support, global-package config separation, and safer env handling.
- CI/release work: NetBSD binaries, RPM packaging, embedded-size reports, and assorted workflow/toolchain bumps.
- Smaller fixes across audit, package editing, patching, shims, store add/prune, and docs.
