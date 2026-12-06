---
date: 2026-12-05
repo: biomejs/biome
size: M
title: "Formatter and lint rule get smarter"
excerpt: "Biome improved type-alias union formatting and now flags optional-chaining `match()` calls in `useRegexpExec`."
commits: 2
authors: [jaeminbird, diluuuu10]
commit_authors: {"0ccda56": jaeminbird, "837bf48": diluuuu10}
---

### **Formatter keeps type alias unions flat when they fit** (0ccda56)
Biome now formats `type` alias unions on a single line after `=` when they fit within the line width, instead of always breaking after the operator. This brings the formatter in line with Prettier 3.9+ behavior and avoids unnecessary vertical expansion.

### **`useRegexpExec` now catches optional-chaining `match()` calls** (837bf48)
The nursery lint rule now reports `value?.match(...)` when the receiver can be nullish, closing a gap where optional chaining could bypass the warning. That makes the rule more complete for nullable strings and improves its usefulness on real-world code.

### Other misc changes
- Added/updated formatter and lint rule fixtures and snapshots.
- Changeset and internal type/runtime metadata updates.
