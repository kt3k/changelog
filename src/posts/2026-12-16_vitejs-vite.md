---
date: 2026-12-16
repo: vitejs/vite
size: M
title: "Vite forwards module types and tightens CSS refs"
excerpt: "Dev transforms now receive `moduleType` from `this.load()`, and build tests lock in CSS reference handling for chunk output and import maps."
commits: 2
authors: [sapphi-red]
commit_authors: {"25517bc": sapphi-red, "7a9c074": sapphi-red}
---

### **Forward `moduleType` from `this.load()` into transforms** (7a9c074)
`this.load()` results now preserve `moduleType` when immediately passed into `transform`, so downstream plugins can filter and handle loaded modules by type. This fixes a dev-server gap where JSON loaded via `this.load()` could miss transform hooks that depend on module type.

### **Strengthen build assertions around CSS output references** (25517bc)
Build tests now verify that emitted chunks don’t accidentally import `shared-style-*.js`, and that unhashed chunk import maps and pure-CSS outputs reference the generated CSS asset filename. These checks harden a subtle output-contract area so CSS asset wiring stays correct across build variants.
