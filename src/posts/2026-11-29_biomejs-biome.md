---
date: 2026-11-29
repo: biomejs/biome
size: M
title: "A11y and formatter fixes land"
excerpt: "Solid/Astro tabindex handling, CSS nesting indentation, JSON duplicate keys, and Playwright describe detection all got meaningful bug fixes."
commits: 6
authors: [dyc3, srikar2130, Yshuro, NavpreetSSidhu]
commit_authors: {"e3987d2": dyc3, "b6b42d7": srikar2130, "5e40dbb": Yshuro, "2936d85": NavpreetSSidhu, "41a4f06": dyc3}
---

### **Solid/Astro tabindex now recognized correctly** (e3987d2)
The a11y rules now detect lowercase `tabindex` in Astro templates and in projects using `solid-js`, instead of only recognizing `tabIndex`. That fixes false positives and aligns diagnostics/code actions with the framework’s expected attribute spelling.

### **CSS formatter stops double-indenting nested functional pseudos** (b6b42d7)
Nested selectors like `&:has(...)` and `.a:not(...)` are now formatted without the extra list indent that was being applied twice. This produces cleaner, more stable CSS output for complex nesting cases.

### **JSON duplicate-key detection now unescapes member names** (5e40dbb)
`noDuplicateObjectKeys` now compares unescaped JSON strings, so keys like `"a"` and `"\u0061"` or `"/"` and `"\/"` are treated as duplicates. This closes a correctness gap that previously let equivalent keys slip through.

### **Playwright describe rule ignores local functions** (2936d85)
`usePlaywrightValidDescribeCallback` now checks semantic bindings and skips `describe` calls when the identifier is locally declared rather than imported from Playwright. That avoids flagging user-defined helper functions as if they were Playwright APIs.

### **`useImportType` preserves default value imports in separated-type fixes** (41a4f06)
The safe fix for `useImportType` no longer converts a default import used as a value into `import type` when applying the `separatedType` style. This prevents an incorrect rewrite of mixed imports like `import spec, { type A, B } from "./mod"`.

### Other misc changes
- Baseline data refresh for CSS `useBaseline` coverage (3ad6f36)
