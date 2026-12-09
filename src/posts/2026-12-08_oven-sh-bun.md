---
date: 2026-12-08
repo: oven-sh/bun
size: L
title: "Bun trims unsafe, AOT, and parser fixes"
excerpt: "Major refactors and API changes landed across codegen, AOT/FFI, test behavior, image encoding, fs promises, and HTTP/uWS internals."
commits: 18
authors: [dylan-conway, sosukesuzuki, Jarred-Sumner, robobun]
commit_authors: {"4d182be": dylan-conway, "ff812d4": dylan-conway, "2afc495": dylan-conway, "cd5f32e": dylan-conway, "f64c7a8": dylan-conway, "6d3f350": dylan-conway, "d6009bd": dylan-conway, "2152c77": dylan-conway, "408c1ad": sosukesuzuki, "f5e8f62": sosukesuzuki, "abe1995": dylan-conway, "15acd4b": sosukesuzuki, "81c4a35": robobun, "a32da52": sosukesuzuki}
---

### **Codegen stops rewriting literals in `src/js`** (4d182be)
The `src/js` preprocessor now avoids rewriting text inside template literals and regular expressions, fixing the source of two earlier bugs. This tightens code generation correctness around help text, plugin namespaces, and any future embedded literals that had been getting mangled.

### **Bun build no longer requires Perl** (ff812d4)
The build pipeline replaces the old Perl-based property-table generator with a TypeScript generator, removing Perl from the default build requirements. That lowers the barrier to building Bun and shifts the remaining Perl dependency to the optional local WebKit build path.

### **Unsafe FFI and pointer-heavy internals get removed** (2afc495)
This refactor deletes the remaining unsound `opaque_*` helpers and moves uWS responses, WebSockets, QUIC, and weak references onto borrowed or owned forms instead. It significantly reduces unsafe code and clarifies lifetimes at FFI boundaries, which should make these subsystems easier to reason about and safer to extend.

### **Resolver and BSS storage drop raw pointers** (cd5f32e)
Raw pointers were removed from the BSS lists and directory cache, replacing them with borrow-checked storage and shared references. That’s a substantial internal safety cleanup in core resolution and allocation paths, with the compiler now enforcing more of the invariants.

### **C++ exports and callbacks take slices instead of raw pointers** (f64c7a8)
Several Rust/C++ bridge points now pass borrowed slices instead of loose pointer-and-length pairs, so the borrow cannot outlive the call. This also updates the generated thunks and FFI helpers, reducing unsafe surface area in the AOT and runtime bridge.

### **Codegen and build graph are consolidated around one generator shape** (d6009bd)
The build system standardizes code generators on a single `readOptions()` / `writeOutputs()` flow and removes scratch-file-based bundling in parts of the build. It also speeds up edit loops by splitting expensive table work and makes codegen behavior more enforceable through source lints.

### **`bun bake --help` and AOT plugin namespace handling fixed** (6d3f350)
This corrects two cases where the `src/js` preprocessor had rewritten literal text: the `bun bake --help` output and the regex used for plugin namespaces under `--aot`. The result is that help text stays accurate and AOT programs accept the same namespace forms as runtime code.

### **`process.stdout._handle` now supports ref/unref/hasRef** (f5e8f62)
Bun now matches Node better for the common `_handle` pattern on `process.stdout` and `process.stderr`, adding the missing lifecycle methods. That removes a TypeError in existing code that expects those methods to be present.

### **`fs.promises` keeps `FileHandle` alive through async calls** (a32da52)
`readFile()`, `writeFile()`, and `appendFile()` now retain the passed `FileHandle` until the operation settles, preventing premature collection from closing the descriptor mid-call. This fixes a real lifetime bug that could make otherwise valid code fail intermittently.

### **`Bun.Image.jpeg()` adds `maxBytes`** (408c1ad)
JPEG encoding can now target a maximum byte size, automatically lowering quality until the output fits. The new option also avoids re-decoding the source on every retry, which matters for repeated size-fitting encodes.

### **`bun test` fixes thenable/done interaction and lost errors** (15acd4b)
The test runner now handles callbacks that take `done` without also treating returned thenables as promises to await, matching the intended lifecycle semantics. It also includes regression coverage for the lost-error path that previously let a run exit successfully despite an unhandled failure.

### Other misc changes
- CI concurrency tweak for test scheduling (2152c77)
- macOS `operator new` alignment fix for system libraries (81c4a35)
- `bun test` event-loop scheduling regression fix (abe1995)
- CLI/build docs updates for the Perl removal (ff812d4)
- Misc internal refactors and comment/test updates across AOT, sema, HTTP, and build scripts
