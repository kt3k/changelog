---
date: 2026-12-09
repo: nodejs/node
size: L
title: "Security-heavy day across HTTP, TLS, and more"
excerpt: "Major security fixes landed in HTTP, TLS, HTTP/2, crypto, and permissions, plus a new experimental YAML module in core."
commits: 30
authors: [ShogunPanda, aduh95, RafaelGSS, panva, nodejs-github-bot, marco-ippolito, marcopiraccini, islandryu, GrinZero, christianaurichzm, IlyasShabi, pimterry, mcollina, Benphemeh, trivikr]
commit_authors: {"ba63411": marcopiraccini, "2ae5b43": islandryu, "f6a2e39": GrinZero, "11fdc83": christianaurichzm, "1beb398": IlyasShabi, "67fdae0": ShogunPanda, "81d97a7": ShogunPanda, "fa0722b": RafaelGSS, "237d64b": ShogunPanda, "474a78e": ShogunPanda, "86a414b": ShogunPanda, "51a40ab": mcollina}
---

### **Experimental `node:yaml` lands in core** (ba63411)
Node.js adds a new experimental `node:yaml` module with `--experimental-yaml`, shipping a built-from-scratch YAML 1.2 parser and a vendored copy of the yaml-test-suite. This is a substantial new core API that broadens what ships out of the box.

### **HTTP client now exposes body diagnostics channels** (f6a2e39)
The HTTP stack gained new diagnostics channels for request body chunks and completion, plus response body chunk events. Inspector support was extended to capture request/response bodies and initiator stacks more accurately, which should make network debugging and tooling much more capable.

### **HTTP/2 memory accounting gets stricter and more accurate** (86a414b)
HTTP/2 now counts inbound DATA against the session budget until JavaScript actually consumes it, not just while a stream is paused. That changes flow/backpressure behavior in a way that makes max-session-memory enforcement more realistic and prevents hidden buffering from slipping past limits.

### **HTTP, HTTPS, and HTTP/2 stop dispatching after socket destroy** (67fdae0)
Destroying a socket during secure connection handling now reliably stops already-parsed requests or streams from reaching user handlers, including pipelined and upgrade/CONNECT cases. This closes a class of surprising post-destroy dispatch bugs and tightens server teardown semantics.

### **TLS session handling gets a defense-in-depth overhaul** (51a40ab)
Externally cached TLS session data is now bound to the SNI, and older cached blobs become cache misses, forcing a full handshake. This is a notable behavioral change for session resumption and strengthens isolation between hostnames sharing a cache.

### **TLS trust-store and certificate edge cases are fixed** (237d64b)
`setKeyCert()` now correctly applies CA/CRL data even when a context has no certificate, and certificate-less SNI contexts no longer silently ignore CRL-only configuration. These fixes matter for revocation enforcement and for deployments that build trust stores dynamically.

### **TLS session resumption is hardened further** (81d97a7)
Authorized client sessions are only resumed under verification, closing off a resumption path that could skip validation. This is a security fix for session reuse behavior.

### **HTTP proxy credentials are redacted more reliably** (474a78e)
Proxy URL redaction was hardened so credentials are removed even when parsing fails or the URL contains tricky delimiters like unencoded slashes, backslashes, `?`, `#`, or line breaks. That prevents secrets from leaking into error messages and logs.

### **QUIC stream limit handling is corrected** (2ae5b43)
`max_client_streams_bidi` is now set correctly, which affects how many bidirectional streams the server will allow. It’s a focused but important protocol-correctness fix.

### **DNS query timeout scheduling is fixed** (11fdc83)
The c-ares timeout timer now re-arms based on the actual deadline instead of ticking at a fixed interval, avoiding cases where queries could wait roughly twice as long as intended. This is a meaningful latency/timeout correctness fix.

### **Permission and fs checks get tighter** (1beb398, fa0722b)
Permission handling now checks `fs.read` during package-scope config lookup, and heap-snapshot destination validation was tightened for near-heap-limit snapshots. These are smaller security/permission correctness improvements.

### Other misc changes
- Release bookkeeping and changelog updates for alpha/LTS lines.
- GPG key maintenance in the release docs.
- Experimental YAML dependency/vendor wiring and related docs.
- Miscellaneous test additions and internal refactors across net, repl, ffi, crypto, and TLS.
