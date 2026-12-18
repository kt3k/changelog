---
date: 2026-12-17
repo: biomejs/biome
size: M
title: "Perf wins and a lint rule cleanup"
excerpt: "Three performance-focused changes plus one JSX lint fix, and one rule migration removing noArrayForEach."
commits: 5
authors: [dyc3, tannn86]
commit_authors: {"9a347f2": dyc3, "a0ddcf2": tannn86, "e0c454f": dyc3, "2a75a71": dyc3, "a7b6164": dyc3}
---

### **Buffer console output and avoid duplicate advice visits** (9a347f2)
The console now uses buffered standard streams and flushes after each write, which reduces write fragmentation when printing markup and keeps threaded output from interleaving mid-message. Diagnostics printing also avoids visiting advices twice when it can skip frame detection, trimming work for common cases.

### **Share source text across emitted diagnostics** (e0c454f)
Diagnostics for a file now reuse a shared source buffer instead of copying the file text into every diagnostic. That should materially cut memory use when a file produces many diagnostics, especially in large lint/check runs.

### **Speed up TypeScript plugin stripping** (2a75a71)
TypeScript source stripping was changed to apply token-level replacements instead of repeatedly rewriting the whole file, fixing cases where overlapping edits could undo one another. The patch also adds broader tests around byte-offset preservation, chained assertions, and runtime-code errors.

### **Ignore `<script>` and `<style>` in `noSuspiciousSemicolonInJsx`** (a0ddcf2)
The JSX semicolon rule no longer flags semicolons inside `<script>` and `<style>` elements, where the content is code rather than markup. This fixes false positives without changing behavior for normal JSX children.

### **Other misc changes**
- Removed nursery rule `noArrayForEach` in favor of `noForEach` and updated migration/config plumbing accordingly (a7b6164)
- Added/updated changeset notes and rule metadata for the above changes
- Added or adjusted tests for migration and rule behavior
