---
date: 2026-12-14
repo: oven-sh/bun
size: L
title: "Bun's type/lifetime safety push accelerates"
excerpt: "Major refactors and bug fixes landed across the runtime, bundler, installer, and bun check, with several crash fixes and AOT improvements."
commits: 44
authors: [dylan-conway, sosukesuzuki, alii, robobun, Jarred-Sumner]
commit_authors: {"8ac8f46": alii, "e644151": alii, "779a9ac": robobun, "97f65bc": Jarred-Sumner, "979c503": Jarred-Sumner, "4c9aeea": dylan-conway, "31d637b": dylan-conway, "209fe6f": dylan-conway, "7e599ac": dylan-conway, "c4d1194": dylan-conway, "390ff3d": dylan-conway, "82f591e": sosukesuzuki, "3a1dbaa": sosukesuzuki, "55a7681": dylan-conway, "ecd1238": dylan-conway, "46b874c": dylan-conway, "9f1dd83": dylan-conway, "d45d0f8": dylan-conway, "0517974": dylan-conway, "d384e84": dylan-conway, "fbd8874": sosukesuzuki, "897d55e": alii, "7a1fb17": sosukesuzuki, "98404e6": sosukesuzuki, "922c83f": sosukesuzuki, "2c21b10": sosukesuzuki}
---

### **bun check fixes false errors for imported type parameters** (779a9ac)
`bun check` now handles `import("...").Ctx<...>`-style type arguments correctly instead of collapsing them to `unknown` and emitting false `TS2339`/`TS2571` errors. This is a real correctness fix for projects using imported generic types, backed by a large new test case.

### **bun check reuses saved results across clones and worktrees** (97f65bc)
Incremental type-checking can now load `tsconfig.bun-check.tsbuildinfo` from a different checkout path, matching `tsc` behavior. The patch also fixes several false positives in the checker’s incremental path, which should make repeated `bun check` runs both faster and more reliable.

### **AOT gets better import-helper detection, startup, and minified-name handling** (979c503)
Compiled programs now recognize more bundler-emitted import helpers, improving startup and loop performance in AOT output. The same change also fixes `fork()` with `{ cwd: __dirname }`, improves minified-name handling for decorators, and updates the bundled WebKit snapshot.

### **The bundler and runtime shed another large layer of unsafe aliasing** (4c9aeea, 31d637b, 209fe6f, 7e599ac, c4d1194, 0517974, d384e84, 9f1dd83, 55a7681, ecd1238, 897d55e)
A broad refactor replaced raw pointers, erased lifetimes, and self-aliasing borrow patterns with explicit borrows, indices, and owned values across the parser, bundler, runtime, installer, and AST allocation paths. This is mostly about soundness and maintainability, but it also removes a lot of unsafe code and makes several previously tricky ownership flows compile-time enforced instead of convention-based.

### **Installer internals are restructured around typed dependency and lockfile state** (e644151)
`DependencyGroup` becomes an enum and the package manager/lockfile code is reshaped around that typed state instead of ad hoc values. This is a substantial internal cleanup that touches resolution, manifest editing, migrations, and CLI commands, reducing the chances of mismatched dependency-state handling.

### **React Compiler and XML get correctness fixes** (8ac8f46, 922c83f)
The React Compiler now preserves the label on a `break` that exits a loop from inside a `switch`, fixing a control-flow bug in compiled output. XML parsing/stringification also gets a behavior fix for tokenized attributes and whitespace validation, which closes a couple of long-standing correctness gaps.

### **AOT, hardened malloc, QUIC, streams, and Bun.serve all get targeted bug fixes** (fbd8874, 3a1dbaa, d45d0f8, 7a1fb17, 98404e6, 2c21b10, 82f591e, 390ff3d, 46b874c)
Several user-facing bugs were fixed across the runtime: stream consumers now return the right types, `Bun.serve` over HTTP/3 handles `idleTimeout: 0` and zero-length bodies correctly, `Bun.write()` now rejects when a direct stream swallows flush errors, and QUIC tests were tightened around datagram ordering. There are also crash fixes in resolver/test discovery/N-API, plus a hardened-malloc memory-reclamation fix and an AOT helper lookup improvement.

### Other misc changes
- Added `#[forbid(unsafe_code)]` to 25 more crates.
- More `LIFETIME_BOUND` annotations on string/crypto APIs.
- Several test-only flake fixes and harness tweaks.
- Build/tooling tweaks, including ASAN instrumentation changes and baseline updates.
- Minor lint/format/internal enum and refactoring cleanups.
