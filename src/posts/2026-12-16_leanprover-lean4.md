---
date: 2026-12-16
repo: leanprover/lean4
size: L
title: "Sort-polymorphic Trans, safer let binders"
excerpt: "Lean 4 tightens binder parsing, makes `Trans` sort-polymorphic, and patches Emscripten/runtime and Lake sandbox edge cases."
commits: 5
authors: [sgraf812, Garmelon, algebraic-dev, Rob23oba, hargoniX]
commit_authors: {"fe8482e": sgraf812, "669cf0f": algebraic-dev, "308313e": Rob23oba, "78e59f3": hargoniX}
---

### **`let (x : T) := v` now errors when it shadows a local** (fe8482e)
Lean now rejects parenthesized binders like `let (x : T) := v` and `have (x : T) := v` when `x` is already a local variable, because the syntax actually introduces `this` and leaves the outer `x` in scope. The new diagnostic points users to remove the parentheses, and the check is covered in both ordinary terms and `do`-notation.

### **`Trans` is now sort-polymorphic** (308313e)
`Trans` has been generalized to live in `Sort` rather than only `Prop`, so transitivity instances can now be proposition-valued when their result type is in `Prop`. This unlocks downstream definitions like `IsTrans r` as an `abbrev` over `Trans r r r`, and updates core instances to match the new shape.

### **Emscripten gets missing uv stubs and a flaky echo test is deflaked** (669cf0f)
The runtime now provides the missing Emscripten-side stubs for several TCP/UDP socket operations, and `os_getpid`/`os_getppid` return real values instead of aborting under that build. The async echo-flush test was also adjusted to exercise a larger, chunked transfer so it better reproduces the Windows flush bug it guards against.

### **Lake sandbox/comparator now reject unsupported `-d`/`-f` combinations** (78e59f3)
Lake now errors earlier when sandboxed commands are paired with `--dir` or `--file`, since the sandbox cannot currently handle those options. The same compatibility check is reused by `comparator` and `check`, preventing confusing failures under the macOS sandbox.

### Other misc changes
- Version bumped for the next development cycle (#17251)
