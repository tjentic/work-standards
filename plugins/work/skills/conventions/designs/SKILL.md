---
name: designs
description: Use when choosing the level of a change at an employer, or writing, placing or getting acceptance for its requirements and design, especially a database migration.
---

# Designs at work

Owns what changes at an employer: the floors that raise a change's level, where requirements and designs live, how they link the product owner's PRD, and who accepts them. The levels are `design:levels`, the contents are `design:requirements` and `design:approach`, the procedure is `design:write`, and a page on Confluence also follows `work:confluence`.

## Floors

- These need at least a full level: a migration of a database that other people or services depend on; a published API or contract; production configuration; authentication or personal data. Every other change a user can see needs at least a brief. The user may lower the level for one change, as `design:levels` allows.

## Where it lives

- Requirements and designs live where the team keeps designs, normally Confluence under the Feature or the area the change touches. The place comes from the clone's personal settings, as `work:personal-tooling` says. Commit them to the employer's repository only if the team keeps its designs there.

## Requirements and approvers

- When the product owner has a PRD, it stands in for the product requirements: link it at the version you read. Our requirements page adds only what it leaves out: constraints, engineering non-goals and observable "done when" checks, and is named as requirements.
- The product owner accepts the product requirements through their PRD. At a full level, the colleague who owns the area talks the design through with the user; draft that request with `work:ask-person`. The user then accepts each page, through TJentic where it runs. The team's own review board or approvers take precedence.
- Use the team's template when it has one; otherwise follow `design:approach` for contents and length. Review independently as `design:write` says, plus any human review the team's process requires.

## Check

Before work on a change at an employer starts, check that its level is at or above every floor above, unless the user lowered it, and that its pages live where the team keeps designs. Check that the requirements link the product owner's PRD where one exists, and that the approvers the team requires have accepted it before the code.
