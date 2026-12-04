---
date: 2026-12-03
repo: leanprover/lean4
size: L
title: "Induction, LSP docs, and compiler fixes"
excerpt: "Big induction/tactic upgrade, safer completion JSON, richer server protocol docs, plus compiler and Lake changes around sorry tracking and build flow."
commits: 7
authors: [mhuisi, Kha, Garmelon, datokrat, hargoniX]
commit_authors: {"89f7d2b": Garmelon, "95d1c02": datokrat, "cd1830d": mhuisi, "b690c4e": mhuisi, "baa3691": Kha, "d32dcc5": Kha, "16f27fe": hargoniX}
---

**Induction now handles wrapped variables in more cases** (95d1c02)
`induction` can now recognize targets wrapped in one-field constructors and projections, including towers of such wrappers, instead of requiring a bare variable in those positions. The change also improves the infoview shown right before `induction`, and adds dedicated infrastructure for the reparametrization step.

**A richer server protocol overview documents real LSP behavior** (cd1830d)
`ProtocolOverview.lean` was expanded to cover more of Lean's language-server deviations and edge cases, including formatting, closed-file request handling, `$/lean/waitForILeans` details, and worker crash restart/error behavior. This is useful both as documentation and as a more accurate reference for client integrations.

**Fast completion serialization now escapes JSON correctly** (b690c4e)
The language server's fast completion path now escapes `InsertReplaceEdit.newText` with `Json.renderString`, fixing invalid JSON when completion text contains quotes, backslashes, or control characters. A regression test covers the compressed completion output end-to-end.

**Axioms are now collected on demand from imported compiled code** (baa3691)
`#print axioms` and related machinery no longer need `.olean` files to store axiom data for imported declarations; instead, Lean can collect that information on demand from recorded compiler metadata. This keeps downstream modules from rebuilding just because a proof started or stopped using an axiom, while preserving `#eval`'s refusal to run code that depends on `sorry`.

**Lake no longer blocks elaboration on plain-import IR jobs** (d32dcc5)
Lake gained a separate elaboration-only import facet so modules that postpone code generation can avoid waiting on the IR of plain imports. That removes unnecessary serialization in the build graph and should improve parallelism for affected projects.

**EPR sort encoding was refactored around generic segments** (16f27fe)
The BitVec-based EPR encoder was reworked to model each sort as a set of generic segments, each responsible for part of the elements and their proofs. This is a major internal refactor that lays groundwork for extending the encoding beyond simple constants.

### Other misc changes
- Release script updates for downstream bumping and repository maintenance (89f7d2b).
