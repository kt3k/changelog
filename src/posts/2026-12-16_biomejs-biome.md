---
date: 2026-12-16
repo: biomejs/biome
size: M
title: "Biomes adds GitHub Actions workflow-name lint"
excerpt: "Introduced a new nursery rule requiring GitHub Actions workflows to define a non-empty top-level name, with config and test coverage."
commits: 1
authors: [Netail]
commit_authors: {"4f46ea9": Netail}
---

### **New nursery rule enforces GitHub Actions workflow names** (4f46ea9)
Biome now ships `useGithubActionsWorkflowName`, a YAML lint rule that flags GitHub Actions workflows missing a top-level `name` or using an empty/invalid one. The change also wires the rule into configuration, diagnostics, and rule docs so it can be enabled and reported like other nursery checks.

### Other misc changes
- Added rule options plumbing and generated config entries for the new nursery rule.
- Extended YAML analyzer handling for GitHub Actions workflow metadata.
- Added invalid-case fixtures and snapshots covering blank, empty, missing, null, boolean, and document-marker name cases.
- Added a changeset entry and updated rule documentation utilities.
