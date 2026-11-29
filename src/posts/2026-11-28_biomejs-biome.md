---
date: 2026-11-28
repo: biomejs/biome
size: M
title: "Markdown parsing fixes and JUnit reporting"
excerpt: "Two Markdown parser bugs were fixed, and the JUnit reporter now emits formatting diagnostics grouped per file."
commits: 3
authors: [dyc3, carlosrobert0]
commit_authors: {"7166077": carlosrobert0, "fb8cede": dyc3, "8a89af1": dyc3}
---

### **Markdown parser now handles quoted fenced code and list endings correctly** (fb8cede, 8a89af1)
Two related Markdown fixes landed: fenced code blocks inside block quotes/list items now respect tab indentation after `>` markers, and quoted lists no longer keep extending past blank lines into unquoted list markers. These changes prevent misparsed content and false diagnostics in tricky quote/list/code combinations.

### **JUnit reporter now includes formatting diagnostics** (7166077)
The CLI’s JUnit output now reports formatting diagnostics too, so `biome check` and `biome format` surface affected files instead of silently omitting them. The reporter also groups test cases into a single `<testsuite>` per file, which should make downstream consumers see cleaner, more consistent results.

### Other misc changes
- Added and updated Markdown parser/formatter fixtures and snapshots for the quote/fence edge cases.
- Added/updated JUnit reporter snapshots and tests for file grouping and formatting diagnostics.
