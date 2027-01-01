---
date: 2026-12-31
repo: nodejs/node
period: monthly
slug: 2026-12
period_label: "December 2026"
size: L
title: "Node.js ships new builtin formats, hardening, and protocol fixes"
excerpt: "December brought new experimental built-ins, DTLS/QUIC/TLS work, stronger permissions and security hardening, plus test runner and stream upgrades."
commits: 585
---

### Major new built-ins and user-facing APIs
**Experimental formats and tooling** — Node added several new experimental built-ins: `node:yaml`, `node:formats/jsonc`, `node:formats/json5`, `node:formats/toml`, and the File API globals (`FileReader`, `FileReaderSync`, `ProgressEvent`). It also introduced experimental `node:logger`, plus `module.clearCache()` for CJS/ESM cache eviction.

**New crypto/TLS/DTLS controls** — TLS gained `tls.getGroups()`, `tlsSocket.getNegotiatedGroup()`, and `--tls-groups`, while DTLS picked up `session.updateKey()` and AEAD/key-update limits. Node also added `buffer.rapidHash()`, `buffer.sipHash13()`, `buffer.sipHash24()`, and `zlib.crc64nvme()`.

**Test runner expands** — The runner gained `repeat`, a `tree` reporter, and a new `test:config` event, making large or flaky suites easier to observe and debug.

### Security, correctness, and hardening
**Broad TLS/HTTP/crypto hardening** — December included a major OpenSSL 4.1.1 update with multiple security fixes, along with hardened TLS session resumption, SNI matching, proxy redaction, header validation, and HTTP/2 teardown behavior. Crypto and native bindings also got substantial safety work around allocation, digest handling, callbacks, and teardown ordering.

**Permission model tightened and clarified** — Permission-audit behavior was refined across DNS, SQLite extensions, symlinks, recursive fs ops, workers, and heap profiling. Windows UNC handling and sandbox/symlink containment were also fixed.

**Safer buffers and async I/O** — Buffer writes now reject immutable backing stores, pending writes retain backing memory correctly, zlib/brotli/zstd async paths guard against detached or resized buffers, and UDP/fs/file-handle paths now keep storage alive until completion.

### Protocol and runtime behavior changes
**QUIC got a major overhaul** — QUIC saw one of the month’s biggest shifts: an explicit connection/session split, stricter `alpn` requirements, safer defaults for validation and rate limiting, better anti-spoofing, and multiple re-entrancy and flow-control fixes. Datagram, stream draining, and session lifecycle handling were also revised.

**HTTP/2 and HTTP shutdown semantics improved** — Several fixes made HTTP/2 more consistent with HTTP/1 shutdown and timeout behavior, including stream destruction on timeout, better trailer delivery, correct `writableFinished` handling, and stopping dispatch after sockets are destroyed or ended. `server.close()` also gained timeout support and changed to wait more predictably for active connections.

**Streams, iterables, and Web Locks matured** — `stream/iter` received a large spec-alignment pass, including better cancellation and drain behavior, while Web Locks were substantially reworked for queueing, diagnostics, async callback semantics, and worker coordination.

### Performance and diagnostics
**Parsing and hot-path speedups** — December brought llhttp SSE4.2 dispatch, faster URL parsing, faster `TextEncoder`/`TextDecoder`, improved `Buffer`/FFI paths, reduced HTTP parser memory use, and optimized JSONC stripping with SIMD. `perfetto` was also promoted to default and updated to a newer vendored version.

**More observability** — New diagnostics channels now cover TLS handshakes, secure contexts, crypto asymmetric operations, and HTTP body traffic, while inspector support improved for binary request bodies and richer tracing data.

### Other misc changes
**CLI and config polish** — `node --run` now forwards signals and preserves exit status, env-file parsing was tightened around script boundaries, `--config-file` quoting/escaping improved, and `process.entrypoint` was exposed.

**Docs, tests, and maintenance** — Numerous docs were refreshed for permissions, HTTP/2, TLS, crypto, and deprecations; vendor bumps touched V8, OpenSSL, nghttp2, simdjson, zlib, sqlite, and more; and a long tail of test fixes, workflow cleanups, and compatibility tweaks landed throughout the month.
