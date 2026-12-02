---
date: 2026-12-01
repo: oven-sh/bun
size: L
title: "Bun adds invisible-char diffs and Happy Eyeballs"
excerpt: "Major CLI/package diff improvements, better multi-address dialing, plus AOT fixes and a WebKit pin for engine bug fixes."
commits: 5
authors: [alii, Jarred-Sumner, cirospaciari]
commit_authors: {"c5aff20": alii, "c325f3d": Jarred-Sumner, "e2419e2": alii, "8f8d146": cirospaciari, "eb0ed8a": Jarred-Sumner}
---

**`bun pm diff` now spots invisible characters** (c5aff20)
The package diff CLI now detects, counts, and renders invisible/control characters instead of folding them into ordinary formatting noise. That makes review output much safer and more precise when packages introduce hidden Unicode or control-byte changes.

**Network connections now follow Happy Eyeballs dialing** (8f8d146)
Bun now connects to resolved addresses one at a time instead of launching several in parallel immediately, with a configurable delay via `BUN_CONFIG_CONNECT_ATTEMPT_DELAY_MS`. This brings `fetch`, `WebSocket`, `Bun.connect`, `Bun.SQL`, `RedisClient`, `S3Client`, and `bun install` closer to RFC 8305 behavior and should improve connection reliability across mixed IPv4/IPv6 setups.

**Text diffing skips unreachable row segments** (e2419e2)
`Bun.diff` got a fairly deep internal rewrite so it can ignore row parts that no shortest diff can touch. That should improve diff quality and reduce wasted work on large inputs.

**AOT and `bun check` fix module-loading and thread-sensitive bugs** (eb0ed8a)
This commit tightens Bun’s ahead-of-time compiler behavior around module loading, test execution, and diagnostics that depended on thread count. It also pins WebKit to a newer preview build with upstream fixes for AOT crashes and startup issues, so compiled programs and `bun test --aot` should behave more consistently.

**WebKit engine updated again for runtime fixes** (c325f3d)
Bun pins WebKit to `0a291857`, pulling in upstream fixes for AOT compiler crashes, compiled executables on older Linux kernels/WSL1, and a test-case behavior change around out-of-memory handling. This is mostly an engine-level stability update, but it can affect compiled runtime behavior.

### Other misc changes
- Docs updated for compiler/executable edge cases and AOT limitations.
- Test coverage updated for `bun pm diff`, DNS interleaving, AOT heap-limit behavior, and compiler/module-loading regressions.
- Build/dependency hash updates for WebKit pins.
