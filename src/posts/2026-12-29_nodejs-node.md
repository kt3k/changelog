---
date: 2026-12-29
repo: nodejs/node
size: L
title: "HTTP/2, encoders, and teardown fixes land"
excerpt: "Notable fixes for a NAPI teardown UAF, HTTP/2 session retention, inspector post data, and stream cleanup/perf improvements."
commits: 19
authors: [nodejs-github-bot, aduh95, mcollina, inoway46, rsc, GrinZero, ronag, anonrig, StefanStojanovic, SimonSiefke, magurotuna]
commit_authors: {"1875011": GrinZero, "ff3476c": mcollina, "799ec2a": ronag, "56d3b88": anonrig, "6d3ec79": inoway46, "8bafaca": mcollina}
---

### **Fix NAPI env teardown use-after-free** (ff3476c)
A finalizer scheduled during environment teardown could release the last reference to `napi_env` before draining its finalizer queue, leaving the drain step to touch freed memory. The fix drains first and drops the reference last, and adds a regression test that reproduces the teardown sequence.

### **Inspector can now return binary request bodies** (1875011)
`Network.getRequestPostData` now supports binary payloads by returning base64 data plus a `base64Encoded` flag, matching the response-body API and upstream CDP behavior. This removes the previous failure for binary or non-UTF-8 request bodies and adds coverage for empty binary concatenation and protocol behavior.

### **Avoid destroying HTTP/2 sessions on stream-level protocol errors** (6d3ec79)
`NGHTTP2_ERR_PROTO` is no longer treated as a session-killing error in Node's HTTP/2 layer when it can represent a stream-only failure such as a content-length mismatch. That keeps the connection alive for subsequent requests after the offending stream is reset.

### **Improve `TextEncoder`/`TextDecoder` hot paths** (56d3b88)
The encoding fast paths were reworked to avoid extra work on short ASCII strings and reduce scratch-buffer overhead, with corresponding changes in the native binding and JS wrapper code. This is a performance-focused change that should improve common encoding workloads.

### **Make delayed platform task removal constant time** (799ec2a)
The platform scheduler now tracks each delayed task's position so removals no longer require a linear search through the scheduled-task vector. That removes an O(n) bottleneck that becomes noticeable with many `Atomics.waitAsync()` timeouts.

### **Add hooks/tests to `SuiteContext` in the test runner** (8bafaca)
`describe()` suites can now register `before`, `after`, `beforeEach`, `afterEach`, and `test()` through the suite context, bringing it closer to `TestContext` capabilities. This expands the test runner's public API for suite authoring.

### Other misc changes
- Dependency bumps and vendor updates: nghttp2, simdjson, V8, perfetto, and LIEF/frozen include fixes.
- libuv backport for Windows AppContainer named pipes.
- Stream cleanup fix for `finished()` abort listeners.
- Async generator reuse in stream `drop()`/`take()`.
- Misc tooling/test updates and Perfetto build/revert follow-ups.
