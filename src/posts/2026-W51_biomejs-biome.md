---
date: 2026-12-20
repo: biomejs/biome
period: weekly
slug: 2026-W51
period_label: "Dec 14–20, 2026"
size: L
title: "Biome adds a wave of new lint rules and trims runtime overhead"
excerpt: "New nursery rules span GitHub Actions, Playwright, Solid, and JS/CSS correctness, while diagnostics and WASM got leaner."
commits: 31
---

### Major lint coverage expands
**New nursery rules for modern workflows and UI code** — Biome added several high-signal checks this week: GitHub Actions workflow, step, and job naming rules; a Playwright rule encouraging retrying assertions; a Solid rule catching early returns that break reactivity; plus JS rules for misleading line breaks, excessive nested calls, async Promise-returning functions, and pre-exit declarations that never matter.

**CSS, YAML, and JSX correctness got tighter** — The linter also picked up real-world fixes for SCSS duplicate-property detection, parent-selector class detection, unused classes, anchor content handling in Vue/Svelte/Astro, and JSX semicolons inside `<script>`/`<style>` blocks.

### Performance and runtime improvements
**Diagnostics and console output are cheaper now** — Biome reduced diagnostic memory usage by sharing source text across emitted diagnostics, and buffered console output to cut fragmentation and interleaving while trimming duplicate advice work.

**TypeScript stripping and WASM builds were streamlined** — TS source stripping now uses token-level replacements for safer, faster transforms, and WASM bundles were slimmed by skipping debug symbols.

### Parser, config, and migration fixes
**Inline config handling is more consistent** — Rule option deserialization was refactored so editor inline config and the JS API better match `biome.json`, fixing previously misread option values.

**Parser and migration edge cases were cleaned up** — The JS parser now accepts `delete` on sequence expressions, and ESLint migration mappings plus rule metadata were updated as new rules landed and `noArrayForEach` was retired in favor of `noForEach`.

### Other misc changes
- Dependency bumps and package metadata refreshes across the repo
- CI/release workflow fix for the main branch release job
- Tests, snapshots, docs, and generated config updates for the new rules
