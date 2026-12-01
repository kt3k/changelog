---
date: 2026-11-30
repo: vitejs/vite
size: M
title: "Vite tightens config merging and Rolldown support"
excerpt: "Config/env merges are fixed, Rolldown integration gets faster and more compatible, and CSS sizing plus builtin handling improve."
commits: 14
authors: [sapphi-red, btea, ShakilUrRehman21, XXMOHAMED012, camc314, jipeng6036-del, shulaoda, hyfdev]
commit_authors: {"6761388": XXMOHAMED012, "10889fa": ShakilUrRehman21, "fe22a73": sapphi-red, "181a3a7": camc314, "a19c577": jipeng6036-del, "b7462b4": hyfdev}
---

### **Fix environment-level config merging** (10889fa)
`mergeConfig` now correctly treats each `environments.*` block as its own merge root, so nested settings like `input` and `assetsInclude` combine instead of being merged at the wrong level. That avoids lost config when layering client and SSR environment overrides.

### **Fallback from WASM es-module-lexer when SIMD isn't available** (fe22a73)
Vite now detects WASM feature support and falls back to the non-WASM `es-module-lexer` path when SIMD can't be used. This improves compatibility on runtimes and hosts that don't support the faster WASM build, while keeping import analysis working.

### **Treat `bun` as a runtime builtin, not a Node builtin** (6761388)
Builtin detection now distinguishes Bun's `bun`/`bun:*` namespace from actual Node builtins. This prevents misclassification in environments where Bun injects its own runtime modules.

### **Speed up SSR flag injection in build output** (181a3a7)
The SSR option propagation path avoids a full descriptor round-trip on every transform call and copies plain data properties directly instead. This is a hot-path optimization for build performance, especially in larger bundles.

### **Default `this.resolve()` results to `external: false`** (a19c577)
Plugin resolution results now explicitly fill in `external: false` unless a resolver marks the id external. That makes `this.resolve()` behavior more predictable for plugins and aligns the container with test expectations.

### **Declare CSS module sizes for Rolldown chunking** (b7462b4)
CSS modules now report their declared size when CSS code splitting is enabled, which helps Rolldown make better chunking decisions. The added tests cover keeping large shared CSS in one asset and keeping shared stylesheet modules out of entry chunks when assets aren’t emitted.

### **Other misc changes**
- Rolldown and related dependency bumps, lockfile updates, and license metadata refreshes (2 commits)
- Minor internal refactor around hook option objects
- Small test-only updates for environment cleanup and HMR/glob-import fixtures
- Build/config cleanup and stale comment removal
