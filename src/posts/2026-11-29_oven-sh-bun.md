---
date: 2026-11-29
repo: oven-sh/bun
size: L
title: "Massive JSC safety refactor lands"
excerpt: "Bun tightened unsafe pointer handling across JSC and socket lifetimes, removing unsound helpers and making ownership explicit."
commits: 2
authors: [dylan-conway]
commit_authors: {"6037662": dylan-conway, "618c254": dylan-conway}
---

### **Bun hardens JSC handle APIs and removes unsound pointer helpers** (618c254)
The JSC opaque-handle layer was reworked to stop exposing safe pointer-to-reference conversions like `opaque_ref`, `opaque_mut`, and `opaque_deref`. That pushes references to come from FFI signatures, RAII wrappers, or checked downcasts, which closes a broad class of unsound patterns and trims a large amount of legacy glue.

### **Socket handles now carry explicit ownership and lifetimes** (6037662)
Socket handles are no longer treated as `Copy` raw pointers that safe code could stash and use after free. Event callbacks now borrow sockets for the duration of the callback, and the rest of the code borrows from the owning field, making the lifetime contract explicit and preventing use-after-free hazards.

### Other misc changes
- Internal codegen and binding updates to match the new opaque-handle model
- Small C/C++ socket/SSL safety adjustments
- Dependency/config cleanup related to the ownership refactor
