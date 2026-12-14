---
date: 2026-12-13
repo: biomejs/biome
size: L
title: "Svelte support gets a major parity push"
excerpt: "Biome added broad Svelte parser, formatter, and lint parity, plus one unsafe TypeScript fix correction."
commits: 5
authors: [ematipico, Athish2002]
commit_authors: {"3834197": ematipico, "8158e22": ematipico, "80b4010": ematipico, "8eee7af": ematipico, "d58b407": Athish2002}
---

### **Svelte parser, formatter, and linting move much closer to parity** (8eee7af)
Biome expanded Full Support for Svelte with new parser corpus coverage and a wide set of fixes for valid Svelte syntax that previously errored, including `{#each}` blocks without items, store subscriptions in directives, and more accurate handling of `{#await}` destructuring. The update also adds new parser conformance workflow coverage and broadens formatter/test cases so Svelte files are exercised more thoroughly.

### **Embedded analysis and rule resolution are more accurate in Svelte components** (3834197)
This change tightens semantic modeling for Svelte so component names and template bindings are resolved with block-local scope, which improves `noUnusedVariables`, `noUnusedImports`, and `noUndeclaredVariables` reporting. It also fixes false positives around Svelte store subscriptions and variable shadowing, making lint results line up better with what Svelte itself accepts.

### **Svelte formatting becomes idempotent and safer for real-world syntax** (80b4010)
Biome fixed several formatter edge cases in Svelte and Astro, including expressions that start on a new line, `//` comments at the end of expressions, and shorthand-like attribute rewrites that Svelte rejects. It also avoids reformatting preprocessor templates such as Pug, and returns no edits for range/on-type formatting requests that the language server cannot safely partial-format.

### **HTML-ish rule false positives are reduced across Vue, Svelte, and Astro** (8158e22)
Several accessibility and correctness rules now understand slots, multiple `on:` handlers, and other framework-specific patterns, so valid HTML-ish component code is less likely to be flagged incorrectly. The commit also improves bulk-fix behavior and component handling for these embedded languages when Full Support is enabled.

### **`useShorthandFunctionType` is now marked unsafe** (d58b407)
Biome changed the fix kind for `useShorthandFunctionType` from safe to unsafe because converting an interface with a call signature into a type alias can break declaration merging and module/global augmentation. That makes the rule’s auto-fix classification more honest for TypeScript users.

### Other misc changes
- Dependency and lockfile updates.
- CI/workflow tweaks for parser conformance and benchmarks.
- Test and snapshot updates for new Svelte cases.
- Small internal refactors in semantic/embed-related crates.
