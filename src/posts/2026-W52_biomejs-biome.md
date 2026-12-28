---
date: 2026-12-27
repo: biomejs/biome
period: weekly
slug: 2026-W52
period_label: "Dec 21–27, 2026"
size: L
title: "Biome adds new lint rules, security fixes, and daemon polish"
excerpt: "A week of new nursery rules, safer migrations, a refined nullish-coalescing fixer, and Windows daemon reliability fixes."
commits: 26
---

### Major linting improvements and new rules
Biome landed a sizable batch of nursery rules across JS, TS, HTML, JSX, and Vue. New checks include **`noArrayReverse`** for non-mutating array updates, **`noDuplicateLogicalOperands`** for repeated boolean operands, **`noMismatchedAccessorTypes`** for getter/setter type mismatches, **`useFormMethod`** for explicit form methods, **`useSvgViewBox`** for scalable SVGs, and **`useVueExpose`** for explicit Vue component exposure.

### Smarter autofixes and fewer false positives
The **`useNullishCoalescing`** rule was substantially expanded to recognize more nullish-check patterns, including optional chaining, bracket access, parentheses, and type assertions. Its fixer is now more conservative about calls, comments, and invalid rewrites. Biome also fixed **`useConsistentTypeDefinitions`** so type-alias-to-interface conversions preserve comments, and **`noAutofocus`** now correctly allows dialog/popover contexts.

### Security, CLI, and daemon reliability
`biome migrate eslint` and `biome migrate stylelint` were hardened to safely load quoted specifiers, removing a code-injection footgun and adding a `SECURITY.md` disclosure policy. Under the hood, the CLI traversal path was refactored into the workspace layer, while Windows daemon startup/shutdown was fixed to avoid duplicate server launches and lingering processes when editors disconnect.

### Performance and tooling
Analyzer rule matching now checks rule names before group names for a small performance win. The repo also saw routine dependency, workflow, and release-tooling refreshes, plus Tailwind sorting fixes that preserve separators in concatenated class strings.

### Other misc changes
- Release/changelog cleanup and changeset housekeeping
- CI workflow version bumps and coverage profile alignment
- Minor manifest, test, and localization updates
