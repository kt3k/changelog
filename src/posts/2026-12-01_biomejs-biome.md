---
date: 2026-12-01
repo: biomejs/biome
size: L
title: "Biome adds four new lint rules"
excerpt: "Major lint expansion with four new nursery rules, plus fixes for parsing, autofix safety, and rule edge cases."
commits: 15
authors: [dyc3, NavpreetSSidhu, vibbix]
commit_authors: {"72c3a7e": dyc3, "674687a": dyc3, "764aba8": dyc3, "ae4791f": dyc3}
---

### **New nursery rule: noCustomErrorDefinition** (764aba8)
Adds a rule to enforce consistent custom error class definitions, covering naming, `name` assignment, `super()` usage, and forwarding `options` to built-in errors. It also wires the rule into config, docs, diagnostics, and ESLint migration support.

### **New nursery rule: noCollectionBracketAccess** (674687a)
Introduces a lint rule that flags square-bracket access on `Map`, `Set`, `WeakMap`, and `WeakSet`, since it targets object properties rather than collection entries. The commit also updates builtin-collection handling and adds migration/config support.

### **New nursery rule: noNegatedComparison** (72c3a7e)
Adds a rule that rewrites negated equality checks into the opposite comparison operator, improving readability and making the intended logic explicit. The rule is fully integrated into config, diagnostics, tests, and ESLint migration.

### **New nursery rule: noMixedReturns** (ae4791f)
Adds a rule for functions that mix bare `return` statements with value returns, including cases where control can fall through after returning a value elsewhere. This helps catch inconsistent return contracts that can lead to subtle bugs.

### **Other misc changes**
- Fixed Tailwind parsing for dashed function names.
- Tightened several autofix and lint edge cases: `noUselessUndefinedInitialization`, `useNumberNamespace`, `useTanstackQueryExhaustiveDependencies`, `noProcessGlobal`, `noComponentHookFactories`, `useHeadingContent`, and `noUnusedExpressions`.
- Performance tweak in JSON duplicate-key analysis.
- Docs: removed one AGENTS.md guideline sentence.
