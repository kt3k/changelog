---
date: 2026-12-13
repo: nodejs/node
period: weekly
slug: 2026-W50
period_label: "Dec 7–13, 2026"
size: L
title: "Node hardens security, adds experimental YAML/JSONC/logger"
excerpt: "A security-heavy week with new experimental built-ins, plus tighter HTTP/TLS/crypto behavior, permission fixes, and internals/perf work."
commits: 139
---

### Major new built-ins and developer tooling
**Experimental `node:yaml`, `node:formats/jsonc`, and `node:logger`** — Node added three experimental built-ins this week. `node:yaml` ships a YAML 1.2 parser behind `--experimental-yaml`, `node:formats/jsonc` parses JSONC with comment/trailing-comma stripping behind `--experimental-jsonc`, and `node:logger` lands as a new experimental logging builtin with vendored dependencies and docs/tests.

**Test runner gets clearer and richer output** — The runner now tags summary diagnostics explicitly, avoiding collisions with user diagnostics, and also gained a new hierarchical `tree` reporter for large suites.

### Security, permissions, and CLI behavior tightened
**Permission model and audit mode were refined** — Audit mode now reports but doesn’t block several DNS lookups, `fs.symlink()` permissions were clarified, inherited workers no longer regain dropped permissions, and heap-profile near-limit callbacks recheck write access right before writing.

**CLI parsing and env handling were corrected** — `--env-file` is now only recognized before the script boundary, closing an argument-scanning gap and aligning docs/manpage behavior.

### HTTP, TLS, and QUIC behavior hardened
**HTTP/HTTPS/HTTP/2 teardown semantics improved** — `server.close()` now waits for active work to finish and then closes busy connections, socket-destroy paths stop dispatching late requests, and HTTP/2 trailers are preserved on empty streams.

**TLS observability and session handling expanded** — Node added diagnostics channels for handshakes and secure-context creation, exposed negotiated TLS groups, and hardened session resumption and trust-store handling with SNI-bound cached sessions and stricter certificate/CRL behavior.

**QUIC and DNS correctness fixes** — QUIC stream scheduling and client stream limits were corrected, and DNS timeout scheduling now uses the real deadline instead of oversleeping.

### Performance and internals
**JSONC, FFI, and crypto got notable speedups** — JSONC stripping received SIMD optimizations and benchmarking, Fast API FFI wrappers were streamlined, and OpenSSL ECC acceleration is now enabled on supported 64-bit builds.

**AbortSignal and Web Locks internals were hardened** — Abort handling moved toward private/internal algorithms for better compatibility and fewer leaks, while Web Locks request lifecycle and worker-exit handling were fixed to avoid stuck requests.

### Other misc changes
**Additional fixes and doc polish** — This week also included `fs.watch` canonical-path permission checks, REPL/inspector hardening, zlib detached-buffer safety fixes, sqlite WAL open support, crypto diagnostics channels and native hardening, HTTP proxy credential redaction improvements, `events.getMaxListeners()` correctness for NodeEventTarget, and assorted docs/test/build updates.
