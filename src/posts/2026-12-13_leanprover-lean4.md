---
date: 2026-12-13
repo: leanprover/lean4
size: L
title: "Lean fixes split hints and unit universe shift"
excerpt: "New split guidance for conjunction goals, a refuting-match bugfix, and a broad PUnit/SUnit universe change landed today."
commits: 6
authors: [nomeata, arthur-adjedj]
commit_authors: {"345a0df": nomeata, "c3e7522": arthur-adjedj, "eb6da6e": nomeata}
---

**`split` now suggests `constructor` for conjunction/structure goals** (345a0df)
When `split` fails on a goal that is a conjunction, pair, or structure, the hint now points to `constructor` instead of `cases`. That makes the fallback advice match the actual goal context and avoids steering users toward the wrong tactic.

**Refuting inductive-family matches no longer hit loose-bvar panics** (eb6da6e)
The matcher now instantiates constructor types before checking whether an inductive family discriminant is refutable, fixing regressions where `nofun`, `nomatch`, and omitted-case `match`es could fail or panic on parameter-dependent families like `Fin`. This closes an `unknown goal`/`loose bvar in expression` class of failures.

**`PUnit` moved to `Type u`, with new `SUnit` for `Sort u` use cases** (c3e7522)
`PUnit` is now universe-polymorphic in `Type u`, and a new `SUnit : Sort u` fills the old “inhabited sort” role for metaprogramming and auxiliary constructions. This is a foundational type-theory change that ripples through elaboration, metavariable utilities, and tests in preparation for later eta-for-unit removal.

### Other misc changes
- Bundled tool updates for con-leche and con-ron (1 commit)
- Stage0 refresh (1 commit)
- Prep work for eta-for-unit removal and related internal adjustments (1 commit)
