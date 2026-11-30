---
date: 2026-11-29
repo: vitejs/vite
period: weekly
slug: 2026-W48
period_label: "Nov 23–29, 2026"
size: L
title: "Vite 8.4 ships with tighter fs security and DX fixes"
excerpt: "Vite 8.4 lands with stricter file-serving controls, better plugin errors, CSS/import fixes, and updated scaffolding."
commits: 22
---

### Security and dev-server hardening
**Stricter file-serving model in Vite 8.4** — The release introduces an allow-list based `server.fs` approach, `server.fs.strict: "extended"`, and `environment.addSafeModule` to narrow what the dev server can expose. It also adds duplicate dev-process detection, failing a second server for the same project unless `--bypass-lock` is used.

**Safer reference tracking for extended fs strictness** — File and worker references are now only registered as safe modules when `server.fs.strict: "extended"` is enabled, reducing the exposed surface while preserving the intended asset-serving behavior.

**Startup and plugin error handling improved** — Plugin hook errors now keep the original thrown message while still carrying accurate plugin metadata, and Vite re-tags hook errors when plugin names change or handlers are replaced. Server startup failures also now close partially initialized dev environments to avoid transport leaks.

### CSS, imports, and runtime behavior
**CSS output and chunking are more correct** — Shared CSS from inlined common chunks is deduped when `cssCodeSplit: false`, fixing duplicate rules and preserving override order.

**Import and asset handling got broader support** — Dynamic import retries now re-fetch related CSS on re-execution, CSS `url()` supports subpath imports, and Wasm source-phase imports are now supported.

### Release and scaffolding updates
**Vite 8.4 and create-vite 9.4.0 are out** — The core package is promoted to stable 8.4.0, while `create-vite` 9.4.0 adds a devtools option, Vite+ package manager support, and Solid 2 templates. New templates also pick up Vite 8.4.0.

### Other misc changes
- Docs cleanup and migration guide pruning
- Linting setup switched to `tsrs`
- Dependency bumps and minor repo maintenance
- Small internal refactors and typo/docs fixes
