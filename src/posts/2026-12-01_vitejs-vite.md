---
date: 2026-12-01
repo: vitejs/vite
size: S
title: "Vite logs lexer fallback and bumps compression"
excerpt: "A small day: es-module-lexer fallback handling gets clearer, and @polka/compression is bumped."
commits: 2
authors: [btea]
commit_authors: {"b0fee68": btea, "14c7399": btea}
---

### Other misc changes
- Follow-up on es-module-lexer WASM SIMD fallback: tests now use the Vite wrapper helpers, and the lexer emits debug logs when it initializes with WASM or falls back to the JS implementation (b0fee68).
- Bumped @polka/compression to 1.0.0-next.28 and refreshed the lockfile (14c7399).
