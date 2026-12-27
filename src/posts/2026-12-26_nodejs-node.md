---
date: 2026-12-26
repo: nodejs/node
size: M
title: "HTTP2 fixes and stale-PR workflow overhaul"
excerpt: "Node.js fixes an HTTP/2 header mutation bug and stream timeout leak, plus replaces PR stale handling with a more resilient workflow."
commits: 5
authors: [rozzilla, Ethan-Arrowood, aduh95, magurotuna, SimonSiefke]
commit_authors: {"c756b94": rozzilla, "a10efa1": Ethan-Arrowood, "707db7c": aduh95, "c2dba96": magurotuna, "f73c63e": SimonSiefke}
---

### **http2: avoid mutating caller arrays in `sentHeaders`** (c756b94)
Repeated headers with array-valued entries no longer append into the caller’s array or produce nested arrays in `sentHeaders`. The getter now builds arrays owned by the headers object, preventing surprising external mutation and matching the new regression test.

### **http2: clear stream timeout when destroying an open stream** (f73c63e)
Destroying an open `Http2Stream` now clears its timeout before teardown continues, so the timer can’t keep the stream alive until it fires. This closes a memory-retention leak and covers the edge case where an `aborted` listener throws.

### **meta: make PR stale detection resilient to non-human updates** (a10efa1)
The repository’s stale automation now ignores updates that should not reset PR staleness, such as bot comments and base-branch force-pushes. It also splits pull-request handling into a dedicated script, which should reduce long-lived stale PRs slipping through the cracks.

### Other misc changes
- Stream operator refactor to reuse async generator functions and reduce V8 overhead (c2dba96)
- Dependency updater script copyedits across many `tools/dep_updaters/*` files (707db7c)
