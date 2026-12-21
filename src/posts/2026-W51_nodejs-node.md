---
date: 2026-12-20
repo: nodejs/node
period: weekly
slug: 2026-W51
period_label: "Dec 14–20, 2026"
size: L
title: "Node tightens protocols, speeds core paths, and hardens internals"
excerpt: "QUIC, DTLS, streams, HTTP, and worker/test internals saw major correctness and performance work, plus new platform and fs capabilities."
commits: 185
---

### Protocols and network APIs get sharper semantics
**QUIC and DTLS were tightened for explicit behavior and safer failure modes** — QUIC now splits connection/session startup, requires `alpn`, fixes 0-RTT pacing and SNI/ALPN handling, and surfaces allocation failures more cleanly. DTLS gained version-aware OpenSSL checks, clearer handshake/rejection behavior, and fixes for settling callbacks promptly. HTTP/2 also picked up IPv6 authority correctness and compat-state fixes.

### Streams and web-compatible iteration move closer to spec
**Iterable streams received a large semantics overhaul** — `stream/iter` picked up ordering, cancellation, abort, and error-propagation fixes, plus new APIs like `broadcastFrom()` and `channel.abort()`. Byte-stream normalization now copies shared/resizable buffers safely, and QUIC drain behavior was aligned with the iterable-stream protocol.

### Core performance improves in hot paths
**Several frequently used paths were optimized** — HTTP client request setup is faster with `AbortSignal`, async binding avoids unnecessary hidden-class churn, worker `postMessage()` fast-paths common argument counts, and ZIP-backed VFS directory lookups cache prefixes instead of rescanning archives. Zlib sync convenience calls also reuse native handles, reducing repeated setup overhead.

### Security and permission checks were tightened
**Permission-model and FFI edge cases were hardened** — recursive file operations now validate every path component under the permission model, FFI teardown rejects active callbacks instead of freeing in-flight state, and a few object-construction paths were changed to avoid re-entrant setters or prototype-sensitive mutations.

### Platform, fs, and runtime capabilities expanded
**New platform support and APIs landed across the runtime** — z/OS support and signal/inspector handling arrived, `process.entrypoint` is now exposed, immutable `ArrayBuffer` serialization preserves immutability, and fs timestamp handling gained `UTIME_NOW`/`UTIME_OMIT` plus better negative-time behavior.

### Other misc changes
- Perfetto integration became default and was refreshed to 59.2.
- SBOM generation was cleaned up for required components and compiler-wrapper detection.
- Test runner fixes covered after-hook failures, mock timers, subtest dequeuing, and stale close-timeout races.
- Misc docs, release metadata, dependency bumps, and smaller fixes across crypto, DNS, HTTP, URL, module, and build tooling.
