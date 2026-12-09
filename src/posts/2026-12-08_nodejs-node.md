---
date: 2026-12-08
repo: nodejs/node
size: L
title: "TLS diagnostics, crypto audit hooks, and fixes"
excerpt: "Major TLS and crypto observability additions land alongside HTTP, event, QUIC, and socket behavior fixes."
commits: 16
authors: [nodejs-github-bot, jasnell, SashaMIT, ShogunPanda, rozzilla, glasser, martenrichter, deokjinkim]
commit_authors: {"4392440": jasnell, "0509017": SashaMIT, "7a091ac": ShogunPanda, "bace9e1": jasnell, "60a2553": jasnell, "c73ffce": glasser, "daa0089": martenrichter, "234efd7": deokjinkim}
---

### **TLS sockets can now report the negotiated group** (4392440)
`tlsSocket.getNegotiatedGroup()` exposes the TLS group used for key agreement, including on server sockets where `getEphemeralKeyInfo()` returns `null`. This fills a long-standing observability gap for modern handshakes like X25519MLKEM768 and other negotiated groups.

### **New diagnostics channels for TLS handshakes and secure contexts** (60a2553)
Node now publishes handshake success/failure events for both client and server TLS sockets, plus a `tls.secureContext.created` event with the resolved protocol and cipher settings. That gives subscribers a chance to inspect negotiated parameters, reject connections, and audit how secure contexts are being configured.

### **Crypto gains an asymmetric-operation diagnostics channel** (bace9e1)
A new `crypto.asymmetric.operation` channel reports successful asymmetric crypto operations across Node crypto and Web Crypto, including signing, verification, encryption/decryption, key agreement, encapsulation/decapsulation, and keypair generation. It deliberately omits key material and payloads, making it suitable for auditing traditional vs post-quantum usage without exposing sensitive data.

### **HTTP server close now avoids truncating in-flight responses** (c73ffce)
`closeIdleConnections()` now checks `writableFinished` instead of `finished`, so `server.close()` won’t destroy a connection while the response body is still buffered but not yet written to the socket. This fixes a real data-loss edge case where slow clients could receive truncated bodies.

### **TLS newSession exceptions now destroy the socket** (7a091ac)
Exceptions thrown by `newSession` listeners are now routed to `socket.destroy(err)` instead of being re-emitted on the server. That aligns this callback guard with the rest of TLS handshake error handling and prevents the handshake from limping onward after a fatal listener bug.

### **`events.getMaxListeners()` now handles NodeEventTarget correctly** (234efd7)
The top-level `events.getMaxListeners()` helper now checks EventTarget-backed objects first, matching `setMaxListeners()` and fixing NodeEventTarget cases like `MessagePort`. This ensures the returned value reflects the actual EventTarget listener limit instead of falling back to the default.

### **BlockList PRIVATE_RANGES now includes localhost-style unspecified addresses** (0509017)
`BlockList.PRIVATE_RANGES` now covers `0.0.0.0/8` and `::/128` in addition to the existing private, loopback, and link-local ranges. That makes common localhost spellings behave consistently with the rest of the private-range set.

### **QUIC updates stream scheduling when max data changes** (daa0089)
QUIC now reacts to `maxdata` frame callbacks by updating scheduled streams and `writedesiredsize` accordingly. This addresses a flow-control bug that could leave streams scheduled incorrectly after remote credit changes.

### Other misc changes
- Dependency bumps and vendored updates (5 commits)
- http2 internal array mutation hardening
- TLS wrapper/docs/tests for `getNegotiatedGroup()`
- Docs added for crypto/TLS diagnostics channels
- `NodeEventTarget` tests expanded
- Misc build/tooling updates
