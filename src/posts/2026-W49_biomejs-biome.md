---
date: 2026-12-06
repo: biomejs/biome
period: weekly
slug: 2026-W49
period_label: "Nov 30 – Dec 6, 2026"
size: L
title: "Biome expands Convex linting and steadies formatter/parser"
excerpt: "A week of major Convex lint coverage, several new quality rules, and fixes across the formatter, CSS parser, and semantic infrastructure."
commits: 44
---

### Convex support gets a big linting boost
**Six new Convex nursery rules** landed to enforce safer framework usage: require `args` validators, prefer explicit table IDs, avoid legacy function registration syntax, block `.collect()` in queries, disallow time/random reads in cached queries, and catch wrong-runtime imports.

### More lint rules for correctness and consistency
**New rules for error, collection, and return handling** added checks for custom error definitions, bracket access on `Map`/`Set`-like collections, negated comparisons, and mixed bare/value returns. The week also tightened `useRegexpExec` to catch nullable optional-chaining `match()` calls.

### Formatter, parser, and fixer quality improved
**Formatting and autofix fixes** made output safer and more polished: literal key rewrites now escape quotes correctly, unified type signatures parenthesize function types, type-alias unions stay flat when they fit, and markdown formatting preserves tricky embedded content and whitespace. CSS parsing also stopped panicking on malformed `@layer` input.

### Infrastructure and semantic model work
**Astro semantics were refactored** onto shared embedded infrastructure, reworking how snippets, scopes, references, and bindings are modeled to better support cross-language semantic features. Baseline CSS data was also refreshed, and indexing now works correctly even when projects sit under scanner-ignored directories.

### Other misc changes
- Tailwind parsing fixed for dashed function names.
- Several autofix/lint edge cases were tightened across existing rules.
- Dependency, CI, docs, tests, snapshots, and release-automation updates.
