---
date: 2026-12-31
repo: nodejs/node
size: L
title: "Security fixes and TLS/HTTP hardening"
excerpt: "Multiple vulnerability fixes landed across ESM, HTTP/2, TLS, UDP, and test runner state handling, plus a few related docs updates."
commits: 13
authors: [ShogunPanda, inoway46, gurgunday, BIGSUS24, jasnell]
commit_authors: {"5476879": ShogunPanda, "e84b63b": inoway46, "4e28886": ShogunPanda, "ef8fce0": ShogunPanda, "7bc830f": ShogunPanda, "b97c95f": ShogunPanda, "b862cb4": ShogunPanda, "45de5d2": ShogunPanda, "843cf95": ShogunPanda, "d6fbd76": gurgunday, "3c4bdf9": ShogunPanda, "997494d": BIGSUS24, "0d0f38c": jasnell}
---

### **Package exports/imports now block whitespace-based path traversal** (5476879)
Node now strips ASCII tab/newline characters before checking export/import subpaths, closing a bypass where `..\t` could normalize into `..` after URL parsing. The new test covers both `exports` and `imports` cases, including traversal attempts and valid patterns.

### **HTTP/2 rejects NUL header values and masks unsafe flags** (4e28886)
Outbound HTTP/2 header serialization now throws on NUL-containing values before they can be encoded, preventing malformed or truncated headers from slipping through. The native header parsing path also masks flags to the protocol-allowed set and switches to bounded scanning, tightening validation for both HTTP/2 and HTTP/3.

### **TLS socket wrapping is reattached when autoSelectFamily swaps handles** (ef8fce0)
When a connecting socket replaces its underlying handle during address fallback, TLS now rewraps the new handle instead of keeping a stale pointer. This fixes a crash path in encrypted output and adds guard rails when the underlying stream disappears mid-operation.

### **TLS session resumption preserves unauthorized state** (b97c95f)
A resumed session no longer flips `authorized` to `true` just because certificate checks were skipped during resumption. This keeps trust decisions consistent with the original handshake and makes the resumed-session behavior explicit in the docs.

### **HTTP stops dispatching pipelined requests after socket end** (7bc830f)
Pipelined requests are no longer dispatched once the socket has ended its writable side, since they can’t get a response anyway. The docs now explain how to discard a connection and any pending requests cleanly.

### **HTTP/2 no longer emits streams after session or stream destruction** (843cf95)
Stream dispatch now checks session and stream destruction state before emitting `'stream'`/`'request'`, preventing already-dead streams from reaching listeners. It also stops processing buffered data after a session is destroyed, avoiding a next-tick TypeError.

### **UDP sends keep Buffer memory alive until completion** (b862cb4)
Pending UDP sends now retain the backing stores for ArrayBuffer views until the send finishes, so detaching a buffer can’t free memory still in use by libuv. This closes a data corruption risk for delayed sends.

### **HTTP servers track connections even without listen()** (3c4bdf9)
`headersTimeout` and `requestTimeout` now apply to sockets handed to a server via `server.emit('connection', socket)` even if the server never called `listen()`. The checker is initialized lazily and remains unref’d so it doesn’t keep the event loop alive.

### **test_runner restores nested mocks in the right order** (0d0f38c)
Mock restoration now handles layered replacements correctly, including repeated mocks and separate getter/setter tracking. This fixes leaks where older mocks could remain installed and affect later tests.

### Other misc changes
- Confirmed-bugs workflow/docs tweak for stale handling (e84b63b)
- SQLite `statement.all()` handle-scope cleanup (d6fbd76)
- Crypto API docs: clarify return values and TLS resumption trust (997494d, 45de5d2)
