---
date: 2026-12-15
repo: oven-sh/bun
size: L
title: "Bun adds AOT, QUIC, and hardening work"
excerpt: "Major compiler/runtime upgrades landed alongside QUIC safety fixes, hardened arm64 support, and several install/bundler correctness fixes."
commits: 35
authors: [alii, sosukesuzuki, dylan-conway, robobun, Jarred-Sumner]
commit_authors: {"3989979": dylan-conway, "720eb2e": dylan-conway, "7a665d4": robobun, "0def06a": dylan-conway, "5569bb0": dylan-conway, "c432405": Jarred-Sumner, "dc57253": robobun, "543c02a": robobun, "7b9fa63": alii, "835db4a": alii, "bb12787": sosukesuzuki, "3a004a9": alii, "1d5f31b": alii, "734fb90": sosukesuzuki, "dd62c6e": sosukesuzuki, "c016458": sosukesuzuki, "2ed4bb1": sosukesuzuki, "86b16e9": sosukesuzuki, "da71d14": sosukesuzuki, "5d7034d": alii, "fa489ee": Jarred-Sumner, "e43de73": alii, "1344db1": alii, "cce347f": sosukesuzuki, "0600c20": sosukesuzuki, "c11bfdf": sosukesuzuki, "b4903e8": sosukesuzuki, "32d53ea": dylan-conway, "dd28a63": dylan-conway, "a0d0091": dylan-conway, "60d2c07": alii, "60cfcc4": alii, "3dd8430": alii, "3fdd451": alii}
---

### **Install refactor replaces invalid IDs with typed optional IDs** (835db4a)
Bun’s installer was reworked around typed IDs and options instead of sentinel `invalid_package_id` values. This is a broad internal cleanup that touches lockfile trees, package resolution, and many install paths, reducing a whole class of “magic ID” bugs.

### **Bun gains branch protection support on Linux arm64** (3989979)
Hardened arm64 builds now emit BTI-enabled code and set up executable memory accordingly. That raises the bar against control-flow hijacking on supported Linux arm64 systems and changes the build pipeline to track the new BTI script.

### **AOT gets better bundled-code support and faster startup paths** (c432405)
The AOT compiler now understands more kinds of bundled wrappers, handles top-level one-time assignments as constants, and trims startup work from compiled programs. That directly improves `bun build --compile --aot` for real-world bundles and can shrink `--trim` output.

### **WebAssembly source-phase imports are now supported** (543c02a)
Bun added `import source` / `import.source()` handling for WebAssembly across the parser, AOT loader, and bundler. This unblocks a newer import phase in the module system and tightens compatibility with wasm tooling.

### **node:quic now owns JS-shared memory safely** (0def06a)
The QUIC endpoint/session/stream stack stopped borrowing raw pointers into ArrayBuffers and now owns the underlying memory. That removes a large amount of unsafe pointer handling and makes the JS/native boundary much harder to misuse.

### **QUIC session tickets and lsquic behavior were patched** (5569bb0)
Session-ticket handling in `node:quic` was updated, and five targeted lsquic patches were added. This should make QUIC connection resumption and SNI-related behavior more reliable without changing the lsquic version pin.

### **HTTP/3 fetch redirect and Alt-Svc handling were fixed** (c11bfdf)
`fetch` over HTTP/3 now properly stops redirect bodies and replaces stale Alt-Svc alternatives instead of reusing them until expiry. That closes connection leaks and fixes cases where Bun would keep choosing an obsolete HTTP/3 route.

### **Bundler now correctly runs wrapped IIFE entry points** (734fb90)
With `--format=iife`, Bun now actually invokes bundled CommonJS or wrapped ESM entry points instead of emitting code that never runs. This fixes a clear correctness bug where builds succeeded but produced dead output.

### **HTML bundling now executes wrapped page scripts** (dd62c6e)
When an HTML page’s script is bundled into a wrapper, Bun now ensures that wrapper gets executed. This fixes pages whose bundled scripts were present in the output but never ran, especially in cases involving `require()`.

### **bun check closes gaps with tsc and incremental mode** (fa489ee)
Type-checking was tightened to eliminate false errors and stale incremental results seen in real repositories and adversarial cases. That makes `bun check` more trustworthy both for correctness and for incremental workflows.

### **React Compiler constant folding now matches JavaScript semantics** (c016458)
Several numeric folding cases were corrected so the compiler matches actual JavaScript behavior for edge cases like `NaN`, `-0`, and overflow-ish bitwise conversions. That avoids miscompilations in optimized React code.

### **bun:test matcher semantics were corrected for numeric predicates** (86b16e9, da71d14)
`toBePositive()` / `toBeNegative()` now test the sign directly instead of rounding first, and `toBeInteger()` now follows `Number.isInteger()` semantics. These are small but important fixes for test expectations that previously disagreed with JavaScript.

### Other misc changes
- `process.versions.llhttp` updated to 9.4.4; parser test added (7a665d4)
- `node:path` win32 normalization/prefix fixes (dc57253, 2ed4bb1)
- More exports switched from raw pointers to slices/typed handles (dd28a63)
- More internal refactors around value binding, map usage, and formatting (5d7034d, 60cfcc4, e43de73, 60d2c07, 1344db1, 3fdd451, 1d5f31b, 3a004a9, 7b9fa63, bb12787, cce347f, a0d0091, 32d53ea, 0600c20, b4903e8, 3dd8430, 720eb2e)
