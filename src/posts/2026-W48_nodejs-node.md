---
date: 2026-11-29
repo: nodejs/node
period: weekly
slug: 2026-W48
period_label: "Nov 23–29, 2026"
size: L
title: "Node tightens security, adds new APIs, and speeds hot paths"
excerpt: "A busy week of security hardening, new CLI/JS APIs, and meaningful stream, HTTP, crypto, and performance fixes."
commits: 161
---

### Major security and correctness hardening
**Permission and file-system safeguards tightened** — SQLite now fully participates in the permission model, including VFS path checks for journals/WAL/temp/attach/backup files; recursive mkdir preserves `EROFS`; oversized `mode` inputs now throw instead of aborting; and invalid package `main` entries no longer fall back to `index.js`.

**Crypto and TLS behavior hardened** — TLS renegotiation is disabled by default, ECDH `setPublicKey()` was removed, X.509 generation now rejects empty key-identifier inputs and uses safer PSS defaults, and TextDecoder fatal errors now reset decoder state correctly.

**Crash and hang fixes in core runtimes** — QUIC stream/session teardown, detached `MessagePort`s, socket reset close paths, SQLite re-entrant reset, and `stream.compose()` tail errors were all fixed to avoid crashes, leaked handles, or stalled processes.

### New and expanded APIs
**HTTP gets late header control and better abort semantics** — A new synchronous `sendingHeaders` hook lets middleware adjust response headers right before serialization, and `Http2ServerRequest` now exposes `request.signal` to match HTTP/1 cancellation behavior.

**`node:sqlite`, `fs`, and `url` grow useful surface area** — SQLite adds `statement.columnCount`; `fs.Stats` gets `Stats.isStats()`; and an experimental `URLPatternList` lands as a new ordered matcher over `URLPattern` objects.

**VM, profiling, and diagnostics improve** — `SourceTextModule.createCachedData()` can now be called in any module state, heap profiles can expose samples and retune sampling intervals, `--process-timeout-worker-stacks` extends timeout diagnostics, and `--hide-internal-stack-frames` trims stack noise.

### Performance and streaming improvements
**Streams and web streams get faster** — ArrayBuffer consumers skip the Blob detour, flowing readers handle reentrant buffering correctly, web stream construction is lighter, and compression streams avoid extra threadpool round-trips.

**Async and native hot paths are slimmer** — `AsyncLocalStorage.run()` and callback scope handling avoid extra frame work when possible, `MakeCallback()` can take a cached `Environment`, and Windows startup improves via DLL delay-loading.

### Other misc changes
- Added CycloneDX SBOM generation for bundled dependencies.
- Improved HTTP/2 compat and client backpressure behavior.
- Fixed source-map, stack-trace, and `node_report` output details.
- Cleaned up docs, tests, benchmarks, CI/tooling, and several small internal refactors.
- Removed experimental ShadowRealm support.
