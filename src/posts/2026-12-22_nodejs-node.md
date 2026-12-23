---
date: 2026-12-22
repo: nodejs/node
size: L
title: "Major module cache control lands"
excerpt: "Node adds experimental cache clearing for CJS/ESM, tightens QUIC and HTTP parsing, and fixes several crypto, zlib, and http2 edge cases."
commits: 27
authors: [jasnell, nodejs-github-bot, aduh95, anonrig, ljharb, Ethan-Arrowood, faizanu94, Trott, ptweezy, panva, MikeMcC399, lightning4747, inoway46, ThanhNguyxn07]
commit_authors: {"2618097": panva, "5357854": jasnell, "e4b459f": anonrig, "a61a308": faizanu94, "548ab16": jasnell, "86acfc8": nodejs-github-bot, "bfc2780": Trott, "3f50c0d": ptweezy, "12a4b7e": jasnell, "d355fca": jasnell, "ebe6578": jasnell, "65d4042": ThanhNguyxn07}
---

### **Experimental `module.clearCache()` adds cache eviction for CJS and ESM** (e4b459f)
Node now exposes `module.clearCache(specifier, options)` to invalidate CommonJS and ES module resolution/load caches, including support for parent-based resolution and import attributes. The implementation also handles tricky cache interactions like query/hash variants and documents the limits around static imports and V8-held references.

### **HTTP upgrade requests now keep parsing as HTTP when ignored** (a61a308)
If a server receives an Upgrade request but chooses not to upgrade it, Node now clears the parser’s upgrade state so pipelined HTTP/1.1 requests in the same chunk are not dropped. This fixes a subtle request-loss bug in both socket-backed and generic stream-backed servers.

### **WebCrypto `supports()` now rejects unknown algorithm parameters** (2618097)
Feature detection for WebCrypto algorithms now returns `false` when callers pass unrecognized own properties, including nested hash identifiers. That makes `supports()` align with future-proof feature detection instead of silently accepting ignored options.

### **QUIC gets re-entrancy hardening and a FileHandle read fix** (ebe6578, d355fca, 12a4b7e, 5357854, 548ab16)
Several QUIC fixes landed together: callbacks and deferred destruction paths were tightened to avoid use-after-free style re-entrancy bugs, packet lifecycle handling was adjusted so send completions release pool slots before notifying listeners, and stream/DataQueue handling was updated for asynchronous reads that can complete after the stream is gone. There are also targeted fixes for TLS session setup/server-name crashes, failed connect cleanup, and ORIGIN frame buffering limits in HTTP/3 clients.

### **HTTP/2 server push now cancels unhandled pushed streams** (65d4042)
Client sessions now attach a no-op error handler and actively cancel pushed streams when nobody is listening. That prevents a later reset from surfacing as an unhandled `'error'` and crashing the process.

### **Zlib compression safety and behavior improvements** (3f50c0d, 86acfc8, bfc2780)
Node re-enables the CRC32 SIMD optimization after addressing the heap corruption issue that originally forced it off, and also updates the bundled zlib to a newer upstream snapshot. A test-only cleanup removes an unused zlib stress case that was no longer useful.

### Other misc changes
- Marked `process.execve`, `util.getCallSites`, and `util.diff` as stable.
- Added two security triage team entries to `SECURITY.md`.
- Updated ESLint tooling dependencies and lockfile.
- Updated googletest and nixpkgs pins.
- Minor doc updates for punycode deprecation and WebCrypto behavior.
- Updated WPT fixtures for WebCrypto and URLPattern.
- Small stream, crypto, and QUIC internal refactors/tests.
