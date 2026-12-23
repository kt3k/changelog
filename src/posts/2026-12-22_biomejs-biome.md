---
date: 2026-12-22
repo: biomejs/biome
size: L
title: "Biome ships a batch of new lint rules"
excerpt: "Nine commits added and wired up several new nursery rules across JS, HTML, and Vue, plus a dependency advisory fix."
commits: 9
authors: [dyc3]
commit_authors: {"885d77d": dyc3, "f6cf45c": dyc3, "63b277a": dyc3, "1eced47": dyc3, "a416f92": dyc3, "2369eb9": dyc3}
---

### **New JS rule: `noArrayReverse`** (f6cf45c)
Adds a nursery lint rule that flags `reverse()` and recommends `toReversed()` so the original array is preserved. It also wires the rule into config, migration support, diagnostics, and tests.

### **New JS rule: `noDuplicateLogicalOperands`** (885d77d)
Introduces a nursery rule that catches repeated operands in `&&`/`||` chains, such as `isReady && isReady`. This helps surface copy-paste logic mistakes that can silently weaken conditions.

### **New JS rule: `noMismatchedAccessorTypes`** (63b277a)
Adds a TypeScript-focused nursery rule that checks getter return types against the corresponding setter’s accepted types. That should catch accessor pairs where the getter can produce values the setter cannot handle.

### **New HTML/Vue rule: `useFormMethod`** (1eced47)
Adds a nursery rule for HTML and JSX forms that enforces a valid `method` attribute instead of relying on browser defaults. This helps prevent accidental GET submissions and makes form behavior explicit.

### **New HTML/JSX rule: `useSvgViewBox`** (a416f92)
Adds a nursery rule that reports `<svg>` elements missing a `viewBox` or using an empty one. It matters because `viewBox` is what keeps SVGs scalable without cropping or awkward spacing.

### **New Vue rule: `useVueExpose`** (2369eb9)
Adds a nursery Vue rule requiring components to declare what parent components can access through template refs. The implementation also updates Vue framework handling, indicating this is more than a simple standalone checker.

### Other misc changes
- Release/changelog cleanup and deleted changeset files from the publish process (1 commit)
- Dependency advisory fix in Cargo manifests/lockfile (1 commit)
