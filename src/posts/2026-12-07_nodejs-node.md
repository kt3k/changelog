---
date: 2026-12-07
repo: nodejs/node
size: M
title: "Permission model, test runner, and docs evolve"
excerpt: "Node tightens permission semantics, tags test diagnostics with a summary kind, and expands public API docs for http2 and permissions."
commits: 10
authors: [RafaelGSS, inoway46, aduh95, vansharora21, UlisesGascon, ShogunPanda, MikeMcC399]
commit_authors: {"92d4b43": aduh95, "07a9aa0": RafaelGSS, "d8d96eb": vansharora21, "68f5261": RafaelGSS, "2cf1e92": inoway46, "89c19a3": RafaelGSS, "29f854d": UlisesGascon, "2bf883a": ShogunPanda, "066aab8": inoway46, "bf9e022": MikeMcC399}
---

### **Permission audit mode stops denying DNS queries** (89c19a3)
`dns.resolve*()`, `Resolver`, `dns.reverse()`, and `dns.lookupService()` now publish a permission denial on the diagnostics channel in audit mode but continue the lookup instead of failing fast. The change also updates the underlying net permission checks so warning-only mode no longer blocks these code paths.

### **Test runner marks summary diagnostics explicitly** (2bf883a)
The test runner now tags end-of-run diagnostic totals with a `kind: 'summary'` field and filters on that instead of guessing from the message text. This avoids dropping user diagnostics that happen to look like summary output and makes the event contract clearer.

### **Http2ServerResponse API docs filled out** (2cf1e92)
The http2 docs now cover several previously undocumented `Http2ServerResponse` members, including methods like `cork()`, `destroy()`, `flushHeaders()`, `uncork()`, and writable-state accessors. This brings the public docs in line with the actual API surface.

### **Permission docs clarify `fs.symlink()` restrictions** (68f5261)
The permissions guide now states that creating symlinks requires both read and write access, since links can point outside granted paths. It also clarifies that audit mode allows the operation while still reporting access outside the sandbox.

### Other misc changes
- WebSocket permission test now asserts the denial via diagnostics channel (07a9aa0)
- Contributor guidance workflow now warns first-time contributors with multiple open PRs (066aab8)
- Several docs/test fixes and wording updates, including ttywrap, TypeScript stripping output, Windows support matrix, and security steward list updates (92d4b43, d8d96eb, 29f854d, bf9e022)
