---
date: 2026-12-17
repo: oven-sh/bun
size: L
title: "Bun ships a wave of compiler fixes"
excerpt: "Windows AOT unwind fixes, bundler regressions, parser correctness fixes, and a malloc memory reduction headline Bun's day."
commits: 54
authors: [sosukesuzuki, alii, dylan-conway, Jarred-Sumner]
commit_authors: {"7520137": sosukesuzuki, "21534cb": dylan-conway, "4d4fe1f": alii, "417f370": alii, "e8b2e84": sosukesuzuki, "5ed88bb": alii, "400deb1": alii, "41969ad": alii, "0c85699": alii, "70e390d": alii, "ad9566b": sosukesuzuki, "24ae0c9": sosukesuzuki, "b0d1662": dylan-conway, "db80dca": dylan-conway, "f0266cc": dylan-conway, "b0169db": dylan-conway, "101d09e": Jarred-Sumner}
---

**Windows arm64 AOT exceptions now propagate correctly** (21534cb)
Bun fixes a Windows arm64 bug where exceptions raised inside `--aot` code could bypass outer handlers and terminate the program. The PE/unwind changes also add exception-directory rows for `.buncode`, which matters for reliable error handling in compiled executables.

**TLS sockets, certificate trust, and server behavior tightened up** (101d09e)
This updates Bun's TLS stack to handle socket shutdown and write ordering more like Node, while also expanding certificate handling rules. It also adds distrust rules for specific SPKI hashes and time-bounds for some roots/intermediates, which is a security-sensitive change.

**The bundler gets a broad correctness pass** (4d4fe1f)
Several sourcemap and metafile issues from the earlier bundler regressions are fixed, including HTML import manifest handling and CSS source-map-related file selection. These are user-visible build correctness fixes, especially for standalone output and source maps.

**`--no-bundle` is faster and uses less memory** (417f370)
The bundler's no-bundle path was reworked to reduce overhead in runtime inlining, source map generation, transpilation, and CLI build plumbing. This should improve build-time performance and memory use for users who rely on transpile-only flows.

**Parser regressions from #50396 continue to be rolled back** (e8b2e84)
This fixes cases where unused expressions were incorrectly dropped even though they could throw or invoke user code, including `!class {}` and `void`/IIFE-related cases. It restores correctness in minification and AOT output where observable side effects must be preserved.

**TypeScript parsing behavior is restored for decorators and related syntax** (5ed88bb)
Bun reverts a set of parser/lowering changes that broke TypeScript behavior around decorators, class lowering, and import handling. That matters for users compiling TS with decorators, where output and metadata must stay compatible with prior Bun behavior.

**Bundler/CommonJS ordering, await, and comment handling are fixed** (400deb1)
This commit repairs multiple bundling regressions around CommonJS conversion, `await` handling, JSX/comments, and DCE behavior. It helps preserve semantics in bundled output and reduces surprises in minified builds.

**CSS module class names are now isolated per chunk** (41969ad)
CSS modules no longer share class-name copies across chunks, avoiding collisions when the same module is emitted in multiple outputs. This is an important correctness fix for multi-chunk builds and AOT metadata generation.

**`build --library` keeps exported names and module semantics** (0c85699, 70e390d)
These commits adjust library-mode behavior so imports are left as written when appropriate, warnings are emitted instead of silently rewriting, and exports from multi-entry library builds keep stable names. That improves compatibility for published libraries and generated declaration files.

**`bun test` isolation and deep mock loading are fixed** (7520137, 24ae0c9)
`--isolate` no longer sometimes keeps finished files alive due to stray stack references, and loading mocks for deeply imported modules is optimized again. These are runtime test-environment fixes that improve both correctness and performance.

**`fs.promises.writeFile()` stops padding files with NUL bytes** (f0266cc)
Writing async iterables no longer over-truncates files after buffered writes flush, which had been extending output with stray zero bytes. This is a clear data-corruption bug fix for Node-compatible file writes.

**A Bun build crash in `dts: true` is fixed** (b0169db)
`Bun.build({ dts: true })` no longer panics about insufficient stack in a path that should not have needed that checker at all. That restores a core API path used for declaration-file generation.

**Error stack capture no longer crashes after Babel wraps stack formatting** (ad9566b, b0d1662)
`Error.captureStackTrace()` and `util.getCallSites()` were fixed to avoid use-after-free crashes with async frames and to accept objects when Babel has replaced `Error.prepareStackTrace`. This is a stability fix for stack-trace tooling and libraries like axios/follow-redirects.

**Formatting now rejects broken CSS instead of rewriting it** (db80dca)
`bun fmt` no longer silently rewrites malformed `@media` / `@custom-media` blocks into invalid output. It now reports the parse error and leaves the file unchanged, which is a safer formatter behavior.

### Other misc changes
- Dependency bumps and WebKit SHA refreshes
- Docs and completion updates for compiler/CSS behavior
- Small internal refactors and test-only adjustments
- Minor parser/minifier edge-case fixes
