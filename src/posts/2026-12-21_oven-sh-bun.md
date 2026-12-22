---
date: 2026-12-21
repo: oven-sh/bun
size: L
title: "Bun ships faster type-checking and key fixes"
excerpt: "Major `bun check` speedups plus fixes for FFI pointer lifetimes, AbortSignal.any GC behavior, build output, SQL, and WebKit crashes."
commits: 9
authors: [sosukesuzuki, Jarred-Sumner, alii, robobun]
commit_authors: {"17e422f": Jarred-Sumner, "4c10050": alii, "00feebc": sosukesuzuki, "987248b": sosukesuzuki, "4ecb524": sosukesuzuki, "26ff16b": sosukesuzuki, "29ebd88": robobun, "7bd3de1": sosukesuzuki}
---

### **`bun check` gets much faster and uses less memory** (17e422f)
The type checker was optimized across `src/sema`, delivering a reported 1.43× geometric-mean speedup over 18 projects with about 10% lower peak memory and unchanged output. This is a substantial performance win for large codebases that rely on `bun check`.

### **`bun:ffi` now keeps `ptr()` buffers alive safely** (987248b)
`ptr(buffer)` no longer leaves the underlying `TypedArray` free to be collected before the native call finishes. The fix adds runtime rooting and updates the API docs/types so pointer use matches the actual lifetime guarantees.

### **`AbortSignal.any()` now survives GC correctly** (4ecb524)
Signals created by `AbortSignal.any()` are now kept alive when they still need to observe aborts from their sources, including timeout-related cases. This closes a class of bugs where listeners and stream operations could silently stop receiving aborts after garbage collection.

### **`bun build` fixes a crash on mixed ES/CJS exports** (26ff16b)
The bundler now handles ES modules that also write to `exports` without crashing during AOT/load processing. That makes packages with mixed module patterns build correctly instead of failing when `bun build` encounters them.

### **`bun:sql` callbacks stay registered in isolated tests** (29ebd88)
Query callbacks are now stored on the realm that registered them, instead of being dropped too early under `--isolate=modules`. This fixes hanging SQL tests and keeps `bun:sql` adapters working across later test files.

### **Bundler keeps bare imports of misspelled builtins** (7bd3de1)
Bare imports like `import "node:typo"` are now preserved so they can throw at runtime, instead of being stripped as if they were harmless externals. This brings Bun in line with source semantics and other bundlers for unknown `node:`/`bun:` specifiers.

### **WebKit bump fixes compile aborts and typed-array `for...of` regressions** (00feebc)
Bun updates its WebKit dependency to pick up fixes for multi-threaded `bun compile` aborts and a slow `for...of` path over typed arrays. The accompanying tests lock in both the crash fix and the JavaScript behavior change.

### **Mordant false warning/leak diagnostics fixed** (4c10050)
The `mordant` UI diagnostics were corrected to avoid a false warning and a missed leak report, with updated expected stderr outputs. This improves the quality of internal tooling warnings rather than changing runtime behavior.

### Other misc changes
- Build/dependency refresh for WebKit and related hashes.
- Minor test/documentation updates around `bun:ffi`, bundler cases, SQL isolation, and Mordant diagnostics.
