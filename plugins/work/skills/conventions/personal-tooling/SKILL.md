---
name: personal-tooling
description: Use when setting up or using agent tooling, instructions, plugin selections, plans or notes in an employer's repository, to keep them out of its commits, branches, pull requests and tracker.
---

# Personal tooling in an employer's repository

Owns where the user's own agent tooling lives when they work in a repository an employer owns.

- Keep the user's agent instructions, plugin selections, plans and notes in the clone's personal layer, which Git never commits, and exclude any other clone-specific file from Git. They get no commit, branch, pull request or tracker item.
- Keep local instruction files and imports of the user's own knowledge documents out of the clone.

```text
Select the work plugin for an employer's repository: in the clone's personal layer, not in the repository's committed settings.
git status afterwards shows no new tracked file.
```

## Check

After setting up tooling in an employer's repository, check that `git status` lists no new tracked file and that nothing was committed, branched or opened as a pull request for it.
