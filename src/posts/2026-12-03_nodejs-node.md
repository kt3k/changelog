---
date: 2026-12-03
repo: nodejs/node
size: L
title: "OpenSSL CVE fix and key Node API changes"
excerpt: "Node updates OpenSSL to 4.1.1 with security fixes, adds a timeout to server.close(), and makes QUIC datagrams synchronous."
commits: 17
authors: [rozzilla, nodejs-github-bot, ShogunPanda, gurgunday, araujogui, martenrichter, MikeMcC399, richiemccoll]
commit_authors: {"04ac372": gurgunday, "e69bcd9": nodejs-github-bot, "42a47ba": araujogui, "95ae1c8": martenrichter, "9cf1a9c": ShogunPanda, "2e869ea": ShogunPanda}
---

**Update OpenSSL to 4.1.1 with multiple security fixes** (e69bcd9)
Node bundles OpenSSL 4.1.1, bringing in fixes for ECH server name verification bypass, a heap overflow in ASN.1 re-encoding, memory growth in ECH transcript handling, and several lower-severity TLS/QUIC issues. This is a meaningful security update for the runtime's crypto stack.

**`http.Server.close()` now supports a timeout for stuck connections** (42a47ba)
`server.close()` can now take an options object with `timeout`, after which any still-open connections are destroyed via `closeAllConnections()`. This gives applications a way to avoid hanging indefinitely on slow or stuck requests when shutting down HTTP/HTTPS servers.

**`quic.sendDatagram()` becomes synchronous** (95ae1c8)
QUIC datagram sending no longer accepts a Promise and now returns a `bigint` datagram ID directly. That removes the async await path and changes the public API, so callers that relied on promise-based datagram payloads need to update.

**SNI matching now ignores a trailing dot in hostnames** (2e869ea)
TLS context selection now treats `host.example` and `host.example.` as the same name when matching `server.addContext()` and client SNI. This fixes a real compatibility bug where otherwise equivalent hostnames could select the wrong certificate.

**Zlib init() now rejects reinitialization during active writes** (9cf1a9c)
Calling `init()` on a compression stream while a write is still in progress now throws instead of racing the thread pool and reusing live state. This closes a correctness and stability issue that could otherwise lead to corruption or crashes.

**EventTarget signals are now cleaned up when listeners are removed** (04ac372)
Listeners registered with `{ signal }` now detach their abort listeners when removed by other means, preventing abort-listener leaks on long-lived signals. This also avoids steadily slowing down repeated add/remove cycles.

### Other misc changes
- Path/inspect/FFI and internal array handling switched from mutable `.push()` to indexed writes in several places.
- OpenSSL arch config files were regenerated for the 4.1.1 upgrade.
- CodeQL workflow dependency bumps (3 commits).
- Minor docs updates, collaborator emeritus list change, and related test-only tweaks.
