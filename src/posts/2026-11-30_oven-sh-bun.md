---
date: 2026-11-30
repo: oven-sh/bun
size: L
title: "Install gets faster and safer under load"
excerpt: "Lockfile writing, install queuing, IPC ack ordering, and several performance/bug fixes landed across Bun’s core subsystems."
commits: 13
authors: [alii, sosukesuzuki, Jarred-Sumner, dylan-conway]
commit_authors: {"33da2f3": alii, "84bca40": alii, "b598b32": alii, "a22f266": alii, "f713c23": alii, "5b24178": sosukesuzuki, "342ce8d": sosukesuzuki, "d2aab8f": sosukesuzuki, "a6233f4": sosukesuzuki, "e192713": sosukesuzuki, "1099a5e": dylan-conway}
---

### **Install avoids spinning and lockfile writes are streamlined** (33da2f3, 84bca40, f713c23)
`bun install` now stops busy-waiting when a lifecycle script is waiting for a free slot, and the lockfile/string-builder path was reworked so strings are written in one pass instead of being pre-counted and resized repeatedly. This also fixes an override/migration panic and a prerelease download ID bug, which matters for reliability in large or tricky dependency graphs.

### **Windows IPC keeps early replies that arrive before write completion** (b598b32)
The send queue now preserves an ack/nack that arrives before libuv reports the write on Windows, instead of dropping it on the floor. That closes a platform-specific race where a child process could be ready before the write callback fired.

### **AOT builtin-resolution no longer over-climbs or loops forever** (e192713)
The AOT compiler’s builtin-use resolution now caches long climbs and can skip over repeated short-circuit rows, preventing builds that never end or overflow the stack. The fix also tightens several position-tracking paths used while lowering expressions.

### **Fetch/stream body handling uses smaller slabs and less allocation** (5b24178)
Streamed fetch bodies start with a smaller slab, and several body/string paths were reshaped to avoid unnecessary buffering and reallocations. This should reduce memory pressure and improve throughput for streaming-heavy workloads.

### **Text decoding and crypto updates get faster on common inputs** (d2aab8f, 342ce8d, a6233f4)
Latin-1/UTF-8 decoding is now faster for short or mostly ASCII text, HMAC update no longer pays an extra Buffer conversion for UTF-8 strings, and `Bun.spawn` builds env lines/arguments in one allocation. These are performance wins on hot paths without changing output bytes.

### **Bun.diff avoids a search that cannot finish** (a22f266)
The diff engine now skips an expensive search path when it can already determine the search can’t complete. That trims a pathological case in text diffing and avoids wasted work.

### **Other misc changes**
- CI images now bake in qemu for `verify-baseline` (1099a5e)
- Misc install refactors and test updates around retries, lockfiles, and migrations
- Additional follow-ups for Bun test/Vitest compatibility
- Minor internal cleanup across install, AOT, and HTTP code paths
