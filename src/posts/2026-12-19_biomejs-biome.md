---
date: 2026-12-19
repo: biomejs/biome
size: L
title: "Playwright rule lands; config and WASM slimmed"
excerpt: "Biome adds a new Playwright lint rule, fixes inline config parsing, and trims WASM build output."
commits: 3
authors: [ematipico, JohnAdib]
commit_authors: {"1309b6f": JohnAdib, "17a887d": ematipico, "b35e629": ematipico}
---

### **New Playwright rule flags one-off assertions** (1309b6f)
Biome now includes `usePlaywrightWebFirstAssertions`, a nursery rule that recommends using Playwright’s retrying assertions instead of checking locator state only once. The change also wires the rule into configuration, diagnostics, and ESLint migration support so it’s usable across the product.

### **Inline config parsing and rule option handling fixed** (b35e629)
This refactor removes `serde::Deserialize` from rule options in favor of Biome’s own `Deserializable`, fixing cases where editor `inlineConfig` and the JS API rejected or misread options that are valid in `biome.json`. It specifically calls out previously broken values like `stableResult: true` for `useExhaustiveDependencies` and `":BLANK_LINE:"` for `organizeImports`.

### **WASM bundles now skip debug symbols** (17a887d)
The WASM build steps were changed to stop passing `-g` to `wasm-opt`, which should reduce output size. This is a straightforward build optimization aimed at slimmer shipped bundles.

### Other misc changes
- Added docs/tests for the new Playwright rule
- Updated generated rule/config metadata for the new lint option
- Minor migration and configuration wiring changes
