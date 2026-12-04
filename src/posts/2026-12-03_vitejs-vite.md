---
date: 2026-12-03
repo: vitejs/vite
size: M
title: "Svelte snippet imports now get scanned"
excerpt: "Vite fixes dependency scanning for Svelte components that export `#snippet`, plus clarifies scan comments."
commits: 2
authors: [sapphi-red, btea]
commit_authors: {"c126c33": sapphi-red, "ce120fb": btea}
---

### **Fix scanner to follow Svelte `#snippet` exports** (c126c33)
Vite now correctly scans imports inside Svelte components that export a snippet, preventing missed dependency crawling in optimizeDeps. This fixes a real edge case where imports used by the snippet could be dropped from scanning and fail to be optimized.

### Other misc changes
- Updated outdated scan comments and wording around transpiler behavior (ce120fb)
- Refactored scan tests to reset the regex via a helper and added fixture coverage for the Svelte snippet case (c126c33)
