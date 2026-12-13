---
date: 2026-12-12
repo: oven-sh/bun
size: L
title: "Bun lands AOT, TLS fix, and QUIC refactors"
excerpt: "Major compiler/runtime changes, including new AOT options, an HTTP/TLS security fix, and large internal ownership refactors."
commits: 22
authors: [dylan-conway, alii, Jarred-Sumner, robobun, sosukesuzuki]
commit_authors: {"6899564": dylan-conway, "d5bcac4": dylan-conway, "bd8099a": dylan-conway, "1b282fc": dylan-conway, "7a0dc3f": alii, "c2427e5": alii, "a0fe55f": alii, "f0e169c": Jarred-Sumner, "7ea729e": Jarred-Sumner, "379e8ce": sosukesuzuki}
---

**AOT compiler gets new flags, stricter behavior, and output changes** (7a0dc3f, c2427e5, a0fe55f, f0e169c, 7ea729e)
Bun's ahead-of-time compiler got a substantial pass: unknown compile flags are now refused, several options were renamed, and the feature is being labeled experimental in docs and completions. The build pipeline also gained separate handling for `.d.ts`/`.aot.ts` outputs and broader library typing support for data-entry files, while the AOT pipeline picked up faster object/import handling and new reachability/lowering logic.

**Security fix: TLS resumptions no longer bypass PSK callbacks** (6899564)
BoringSSL session resumption is now constrained so resumed handshakes can't skip `pskCallback`, closing CVE-2026-143937. The fix also changes session-ticket behavior for servers using PSK and updates the Node/TLS test coverage to reflect the new semantics.

**HTTP request ownership was made typed and thread-safe** (bd8099a)
HTTP request internals were overhauled to replace erased callback/context state with a typed `RequestOwner`, split state by thread, and rework URL handling around borrowed/owned parsed URLs. This is a large refactor that substantially reduces `unsafe` use and should make request lifetime and cross-thread behavior easier to reason about.

**node:quic now passes lsquic connections and streams by reference** (1b282fc)
The QUIC shim and runtime wrappers were refactored so lsquic connections/streams are handled through references instead of copy-style pointer wrappers. That tightens invariants around opaque connection/stream handles and reduces aliasing risk in `node:quic`.

**Hardened malloc build mode and CI support were added** (379e8ce)
Bun now has a `--hardened-malloc=on` build profile, with CI/pipeline wiring to build and test it separately from the existing hardened profile. This adds another security-focused build configuration and new test selection logic for allocator-sensitive cases.

**AOT executables follow forked entrypoints and data values get typed JSON output** (7ea729e, a0fe55f)
Compiled executables now follow explicit `fork()` / `cluster.setupPrimary()` entrypoint files instead of only the original process path, which makes multi-entry AOT builds behave more like plain Bun. Separately, JSON/TOML/YAML/XML entry points now get type-shaped output during bundling, including support for user-authored `.d.yaml.ts` / `.d.ts` type definitions.

**HTTP/3 listen/bind behavior was corrected across platforms** (d5bcac4)
HTTP/3 test servers now bind to `127.0.0.1` when that's what tests dial, and Windows client UDP sockets are made exclusive to avoid port-sharing glitches. This addresses intermittent handshake failures and makes HTTP/3 test networking more deterministic.

### Other misc changes
- Test flake fixes and bound adjustments across AOT, bundler, VM, glob, git, install, check, and fetch tests (multiple commits).
- A macOS CI maintenance change removes the `coresymbolicationd` symbol cache on bare agents.
- `mordant` was moved into `tools/mordant`, and its repo license was switched to MIT.
- Several internal size/layout cleanup commits shrank structs and removed dead fields.
