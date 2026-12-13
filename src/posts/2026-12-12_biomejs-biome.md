---
date: 2026-12-12
repo: biomejs/biome
size: L
title: "Biomes adds a wave of new lint rules"
excerpt: "Biome shipped six new nursery lint rules, plus a performance improvement and a fix for an unsafe autofix."
commits: 10
authors: [dyc3]
commit_authors: {"6da52a9": dyc3, "751a127": dyc3, "f626d12": dyc3, "ec307b1": dyc3, "1a97493": dyc3, "56facc8": dyc3, "e4f87bc": dyc3, "b0cba6c": dyc3, "ea4a8a5": dyc3}
---

### **New nursery rule: `noUnsafeMemberAccess`** (751a127)
Flags property access on values typed as `any`, plus computed access where the key is `any`. This closes a common TypeScript safety hole and adds config/schema/migration support so the rule can be enabled and migrated like the rest.

### **New nursery rule: `useAwaitInsteadOfThen`** (f626d12)
Adds a rule that prefers `await` over `.then()`, `.catch()`, and `.finally()` chains inside functions. It brings along the full analyzer implementation, tests, and ESLint migration mapping.

### **New nursery rule: `usePackageJsonValidOs`** (ec307b1)
Introduces validation for the `os` field in `package.json`, ensuring it’s an array of known operating systems. That helps catch invalid package metadata before publish-time surprises.

### **New nursery rule: `usePromiseParamNames`** (1a97493)
Checks the executor passed to `new Promise()` so its parameters follow the expected `resolve`/`reject` naming pattern, with configurable allowed aliases. This is a correctness and readability rule with autofix-ready plumbing.

### **New nursery rule: `useRegexIgnoreCase`** (56facc8)
Adds a regex simplification rule that recommends using the `i` flag when a character class or pattern can be made case-insensitive without changing meaning. The implementation includes a substantial regex-syntax dependency bump and large pattern-matching logic.

### **New nursery rule: `useSetHas`** (e4f87bc)
Detects repeated `includes()` checks on arrays that would be better modeled as a `Set`. This is the biggest new rule of the day and can meaningfully improve both code clarity and runtime behavior in hot paths.

### **New nursery rule: `useConsistentGenericConstructors`** (b0cba6c)
Enforces a single place for constructor type arguments: either on the `new` call or on the type annotation. This helps keep generic constructor usage consistent across TypeScript codebases and includes migration/schema updates.

### **Perf: skip `noImportCycles` work outside the SCC** (6da52a9)
The `noImportCycles` linter now avoids analyzing modules that aren’t part of the file’s strongly connected component. That should reduce unnecessary graph work and make cycle checks faster on larger projects.

### **Fix: `useObjectSpread` autofix now avoids ASI hazards** (ea4a8a5)
The `useObjectSpread` fix now inserts a semicolon when replacing an `Object.assign()` call after an unterminated statement, preventing accidental function-call parsing. This is a practical bug fix for a potentially dangerous auto-correction.

### Other misc changes
- Release housekeeping and changeset cleanup (1 commit)
