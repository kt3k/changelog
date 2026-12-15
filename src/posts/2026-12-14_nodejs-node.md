---
date: 2026-12-14
repo: nodejs/node
size: L
title: "QUIC API split, z/OS support, and bug fixes"
excerpt: "Major QUIC API changes headline a day of platform work and targeted fixes across DNS, fs, and HTTP/2."
commits: 19
authors: [pimterry, IlyasShabi, gabylb, guybedford, inoway46, jasnell, aduh95, RafaelGSS, UlisesGascon, colinaaa, mustafamengutay, WillMuller, Skill4ace]
commit_authors: {"9997197": guybedford, "5e51dac": IlyasShabi, "1e4bf6c": IlyasShabi, "95444fa": gabylb, "d79b225": gabylb, "14a2b41": pimterry, "c03b91d": pimterry, "0fde671": pimterry, "79fe7dc": pimterry, "4074e9a": colinaaa}
---

### **QUIC gains explicit connection/session split** (14a2b41)
`quic.connect()` and `quic.listen()` now return a `QuicConnection` first, with `QuicSession`/`Http3Session` started separately. The new `autoStart` option preserves the old ALPN-driven behavior by default, but also lets advanced users manually start sessions and choose raw QUIC vs HTTP/3 more explicitly.

### **QUIC now requires `alpn` instead of defaulting to HTTP/3** (c03b91d)
The module no longer assumes `'h3'` when ALPN is omitted; missing `options.alpn` now throws `ERR_MISSING_OPTION`. This is a breaking API tightening that makes protocol choice explicit and removes the old hidden HTTP/3 default.

### **z/OS signal handling and inspector support land** (d79b225, 95444fa)
Node gains new z/OS-specific startup and signal-handling code, including dedicated support files, special linker setup, and custom SIGABRT / SIGUSR1 behavior. The changes are aimed at making process shutdown, inspector wakeups, and V8 flag handling work correctly on z/OS.

### **QUIC 0-RTT pacing and test behavior are fixed** (79fe7dc)
Early-data sends now skip packet pacing until the handshake completes, so 0-RTT traffic is transmitted immediately instead of being delayed. The accompanying test updates make the regression more explicit by checking bytes sent before handshake completion and adjusting the session close flow.

### **QUIC SNI config no longer drops ALPN settings** (0fde671)
Fixes a bug where updating SNI contexts could accidentally discard the connection's ALPN configuration. That matters because it could silently change which application protocol the connection negotiated.

### **HTTP/2 keeps IPv6 brackets in default `:authority`** (4074e9a)
`http2.connect()` now preserves bracketed IPv6 literals when constructing the default `:authority` pseudo-header, matching RFC expectations. This avoids malformed values like `::1:8080` and fixes a real interoperability bug for IPv6 connections.

### **Filesystem timestamps now preserve negative times** (9997197)
Negative `utimes` values are treated as pre-epoch timestamps instead of being coerced to "now," bringing behavior in line with POSIX. The docs were updated accordingly, and the change intentionally accepts Windows tradeoffs around post-2038 representation limits.

### **DNS resolver and lookupService edge cases are corrected** (5e51dac, 1e4bf6c)
`dns.Resolver({ maxTimeout })` now validates the option as an int32, and `lookupService()` now normalizes `-0` correctly. Async lookupService errors also report the original hostname instead of an internal field, improving diagnostics.

### Other misc changes
- Build/upload targets now use `scp_with_retry`.
- `igname` dependency updated.
- Collaborator documentation/mailmap update.
- QUIC validator and docs refinements.
- Documentation updates for buffer slice methods, fs stream options, permissions guidance, and security-release process.
- TypeScript signature fix for `cpSyncCopyDir`.
