---
date: 2026-12-13
repo: biomejs/biome
period: weekly
slug: 2026-W50
period_label: "Dec 7–13, 2026"
size: L
title: "Biome adds a wave of new lint rules and Svelte parity"
excerpt: "Major new nursery rules, safer autofixes, faster cycle checks, and big Svelte parser/formatter/lint improvements."
commits: 39
---

### Major lint expansion and safer fixes
**New nursery rules across JS, TS, package.json, and regexes** — Biome added several new rules, including `noUnsafeMemberAccess`, `useAwaitInsteadOfThen`, `usePackageJsonValidOs`, `usePromiseParamNames`, `useRegexIgnoreCase`, `useSetHas`, and `useConsistentGenericConstructors`, with config/migration support where needed.

**Autofixes got safer in more places** — Multiple fixes now guard against ASI hazards or correctness regressions, including `useExponentiationOperator`, `useObjectSpread`, `useUnicodeRegex`, and `noMisleadingCharacterClass`. One existing rule, `useShorthandFunctionType`, was reclassified as unsafe to better reflect its TypeScript impact.

**Linting correctness improved in core JS rules** — Duplicate object key/member detection now compares runtime property keys, `useRegexpExec` and `useDomNodeTextContent` got broader and less noisy coverage, and `noStaticElementInteractions` was refined for Vue-rendered components.

### Svelte and embedded-framework support took a big step forward
**Svelte moved much closer to full parity** — Parser, formatter, and linting support were expanded for valid Svelte syntax and real-world patterns like `{#each}` without items, store subscriptions, and `{#await}` destructuring.

**Embedded analysis is now more accurate** — Semantic resolution in Svelte components now handles block-local scope better, reducing false positives in unused/undeclared symbol rules and improving behavior around shadowing and stores.

**Vue, Astro, and HTML-ish rules were tuned** — Several framework-aware rules were updated to recognize slots, multiple `on:` handlers, Vue component patterns, and other embedded-language edge cases, reducing false positives while keeping full-support behavior intact.

### Performance, migration, and analyzer improvements
**`noImportCycles` and scan tracking got faster and more robust** — The linter now avoids extra work outside a file’s SCC, and the daemon keeps project scans alive correctly across concurrent editor sessions so analysis doesn’t disappear mid-workspace.

**Migration tooling handles more real-world ESLint configs** — Aliased flat-config plugins, promised JS configs, and cyclic config objects are now handled more gracefully during `biome migrate eslint`.

**Several lookup-heavy helpers were optimized** — CSS/ARIA/HTML matching paths switched to case-insensitive binary searches, cutting repeated lowercase allocations and improving hot-path performance.

### Other misc changes
**Markdown/YAML formatting and range support** — Range and format-on-type formatting paths were fixed for Markdown and YAML, with broader selection handling for partial formatting.

**GitHub Actions groundwork landed** — Biome added a GitHub Actions YAML deserializer plus a new `github` rule domain, paving the way for future workflow analysis.

**Cleanup and maintenance** — Parser scaffolding cleanup, fuzzing workspace removal, benchmark fixture updates, release workflow fixes, and dependency/lockfile bumps rounded out the week.
