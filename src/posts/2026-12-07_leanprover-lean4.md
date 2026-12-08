---
date: 2026-12-07
repo: leanprover/lean4
size: L
title: "Lean4 gets faster, safer, and more exact"
excerpt: "Major export-reader rewrite, specialization-cache fix, macOS sandboxing, and several runtime/perf improvements land together."
commits: 17
authors: [hargoniX, Kha, nomeata, Rob23oba, TwoFX, Garmelon, marcelolynch]
commit_authors: {"6a569bd": hargoniX, "b917a12": nomeata, "fd7b5c7": hargoniX, "533c87d": Kha, "77575ae": Kha, "47885f9": nomeata, "c35dc5d": hargoniX, "6ab81a8": Kha, "5ec2bd0": hargoniX}
---

### **Verified export reader replaces line parsing** (b917a12)
`LeanExport.parseStream` was rewritten around a proved byte scanner, tightening accepted input and improving diagnostics with line numbers for malformed exports. The change also claims a large instruction-count reduction when reading exports, and it ships with extensive verification and regression tests.

### **`lake check` and `lake comparator` now sandbox on macOS** (6ab81a8)
Lake’s challenge runner now supports Seatbelt on macOS in addition to `bwrap` on Linux, so adversarial builds are sandboxed across both major platforms. The sandbox model is expanded and clarified, which matters for keeping exported checks isolated from the host system.

### **Specialization cache keys no longer alias distinct call sites** (6a569bd)
The LCNF specialization cache now includes a more accurate key, preventing incorrect sharing of specializations across different call sites. This fixes a correctness bug that could produce the wrong specialized code in cases with partially specialized arguments.

### **`lake check` exports all constants by default** (fd7b5c7)
`dumpEnv` now includes internal constants unless the caller explicitly filters them, aligning export behavior with the expectation that the caller decides what to omit. The export path also stops treating `partial` declarations as ordinary safe declarations, closing a gap in what gets serialized.

### **ByteArray gains `replicate`, `shrink`, and 32-bit LE accessors** (533c87d, 77575ae)
`ByteArray` now has constructors/mutators for filling, shrinking, and reading/writing little-endian `UInt32` values at arbitrary offsets. These are practical API additions with runtime support, and the latter also improves low-level access efficiency.

### **Copy-slice and specialization performance regressions are addressed** (c35dc5d, 47885f9, 5ec2bd0)
`ByteArray.copySlice` now clamps oversized `Nat` offsets instead of aborting on bignums, and comparator/kernel checks release freed memory earlier. Separately, `getFunInfo` and the unused-section-variable linter now traverse shared expressions linearly instead of exponentially, fixing a serious elaboration-time blowup.

### Other misc changes
- Upgrade to mimalloc 3.6.1, with an added `assert.h` shim
- Persist lint logs without absolute source paths
- Cache uploads gain a no-overwrite mode and CLI flag
- Move some tests and string parsing internals; add benchmarks
- Update bundled external tools
- Add a new deriving framework
- Various test additions and maintenance updates
