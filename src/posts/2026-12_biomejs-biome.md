---
date: 2026-12-31
repo: biomejs/biome
period: monthly
slug: 2026-12
period_label: "December 2026"
size: L
title: "Biome lands a month of rule expansion, safety fixes, and perf wins"
excerpt: "Major new lint coverage across JS, CSS, HTML, Vue, Svelte, GitHub Actions, plus safer autofixes, parser/formatter fixes, and key performance work."
commits: 150
---

### Major lint coverage expands across the ecosystem
Biome spent the month adding a large wave of nursery rules across JavaScript, TypeScript, CSS, HTML, Vue, Svelte, YAML, and GitHub Actions. New checks covered safer async patterns (`useAwaitInsteadOfThen`, `useAsyncPromiseFunction`), collection and array usage (`noCollectionBracketAccess`, `useSetHas`, `noArrayReverse`), correctness issues (`noUnsafeMemberAccess`, `noDuplicateLogicalOperands`, `noMismatchedAccessorTypes`), and workflow hygiene (`useGithubActionsWorkflowName`, `useGithubActionsWorkflowStepName`, `useGithubActionsWorkflowJobName`, wildcard permissions). CSS also gained rules for unknown at-rule descriptors and invalid media feature values, while HTML/Vue/Svelte got new accessibility and framework-specific rules like `useFormMethod`, `useSvgViewBox`, `useVueExpose`, and `noSolidEarlyReturn`.

### Formatter, parser, and embedded-language support got much stronger
The formatter saw several quality-of-life improvements, including flatter type alias unions when they fit, better sequence-expression formatting to match Prettier, smarter SCSS statement wrapping, and safer handling of broken CSS input. Parser and semantic-model work also landed across JS, CSS, Astro, Svelte, Vue, and YAML, with notable fixes for stray CSS tokens, nested destructuring, Svelte embedded scopes, GitHub Actions workflow analysis, and more accurate class/selector matching. Biome also continued wiring embedded support through its shared semantic infrastructure, especially for Astro and Svelte.

### Autofixes became safer and more conservative
A recurring theme this month was making fixes less likely to change behavior accidentally. Several rules now avoid ASI hazards by inserting semicolons when needed, `useUnicodeRegex` and related regex rules became more conservative about auto-applying the `u` flag, `useArrowFunction` now skips cases that depend on prototypes or would delete reachable code, and `useConsistentTypeDefinitions` preserves comments during rewrites. Other fixes improved `noNullishCoalescing`, `useObjectSpread`, `useShorthandFunctionType`, and `noUselessEscapeInString`, reducing false positives and unsafe suggestions.

### Performance, stability, and tooling were tightened
Biome made meaningful internal performance and reliability improvements: faster analyzer rule matching, lower-memory diagnostics, buffered console output, shared source text in diagnostics, quicker TypeScript stripping, and better `noImportCycles` behavior on large graphs. The daemon and CLI also got notable fixes, including project-scan tracking, Windows daemon startup/cleanup corrections, and a safer `biome migrate` loader that closes a code-injection footgun while adding SECURITY.md. WASM bundles were slimmed, and config handling was refactored so inline config and JS API behavior are more predictable.

### Other misc changes
- Refreshed dependencies and lockfiles throughout the repo, including Prettier, TypeScript, `@changesets/cli`, and security-related bumps.
- Expanded migration support, generated metadata, docs, fixtures, and snapshots for the new rules and fixes.
- Cleaned up release automation, parser test scaffolding, and assorted internal refactors.
