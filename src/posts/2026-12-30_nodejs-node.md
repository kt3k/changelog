---
date: 2026-12-30
repo: nodejs/node
size: L
title: "DTLS key updates land, HTTP gets faster and smaller"
excerpt: "Major DTLS 1.3 key-update APIs and RFC limit handling, plus HTTP parser memory and CPU optimizations."
commits: 34
authors: [jasnell, aduh95, anonrig, SudhansuBandha, nodejs-github-bot, mcollina]
commit_authors: {"8dbf80d": jasnell, "b84ea26": jasnell, "26cced8": jasnell, "b251f45": jasnell, "d42beaf": jasnell, "df3db6b": SudhansuBandha, "e5ca938": anonrig, "009ad9e": jasnell, "f03ba2b": jasnell, "b91943d": jasnell, "4d979d0": jasnell, "1b763d5": jasnell, "311c62e": jasnell, "8a730b2": jasnell, "49aa367": jasnell, "513eb83": jasnell, "90b46b5": jasnell, "b1f8084": jasnell, "2f07314": jasnell, "38de433": jasnell, "3966a60": jasnell, "e472ee3": jasnell, "0d43782": jasnell, "fc89323": jasnell, "d8a99c5": jasnell}
---

### **DTLS 1.3 key updates and AEAD limits land** (d8a99c5)
Node.js now exposes `session.updateKey()` for DTLS 1.3, along with key-update counters and detailed docs/tests. This is a major API addition that enables explicit traffic key rotation and lays the groundwork for enforcing DTLS usage limits.

### **DTLS key-update behavior is hardened around OpenSSL quirks** (fc89323, 49aa367, 38de433, 3966a60, 2f07314, b1f8084, 8a730b2, 513eb83, 311c62e, 90b46b5, 1b763d5, f03ba2b, 4d979d0)
The DTLS stack was substantially reworked to handle OpenSSL 4.1/4.1.1 behavior: crossed updates, dropped retransmissions, ticket ordering, server/client update rules, and AEAD integrity/confidentiality limits. The result is a much more robust DTLS 1.3 implementation with clearer failure modes and new error codes for limit exhaustion.

### **DTLS documentation and tests now describe the real model** (0d43782, e472ee3, 1b763d5, 8a730b2, 311c62e, 90b46b5, 38de433, fc89323)
The DTLS API docs were expanded to explain key updates, AEAD limits, known OpenSSL issues, and the updated server/client behavior. A large set of new and revised tests covers the new semantics and regressions.

### **URL hot paths are optimized for less allocation and overhead** (e5ca938)
`new URL(input, base)` and `URL.parse()` were sped up by reducing wrapper/allocation overhead and moving URL state into cheaper internal fields. This should improve common URL parsing workloads while preserving inspect/debug behavior.

### **HTTP parser memory use drops and header parsing gets faster** (26cced8, b84ea26, 8dbf80d, 009ad9e, b91943d, f03ba2b, 4d979d0)
The HTTP parser was trimmed down in memory footprint, reworked to reuse common header strings, and changed to grow split strings more efficiently. Combined with queueing/pending-request fixes, these changes reduce CPU and memory costs for busy or pipelined connections.

### **`node:bench` graduates to stable** (d42beaf, b251f45)
The benchmark runner is now enabled by default and no longer emits experimental warnings. CLI/docs/test updates follow the API graduation and clarify the new default behavior.

### **CppGC wrapper handling is made sandbox-safe** (5e24e152)
Wrapper unwrapping now uses per-type tags instead of raw internal-field pointer reads, fixing builds with pointer-compression/shared-cage sandboxing enabled. Wrong-type unwraps now fail cleanly instead of aliasing memory.

### **Worker exit notifications are exposed on BroadcastChannel** (df3db6b)
Worker termination events now flow through BroadcastChannel, letting consumers observe exit state and thread IDs. This adds a new observable lifecycle hook for worker coordination.

### Other misc changes
- DTLS docs cleanup and release-note updates
- Test cleanup around `tmpdir.resolve()` usage
- Lint/doc fixes and small internal refactors
