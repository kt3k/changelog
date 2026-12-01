---
date: 2026-11-30
repo: oven-sh/bun
period: monthly
slug: 2026-11
period_label: "November 2026"
size: L
title: "Bun’s November: AOT arrives, Rust takes over hot paths"
excerpt: "Major AOT compiler rollout, broad runtime safety refactors, and big networking/compression rewrites landed alongside many compatibility fixes."
commits: 295
---

### **AOT compiler matured from rewrite to usable experimental flow**
November was dominated by the ahead-of-time compiler rewrite landing in stages: new lowering and reachability analysis, expanded support for `bun build --compile --aot` and `bun test --aot`, better diagnostics, and docs/bench updates. The month also brought several correctness fixes for module resolution, builtins, mocks, and incompatible flag combinations, so the experimental path is much more usable and harder to misconfigure.

### **Rust replaced more of Bun’s performance-critical native stack**
A lot of core infrastructure moved away from C/C++ and toward in-tree Rust implementations or Rust-backed bindings. The biggest swaps included HTTP/1 and HTTP/2 parsers, WebSocket server/request parsing, `URLPattern`, ICU pieces, zlib/brotli/zstd compression, WebP, and large parts of the Redis/Postgres/MySQL/HTTP/IO state machines. These changes mostly read as internal refactors, but together they reduce external dependencies and should make Bun easier to maintain, audit, and extend.

### **Safety and ownership were overhauled across the runtime**
A month-long unsafe cleanup touched almost every subsystem: event loop, timers, sockets, FFI, JS bindings, Blob/fetch/Response, DNS, crypto, install, bundler, and shell. The recurring theme was replacing raw pointers and ad hoc lifetime juggling with explicit ownership, typed wrappers, `RefPtr`/`Arc`, scope guards, and owned descriptors. That is a major maintenance win and also closed several real UAF/reentrancy hazards.

### **Compatibility and correctness improved across Node-like APIs**
Bun tightened Node compatibility in `node:crypto`, WebCrypto, `net`, `http`, `quic`, `fetch`, `diff`, `deepEquals`, and `URLPattern`. Notable fixes included better stack traces on arm64 PAC, safer timer semantics, Brotli behavior matching expectations, Redis database reconnect behavior, more accurate tar/npm handling, and numerous CSS bundling fixes around layer ordering and imports.

### **Build, CI, and release infrastructure became more secure**
The release pipeline and image builders moved to OIDC/federated identities, GitHub App tokens, and integrity checks for downloaded artifacts. November also added stronger branch/history validation for releases, stricter tarball credential handling, pinned vendored test commits, and safer Windows/Linux image workflows. These changes reduce secret exposure and make release automation less fragile.

### **Performance and memory improvements landed on hot paths**
Several changes were clearly aimed at hot paths: faster diffing and patch application, less-copying file and stream IO, improved text decoding and UTF-8/Latin-1 handling, smaller fetch body slabs, more efficient Redis/Postgres queues, and reduced compression overhead. None of these alone redefine the runtime, but they add up to noticeably better behavior in common workloads.

### Other misc changes
- Prisma guides were updated for Prisma ORM 8 and newer project setup flows.
- Windows shell/IPC and path handling received a number of targeted fixes.
- Build trimming, test harnesses, and vendored suite workflows were cleaned up.
- Misc docs, baseline, lint, and dependency bumps accompanied the larger refactors.
