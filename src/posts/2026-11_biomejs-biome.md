---
date: 2026-11-30
repo: biomejs/biome
period: monthly
slug: 2026-11
period_label: "November 2026"
size: L
title: "Biome’s November adds deep framework linting and MDX support"
excerpt: "Big month for Vue, React, Convex, and TanStack rules, plus MDX support, parser/formatter fixes, and major performance work."
commits: 439
---

### Framework-aware linting expands dramatically
Biome added a large wave of framework-specific rules across Vue, React, TanStack Query, Svelte, Astro, Tailwind, Playwright, and Convex. Highlights include stricter Vue template/component checks, React state mutation detection, TanStack Query correctness rules, Convex query/runtime guardrails, and broader test-rule coverage. Many of these landed with ESLint migration support and config/schema wiring, making them ready for adoption in real codebases.

### MDX becomes a first-class language
MDX support moved from partial parsing to end-to-end handling across parser, formatter, analyzer, and CLI integration. Biome now understands JSX tags, ESM blocks, expressions, and embedded JS more reliably, with related fixes for frontmatter, comment-only snippets, and host-document behavior. This is a major step for users working with docs sites and content-heavy repos.

### Type inference and control-flow analysis got much smarter
Several rounds of inference improvements made type-aware linting noticeably more precise. Biome expanded overload resolution, conditional-type evaluation, narrowing through aliases/properties/logical assignments, and destructuring-default handling. These changes improved rules like `useNullishCoalescing`, `noFloatingPromises`, `noMisusedPromises`, `noUnnecessaryConditions`, and `useExhaustiveSwitchCases`, reducing both false positives and false negatives.

### Performance work touched core traversal and plugin execution
The month included meaningful speedups in syntax walking, parser internals, batch mutation application, Tailwind parsing, query profiling, and CLI traversal. Biome also introduced new plugin runtime APIs, made plugin failures surface as real errors, and added trivia-aware diagnostics/query support for JavaScript plugins. Together, these changes improve both core lint performance and plugin ergonomics.

### Parser and formatter correctness improved across languages
A steady stream of fixes tightened Markdown, HTML, CSS/SCSS, Svelte, Astro, and JSON behavior. Notable improvements include better blockquote/list/code handling in Markdown, more stable HTML/Svelte comment and sibling formatting, safer CSS/SCSS parsing, more accurate JSON duplicate-key detection, and fixes for tricky embedded-language cases. Several source-action and autofix paths were also hardened to avoid corrupting nested structures.

### Other misc changes
- New rules and fixes for JS/TS style and correctness patterns, including `noAmd`, `noDuplicateIfBranches`, `useSetMethods`, `useNegativeIndex`, `noArrayReduce`, `noUntrustedSqliteInterpolation`, and more.
- CLI/reporting improvements such as cleaner filesystem diagnostics, path handling refactors, faster check/lint paths, and JUnit output that now includes formatting diagnostics.
- Publishing/release automation, dependency bumps, rule metadata refreshes, and assorted test/snapshot updates.
