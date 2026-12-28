---
date: 2026-12-27
repo: denoland/deno
period: weekly
slug: 2026-W52
period_label: "Dec 21–27, 2026"
size: L
title: "Deno tightens runtime safety and release tooling"
excerpt: "Security hardening across loaders, VM caches, timers, and parsers, plus CI/release workflow improvements and a Windows shim fix."
commits: 12
---

### Security and runtime hardening
**Loader and builtin access checks tightened** — Node resolve hooks can still return `node:` URLs, but Deno now verifies they map to real public builtins before treating them as internal modules.

**`node:vm` rejects user-provided bytecode caches** — `vm.Script` and `vm.compileFunction` now ignore caller-supplied `cachedData`, closing a risky trust boundary around V8 code caches.

**Timer, immediate, and HTTP handle ownership is safer** — Core timer state moved onto V8-owned backing stores with detach-key protection, and HTTP native response handles were reworked to be GC-owned and idempotent to reduce raw-pointer lifetime hazards.

**ArrayBuffer and parser teardown bugs fixed** — Resizable ArrayBuffer reads now revalidate the live `Uint8Array` window, and the llhttp parser teardown path now suppresses callbacks while freeing state to avoid request mix-ups or crashes.

### Cache, lockfile, and compatibility updates
**Cache keys stay stable across the `url` crate bump** — Deno now normalizes `^` and `` ` `` in URL paths back to the prior serialization when hashing cache and lockfile keys, preserving compatibility with existing entries while still supporting exact serialization where needed.

**Windows npm shim invocation fixed** — The generated `deno.cmd` wrapper now handles quoted PATH lookups correctly, which should keep `npx deno` and similar launches working on newer npm versions.

### Release and CI improvements
**Full CI can now be opt-in for other repos** — Workflows gained `DENO_FULL_CI` gating so non-main repositories can run the broader build matrix and even publish release artifacts, including signing and delta generation.

**Release verification got stricter** — CDN purge handling now re-fetches assets after eviction to confirm the edge is actually serving fresh content, and the cargo publish workflow is limited to the main `denoland/deno` repository.

### Other misc changes
- Release/version bumped to 2.9.10.
- Added and updated tests around module provenance, runtime safety, and cache behavior.
