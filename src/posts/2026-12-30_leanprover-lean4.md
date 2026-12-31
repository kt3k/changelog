---
date: 2026-12-30
repo: leanprover/lean4
size: L
title: "Lean4 gets async, HTTP, and runtime fixes"
excerpt: "Major runtime and stdlib work: faster ST.Ref paths, safer HTTP/async behavior, and compiler/runtime optimizations."
commits: 10
authors: [leodemoura, algebraic-dev, hargoniX, Vtec234]
commit_authors: {"ccaeb74": hargoniX, "4335b3c": leodemoura, "20aefb1": algebraic-dev, "64fdcb3": leodemoura, "f874458": leodemoura, "4b61428": algebraic-dev, "34b4848": algebraic-dev, "18dd5ee": Vtec234}
---

### **Faster single-threaded `ST.Ref` operations** (ccaeb74)
The runtime now uses inline fast paths for single-threaded `ST.Ref` get/put/take/swap operations, avoiding the previous error-throwing path in the common ST case. This should reduce overhead for ST-heavy code, while preserving the multi-threaded fallback for shared refs.

### **Compiler optimization for field projection on refs** (64fdcb3)
`IO.Ref.get`/`ST.Ref.get` can now be fused with a field projection, so reading just one field no longer needs to retain and rebuild the whole record value. This adds a new runtime primitive and a coalescing pass in LCNF, improving generated code for ref-heavy programs.

### **Monadic return values are now unboxed in C backend hot paths** (f874458)
`Except` and `EST.Out` are marked for unboxing, and the C backend/LCNF pipeline was extended to return some uniform tagged sums directly by tag + payload. The change targets monadic code in particular and should cut allocation overhead in performance-critical compiler/runtime code.

### **HTTP/1.1 server responses are validated more strictly** (4b61428)
The HTTP server now rejects invalid `101 Switching Protocols` responses that do not actually name an upgrade protocol, and also refuses statuses above 599. It also tightens framing/redirect handling and updates tests to keep server responses RFC-compliant when handlers misbehave.

### **`Std.Async`/`Std.Sync` get correctness fixes for races and empty inputs** (34b4848)
This fixes several hangs, crashes, and ordering bugs in async/sync primitives, including keeping channels alive while operations are pending and ensuring `raceAll` on empty collections errors instead of waiting forever. It also hardens libuv persistence handling and cancellation behavior.

### **Bounded channels now preserve send order and close cleanly** (20aefb1)
Bounded `Std.Channel` and `Std.CloseableChannel` no longer let later sends overtake blocked ones, fixing out-of-order delivery under backpressure. Pending operations on a dropped closeable channel are now resolved as closed instead of leaking.

### **Equation lemmas now get per-lemma heartbeat limits** (4335b3c)
Generating equation theorems for large definitions no longer times out just because the total batch exceeds the heartbeat budget. The limit is now applied separately to each equation lemma, which should unblock definitions with many cheap cases.

### **InfoView can distinguish plain text from highlighted Lean code** (18dd5ee)
`MessageData.ofFormat` has been reintroduced so diagnostics can tell plain formatted text apart from Lean code and syntax-highlight the latter in the InfoView. This also reduces some `TaggedText` packet sizes and fixes the branch mix-up that removed the constructor before.

### Other misc changes
- Stage0 updates (2 commits)
