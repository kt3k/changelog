---
date: 2026-12-27
repo: oven-sh/bun
period: weekly
slug: 2026-W52
period_label: "Dec 21–27, 2026"
size: L
title: "Bun leans into Rust, with big speedups across core APIs"
excerpt: "WebCrypto, StringDecoder, and Bun.diff moved to faster Rust paths, alongside major wins in type-checking, crypto, allocators, and build tooling."
commits: 27
---

### Major performance wins across core tooling and APIs
**`bun check` gets much faster and lighter** — Type-checking saw a reported 1.43× geometric-mean speedup with about 10% lower peak memory, while keeping output unchanged.

**Core runtime hot paths sped up** — `Bun.CryptoHasher`, forgiving base64, URL setters, stream readers, and `Bun.diff.chars()`/`words()` all got targeted optimizations, with the biggest wins landing on large inputs and common hashing paths.

**macOS and Windows workloads get faster** — Bun sped up Windows standalone executable generation, improved macOS socket reset timing for aborted fetches, and made macOS malloc faster for large reallocations and Worker-heavy workloads.

### Rust migrations and safer internals
**WebCrypto moved to Rust** — `crypto.subtle` and `CryptoKey` were rewritten in a new `bun_webcrypto` Rust crate, improving memory safety, tightening key lifetime rules, and removing a chunk of WebKit C++ plumbing.

**`StringDecoder` moved to safe Rust** — The decoder is now implemented in Rust, preserving behavior while improving chunked-input performance and reducing native surface area.

**Pointer and GC lifetime bugs were fixed** — `bun:ffi` now roots `ptr()` buffers safely, and `AbortSignal.any()` was fixed to stay alive through GC when it still needs to observe aborts.

### Build, bundler, and runtime correctness fixes
**`bun build` and module handling were hardened** — Bun fixed crashes and mis-rewrites around mixed ES/CJS exports, `--aot` bundle behavior, and misspelled `node:`/`bun:` builtin imports so runtime errors now surface as intended.

**VM, router, and fetch edge cases were corrected** — `node:vm` import() and stack trace regressions were fixed, the FileSystemRouter reload path got safer and less redundant, and macOS fetch aborts now reset sockets sooner.

**Init/create are safer on failure** — Scaffolding commands now avoid wiping user files when extraction or resource loading fails.

### Test, CI, and harness improvements
**CI and test runs got faster and more reliable** — More work now runs in parallel in CI, dev-server cases are batched more efficiently, and the TypeScript conformance baseline can reuse parsed libraries to cut repeated setup.

**Internal diagnostics and runtime helpers improved** — Bun added better cron clock control for tests, fixed Mordant warning/leak diagnostics, and trimmed several harness and dependency rough edges.

### Other misc changes
- WebKit and dependency refreshes, plus related build/config updates.
- Expanded benchmarks, fuzzing helpers, and test coverage across crypto, streams, SQL, allocator, and bundler paths.
- Minor docs, lint, and internal refactors.
