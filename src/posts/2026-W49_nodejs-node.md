---
date: 2026-12-06
repo: nodejs/node
period: weekly
slug: 2026-W49
period_label: "Nov 30 – Dec 6, 2026"
size: L
title: "Node lands security fixes, TLS APIs, and shutdown polish"
excerpt: "OpenSSL 4.1.1, new TLS group controls, safer buffers/streams, and better HTTP/QUIC shutdown behavior headline the week."
commits: 77
---

### Security and data-safety fixes
**OpenSSL 4.1.1 upgrade** brought multiple crypto/TLS/QUIC security fixes, including ECH verification and ASN.1 re-encoding issues.
**Buffer and stream write hardening** now rejects writes to immutable ArrayBuffers and keeps Buffer backing stores alive until async writes finish, reducing corruption and UAF-style risks.
**QUIC lifetime fixes** pinned session state during re-entrant callbacks and cleaned up stateless reset token ownership so tokens can’t outlive their session.

### TLS and crypto surface grows
**TLS group discovery and configuration** landed via `tls.getGroups()` plus a new `--tls-groups` option to set the default ECDH curve list at startup.
**SNI matching and shutdown behavior** improved with trailing-dot hostname matching, making certificate selection more forgiving and predictable.

### HTTP, HTTP/2, and server lifecycle improvements
**Server shutdown got a timeout option** so `http.Server.close()` can now force-close stuck connections instead of hanging indefinitely.
**HTTP/2 compat behavior was tightened** to destroy streams on explicit destroy/timeout paths, align with HTTP/1 semantics, and close cleanly through async disposal.
**HTTP client reuse got safer** with better proxy-env handling for custom agents and extra checks to avoid reusing keep-alive sockets that still have pending data.

### Runtime API and platform changes
**QUIC datagram sends are now synchronous**, returning a datagram ID directly instead of a Promise.
**`node --run` now forwards signals and preserves exit status**, making script orchestration and Ctrl+C handling much closer to `npm run`.
**`fs.Stats` is now end-of-life** as a constructor, and the legacy pipe-to-emitter fallback is now officially deprecated.

### Other misc changes
**Permission and fs cleanup** includes allowing SQLite extensions in audit mode and removing the recursive-readdir permission fallback.
**Parsing and diagnostics fixes** cover `parseEnv()` edge cases, `AbortSignal.any()` timeout races, Windows stack frame names, and inspector session-id parsing safety.
**Dependency and tooling refreshes** include llhttp 9.5.0 with SSE4.2 dispatch, undici updates, V8/simdjson/zlib bumps, lint/test cleanups, and assorted docs/workflow updates.
