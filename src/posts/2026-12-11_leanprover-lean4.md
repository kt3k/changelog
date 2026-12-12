---
date: 2026-12-11
repo: leanprover/lean4
size: L
title: "Lean lands sandboxing, perf, and fix wave"
excerpt: "Big runtime verification, Lake sandboxing, and several correctness/perf fixes landed alongside API refactors and tactic/elaborator improvements."
commits: 36
authors: [Kha, nomeata, TwoFX, kmill, hargoniX, datokrat, mhuisi, wkrozowski, emerardd, arthur-adjedj]
commit_authors: {"6976672": Kha, "7688491": datokrat, "2a9c606": nomeata, "779e3be": Kha, "da87630": Kha, "13044a1": mhuisi, "3adc469": hargoniX, "b0a7648": wkrozowski, "a6eaa3b": Kha, "d79d964": Kha, "e0cc06f": Kha, "4cd3ea9": Kha, "ecd4861": emerardd, "b83d18c": Kha, "4cbda15": TwoFX, "c6cdbf2": Kha, "35a493c": arthur-adjedj, "c96e4de": kmill, "539afa1": Kha, "2e3d532": Kha, "76d08cf": TwoFX, "dff389d": Kha, "06afc9e": TwoFX, "29120ca": TwoFX, "7253bdc": nomeata}
---

**Big numbers get a runtime and proof overhaul** (2e3d532)
Lean’s big natural-number implementation was substantially strengthened: the runtime glue and proofs were reworked so verification no longer depends on step budgets, size hypotheses, or trusted glue. This is a major internal correctness upgrade for `Nat`/`Int` arithmetic and their runtime implementation.

**Lake commands that load workspaces now support sandboxing** (c6cdbf2)
A new `--sandbox` mode and `LAKE_SANDBOX=1` wrap workspace-loading Lake commands in the same containment model used by `lake check`. This reduces the risk of executing untrusted package code during config loading, script execution, or builds.

**Elaborator cancellation and incremental reuse were tightened** (e0cc06f, 4cd3ea9, 13044a1)
The language server now cancels outdated kernel-checking work sooner, reuses failed tactic results during incremental elaboration, and avoids forwarding truncated file-worker messages that could crash the server. Together these changes make editing large files more responsive and more robust.

**`collectAxioms` now handles unresolved imports and cycles more correctly** (6976672, d79d964)
`collectAxioms` now errors by default on unloaded imported bodies instead of silently spawning a separate collection process, and it no longer caches incomplete results inside dependency cycles. That makes axiom reporting more predictable and fixes under-reporting in cyclic dependency cases.

**`cases` and `sym =>` gained more expressive tactic support** (7688491, 2a9c606)
`cases` can now peel through one-field-structure constructors and projections, even when variables are wrapped in towers of those forms. Separately, `sym =>` can now use `refine`, which enables proof skeletons with holes under binders instead of only backward application.

**Pretty printing and delaboration were corrected and streamlined** (c96e4de, ecd4861, dff389d)
Several output bugs were fixed: free variables are now delaborated with `@` when needed, instance binders are preserved in later lambda binders, and `Sym.simp`’s function-extensionality proof now uses the correct universe level. These changes improve both printed term correctness and some pretty-printer performance.

**Runtime and compiler performance work landed across key paths** (779e3be, 3adc469, b83d18c, da87630, 7253bdc)
Startup and elaboration costs were trimmed by avoiding extra copies of builtin attribute tables, adding borrow annotations to exported functions, skipping specialization-cache imports, resolving duplicate declaration heads more directly, and avoiding an unnecessary beta-redex when reducing recursors. These are targeted throughput wins rather than user-visible feature changes.

**Public names and internal APIs were cleaned up or renamed** (b0a7648, 76d08cf, 06afc9e, 29120ca, 539afa1, 4cbda15, 35a493c, a6eaa3b)
A set of broader refactors and naming cleanups landed, including forwarded deprecated attributes, several `Nat`/`Char`/big-number namespace renames, moving big-number code into `Lean.Runtime`, and extracting `Prod.Lex` into its own file with a simpler definition. These are mostly API- and maintainability-oriented changes with some downstream breakage potential.

### Other misc changes
- Security hardening for Lake comparator execution.
- Fixes for `structure`/`class` metavariable checking and `elabAsElim` motive reduction.
- ByteArray mixed-width store aliasing fix.
- Minor stage0 updates and test/doc additions.
