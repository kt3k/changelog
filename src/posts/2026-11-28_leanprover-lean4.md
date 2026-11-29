---
date: 2026-11-28
repo: leanprover/lean4
size: M
title: "Windows-safe `.olean` read failure cleanup"
excerpt: "Lean 4 now releases mapped `.olean` buffers when read/validation fails, fixing a Windows file-locking leak on truncated files."
commits: 1
authors: [Kha]
commit_authors: {"80362ee": Kha}
---

### **Release mapped buffers on `.olean` read failure** (80362ee)
`CompactedRegion.read` now frees the file mapping/copy if framing checks or `region_reader::read` throw, instead of leaving the buffer alive. This fixes a Windows-specific leak where a rejected `.olean` could stay locked and block overwrite/delete operations, especially for truncated files.

### Other misc changes
- Updated the truncated `.olean` test to cover the cleanup path.
