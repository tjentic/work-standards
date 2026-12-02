---
name: designs
description: Use when choosing the level of a change at an employer, or writing, placing or getting acceptance for its requirements and design, especially a database migration.
---

# Designs at work

Owns what changes at an employer: the floors that raise a change's level, where requirements and designs live, how they link the product owner's PRD, and who accepts them. The levels themselves are `design:levels`, the contents are `design:requirements` and `design:approach`, the procedure is `design:write`, and a page on Confluence also follows `work:confluence`.

## Agreed

### Floors

- These changes need at least a full level, however small they look: a migration of a database that other people or services depend on; a published API or contract; production configuration; authentication or personal data. Every other change a user can see needs at least a brief. The user may still lower the level for one change, as `design:levels` allows. Why: at an employer a migration can lock a table in production, break a reader deployed separately or lose data nobody can rebuild. A contract or configuration change reaches teams who never saw it, and the database can't be wiped and rebuilt as a personal project's can. Source: Tommy, 2026-12-01 and 2026-12-02.

### Where it lives

- Requirements and designs live where the team keeps designs, normally Confluence under the Feature or the area the change touches. The place comes from the clone's personal settings, never from a file in the employer's repository. Never commit them to the employer's repository unless the team keeps its designs there. Why: an employer's repository carries only what the team chose, as `work:personal-tooling` says, and the team reads designs where it keeps them. Source: Tommy, 2026-12-02.

### Requirements and approvers

- When the product owner has a PRD, it stands in for the product requirements. Link it at the version you read and never copy it. Our requirements page adds only what it leaves out: constraints, engineering non-goals and observable "done when" checks. Never call our page a PRD. Why: the PRD is the product owner's, a copy drifts from it, and a page of ours under that name reads as overriding theirs. Source: Tommy, 2026-12-02.
- The product owner accepts the product requirements through their PRD. At a full level, expect the colleague who owns the area to talk the design through with the user; draft that request with `work:ask-person`. The user then accepts each page, through TJentic where it runs. Where the team has its own review board or approvers, theirs wins. Why: at an employer the people who own the product and the area carry the consequences, and the team's process is not ours to replace. Source: Tommy, 2026-12-02; [TJ Agents `company:design-first`](https://github.com/tj-agents/company/blob/db2ceba8edfd88aeb3210fea50bed8a1685caa79/plugins/company/skills/design-first/SKILL.md) step 3.
- Use the team's template when it has one; otherwise follow `design:approach` for contents and length. Review it independently as `design:write` says, plus any human review the team's process requires. Why: a team reads its own template faster, and an agent's review doesn't replace the team's. Source: Tommy, 2026-12-02.

## Check

Before work on a change at an employer starts, check that its level is at or above every floor above, unless the user lowered it, and that its pages live where the team keeps designs, not in the employer's repository. Check that the requirements link the product owner's PRD where one exists and never copy it, and that the approvers the team requires have accepted it before the code.
