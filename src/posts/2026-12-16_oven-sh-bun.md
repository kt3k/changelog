---
date: 2026-12-16
repo: oven-sh/bun
size: L
title: "Bun lands AOT, HMR, shell and Windows fixes"
excerpt: "Major day with new AOT/source-import support, dev-server hot update fixes, shell streaming/export behavior changes, and several crash/security fixes."
commits: 49
authors: [alii, sosukesuzuki, dylan-conway, robobun, Jarred-Sumner]
commit_authors: {"74c5b57": dylan-conway, "a54726e": dylan-conway, "8b504fb": sosukesuzuki, "20acd78": sosukesuzuki, "399c4e1": sosukesuzuki, "ae3a835": sosukesuzuki, "fffaf3b": alii, "bec7522": alii, "dd4c6c8": alii, "88728d4": alii, "f26ea9b": alii, "0764190": dylan-conway, "97dd6aa": dylan-conway}
---

### **AOT, build, and dev server now understand source-phase imports** (20acd78)
`import source`, `import.source()`, and `import.defer()` are now supported across `bun build`, `--aot`, and the dev server. This changes bundling/runtime behavior for WebAssembly and source imports, adds browser-target runtime shims, and updates docs plus compiler prelude helpers.

### **Hot updates stop rerunning unchanged modules** (74c5b57)
The dev server no longer re-executes modules that didn’t actually change during a hot update. This fixes stale tracking in the incremental graph and closes a class of incorrect HMR behavior where later files in a bundle could become “stale” just because of earlier bundle growth.

### **Windows memory-pressure events are fixed** (a54726e)
`process.on("memoryPressure")` on Windows now drops false positives and emits based on low commit conditions instead of spurious cache-reuse pressure. This matters because the old behavior could fire critical events with plenty of memory available and mask the real signal.

### **Bun.serve now defaults to production** (dd4c6c8)
Servers now run in production unless you explicitly opt into development with `development`, `--hot`, or `--watch`. This is a breaking change, but it closes a real footgun where missing `NODE_ENV` could expose source and file paths to clients on handler errors.

### **Shell redirects now stream Response bodies** (399c4e1)
Shell stdin redirection from `Response` now streams as data arrives instead of waiting for the whole body to be buffered. That fixes timing-dependent behavior for large or streaming fetch responses and makes shell pipelines behave much more like users expect.

### **Shell export semantics are closer to sh** (ae3a835)
Exported variables now keep their values correctly, and later assignments behave as expected both for `export X` and `export X=...` cases. This fixes mismatches between the shell’s internal variable map and the environment seen by subprocesses.

### **`bun compile`/AOT mode now defaults to production and gains new flags** (88728d4, f26ea9b)
The compiler flow now defaults to production output, adds `--development`, and introduces `--no-compile-runtime` plus `--aot-program-file`. These are major workflow changes for compiled executables and AOT deployment, including runtime-sharing support and updated CLI/docs/type definitions.

### **Path/syscall handling is hardened on Linux and PRoot** (0764190)
Bun now uses a direct open syscall path on Linux to avoid PRoot/Termux register clobbering bugs that were crashing installs and archive extraction. The broader syscall rewrite also removes `rustix` from this path, which is a significant low-level portability fix.

### **Node/FFI boundary types were tightened** (97dd6aa)
Several raw-pointer FFI boundaries were replaced with typed wrappers and lifetime-aware handles, reducing unsafe surface area across crash handling, node:http sockets, TLS, and TinyCC bindings. This is a substantial internal hardening/refactor with direct safety implications.

### **The parser and printer got performance and correctness fixes** (8b504fb, bec7522, fffaf3b)
Bun fixed minifier/parser regressions that could generate unparseable nested chains, and also shipped additional parser/printer regressions fixes from the earlier restructuring work. There’s also a small parse/print speedup here, making this more than just cleanup.

### Other misc changes
- Dependency, docs, and build-script tweaks.
- Mordant baseline updates and cleanup across several analysis categories.
- Miscellaneous test additions/fixes for inspector teardown, time zones, check/lint formatting, and bundler regressions.
- Smaller Windows, HTTP/2, install, and type-definition fixes.
