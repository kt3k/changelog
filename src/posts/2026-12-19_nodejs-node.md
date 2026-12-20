---
date: 2026-12-19
repo: nodejs/node
size: M
title: "FFI safety, test runner fix land"
excerpt: "FFI teardown is now guarded against active callbacks, the test runner exits non-zero on failed global after hooks, and several runtime edge cases were tightened."
commits: 8
authors: [daeyeon, gurgunday, Renegade334, jasnell, ThanhNguyxn07, inoway46, manusingh090]
commit_authors: {"e933153": Renegade334, "8c93175": jasnell, "4cc3dc3": ThanhNguyxn07, "75791d9": inoway46, "e3f4eb2": daeyeon}
---

### **FFI teardown now rejects active callbacks** (e3f4eb2)
The native FFI binding now tracks in-flight callback invocations and throws `ERR_INVALID_STATE` if code tries to close a library or unregister a callback while it is executing. This closes a crash-prone hole where teardown could free callback state mid-call.

### **Global after-hook failures now fail the test run** (4cc3dc3)
A failing root-level `after()` hook now marks the test harness as unsuccessful, so the process exits with a non-zero status instead of reporting a false success. That fixes a summary/exit-code mismatch in `node:test`.

### **HTTP server close timeouts now behave correctly across relisten/close races** (75791d9)
The server close-timeout logic now clears stale deadlines in a few edge cases: when a new listen succeeds, when a listening handler re-closes the server with a new timeout, and when a re-listen attempt fails. The accompanying test covers the race where a server is closed again before the `'listening'` event fires.

### **Primordials gains SafeRegExp to avoid species protector invalidation** (e933153)
`primordials` now exposes `SafeRegExp`, replacing the older `hardenRegExp()` approach that mutated a RegExp instance’s own `constructor` property and invalidated the isolate’s species protector. Internal test-runner code and docs were updated to use the safer wrapper.

### **GC/perf detail objects are built without re-entrant setters** (8c93175)
Performance entry detail objects now use `DefineOwnProperty` instead of `Set`, preventing accessors on `Object.prototype` from firing during GC and HTTP/2 perf reporting. This removes a potential re-entrant setter path while constructing perf data.

### Other misc changes
- VM cached-data tests were skipped under `NODE_V8_COVERAGE` because V8 no longer rejects code caches while precise coverage is collected.
- Commit-lint workflow now installs with `--omit=dev` to avoid noisy dependency warnings.
- PR labeler rules were expanded for FFI source, deps, and tests.
