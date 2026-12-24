---
date: 2026-12-23
repo: biomejs/biome
size: M
title: "Lint rule gets a major nullish coalescing fix"
excerpt: "Biome tightens `useNullishCoalescing` to catch more patterns and avoid unsafe fixes, plus adds repo policy and sponsor updates."
commits: 3
authors: [ematipico, pkallos]
commit_authors: {"fe18712": pkallos, "5af66f3": ematipico, "059a97d": ematipico}
---

### **Refined `useNullishCoalescing` matching and fixes** (fe18712)
Biome substantially expanded this rule’s understanding of nullish checks, including optional chaining, bracket access, parentheses, and type assertions, so it can catch more ternary and `if`-style patterns accurately. The fixer is also now more conservative: it skips subjects containing calls and avoids edits that would remove comments or produce invalid code.

### Other misc changes
- Added an AGENTS policy note forbidding bot/model authorship trailers in commits (5af66f3)
- Updated sponsor listings across localized README files (059a97d)
