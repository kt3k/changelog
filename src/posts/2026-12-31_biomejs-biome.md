---
date: 2026-12-31
repo: biomejs/biome
size: L
title: "Linter and formatter fixes across JS, CSS, GritQL"
excerpt: "Biome tightened several lints, fixed a CSS formatter hang, improved React compiler analysis, and corrected GritQL parsing/matching."
commits: 8
authors: [dyc3]
commit_authors: {"e2e4c25": dyc3, "e849796": dyc3, "884f388": dyc3, "c49a33c": dyc3, "1b9022c": dyc3, "2ecf8f7": dyc3, "990b1a6": dyc3, "a61632c": dyc3}
---

**Fix `useReactCompiler` to analyze more TS/TSX shapes** (1b9022c)
The rule now runs on files containing `declare` statements, namespaces, overload signatures, default-exported interfaces, and assignments wrapped in type assertions. That closes a set of silent misses where React compiler diagnostics were previously skipped.

**Fix `noConditionalExpect` for nested functions inside conditions** (884f388)
`expect()` calls are now reported even when they sit inside a function nested under a conditional in a test. The rule’s conditional-context detection was expanded so assertions hidden behind callbacks don’t slip through.

**Teach `useExpect` and `noSkippedTests` about table tests** (c49a33c)
Both rules now inspect `.each`/`.for` table-test forms, including skipped variants. This makes them catch missing `expect()` usage and skipped tests in a common test pattern they previously overlooked.

**Prevent `useExplicitType` from flagging `satisfies`-wrapped assertions** (e2e4c25)
The lint now accepts `as const satisfies T` in places where `as const` was already allowed, and it no longer flags arrow functions returning a parenthesized `as const` assertion. Plain `satisfies` without an assertion is still reported.

**Fix `useArrowFunction` safe-fix output after a leading return** (a61632c)
The autofix no longer rewrites a function body when additional statements follow the `return`, avoiding accidental deletion of reachable code. This makes the suggested conversion safer for functions with hoisted declarations after the return.

**Fix CSS formatter hangs on broken comma-separated values** (e849796)
When `formatWithErrors` is enabled, the formatter now stops iterating after a comma-group entry fails instead of looping forever. Invalid declarations are preserved as written while the rest of the file still formats normally.

**Fix GritQL string unescaping and optional-chain metavariables** (2ecf8f7, 990b1a6)
GritQL strings now only unescape the character immediately following a backslash, which fixes over-unescaping and garbled plugin text. Separately, property metavariables now match after optional chaining, so patterns like `a?.$b` work as expected.

### Other misc changes
- Dependency/changelog entries for the above fixes (8 commits total)
- Test coverage added or updated across JS, CSS, GritQL, and React compiler cases
