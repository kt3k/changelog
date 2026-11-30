---
date: 2026-11-29
repo: biomejs/biome
period: weekly
slug: 2026-W48
period_label: "Nov 23–29, 2026"
size: L
title: "Biome expands lint coverage and speeds up CLI traversal"
excerpt: "Major MDX support, lots of new lint rules, faster file traversal, plus parser, formatter, and reporter fixes across the week."
commits: 67
---

### MDX becomes a first-class language
Biome’s MDX support expanded across the parser, formatter, analyzer, and CLI, enabled behind the `lang_mdx` feature. This unlocks real formatting and linting for MDX documents, including JSX/tag snippets and embedded JS behavior, instead of treating them as plain Markdown/JS.

### Lint coverage grows across many domains
The biggest theme of the week was a large wave of new nursery and project rules. Biome added rules for plugin authors (`biomePlugin`), module correctness (`noDuplicateExports`, `noUselessReExportAll`), control-flow and style (`useElseIf`, `noDuplicateIfBranches`, `noTailwindLegacyImportant`), collections and array patterns (`useSetMethods`, `useNegativeIndex`, `noArrayReduce`), plus Convex- and Vue-specific checks. Several existing rules were also refined to reduce false positives, including `useNullishCoalescing`, `useErrorCause`, `noUnnecessaryConditions`, `noFloatingPromises`, and `noMisusedPromises`.

### Performance work landed in the CLI and formatter
Biome’s file crawler was optimized to evaluate and handle files during traversal, skipping redundant ignore checks and reportedly improving `check`/`lint`/`format` throughput by roughly 14%–18%. Alongside that, formatter and core memory work landed, including syntax-kind handling tweaks, a memory reduction pass in workspace handling, and internal cleanup around generated debug code.

### Parser and formatter correctness fixes
The week also brought several output-stability fixes: Markdown list indentation now respects `indentWidth`, quoted fenced code and list endings parse correctly, CSS nested functional pseudos no longer double-indent, and the JS formatter improves logical-expression flattening. On the analysis side, top-level suppressions now work after MDX comment-only snippets, JSON duplicate-key detection now unescapes member names, and Playwright/Astro/Solid edge cases were corrected.

### CLI and reporting improvements
Biome’s JUnit reporter now includes formatting diagnostics and groups test cases per file, improving downstream CI consumption. There were also smaller CLI and workflow updates, including faster CI parallelization and musl binary relocation tweaks.

### Other misc changes
- Svelte `{#each}` parsing and embed/binding fixes
- EditorConfig negative-range matching fix
- Import-attribute and `useImportType` fixups for mixed imports
- SPDX `+` license expressions now handled correctly
- Dependency bumps, schema/config plumbing, snapshots, and test updates
