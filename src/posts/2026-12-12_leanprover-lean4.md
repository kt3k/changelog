---
date: 2026-12-12
repo: leanprover/lean4
size: L
title: "Lean gets sort-polymorphism, sturdier tools"
excerpt: "Sort-polymorphic pairs, ext/quotient/kernel fixes, and Lake improvements for caches and glob ordering."
commits: 12
authors: [arthur-adjedj, tydeu, nomeata, TwoFX, kmill]
commit_authors: {"2ee0c44": arthur-adjedj, "8e5ab06": nomeata, "4b1b340": arthur-adjedj, "0acf497": kmill, "664e289": tydeu, "83b301d": tydeu, "e914f56": tydeu}
---

### **Sort-polymorphic `PProd` and `PSigma`** (2ee0c44)
`PProd` and `PSigma` now live in `Sort (max u v)` instead of always forcing an extra `1` in the universe level. This removes the old bootstrap universe-check workaround and makes these core dependent pair types more flexible across universes.

### **`ext` no longer leaves metavariables behind** (0acf497)
The `ext` tactic was tightened so it only applies extensionality lemmas when they are actually compatible with the goal, and it now handles recursive ext application through a dedicated stateful flow. This fixes a class of unassigned-mvar bugs and makes failures more informative when no ext theorem applies.

### **Kernel replay now handles quotient constants as a unit** (8e5ab06)
`Kernel.Environment.replay` and `leanchecker` now treat `Quot`, `Quot.mk`, `Quot.lift`, and `Quot.ind` consistently, matching the kernel’s behavior when quotient constants are introduced together. This fixes `--from-export` replay failures for declarations that use quotient APIs without mentioning `Quot` syntactically.

### **Nested inductives preserve binder info correctly** (4b1b340)
The kernel and size-of generation now compare nested occurrences with binder information intact, instead of accidentally conflating structurally similar binders. This fixes a rare type-checking bug and prevents malformed `sizeOf_*_eq` lemmas for nested inductives.

### **Lake cache commands gain bounded parallel transfers** (e914f56)
Lake cache operations now accept `--max-transfers`, with a shared default wired through CLI help, options, and build context. The new knob controls artifact download/upload concurrency, which matters for performance and avoiding descriptor-limit issues on platforms like macOS.

### **Lake cache parsing is more robust and linear** (83b301d)
`parseCacheEntry` was reworked to mutate the cache map linearly while parsing JSONL input. This improves performance on large mappings files and keeps malformed lines from derailing otherwise valid entries.

### **Lake globbed module discovery is now deterministic** (664e289)
Modules discovered through globs are sorted by name before being returned, so build and query results no longer depend on filesystem enumeration order. That removes a platform-specific source of nondeterminism in `lake`.

### Other misc changes
- Stage0 updates (2 commits)
- Bundled tool updates (`con-leche`, `con-ron`)
- Missing-docs linter now skips deprecated declarations
- Various test updates and bootstrap flag removals
