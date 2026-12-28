---
date: 2026-12-27
repo: biomejs/biome
size: M
title: "Windows daemon startup and cleanup fixes"
excerpt: "Biome fixes two Windows daemon race/cleanup bugs and a Tailwind class-sorting edge case, improving reliability and preserving class separators."
commits: 3
authors: [vgerasymenko, dyc3]
commit_authors: {"9d40061": vgerasymenko, "f809dd6": dyc3, "ed72e2e": vgerasymenko}
---

### **Windows daemon now starts only one server process** (9d40061)
Biome changed its Windows daemon startup flow to spawn a single `biome.exe` server and wait for it instead of repeatedly launching new ones if startup is slow. This avoids duplicate server processes and makes connection establishment more reliable.

### **Daemon exits cleanly on Windows when the editor closes** (ed72e2e)
The Windows daemon command now drops its instruction channel after the runtime finishes, allowing the watcher and its blocking task to shut down so `biome.exe` doesn’t linger. This fixes a process-leak style cleanup bug when the client disconnects.

### **Tailwind class sorting preserves separators in concatenations** (f809dd6)
`useTailwindSortedClasses` now handles `+`-joined strings without stripping spaces that separate class names, so fixes keep valid Tailwind boundaries intact. The rule also tightens whitespace handling around template and concatenated edges to avoid malformed output.

### Other misc changes
- Patch release notes for the three fixes
- Small internal refactors and test updates around Tailwind sorting
- Minor dependency manifest adjustment in `biome_cli`
