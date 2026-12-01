---
date: 2026-11-30
repo: leanprover/lean4
size: L
title: "Lean sharpens parsing, fixpoint, and checker replay"
excerpt: "Kernel and elaborator changes add stronger induction support, fix a sym apply goal bug, tighten replay safety, and tweak parser precedence."
commits: 10
authors: [nomeata, Garmelon, tydeu, mhuisi, arthur-adjedj, Kha, leodemoura]
commit_authors: {"6079107": tydeu, "fe98208": mhuisi, "c2da3c8": arthur-adjedj, "a40849e": nomeata, "ff05833": nomeata, "fd149e0": leodemoura}
---

**Stronger `partial_fixpoint` induction steps** (a40849e)
The generated induction principles now let each step assume the approximation is below the defined function, which makes recursive proofs more usable. The elaborator was updated to thread these new hypotheses through `partial_fixpoint` codegen.

**`sym => apply` now returns undetermined arguments as goals** (fd149e0)
Backward application no longer leaves hidden metavariables unresolved when theorem arguments are still unknown. This fixes a class of stuck proofs by surfacing those arguments as explicit goals instead of silently assigning them away.

**Kernel replay now rejects unsafe constructors/recursors of safe inductives** (ff05833)
`Kernel.Environment.replay` now drops unsafe and partial constants from the replayed map before comparison, so forged stored content can’t slip through for safe inductives. This closes a checker soundness gap and aligns replay with what the kernel actually generates.

**Unit-like eta criteria now cover more structures and pi-types** (c2da3c8)
The kernel’s unit-like check was generalized to recognize dependent arrows whose codomain is unit-like, and structures whose fields are all unit-like or proof-irrelevant. This broadens eta-related definitional equality, with regression tests added for the new cases.

**Parser precedence for dedented `if let` was tightened** (fe98208)
`termIfLet` now has `default+1` priority so it wins ties against the `let`-condition parsing path when the value expression dedents. That avoids ambiguous parses/choice nodes for `if let ... then ... else ...` in edge cases.

**`BuildTrace.inputs` switched to a reversed `List`** (6079107)
Lake’s build trace inputs are now stored as a reversed list so `mix` is O(1) instead of repeatedly copying arrays across threads. Serialization reverses the order back, preserving output format while reducing no-op build overhead.

### Other misc changes
- Added a weekly workflow and `script/update-tools.py` to auto-bump bundled external tools, plus a manual bundled-tools update commit.
- Temporarily disabled bundled `lean4lean` and `nanoda` checker runs/pins while they catch up with the kernel renovation.
- Stage-0 native initializer lookup now handles all modules to avoid duplicate `[init]` execution in stage-1 builds.
- Misc test and CI updates accompanying the above changes.
