---
date: 2026-12-21
repo: biomejs/biome
size: M
title: "Biome tightens linting and updates tooling"
excerpt: "Autofocus linting was corrected for dialog/popover contexts, alongside several dependency and CI/tooling updates."
commits: 6
authors: [dyc3]
commit_authors: {"ea53d8a": dyc3}
---

### **`noAutofocus` now allows dialog/popover contexts** (ea53d8a)
Biome’s accessibility rule was fixed so `autofocus` is permitted on `<dialog>` elements, elements with `popover`, and their descendants. This aligns the lint behavior with the rule’s documented modal-context exception and removes false positives in HTML, Astro, Svelte, and Vue tests.

### **Dependencies and release tooling were refreshed** (9ce6f7c, 5aa4859, 8bdb06c, 0ef07d4)
Multiple package manifests were bumped, including Prettier, TypeScript, `@changesets/cli`, and pnpm. These updates keep the repo’s formatter/test fixtures and release tooling current, but do not change Biome’s public behavior directly.

### **GitHub Actions workflows were updated** (a3bd148)
Several workflow actions and Node versions were refreshed across CI/release pipelines. This is maintenance work to keep automation on supported versions and reduce future workflow breakage.
