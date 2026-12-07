---
date: 2026-12-06
repo: leanprover/lean4
size: M
title: "Projection regression fix in elaboration"
excerpt: "Lean4 restores the intended projection validity check, fixing a regression that caused spurious errors with universe metavariables."
commits: 1
authors: [arthur-adjedj]
commit_authors: {"835f356": arthur-adjedj}
---

### **Fix projection validity check for translated recursors** (835f356)
`mkProjUsingRec` now checks only the projection actually being translated, instead of validating earlier projections too. That restores the pre-#16984 behavior and fixes a regression where elaboration could raise `lean.projNonPropFromProp` unexpectedly in the presence of universe metavariables.

### Other misc changes
- Updated the invalid projection test to match the corrected elaboration behavior.
