---
date: 2026-12-10
repo: nodejs/node
size: L
title: "Security fixes and major API behavior shifts"
excerpt: "A day of notable bug fixes spans crypto, zlib, fs, http, sqlite, HTTP/2, and test runner features, plus a breaking server.close() change."
commits: 36
authors: [panva, ShogunPanda, WhatCats, legendecas, ychuhai, seungwoo505, pimterry, fatihguzeldev, UlisesGascon, farisbasha, gengjiawen, IlyasShabi, narobertson42, marco-ippolito, archidoge0, inoway46]
commit_authors: {"e4b8428": WhatCats, "7e2de60": legendecas, "54be7cd": panva, "0aedce1": panva, "9f6aea6": panva, "85d9a46": panva, "fd6fd62": panva, "b773e4f": panva, "0293991": panva, "d207609": panva, "fb37748": panva, "375be47": panva, "4e1f024": panva, "333b1e5": panva, "74ff4be": panva, "443422c": panva, "57c5e86": seungwoo505, "f33606c": WhatCats, "398da8e": pimterry, "9d803ec": fatihguzeldev, "74f3f77": ShogunPanda, "982ec79": UlisesGascon, "549688d": ShogunPanda, "19ff390": ShogunPanda, "bad5ce5": ShogunPanda, "ebf8c48": farisbasha, "8af90d1": gengjiawen, "567ddec": ShogunPanda, "1df5836": ShogunPanda, "245195e": ShogunPanda, "21e759d": IlyasShabi, "0dc3f0d": narobertson42, "153e1a4": marco-ippolito, "92d2e0d": archidoge0, "f6e0f90": inoway46}
---

### **HTTP server.close() now waits for active connections to finish** (f33606c)
`server.close()` no longer leaves busy keep-alive connections open until the keep-alive timeout; once an in-flight request finishes, that connection is closed too. This is a breaking behavior change that affects pipelining, response headers, and shutdown semantics for servers that call `close()` while requests are still active.

### **zlib async compression no longer crashes on detached/resized buffers** (74f3f77)
Asynchronous zlib, brotli, and zstd operations now guard against ArrayBuffers being detached or resized while worker threads are using them, and they surface failures as stream errors instead of crashing or throwing uncaught exceptions. The API docs were also updated to spell out that async compression buffers must stay alive and unchanged until the operation completes.

### **node:sqlite adds a `wal` open option** (8af90d1)
A new `wal` option lets `Database` open connections in WAL mode by issuing `PRAGMA journal_mode = WAL`, with explicit errors if SQLite cannot switch modes. This makes WAL a first-class open-time configuration and documents the read/write implications and restrictions.

### **fs stream creation now releases FileHandles on failure** (57c5e86)
Creating read/write streams from `FileHandle` objects now attaches and detaches the handle more carefully so failed construction no longer leaves dangling close listeners or leaked references. The change also rejects unsupported `buffer` encoding earlier for file-handle-backed write streams.

### **Web Locks wake up properly when workers exit** (9d803ec)
Pending web lock requests are now woken after worker cleanup, and granted locks are recorded under the mutex to avoid races with other environments. This fixes stuck requests and improves correctness around worker exit and exclusive lock ownership.

### **HTTP/2 trailers are preserved on empty streams** (398da8e)
The HTTP/2 implementation now defers ending empty streams so queued trailers and `wantTrailers` cases are delivered instead of being silently dropped. This fixes cases where responses previously ended with `END_STREAM` too early.

### **crypto: harden native encoding, allocation, and error handling** (54be7cd, 0aedce1, 9f6aea6, 85d9a46, fd6fd62, b773e4f, 0293991, d207609, fb37748, 375be47, 4e1f024, 333b1e5, 74ff4be, 443422c)
A broad crypto/ncrypto hardening pass fixes multiple failure paths and correctness issues: input length checks, allocation failures, buffer-capacity handling, output-length preservation, ECDH/ECDSA error propagation, RSA OAEP MGF1 digest handling, bytes-to-key digest forwarding, and Argon2 version forwarding. It also repairs EC wrapper ownership and adds coverage for the affected native paths, which closes off a cluster of bugs and potential memory-safety issues.

### **test_runner gets a tree reporter** (19ff390)
The test runner now has a new `tree` reporter that groups results by file and renders nested tests hierarchically, with a summarized final report and failure lists. This is a user-facing feature for improving large test run readability.

### **zlib params now serialize cleanly with writes** (549688d)
Parameter changes are now queued so `params()` cannot race a concurrent write, and the native binding rejects changes while a write is in progress. This fixes concurrency bugs in deflate parameter changes and adds regression coverage.

### **sqlite WAL, zlib, fs, and test runner polish** (0dc3f0d, 92d2e0d, 245195e, bad5ce5, 567ddec, 21e759d, ebf8c48, 153e1a4, f6e0f90, 1df5836, 982ec79, e4b8428, 7e2de60)
A mix of smaller fixes and doc updates landed across zlib, buffer, https, child_process, sqlite docs, fs bindings, module stability docs, security docs, and HTTP API docs.
