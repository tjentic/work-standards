---
name: ask-infra
description: Use to draft a request for infrastructure or access when a deployment, pipeline or environment is blocked by something we do not hold, such as "ask infra", "ask DevOps" or a message requesting a grant.
---

# Ask for infrastructure or access

Draft a request to whoever owns infrastructure or access. The shared rules in `work:ask` apply first. Provider commands and routing come from the project's instructions or the `company` plugin, not from this task.

1. **Establish the blocker.** Tell an access or environment blocker from a defect you can fix. Find out what the user can do at the exact scope, including inherited and group roles and any role they can activate themselves, and whether the proposed recipient can perform the action. Never infer either from a job title, an incomplete role list or someone having done it before. Use the provider evidence and the employer's procedures to check both sides. Where a check is unavailable, say what is unverified and ask the owner to confirm or route it; do not claim the user cannot do it or the recipient can. Where evidence exists, name a comparable environment that works and the difference. Why: a request built on a guess about who can do what is refused or misrouted. Source: [TJ Agents `work:ask-infra`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/infra/SKILL.md).
2. **Draft four sentences at most.** Say what failed and where, name the exact principal and scope, ask for the concrete grant or change, and state the verified capability blocker. A verified difference from a working environment may be the one supporting reason when it helps the owner act. Put backticks around machine identifiers. Ask for the existing permission shape that meets the need, never broader access. Keep command walkthroughs, role dumps, pipeline mechanics and the full investigation out; keep the evidence for follow-up. Why: the owner needs the ask and the scope, not the investigation. Source: [TJ Agents `work:ask-infra`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/infra/SKILL.md).
3. **Keep working while you wait.** Continue work the permission cannot change. Keep blocked deployments and approvals parked, and do not rerun a known failure without evidence that the relevant state changed. A fork in a requirement uses `work:ask-the-team`, and findings on code use `work:draft-comment`. Source: [TJ Agents `work:ask-infra`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/infra/SKILL.md).

```text
Request: tell infra the dev pipeline cannot pull from the shared registry.
Draft:   The dev pipeline fails to pull `base-image` from `shared-registry`. Its principal `dev-pipeline` has no pull role on that registry. Could you grant `Pull` on `shared-registry` to `dev-pipeline`? The test pipeline already has it and pulls fine.
Sent:    no.
```

## Check

Check that the request names the principal, the scope and the exact grant, that the capability on both sides is verified or marked unverified, and that it is four sentences or fewer.
