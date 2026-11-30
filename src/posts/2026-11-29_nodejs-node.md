---
date: 2026-11-29
repo: nodejs/node
size: L
title: "Node gets URL, streams, and stack-trace wins"
excerpt: "Major API additions, a ShadowRealm removal, and several performance and correctness fixes across fs, vm, streams, async hooks, and URL handling."
commits: 30
authors: [dasunNimantha, anonrig, jasnell, LiviaMedeiros, inoway46, joyeecheung, prateeknitcse, magurotuna, gurgunday, legendecas, Udit-Agarwal20, Pranshu12354]
commit_authors: {"4657394": gurgunday, "a7e1f8e": LiviaMedeiros, "4b26c72": magurotuna, "63c39dc": anonrig, "722bff7": anonrig, "f089013": Pranshu12354, "02cca56": anonrig, "f6bb3e7": anonrig, "12f8e66": jasnell, "8ec2665": jasnell, "41c43a9": jasnell}
---

**Add `Stats.isStats()` for reliable `fs.Stats` checks** (a7e1f8e)
`fs.Stats` now has a static `isStats()` helper that recognizes both regular and bigint stats objects. That gives callers a supported way to detect stats instances without depending on `instanceof` behavior.

**Add experimental `URLPatternList`** (f6bb3e7)
Node now exports `url.URLPatternList`, an ordered matcher over `URLPattern` objects with early-development stability. This is a substantial new URL API surface, including docs, tests, benchmarks, and a C++ implementation.

**Remove experimental ShadowRealm support** (02cca56)
The `--experimental-shadow-realm` flag, host integration, and related tests/docs were removed entirely. This is a breaking cleanup of an experimental feature that Node no longer wants to carry.

**Speed up WHATWG web streams construction paths** (63c39dc)
Readable/Writable/TransformStream internals were reworked to defer some controller setup and skip unnecessary validation on empty constructions. The change targets hot paths and should reduce overhead for stream-heavy code.

**Avoid extra frame copies in `AsyncLocalStorage.run()`** (4657394)
Async context frames are now copied with `forEach()` instead of going through the iterator protocol, and `run()` restores state more cheaply when nothing changed. This should improve AsyncLocalStorage performance and reduce allocation churn.

**Allow `createCachedData()` in any module state** (4b26c72)
`SourceTextModule.createCachedData()` is no longer restricted to pre-evaluation states, and the old `ERR_VM_MODULE_CANNOT_CREATE_CACHED_DATA` path was removed. The docs now reflect that cached data can be created after evaluation, which can capture more lazily compiled functions.

**Cut threadpool round trips in CompressionStream/DecompressionStream** (722bff7)
Compression web streams were rewritten to drive zlib/brotli handles synchronously through TransformStream instead of bouncing every chunk through the threadpool. That directly reduces latency and overhead for small-chunk streaming workloads.

**Fix `require()` re-imports of re-exported CJS deps after cache deletion** (f089013)
Node’s CommonJS loader now mirrors the normal cache-path checks in its fast path, preventing ESM-preparsed re-exported dependencies from being mistaken for circular requires. This fixes empty-exports behavior after cache deletion and re-import.

**Add hidden internal stack frames CLI flag** (8ec2665)
A new `--hide-internal-stack-frames` flag collapses consecutive `node:internal` and wrapper-script frames in printed stack traces and diagnostic reports. This makes default error output much shorter without changing the underlying frames seen by custom stack formatting APIs.

**Fix `node_report` to include the last stack frame** (12f8e66)
The report formatter now preserves the final JavaScript stack frame instead of dropping it when no trailing newline is present. That makes diagnostic reports more complete and more useful for debugging.

**Fix detached `MessagePort` crash** (41c43a9)
A crash in detached message-port handling was patched in `src/node_messaging.cc`. This is a user-visible correctness fix for worker/message-channel edge cases.

### Other misc changes
- Documentation updates for external dependencies, test tags, `tls.rootCertificates`, and `util.isDeepStrictEqual`.
- URL/zlib fast-path fixes to avoid string flattening and GC-triggered aborts, plus related tests.
- Test-only updates and deflake work across HTTP2 compat, worker timeout stacks, fast API counts, and VFS/fast UTF-8 stream suites.
- Several dependency bumps in GitHub Actions workflows.
