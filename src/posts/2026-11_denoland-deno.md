---
date: 2026-11-30
repo: denoland/deno
period: monthly
slug: 2026-11
period_label: "November 2026"
size: M
title: "Deno rolls back TS migration pieces and tightens runtime edges"
excerpt: "November focused on undoing TypeScript migration leftovers, restoring flags/checker behavior, and shipping a handful of runtime, install, and CI fixes."
commits: 15
---

### TypeScript migration rollback continued
**Removed leftover TS migration plumbing** — Deno deleted the unstable `deno sync-types` subcommand and the native `tsc` module, along with their installer, parser, tsconfig, and `DENO_TSC_BIN` wiring. This further simplified the toolchain after the in-process checker change made those paths redundant.

**Restored the forked TypeScript checker** — A later revert brought back Deno’s forked checker and rolled back stock-TypeScript behavior changes, including the `export =` declaration adjustment and web-platform global relocation. The month’s TS work was mostly about undoing the earlier migration experiment and stabilizing behavior.

**Re-enabled hidden `--unstable-tsgo` support** — Deno once again recognizes the `--unstable-tsgo` flag across CLI parsing, standalone binary generation, and feature metadata, restoring the unstable TS Go integration path.

### Runtime correctness and API fixes
**Hardened N-API typedarray validation** — `napi_create_typedarray` now uses checked arithmetic when validating size calculations, closing an overflow gap and adding regression coverage for both invalid lengths and overflow cases.

**Fixed `Deno.inspect` on bare web prototypes** — Inspection now avoids illegal-invocation errors for `AbortSignal`, `AbortController`, `Blob`, and `File` prototypes by distinguishing real instances from uninitialized prototype objects.

**Improved coverage path matching** — Coverage filters now match both raw and percent-decoded script URLs, fixing include/exclude behavior for paths with spaces or non-ASCII characters.

### Install, networking, and async I/O updates
**Fixed skipped-script guidance for global installs** — Global `deno install` flows now carry the right context so lifecycle-script warnings point users to the correct recovery path instead of misleading advice.

**Updated Tokio and socket handling** — Deno moved to tokio 1.54, switched several `AsyncFd` paths to `register`, and cleaned up `uv_tcp_reset` to use a zero-linger helper. These changes keep pipe/stream/tty readiness handling aligned with newer APIs.

### Other misc changes
**CI and workflow tweaks** — macOS cache keys were bumped, lint now runs on arm64 with the needed linker setup, and a few test expectations/fixtures were refreshed.

**Logging and dependency refreshes** — The CLI logger now suppresses noisy `notify` INFO output, and several dependencies were bumped with small compatibility cleanups.
