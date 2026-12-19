---
date: 2026-12-18
repo: biomejs/biome
size: L
title: "Biome ships new GitHub Actions and Solid rules"
excerpt: "Major lint additions for GitHub Actions, Solid, CSS, and parser fixes, plus a few targeted bug fixes."
commits: 8
authors: [Netail, dyc3, vibbix, necofuryai, Yumeo0, abinrajmk8]
commit_authors: {"7d3e449": Netail, "1db2329": Netail, "6192ac6": vibbix, "838a2cc": necofuryai, "92d0ce2": Yumeo0, "96cc352": abinrajmk8}
---

### **GitHub Actions step names are now enforced** (7d3e449)
Biome adds `useGithubActionsWorkflowStepName`, a new nursery rule that requires every GitHub Actions step to have a non-empty `name`. The YAML analyzer and schema were extended to understand workflow steps more precisely, so this now plugs a real gap in workflow linting.

### **GitHub Actions job names are now enforced** (1db2329)
Biome also adds `useGithubActionsWorkflowJobName`, which requires GitHub Actions jobs to have a non-empty `name`. This strengthens workflow readability and brings the job-level check in line with the existing workflow naming rules.

### **New Solid rule blocks early returns that break reactivity** (92d0ce2)
A new nursery rule, `noSolidEarlyReturn`, was added to catch early returns and conditional return expressions in Solid components. That matters because Solid component functions run once, so these patterns can silently break reactivity; the ESLint migration path was updated too.

### **SCSS parent selector suffixes now count for unused-class detection** (6192ac6)
`noUnusedClasses` now understands SCSS parent selector suffixes like `&__element` and checks the generated class name, such as `block__element`, instead of missing it. This closes a false negative for nested SCSS patterns and makes the rule much more accurate in real stylesheets.

### **Anchor-content lint no longer flags paired custom components** (838a2cc)
`useAnchorContent` was fixed for Vue, Svelte, and Astro so paired custom components like `<Icon></Icon>` count as content inside links. The Astro special case for `Image` is now handled correctly too: its children no longer count, and only usable accessibility attributes satisfy the rule.

### **JavaScript parser now accepts `delete` on sequence expressions** (96cc352)
The JS parser now handles expressions like `delete (a, b)` correctly instead of rejecting them. That fixes a real syntax bug involving `delete` operands that are sequence expressions, including cases that end in a private member or identifier.

### **Other misc changes**
- Rule metadata and unsupported-rule mappings updated.
- ESLint migration mappings expanded for additional rules.
- AGENTS guidance updated to avoid picking up untriaged or claimed issues.
