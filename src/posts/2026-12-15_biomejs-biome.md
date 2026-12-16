---
date: 2026-12-15
repo: biomejs/biome
size: L
title: "Biome adds four new lint rules"
excerpt: "Major linting expansion: four new nursery rules landed, plus CSS fixes for SCSS nesting, mixins, and escape handling."
commits: 10
authors: [dyc3, vibbix]
commit_authors: {"f634a7c": dyc3, "ba89673": vibbix, "47b5d28": dyc3, "f22bdd2": dyc3, "4152d29": dyc3, "cc0d7a8": dyc3, "dc81fe0": vibbix, "1bb1722": vibbix, "41ae46b": dyc3}
---

**Add `noDeclarationsBeforeEarlyExit` for unreachable pre-exit declarations** (47b5d28)
This new nursery rule flags `let`/`const` declarations that appear before an early `return`, `throw`, `break`, `continue`, or `process.exit()` when the value is only used after that exit. It also wires the rule into config, diagnostics, and ESLint migration support.

**Add `useAsyncPromiseFunction` to require async Promise-returning functions** (f22bdd2)
Biome now ships a type-aware nursery rule that reports functions returning a Promise without being marked `async`. The implementation also updates typed analysis helpers and migration/config plumbing so the rule can be enabled and mapped from ESLint equivalents.

**Add `noExcessiveNestedCalls` to cap call nesting depth** (4152d29)
This new rule warns when function calls are nested too deeply inside other call arguments, with a configurable `max` threshold defaulting to 3. It broadens Biome's complexity checks and includes coverage for JS, JSX, and type-specific cases.

**Add `noMisleadingLineBreaks` for statement-breaking line breaks** (cc0d7a8)
Biome now detects line breaks that visually suggest a statement ended, but actually continue the expression. The rule is integrated across configuration, diagnostics, and workspace schema, making it available to users and ESLint migrations.

**Fix CSS duplicate-property checks for SCSS nesting and mixins** (ba89673, 1bb1722)
`noDuplicateProperties` and `noDuplicateCustomProperties` now correctly walk SCSS nested property syntax and mixin/include bodies, so duplicate declarations are caught where Sass actually merges them. The CSS lint also avoids false positives for Tailwind fallback utilities and CSS Modules `composes`, improving real-world signal.

**Fix useless-escape reporting for SCSS interpolation and HTML script escapes** (dc81fe0, 41ae46b)
`noUselessEscapeInString` now preserves escapes that change SCSS interpolation behavior and keeps `<\/script>` untouched so inline script tags don't terminate early. These are correctness fixes to the safe-fix logic, not just warning text.

### Other misc changes
- CI/release workflow fix for main branch release job (f634a7c)
- Minor rule/config plumbing and generated file updates tied to the new lint rules
- Test fixture and snapshot additions for all of the above
