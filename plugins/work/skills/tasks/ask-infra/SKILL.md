---
name: ask-infra
description: Use to draft a request for infrastructure or access when a deployment, pipeline or environment is blocked by something we do not hold, such as "ask infra", "ask DevOps" or a message requesting a grant.
---

# Ask for infrastructure or access

Draft a request to whoever owns infrastructure or access. The shared rules in `work:ask` apply first. Provider commands and routing come from the project's instructions or the `company` plugin.

1. **Establish the blocker.** Tell an access or environment blocker from a defect you can fix. Find what the user can do at the exact scope, including inherited and group roles and any role they can activate themselves, and whether the recipient can perform the action, from provider evidence and the employer's procedures. Where a check is unavailable, say what is unverified and ask the owner to confirm or route it. Where evidence exists, name a comparable environment that works and the difference.
2. **Draft four sentences at most.** Say what failed and where, name the exact principal and scope, ask for the concrete grant or change, and state the verified capability blocker. A verified difference from a working environment may be the one supporting reason. Put backticks around machine identifiers. Ask for the existing permission shape that meets the need. Keep the evidence for follow-up.
3. **Keep working while you wait.** Continue work the permission cannot change, keep blocked deployments and approvals parked, and rerun a known failure only with evidence that the state changed. A fork in a requirement uses `work:ask-the-team`, and findings on code use `work:draft-comment`.

```text
Request: tell infra the dev pipeline cannot pull from the shared registry.
Draft:   The dev pipeline fails to pull `base-image` from `shared-registry`. Its principal `dev-pipeline` has no pull role on that registry. Could you grant `Pull` on `shared-registry` to `dev-pipeline`? The test pipeline already has it and pulls fine.
Sent:    no.
```

## Check

Check that the request names the principal, the scope and the exact grant, that the capability on both sides is verified or marked unverified, and that it is four sentences or fewer.
