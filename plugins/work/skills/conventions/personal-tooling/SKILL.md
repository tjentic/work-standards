---
name: personal-tooling
description: Use when setting up or using agent tooling, instructions, plugin selections, plans or notes in an employer's repository, to keep them out of its commits, branches, pull requests and tracker.
---

# Personal tooling in an employer's repository

Owns where the user's own agent tooling lives when they work in a repository an employer owns.

## Agreed

- Personal agent tooling in an employer's repository gets no commit, no branch, no pull request and no tracker item. This covers agent instructions, plugin selections, plans and notes that are the user's own. Keep them in the clone's personal layer, which Git never commits, and exclude any other clone-specific file from Git. Why: the employer's repository is the employer's, and the personal layer keeps the employer from ever seeing the user's tooling. Source: [TJ Agents `company:work-context`](https://github.com/tj-agents/company/blob/db2ceba8edfd88aeb3210fea50bed8a1685caa79/plugins/company/skills/work-context/SKILL.md) (personal agent wiring never touches work surfaces); [TJentic plan, design before code](https://github.com/tjentic/tjentic/blob/c2f9be2068cc75fd391bb37cea39e891c21beec3/plans/migration/PLAN.md#design-before-code-in-every-project) (Tommy, 2026-11-30).
- Do not add local instruction files or imports of the user's own knowledge documents to an employer's clone. Why: a stray file shows up in the employer's review and history. Source: [TJ Agents `company:work-context`](https://github.com/tj-agents/company/blob/db2ceba8edfd88aeb3210fea50bed8a1685caa79/plugins/company/skills/work-context/SKILL.md).

```text
Select the work plugin for an employer's repository: in the clone's personal layer, not in the repository's committed settings.
git status afterwards shows no new tracked file.
```

## Check

After setting up tooling in an employer's repository, check that `git status` lists no new tracked file and that nothing was committed, branched or opened as a pull request for it.
