---
date: 2026-12-27
repo: nodejs/node
size: L
title: "Node lands test-runner config events, API graduates"
excerpt: "A new test-runner config event and several APIs graduate from experimental to stable, plus a TextEncoder speedup."
commits: 6
authors: [jasnell, mertcanaltin, atlowChemi]
commit_authors: {"9348580": jasnell, "baecf01": jasnell, "fede266": jasnell, "c0f5055": mertcanaltin, "2ab7b30": atlowChemi}
---

**Add an experimental `test:config` event for test runs** (2ab7b30)
The test runner now emits a new first-event snapshot of the resolved run configuration, covering filters, sharding, concurrency, coverage, repeat counts, timeout, randomization, and run mode. This gives reporters a reliable source of truth instead of guessing from `process.execArgv` or `run()` options.

**Graduate `navigator`/`URLPattern` and the `--no-global-navigator` CLI switch** (9348580)
Node removes the experimental/stability warnings for the global `navigator` API and `URLPattern`, and introduces the non-experimental `--no-global-navigator` flag as the documented alias. The config schema and manpage are updated too, so these APIs are now presented as stable, user-facing surface area.

**Optimize `TextEncoder.encode()` for short strings** (c0f5055)
`TextEncoder.prototype.encode()` now uses an on-heap `Uint8Array` scratch path for inputs up to 64 bytes, reducing allocation overhead for small encodes while preserving the old fast path for very small strings. The binding changes support writing into caller-provided scratch space, and the benchmark/test updates suggest this was a deliberate performance tuning pass.

### Other misc changes
- Documentation metadata fixups for the stable API announcements (baecf01)
- Remove an incorrect stability label from `process.features.typescript` docs (fede266)
