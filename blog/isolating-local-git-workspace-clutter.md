---
title: "Isolating Local Git Workspace Clutter"
description: "How to isolate local scratchpads and debug artifacts using .git/info/exclude without polluting shared repository rules or leaking machine settings to upstream branches."
date: 2026-12-15
tags: ["git", "automation"]
draft: true
---

## Polluted Commits From Local Scratchpads

I keep local markdown notes inside open-source clones to track task context, checklists, and review snippets. The friction starts when `git status` lists these scratchpads alongside modified source files. A routine `git add .` risks accidentally staging my unvetted notes into an upstream pull request, contaminating the commit boundary.

Adding personal rules to the root `.gitignore` is not an option. Even leaving those changes uncommitted causes constant friction during routine branch rebases. Git refuses to rebase branches whenever modified tracked files linger in the working tree. Private notes require an exclusion mechanism that stays completely invisible to Git operations.

---

## Three Scopes For Git Ignores

```text
+-------------------------------------------------------------+
|               Git Exclusion Precedence Model                |
+-------------------------------------------------------------+
|  Priority 1: .gitignore          -> Shared across clones    |
|  Priority 2: .git/info/exclude   -> Local repository rules  |
|  Priority 3: core.excludesFile   -> Global machine fallback |
+-------------------------------------------------------------+
```

Git resolves file exclusion rules through a strict three-tiered evaluation hierarchy:

- Project rules in `.gitignore` hold top priority, applying universally to all contributors across clones.
- Repository rules in `.git/info/exclude` rank second, applying strictly to the local clone without creating tracked diffs.
- Machine rules in `core.excludesFile` act as a global fallback across every repository on the host.

Standard workflows often jump straight from root `.gitignore` files to global machine configurations, bypassing the local repository tier entirely. Using `.git/info/exclude` provides the missing boundary: it applies standard pattern syntax privately within `.git/`, hiding scratch files from `git status` without modifying tracked workspace files.

---

## Putting Local Excludes To Work

Configuring `.git/info/exclude` takes seconds and follows standard ignore syntax. I name my scratch directory `z-local/` so file explorers sort it to the bottom of the project tree. Adding `z-local/` to the exclude file ensures my notes never leave the local clone, keeping my working tree clean while upstream pull requests remain untouched.

Inside `z-local/`, temporary artifacts stay isolated without breaking repository hygiene. I use that directory to hold task checklists, draft commit messages, temporary diffs, and review snippets directly alongside the source code. Once my pull request is merged, archiving or deleting the folder requires a single command.

---

## Conclusion

Exclusion boundaries require balancing contributor isolation against repository hygiene. In my workflow, adding private scratch patterns to root `.gitignore` files polluted upstream diffs and blocked branch rebases, while global machine rules risked ignoring directories another project intentionally tracks.

Using `.git/info/exclude` gives me an ideal containment boundary. It isolates my task checklists and debug artifacts within the local clone's metadata, keeping context close to the code while guaranteeing zero leakage into upstream pull requests.

