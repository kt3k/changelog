---
date: 2026-12-13
repo: nodejs/node
size: L
title: "Node gains experimental logger and key fixes"
excerpt: "A new experimental logger module lands alongside fixes for permissions, HTTP/2 crashes, and env-file parsing."
commits: 15
authors: [ShogunPanda, jasnell, panva, seungwoo505, legendecas, styfle, yohannesjoya, IlyasShabi]
commit_authors: {"4052633": ShogunPanda, "8840520": jasnell, "5cdbfc1": seungwoo505, "d75eccf": legendecas, "4c61c2f": styfle, "c98ddb8": jasnell, "3bacb6b": jasnell, "f1222c2": panva, "9b1a77c": panva, "f8decb9": yohannesjoya, "678b643": ShogunPanda, "803218b": ShogunPanda, "51d2780": ShogunPanda, "be37717": IlyasShabi, "a108ff6": ShogunPanda}
---

**Experimental `node:logger` module added** (c98ddb8, 8840520, 3bacb6b)
Node.js now ships an experimental `node:logger` built-in behind `--experimental-logger`, plus the vendored `@nodejs/logger` dependency and full docs/tests. The builtin loading path was also refactored so dependencies compile as plain CommonJS and can safely resolve relative files within `internal/deps/`.

**Permission model now preserves drops for inherited workers** (51d2780)
Workers that inherit the parent’s permission flags no longer regain permissions the parent already dropped. The change records dropped grants, replays them into default workers, and updates the permissions docs and tests accordingly.

**HTTP/2 avoids crashing when aborted streams are destroyed** (678b643)
`onStreamClose()` now returns early if an `'aborted'` listener destroys the stream while a clean reset is being handled. This fixes a TypeError during stream teardown and adds regression coverage for both client- and server-side cases.

**`--env-file` parsing no longer leaks past script args** (a108ff6)
Node now only treats env-file flags as Node.js options before the script boundary, rather than scanning arguments after the script name or `--`. This closes an options-parsing gap and keeps the CLI docs/manpage in sync.

**Heap-profile near-limit callbacks recheck write permission** (803218b)
The near-heap-limit heap profile callback now verifies filesystem write access again right before writing, instead of trusting the earlier registration-time check. If permission is gone, it uninstalls the callback and defers the access-denied error safely.

### Other misc changes
- Deflake macOS `fs.watch` permission test (5cdbfc1)
- Update nomination governance template (d75eccf)
- Clarify querystring performance docs (4c61c2f)
- Share Web Crypto operation definitions (f1222c2)
- Refine test runner tree reporter output (4052633)
- Restructure Web Crypto docs (9b1a77c)
- Fix function names in `SetFastMethod` helpers (f8decb9)
- Fix config typo in legacy `process.binding('natives')` (be37717)
