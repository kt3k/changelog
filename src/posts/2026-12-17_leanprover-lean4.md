---
date: 2026-12-17
repo: leanprover/lean4
size: L
title: "Lean adds async processes and stronger matching"
excerpt: "Major IO process changes land alongside match equation/perf work, a new mistyped-instance guard, and several VCGen improvements."
commits: 19
authors: [TwoFX, nomeata, sgraf812, datokrat, Vtec234]
commit_authors: {"a0e41d6": Vtec234, "8a7c28f": TwoFX, "9c933b3": sgraf812, "d16d0ef": TwoFX, "1b373a1": TwoFX, "b35dd0d": datokrat, "f04246c": TwoFX, "0973a99": sgraf812, "9f2e679": datokrat, "451ec3e": nomeata, "90dd1d2": TwoFX, "e41827a": nomeata, "95bb371": datokrat, "c8f509d": nomeata, "f06413f": nomeata, "9afc056": nomeata}
---

**Async child process waiting becomes non-blocking** (8a7c28f)
Lean now exposes `IO.Process.Child.exitCode` as a task-based API and rewires `Child.wait` to use it. Waiting no longer blocks a thread, but it now requires a task manager and can panic in `initialize` blocks or with `LEAN_NUM_THREADS=0`, so this is a meaningful runtime behavior change.

**VCGen now handles dependent value specs** (0973a99)
`vcgen` can now apply specs whose `WP` instance depends on the program’s value type, instead of rejecting them as “No spec applicable.” The new normalization step aligns the goal’s value type with the spec’s `WP`-fixed out parameter, which fixes cases like `readReg r : M (T r)`.

**Lean can now reject mistyped instance assignments** (9f2e679)
A new option, `backward.isDefEq.preventMistypedInstances`, tightens type checking for instance assignments at `.instances` transparency. This is off by default, but when enabled it helps prevent Lean from silently accepting instances whose inferred type doesn’t match the metavariable’s expected type.

**`match`/`split` machinery is pushed further toward on-demand generation** (e41827a, c8f509d, 451ec3e)
The matcher infrastructure now separates splitters from equation theorems more aggressively and generates match equations one alternative at a time. Combined with the `simp` and discrimination-tree changes, this should reduce unnecessary theorem generation and speed up large `match`-heavy developments.

**`casesOn` is now constructed in Lean rather than C++** (f06413f)
The auxiliary `casesOn` construction was ported from the runtime C++ implementation to Lean. The generated declarations stay essentially the same, but this removes another chunk of hand-written runtime construction code and keeps the implementation in the Lean metaprogramming layer.

**More `Float` math functions are available** (90dd1d2)
Lean adds `Float.signBit`, `expm1`, `hypot`, `erf`, `erfc`, `gamma`, `trunc`, `fmod`, `remainder`, `nextAfter`, and `copySign`. This expands the standard library’s floating-point surface area for users who need direct access to C libm-style operations.

### Other misc changes
- Preserved Lean code-block info strings in Verso Markdown output (a0e41d6)
- Renamed several `Std.WP.Triple` lemmas; old names remain deprecated aliases (9c933b3)
- Renamed internal `le`/`lt` definitions to `LE`/`LT` across core datatypes (d16d0ef)
- Renamed `IteratorLoop.rel` to `IteratorLoop.Rel` (f04246c)
- Temporarily disabled the `con-leche` CI check (1b373a1)
- Preparations for stricter instance-type checks and bootstrapping support (b35dd0d, 95bb371)
- Updated bundled tools / stage0 and minor build wiring (e3861d9, 9afc056)
