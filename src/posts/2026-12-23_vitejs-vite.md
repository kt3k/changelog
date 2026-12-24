---
date: 2026-12-23
repo: vitejs/vite
size: L
title: "Vite hardens bundled dev and asset handling"
excerpt: "Bundled dev HMR got stateful reconnect fixes, asset inlining/caching was tightened, and Windows resolve coverage improved."
commits: 8
authors: [shulaoda, sapphi-red, james-elicx, h-a-n-a, jamesopstad]
commit_authors: {"46e06b1": james-elicx, "d36ac00": h-a-n-a, "290ee08": sapphi-red, "e2abf05": sapphi-red, "615bd3b": shulaoda}
---

### **Bundled dev now recovers missed updates on reconnect** (d36ac00)
Vite’s bundled-dev HMR flow now handles pages that connect after an update or error has already happened, instead of losing that state. The client/server protocol now carries explicit bundled-dev state, and the reconnect path can clear stale overlays or replay errors so late-connecting pages stay in sync.

### **Asset inlining and URL caching now respect request context** (e2abf05, 46e06b1)
Asset resolution was reworked so built URLs are cached by inlining outcome as well as by ID, preventing incorrect reuse when the same asset is requested with different inline/no-inline behavior. The entry-asset logic also now checks the loaded module when deciding whether to inline, fixing cases where load order could change whether an entry asset is emitted or inlined.

### **Bundled-dev HMR no longer relies on client IDs** (290ee08)
The bundled-dev runtime and module runner were refactored to stop generating and exchanging client IDs for HMR coordination. This simplifies the reconnect/reset path and shifts the protocol toward connection/state messages instead of per-client identity tracking.

### **Windows resolve handling now covers 8.3 short-name link targets** (615bd3b)
Resolve tests now cover junction targets that go through 8.3 short names on Windows, including both dev resolution and build bundling. This guards against path-canonicalization bugs where linked modules could be resolved inconsistently or bundled more than once.

### Other misc changes
- Asset URL and HMR regressions got new/fixed tests.
- Flaky build and HMR tests were stabilized.
- Minor test/playground adjustments around late reconnects and reload timing.
