---
date: 2026-12-20
repo: nodejs/node
size: L
title: "Node gets zlib, fs, and worker wins"
excerpt: "Performance, API, and correctness fixes land across zlib, fs timestamps, workers, crypto, HTTP/2, and QUIC."
commits: 14
authors: [magurotuna, jasnell, nodejs-github-bot, daniellockyer, inoway46, SoumaCloud, tniessen, rozzilla, soumyachk101, vishalranaut, hoodmane]
commit_authors: {"c0a259d": daniellockyer, "5b5139c": SoumaCloud, "0c3f9ea": tniessen, "9c353c8": rozzilla, "90f5e0a": soumyachk101, "902f4a6": jasnell, "7aa3a02": vishalranaut, "0ca7f16": hoodmane, "5e1f13f": magurotuna, "bb5c29c": magurotuna}
---

### **zlib: reuse native sync handles for faster convenience calls** (c0a259d)
`zlib.*Sync()` now caches and resets native handles instead of creating and closing one on every call, reducing repeated table allocation work in zlib and zstd paths. The change also avoids caching in snapshot builds and drops poisoned handles after errors, so correctness stays intact while common sync calls get faster.

### **fs: add `UTIME_NOW` and `UTIME_OMIT` timestamp constants** (0ca7f16)
`fs.utimes()`, `fs.futimes()`, `fs.lutimes()`, and their promise/sync variants can now accept `fs.constants.UTIME_NOW` and `fs.constants.UTIME_OMIT` for `atime`/`mtime`. This brings Node in line with `utimensat(2)` semantics, letting callers set “use current time” or “leave unchanged” explicitly.

### **crypto: fix unknown digest sizes and SHAKE finalization** (0c3f9ea)
Digest size handling now treats unknown or invalid sizes as “not available” instead of casting `-1` into a huge allocation request. That closes a crashy failure mode for XOFs like SHAKE on newer OpenSSL builds and makes signing/verifying fail cleanly when the output length is not known.

### **worker: speed up `postMessage()` and watch-env message routing** (5e1f13f, bb5c29c)
Worker message sending now fast-paths 0, 1, and 2 arguments directly, avoiding rest-parameter overhead and `ReflectApply` for the common cases. Message relay for watch mode also avoids unnecessary environment lookups on ordinary worker messages, which should reduce contention and improve throughput.

### **test runner: fix stale mock timers and make subtest dequeue O(1)** (5b5139c, 90f5e0a, 9c353c8)
Mock timer resets now clear stale state correctly, including restoring scheduler behavior after a reset. Separately, pending subtest dequeueing no longer shifts large arrays on every removal, which removes an O(n^2) hot path for large flat test suites.

### **HTTP/2 compat: correct `writableFinished` for HEAD responses** (7aa3a02)
`Http2ServerResponse.writableFinished` now reflects headers-sent state for HEAD responses, matching the fact that the writable side starts finished but shouldn’t count as done before headers are sent. The compat layer also documents `response.closed` and `response.destroyed`, and the related close/finish behavior is covered by new tests.

### **QUIC: stop hiding allocation failure in Store copies** (902f4a6)
QUIC’s `Store::CopyFrom()` helper was removed, and call sites now use `Store::From()` so allocation failure is surfaced instead of silently returning an empty store. That avoids later `CHECK()` aborts in TLS option handling and makes QUIC option parsing fail safely.

### **Other misc changes**
- Update bundled `gyp-next` to 0.23.0
- DNS trace test updated for Perfetto binary traces
- Remove an unused QUIC constructor
- Use a scoped read lock in `BuiltinLoader`
