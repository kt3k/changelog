---
date: 2026-12-20
repo: leanprover/lean4
period: weekly
slug: 2026-W51
period_label: "Dec 14–20, 2026"
size: L
title: "Lean 4 lands raw terms, async/runtime fixes, and big perf wins"
excerpt: "A week of major tooling and kernel work: raw terms, non-blocking process waits, stronger VCGen/match handling, and several core performance fixes."
commits: 96
---

### Major language and tooling additions
**Raw terms for fully explicit expression input** — Lean now supports `raw⟦ … ⟧`, plus `show_raw_term` and `#print raw`, to feed elaborated expressions directly without syntax expansion, namespace resolution, coercions, or typeclass search. This is a major new surface for generated code and tooling.
**Async process waiting becomes task-based** — `IO.Process.Child.exitCode` is now task-based and `Child.wait` no longer blocks a thread. This changes runtime behavior meaningfully: waiting now depends on a task manager and behaves differently during initialization and with zero worker threads.
**VCGen grows smarter and smaller obligations** — Verification-condition generation gained equation rewriting/simplification and better handling for dependent value specs, producing leaner goals and fixing previously rejected specs.

### Core kernel, elaboration, and theorem proving improvements
**Safer binder and instance handling** — Lean tightened shadowing checks for mutable variables, rejected problematic parenthesized binders that shadow locals, and added an option to refuse mistyped instance assignments during `isDefEq`-based synthesis. `dsimp` also gained a guarded rewrite path to avoid leaving mistyped instances behind.
**Kernel and reduction performance gains** — Several hot paths were optimized, including memoizing unit-like checks, caching negative ι-reduction results, reducing redundant traversals in `whnfCore`/`isDefEq`, and avoiding exponential blowups in shared-expression scans.
**Inductive and elimination fixes** — Large elimination, nested inductives, and `below`/`brecOn` handling were tightened, with follow-up fixes in tactics like `simp`, `contradiction`, `injection`, `grind`, and projection elaboration so they no longer assume constructors or helpers that may not exist.

### Match/do, iterators, and API cleanup
**`do`/`match` machinery gets more correct and scalable** — Nested `do` control-flow propagation was fixed, join-point registration stopped scaling quadratically, and matcher/split infrastructure moved further toward on-demand generation. These changes improve correctness and should help large `match`-heavy developments.
**Iterator and recursion APIs were cleaned up** — The well-founded/iterator naming was made more explicit and consistent, including broader `wf`/`rel` renaming and simplification of `WellFounded`/`Init.WF` internals.
**`Trans` and `Float` surfaces expanded** — `Trans` is now sort-polymorphic, and more libm-style `Float` functions were exposed to Lean programs.

### Runtime, Lake, and LSP fixes
**Import/codegen and runtime startup got faster and safer** — Imported extension state is now lazy, module initializers resolve through their defining module, interpreter caches persist across repeated native calls, and `lean_mark_mt` skips unnecessary marking work. Lake and the comparator/check pipeline also picked up fixes for postponed codegen, sandbox argument validation, private olean handling, and comparator extensibility.
**LSP and export interop improved** — Workspace edits now serialize optional document versions correctly, and `leanexport` now fails cleanly on missing constants instead of panicking.
**Async/runtime and platform fixes** — Program shutdown now preserves deliverable async results, Emscripten gained missing socket/process stubs, and several CI/test flakes were addressed.

### Other misc changes
**Miscellaneous maintenance and cleanup** — Renames and deprecations across `Std.WP`, iterator internals, and core datatypes; stage0 and bundled tool updates; small doc/help text fixes; and assorted CI adjustments and test updates.
