---
date: 2026-11-30
repo: biomejs/biome
size: L
title: "Big Convex lint expansion lands"
excerpt: "Multiple new Convex rules ship alongside bug fixes for markdown, JS lint fixes, and repository indexing behavior."
commits: 22
authors: [dyc3, diluuuu10, MaxWang007]
commit_authors: {"32ada57": diluuuu10, "7ac32bd": dyc3, "dc7e82a": MaxWang007, "735dddc": diluuuu10, "0466735": dyc3, "4de1a09": dyc3, "de81ca9": dyc3, "cfec26a": dyc3, "1cb1e56": dyc3, "88aa8a5": dyc3, "b465622": dyc3, "e2fff80": dyc3, "4755be1": dyc3, "8f3c808": dyc3}
---

### **New rule: noConvexTimeOrRandomInQueries** (cfec26a)
Adds a nursery rule that flags Convex queries using `Date.now()`-style time reads or random values, which can produce stale or repeated results because queries are cached. This closes a real correctness gap for Convex apps relying on query determinism.

### **New rule: useConvexArgsValidator** (1cb1e56)
Introduces a rule requiring Convex queries, mutations, and actions to declare an `args` validator so inputs are checked before handler execution. That makes invalid calls fail earlier and brings Convex projects in line with the framework’s safer object-based API.

### **New rule: noConvexOldRegisteredFunctionSyntax** (4de1a09)
Adds a rule that reports Convex functions registered with the legacy plain-function form instead of the object form. It nudges users toward the newer syntax that supports validators and clearer API structure.

### **New rule: noConvexCollectInQuery** (de81ca9)
Adds a rule against calling `.collect()` in Convex queries, recommending `.take()` or `.paginate()` instead. This helps avoid loading every matching document when only a bounded or paginated result is needed.

### **New rule: useConvexExplicitTableIds** (88aa8a5)
Adds a rule for Convex `db.get()`, `db.patch()`, `db.replace()`, and `db.delete()` calls that omit the table name as the first argument. That makes table access more explicit and less error-prone.

### **New rule: noConvexWrongRuntimeImports** (0466735)
Adds a rule that detects Convex runtime files importing modules marked with `"use node"`. This prevents runtime mismatches that can fail only after code is deployed or executed in the wrong environment.

### **New rule: noVueRestrictedComponentOptions** (b465622)
Introduces a Vue rule that flags component options listed in `componentOptions`, including nested props checks. It gives teams a way to enforce local Vue style/architecture constraints consistently.

### **Bug fix: useLiteralKeys now escapes unsafe quotes** (dc7e82a)
The unsafe fix for `useLiteralKeys` now escapes `"` and `'` when converting computed keys into string literals, avoiding invalid output like unescaped quotes inside the generated literal. It also leaves keys with raw line breaks untouched instead of generating broken syntax.

### **Bug fix: useNamedCaptureGroup handles escaped parentheses** (32ada57)
Fixes `useNamedCaptureGroup` so escaped parentheses inside RegExp strings are handled correctly. This reduces false positives and makes the lint more accurate on real-world regex literals.

### **Bug fix: useUnifiedTypeSignatures parenthesizes function types** (735dddc)
Updates the fixer so function types are parenthesized when rewriting to unified type signatures. That keeps the suggested output valid and preserves the intended type structure.

### **Bug fix: scanner-ignored directories are still indexed** (7ac32bd)
Projects inside scanner-ignored directories are now still indexed correctly, which fixes dependency-aware behavior in cases where rules are resolved through ignored ancestors. This matters for CLI and workspace analysis that relies on project discovery.

### **Bug fix: markdown formatter preserves whitespace-only list code lines** (e2fff80)
The markdown formatter now keeps whitespace-only lines inside fenced code blocks embedded in lists instead of dropping them. That improves fidelity for markdown content where blank-looking lines are semantically important.

### **Bug fix: markdown embedded HTML keeps leading comments out** (4755be1)
Fixes embedded HTML parsing/formatting so leading comments stay outside the HTML block. This avoids comment duplication or mis-nesting when markdown contains HTML islands.

### **Bug fix: markdown escapes lazy setext-like continuation lines** (8f3c808)
Improves markdown quoting/formatting so continuation lines that could be mistaken for setext headings are escaped correctly. This prevents accidental structural changes when rewriting markdown text.

### Other misc changes
- Dependency bumps: GitHub Actions, pnpm, `@types/node`, Rust, Prettier, and `@biomejs/*` packages.
- Rule metadata/config generation updates for the new rules.
- Tests, snapshots, and changeset/docs additions for the above features.
