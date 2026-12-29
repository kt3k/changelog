---
date: 2026-12-28
repo: denoland/deno
size: M
title: "Deno tightens SQLite, HTTP/2, TLS, and CLI parsing"
excerpt: "A bug-fix day across Node compatibility and flag parsing, with reentrancy fixes in sqlite/http2/tls and a CLI parser correction."
commits: 4
authors: [bartlomieju, Aayush-Raj-01]
commit_authors: {"5dc81de": bartlomieju, "72792ab": Aayush-Raj-01, "7dd2f2c": bartlomieju, "5ab50fe": bartlomieju}
---

### **SQLite statements are now guarded against re-entry and closure** (5dc81de)
Active prepared statements are now protected from being finalized while they’re binding parameters or running callbacks, preventing use-after-close style bugs in the Node sqlite bindings. The fix adds an explicit “statement in use” error and broader coverage around close/deserialization paths, plus regression tests.

### **Global env flags now work before subcommands** (72792ab)
`--env-file` and its `--env` alias are now recognized as global flags even when they appear before a subcommand like `run` or `task`. This fixes mis-parsing of common invocations such as `deno --env-file run main.ts` and is backed by new parser tests.

### **HTTP/2 reentrancy guards were moved out of `Session`** (7dd2f2c)
The HTTP/2 session’s reentrancy flags now live in a separate `Rc` so they remain visible across nghttp2 callbacks and other re-entrant FFI paths. That avoids optimizer-related stale-state issues that could lead to premature teardown or double-free behavior during nested send/receive flows.

### **TLS transport handles stay alive while attached** (5ab50fe)
TLS wrapping now keeps a traced reference to the underlying JS transport handle, so attachment state survives across GC and close() transitions. The attach APIs also now validate the passed object more explicitly and the change is covered by new TLS attachment tests.

### Other misc changes
- Reentrancy/guard refactors in Node internals.
- Additional unit and parser test coverage.
