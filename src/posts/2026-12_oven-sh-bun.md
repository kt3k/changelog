---
date: 2026-12-31
repo: oven-sh/bun
period: monthly
slug: 2026-12
period_label: "December 2026"
size: L
title: "Bun 1.5 hardens core systems and speeds up key paths"
excerpt: "December brought major safety refactors, a build pipeline rewrite, AOT/runtime fixes, plus faster check, diff, and allocator paths."
commits: 514
---

### Major runtime, build, and safety overhauls
**Build pipeline rewrite and AOT workflow changes** — Bun dropped Ninja from the build flow, moved library builds to `bun build`, removed obsolete `--aot=off`, and made `bun build`/`bun serve` default to production unless explicitly opted into development. The compiler and AOT toolchain also gained new flags, stricter validation, better startup behavior, and more deterministic output handling.

**Large safety refactors across Rust/C++ boundaries** — A major theme this month was replacing raw pointers, erased lifetimes, and ad-hoc mutable state with borrows, owned values, typed callbacks, and slices. This touched Web platform internals, request handling, QUIC, structured clone, blobs/FFI, installer state, and compiler plumbing, significantly reducing `unsafe` surface area.

**WebKit and AOT stability work** — Bun repeatedly updated its embedded WebKit/JSC snapshot to pick up AOT crash fixes, startup improvements, and runtime behavior corrections. Several compiled-executable issues were fixed across Windows, Linux, and WSL, including unwind/exception reporting, module loading, entrypoint handling, and crash observability.

### Compatibility and security fixes
**Security-sensitive TLS changes** — Bun added PSK support across TLS/HTTPS/HTTP2, tightened session resumption so it can’t bypass PSK callbacks, and updated certificate selection/trust behavior. It also improved handling for ML-DSA certs and fixed several platform-specific socket/TLS edge cases.

**Archive, filesystem, and networking parity** — `Bun.Archive` gained zip support plus encrypted ZIP decoding, better extraction semantics, and more precise error handling. Networking work included Happy Eyeballs dialing, HTTP/3 and fetch fixes, Windows stdin/socket cleanup, Linux `fs.watch` inode correctness, and a CPU-spin fix for failing accept loops.

**Breaking behavior and correctness fixes** — `Bun.serve` now defaults to production, `bun pm diff` gained invisible-character detection, and `bun write`/CommonJS/import resolution saw several regression fixes. A notable security fix also landed for TLS resumptions bypassing PSK callbacks.

### Performance wins
**Faster type checking, diffing, and builds** — `bun check` got a substantial speedup with lower memory usage, `Bun.diff` became much faster on chars/words, sourcemap writing and `--no-bundle` builds sped up, and several hot paths in parsing, formatting, crypto, fetch, and allocator code were optimized.

**Allocator and memory improvements** — Bun replaced mimalloc with a Rust allocator and then iterated on it heavily, fixing deadlocks, remote frees, zeroing, and reclamation while also improving macOS large-buffer behavior. Related work reduced idle wakeups, released loop-buffer memory sooner, and trimmed memory usage in type checking and networking paths.

### Other misc changes
**Testing, linting, and tooling** — Mordant gained a prover and new lint coverage, `bun test` picked up isolation and semantics fixes, and `bun check`/`bun lint` were tightened to better match TypeScript and avoid false positives. Docs, completions, CI, release automation, and various test harnesses were updated throughout the month.

**Language/runtime feature additions** — Bun added keyed Promise combinators, `StringDecoder` moved to safe Rust, WebCrypto moved to Rust with improved JWK handling, WebAssembly source-phase imports were supported, and several Node-compatible APIs (`dns`, `ffi`, `vm`, `sql`, `quic`) got parity and stability fixes.
