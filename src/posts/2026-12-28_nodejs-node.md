---
date: 2026-12-28
repo: nodejs/node
size: L
title: "Node lands JSON5, TOML, and Web Locks fixes"
excerpt: "Major new experimental format modules and several Web Locks, zlib, and async context improvements headline the day."
commits: 26
authors: [jasnell, aduh95, ronag, berniemackie97, LiviaMedeiros, nodejs-github-bot, ychuhai, alejandrodev-vn, rozzilla]
commit_authors: {"88727bc": jasnell, "059cefd": ronag, "721a360": berniemackie97, "bda10a0": LiviaMedeiros, "217c65c": jasnell, "f854591": jasnell, "8b0c82a": jasnell, "39ed5eb": jasnell, "890447e": jasnell, "f2a9ef4": jasnell, "77a499c": jasnell, "289dcf1": jasnell, "7054b68": jasnell, "25b4086": jasnell, "3ba9115": ronag, "6af5a09": aduh95, "964367d": ychuhai}
---

### **Experimental `node:formats/json5` lands** (88727bc)
Node now ships an experimental JSON5 formatter/parser behind `--experimental-json5`. The new builtin adds docs, benchmarks, tests, config wiring, and vendorized JSON5 test vectors, making it possible to parse and stringify JSON5-style config data in core.

### **Experimental `node:formats/toml` lands** (6af5a09)
Core gains an experimental TOML parser/serializer behind `--experimental-toml`, backed by the vendored Pomodoro dependency. This adds a new builtin module, CLI/config docs, error reporting, and fixtures so Node can read trusted TOML configuration without external packages.

### **Web Locks get a major spec and semantics overhaul** (25b4086, 890447e, 39ed5eb, 217c65c, f854591, 8b0c82a, f2a9ef4, 77a499c, 289dcf1, 7054b68)
Web Locks were reworked for correctness, observability, and performance: queueing is now per-name, `query()` reports locks across all threads, callbacks are always async and hold the lock until thenables settle, and diagnostics channels now provide richer request lifecycle data. The implementation also hardened naming, cancellation, and error handling, which matters for fairness, tracing, and avoiding pathological lock behavior.

### **`zlib` sync calls skip the stream path for `maxOutputLength`** (3ba9115)
Synchronous compression/decompression now avoids constructing a Transform stream when the only relevant options are `maxOutputLength` and, for zstd, `params`. That trims overhead for small one-shot calls and restores much of the old fast path while still enforcing output limits.

### **`AsyncLocalStorage.snapshot()` avoids extra async resources when possible** (059cefd)
Snapshot capture now uses a direct context-frame exchange when no async hooks are enabled, instead of always creating an `AsyncResource`. That preserves caller async IDs in the hook-free case and reduces overhead for snapshot-heavy code.

### **`Buffer` inheritance now returns the right value for ES2023 methods** (bda10a0)
Inherited ES2023 `Buffer` methods now return the expected value instead of misbehaving on generic receivers. This fixes a user-visible API edge case and comes with targeted regression coverage.

### **Config-file node options are now safely quoted and escaped** (721a360)
Options coming from `--config-file` now survive round-tripping through Node option parsing even when they contain spaces, quotes, or backslashes. That prevents arguments from being split or re-tokenized incorrectly when config files feed CLI flags.

### **`assert.deepEqual()` fixes loose array/null mismatches** (964367d)
Loose deep equality no longer incorrectly treats arrays with `null` slots as matching in asymmetric cases. This closes a correctness hole that let comparisons like `[42]` vs `[null]` pass unexpectedly.

### Other misc changes
- Dependency bumps and toolchain updates, including `minimatch` and nixpkgs
- Perfetto updater hardening and copyedits
- Minor test/doc cleanup and benchmark additions
