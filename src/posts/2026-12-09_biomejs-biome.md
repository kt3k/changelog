---
date: 2026-12-09
repo: biomejs/biome
size: M
title: "Biome tightens linting and trims dead code"
excerpt: "New regex and DOM-text lint fixes headline the day, alongside parser cleanup and removal of obsolete fuzz/test scaffolding."
commits: 5
authors: [ematipico, Netail, MuhammadFaizan-prog, dyc3]
commit_authors: {"c466a62": Netail, "c94021c": ematipico, "b905d5d": ematipico, "0d6408f": MuhammadFaizan-prog, "54a5b15": dyc3}
---

### **Regex exec lint now catches RegExp() constructors** (54a5b15)
`useRegexpExec` now reports `String#match()` cases where the regex was created via `RegExp()`/`new RegExp()` and is known not to have a `g` flag. The rule also consolidates regex-flag detection into shared utilities, which broadens coverage and reduces duplicated logic.

### **DOM text-content lint stops flagging method calls** (0d6408f)
`useDomNodeTextContent` now skips `innerText` when it is being used as a method call target, fixing false positives for patterns like Playwright's `locator.innerText()`. The rule's test coverage was expanded to lock in the distinction between property access and callable APIs.

### **Parser test scaffolding and dead references removed** (b905d5d)
Large swaths of parser files had old inline test references deleted, plus a couple of dedicated parser snapshots were added to preserve coverage for the remaining cases. This is mostly cleanup, but it meaningfully reduces maintenance noise across the JS parser.

### Other misc changes
- Removed the fuzzing workspace and related targets/configuration (c94021c)
- Type formatting cleanup in JS API/runtime declarations and eval helper types (c466a62)
