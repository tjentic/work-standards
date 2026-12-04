---
name: designs
description: Use when choosing the level of a change at an employer, or writing, placing or getting acceptance for its requirements and design, especially a database migration.
---

# Designs at work

Owns what changes at an employer: level floors, where requirements and designs live, the product owner's PRD and who accepts them. Levels are `design:levels`, contents `design:requirements` and `design:approach`, the procedure `design:write`; a Confluence page also follows `work:confluence`.

- Give at least a full level to a migration of a database others depend on, a published API or contract, production configuration, and authentication or personal data, and at least a brief to any other change a user can see. The user may lower one change's level, as `design:levels` allows.
- Keep requirements and designs where the team keeps designs: normally Confluence under the Feature or the area touched, at the place the clone's personal settings name (`work:personal-tooling`), or the employer's repository when the team keeps them there.
- Link the product owner's PRD, when there is one, at the version you read, as the product requirements. Our page, named requirements, adds only what it leaves out: constraints, engineering non-goals and observable "done when" checks.
- The product owner accepts the PRD. At a full level, the colleague who owns the area talks the design through with the user; draft that request with `work:ask-person`. The user then accepts each page: where the harness provides a tool that records acceptance, use it; otherwise take the user's explicit go. The team's own review board or approvers take precedence.
- Use the team's template, or else `design:approach` for contents and length. Review independently as `design:write` says, plus any human review the team requires.

## Check

Before work starts, check the level meets every floor unless the user lowered it, the pages are where the team keeps designs, any PRD is linked, and the team's approvers accepted them before the code.
