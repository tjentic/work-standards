---
name: personal-tooling
description: Use when setting up or using agent tooling, instructions, plugin selections, plans or notes in an employer's repository, to keep them out of its commits, branches, pull requests and tracker.
---

# Personal tooling in an employer's repository

Owns where the user's own agent tooling lives in a repository an employer owns.

Keep the user's agent instructions, plugin selections, plans and notes in the clone's personal layer, which Git never commits, with no branch, pull request or tracker item. Keep local instruction files and imports of the user's own knowledge documents out of the working tree, and exclude any other clone-specific file from Git.

## Check

After setup, check that `git status` lists no new tracked file and nothing was committed, branched or opened for it.
