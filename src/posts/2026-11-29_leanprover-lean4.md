---
date: 2026-11-29
repo: leanprover/lean4
size: M
title: "Partial fixpoint flat-order API gets easier"
excerpt: "Lean4 now states `admissible_flatOrder` over `P b`, simplifying downstream flat CCPOs and adding a regression test for custom `Except`-based modules."
commits: 1
authors: [nomeata]
commit_authors: {"3e00134": nomeata}
---

**`admissible_flatOrder` now takes `P b` instead of `P (.mk b b)`** (3e00134)
This slightly sharpens the API so downstream code using a custom flat order can prove admissibility without reaching into `Init.Internal.Order.Basic`. It removes an awkward wrapper around the bottom element and makes `partial_fixpoint` easier to use with `Except`-style monads.

**Custom-module regression test for `partial_fixpoint` on `Except`** (3e00134)
A new test shows a downstream `module` defining its own flat `CCPO` instance for `Except String`, then using `admissible_flatOrder` and `partial_fixpoint` successfully. This guards the new formulation against regressions in modular setups.

### Other misc changes
- Updated `Option.admissible_eq_some` to use the new lemma shape.
- Small internal proof cleanup in `Init.Internal.Order.Basic`.
