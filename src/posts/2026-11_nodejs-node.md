---
date: 2026-11-30
repo: nodejs/node
period: monthly
slug: 2026-11
period_label: "November 2026"
size: L
title: "Node.js November: security hardening, streams, and ESM shakeups"
excerpt: "Major LTS security fixes, async loader removal, faster streams, and broad correctness/perf work across HTTP/2, TLS, crypto, fs, sqlite, and QUIC."
commits: 581
---

### **Security and protocol hardening dominated the month**
Node shipped multiple LTS security releases and a steady stream of fixes for HTTP/2, TLS, HTTP, and QUIC. The biggest user-facing wins were hardening against parser re-entrancy, poisoned socket reuse, lifetime bugs, and memory-safety issues, plus fixes for detached buffers, stale OpenSSL errors, session-memory accounting, and QUIC session teardown.

### **ESM/custom loader story changed materially**
Async module customization hooks were removed entirely, including `module.register()` and the `--loader`/`--experimental-loader` flags. Module customization now goes through synchronous `module.registerHooks()`, making this the month’s most important breaking change for ESM tooling and custom loaders.

### **Crypto and X.509 capabilities expanded while tightening behavior**
Node added first-class X.509 certificate generation APIs, richer X.509 inspection/serialization support, and several validation hardenings around certificate fields, TLS hostname checks, session reuse, and renegotiation defaults. At the same time, direct `crypto.Hash`/`Hmac` construction was forbidden, stale OpenSSL error handling was cleaned up, and several backend-specific paths were clarified or hardened.

### **Streams, Web Streams, and async context saw major correctness and perf work**
A large set of changes improved stream throughput, reduced copying, and fixed subtle edge cases in flowing mode, `pipeTo()`, stream consumers, adapters, and Web Streams brand checks. Node also preserved async context more reliably across stream bridges and rewrote parts of `stream/iter` to cut promise churn and queue overhead.

### **Filesystem, module loading, and process/runtime behavior were tightened**
FS work fixed VFS loading on Linux, realpath/symlink handling, abortability on FIFOs and devices, `cpSync()` edge cases, `fs.writev()` retries, recursive mkdir/readFile behavior, and permission-model gaps. Module loading got performance wins and behavior corrections around package format detection, invalid `main` fallbacks, exports/imports deprecations, and source-map handling.

### **SQLite, HTTP, and diagnostics gained several notable features**
SQLite moved toward fuller permission-model enforcement, better error handling, and new API surface like `columnCount`, while HTTP/HTTP2 gained safer header handling, compatibility helpers, and diagnostics hooks. Observability also improved with new diagnostics channels, improved benchmark metadata, better process timeout reporting, and stack-trace/report formatting controls.

### Other misc changes
- V8 was updated multiple times across the month, including a jump to 15.8 with corresponding ABI/toolchain work.
- SEA/VFS support improved, including build-time code cache generation and source-map loading.
- Bench tooling gained GC controls, environment snapshots, and dead-code-elimination protection.
- Various docs, tests, workflows, dependency bumps, and deflake fixes landed across the tree.
