---
date: 2026-12-09
repo: oven-sh/bun
size: L
title: "Bun lands allocator swap and compiler wins"
excerpt: "Major allocator replacement, AOT/codegen size cuts, and several bug fixes across check, fetch, and build workflows."
commits: 17
authors: [Jarred-Sumner, dylan-conway, robobun]
commit_authors: {"1123701": Jarred-Sumner, "cc54e79": dylan-conway, "4e70995": Jarred-Sumner, "addfb57": dylan-conway, "d292989": Jarred-Sumner, "339f910": Jarred-Sumner, "42aa500": robobun, "14b690c": dylan-conway, "5f6b33b": dylan-conway, "b05d24e": Jarred-Sumner, "575ea93": Jarred-Sumner, "096a7a8": Jarred-Sumner, "85c2214": Jarred-Sumner, "e18a7d6": dylan-conway, "a2ad925": Jarred-Sumner, "707db32": Jarred-Sumner}
---

### **Bun replaces mimalloc with a Rust allocator** (d292989)
Bun swaps out mimalloc for a new Rust crate, `bun_malloc`, while keeping the `mi_*` interface that Bun and JavaScriptCore expect. The new allocator adds bitmap-based safety checks for invalid and double frees and reports modest memory/time wins in benchmarks.

### **AOT/compiler size work trims codegen and tightens builtin tracking** (339f910, 096a7a8, 85c2214, a2ad925)
Several compiler/AOT changes landed together: Bun now compiles the JavaScript printer and sort helpers once, reworks builtin-name storage, and expands AOT reachability/obfuscation handling. These changes are aimed at smaller executables and faster builds, while also fixing cases where exports, Promise replacement, or builtin references were misdetected.

### **`bun check` gets lower memory use and fixes for crashes/hangs** (575ea93, 707db32, 5f6b33b, b05d24e)
The type checker got a series of memory and correctness improvements, including less peak usage on large programs and fixes for broken-file crashes and hangs. A related build fix also resolves a regression from the new module-tree changes.

### **HTTP fetch aborts now behave better on Linux** (4e70995)
Aborting a fully-sent HTTP/1.1 fetch on Linux now sends a FIN first instead of always resetting immediately, which plays nicer with proxies and avoids leaving the connection in TIME_WAIT in the common post-send-abort case. macOS and Windows behavior stays unchanged.

### **Build and release tooling gets safer and less flaky** (addfb57, e18a7d6, 14b690c, 42aa500, cc54e79)
The build system now tolerates truncated mtimes in containerized environments, pins more third-party downloads by SHA-256, and fixes S3 upload URLs that contained raw `+` characters. The release workflow also drops a permanently failing Sentry notification job.

### Other misc changes
- Make pretty-formatting compile-time only and remove runtime pretty parsers (1123701)
- Test-only fixes and updates across CLI, fetch, spawn, YAML, net, timers, and regressions (5f6b33b)
- Minor docs, comments, and CI/workflow edits (multiple commits)
