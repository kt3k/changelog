---
date: 2026-11-28
repo: nodejs/node
size: L
title: "Node adds sendingHeaders and heap sampling APIs"
excerpt: "Major HTTP header hooks, V8 heap profile sampling controls, a Windows startup win, and several refactors plus a socket close fix."
commits: 24
authors: [jasnell, LiviaMedeiros, araujogui, DaveyEke, azchohfi, adityareddy-dev, bjohansebas, GauBen, richiemccoll, aduh95, IlyasShabi]
commit_authors: {"9847287": bjohansebas, "40c40fa": araujogui, "7dc685b": azchohfi, "abaee7d": IlyasShabi}
---

### **HTTP response header manipulation gets a new `sendingHeaders` hook** (9847287)
Node now emits a synchronous `'sendingHeaders'` event right before response headers are serialized for HTTP and HTTP/2. This gives middleware a last chance to read, add, remove, or rewrite headers and status details before anything is sent on the wire.

### **V8 heap profiling can now inspect and retune live samples** (abaee7d)
The heap profiling API gains `getSamples()` and `setSampleInterval()` for both sync and worker-based profiles, letting users inspect retained allocation samples without stopping profiling. The change also adds a new `ERR_HEAP_PROFILE_NOT_STARTED` error and records each sample's interval for more precise profiling data.

### **Windows startup is faster by delay-loading rarely used DLLs** (7dc685b)
Node.exe now delay-loads several system DLLs, so they are only pulled in on first use instead of at process start. The commit notes a measurable reduction in loaded images and a small per-process startup improvement on Windows 11.

### **Socket reset failures now still lead to a normal close** (40c40fa)
If `uv_tcp_close_reset()` fails during a pending shutdown, Node no longer leaves the TCP handle in a permanently closing state. That fixes a case where sockets failed to emit `'close'` and the process could stay alive unexpectedly.

### Other misc changes
- Documentation updates for `require.extensions`, SEA/VFS wording, and module source map null handling.
- Small HTTP internal cleanup to avoid prototype primordial use.
- Several refactors in `src/` and `node-api` to share helper logic across code paths.
- Test and tooling cleanup, including `tmpdir.resolve()` usage and Ruff/lint adjustments.
