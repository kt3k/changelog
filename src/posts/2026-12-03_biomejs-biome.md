---
date: 2026-12-03
repo: biomejs/biome
size: M
title: "Astro semantics get embedded support"
excerpt: "Astro semantic modeling was refactored around shared infrastructure, plus a CSS parser panic fix shipped."
commits: 4
authors: [ematipico, carlosrobert0]
commit_authors: {"9d3f750": ematipico, "da04349": ematipico, "644c81a": carlosrobert0}
---

### **Astro semantic model now plugs into shared embedded infrastructure** (9d3f750)
The Astro semantic package was refactored to use the shared `biome_semantic` crate and a new embedded-model layer. This reorganizes how snippets, scopes, references, and bindings are tracked, which should make cross-language semantic features easier to extend and maintain.

### **CSS parser no longer panics on stray `)` in `@layer`** (644c81a)
The CSS parser now treats `)` as a list terminator in `@layer` preludes instead of panicking, and adds regression coverage for malformed cases like `@layer)` and `@layer a b)`. That turns a crash into a recoverable parse error, which is a user-visible stability fix.

### Other misc changes
- CI workflow target changed for PR title linting (da04349)
- Release automation cleanup removed generated changeset files (2bd04a2)
