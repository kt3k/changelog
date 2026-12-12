---
date: 2026-12-11
repo: nodejs/node
size: L
title: "Web Locks, fs.watch, and REPL hardening"
excerpt: "Node tightens lock lifecycles, canonicalizes watched paths, and makes REPL/inspector state immune to user tampering."
commits: 10
authors: [ShogunPanda, vansharora21, aduh95, colinaaa, kxxt, panva, inoway46]
commit_authors: {"8166595": panva, "0dff7b9": aduh95, "1e66640": ShogunPanda, "429e42c": ShogunPanda, "4d8f7d5": inoway46}
---

### **Web Locks request lifecycle fixed** (1e66640)
Pending lock requests now keep the right environment alive, cancel native requests on abort, and preserve atomic grant/rollback behavior. This fixes stuck or misrouted lock handling across main thread and workers, including stolen-lock cleanup and worker-exit wakeups.

### **fs.watch now resolves and checks a canonical path** (429e42c)
`FSEventWrap` now resolves the watched path once and uses that same canonical path for permission checks, starting the watch, and validating events. This closes gaps where `process.chdir()`, symlink swaps, or platform-specific path forms could cause permission checks to disagree with the actual watched target.

### **REPL/inspector no longer depends on mutable `globalThis`** (0dff7b9)
The REPL inspector stash is now passed by object id and message payloads are normalized onto null-prototype trees before dispatch. That makes the inspector path resilient against user code that deletes, shadows, or mutates globals and prototype chains.

### **Net server abort listeners are cleaned up on failed listen()** (4d8f7d5)
A failed `listen({ signal })` call now removes its abort listener and tracks the active listen attempt so stale aborts cannot close a later server instance. This fixes a race that could make retries fail or shut down the wrong listener.

### **Web Crypto restores SHA-3 HMAC default key lengths** (8166595)
HMAC key generation and derivation now use the SHA-3 block sizes when length is omitted, matching the Web Crypto defaults for these algorithms. This changes support and behavior for SHA-3-based HMACs, especially in `generateKey()` and `deriveKey()`.

### Other misc changes
- TLS resume PSK test deflake and assertions tightened.
- Security docs updated to warn about hash-collision risks with untrusted integer keys.
- Minor doc example fixes for `events` and `MIMEType`.
- WPTRunner concurrency further reduced on RISC-V.
