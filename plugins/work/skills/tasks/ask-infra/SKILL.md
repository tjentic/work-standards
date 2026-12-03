---
name: ask-infra
description: Use to draft a request for infrastructure or access when a deployment, pipeline or environment is blocked by something we do not hold, such as "ask infra", "ask DevOps" or a message requesting a grant.
---

# Ask for infrastructure or access

Draft a request to the owner of the infrastructure or access, following `work:ask`. Provider commands and routing come from the project's instructions or the `company` plugin.

1. **Establish the blocker.** Confirm it is access or environment, not a defect you can fix. From provider evidence and the employer's procedures, find what the user can do at the exact scope, counting inherited, group and self-activated roles, and whether the recipient can do the action. Mark each check you could not run unverified and ask the owner to confirm or route it. Where evidence exists, name a working comparable environment and the difference.
2. **Draft at most four sentences:** what failed and where, the exact principal and scope, the concrete grant or change, and the verified blocker. A verified difference from a working environment may be the one supporting reason. Ask for an existing permission shape that meets the need, and keep the evidence for follow-up.
3. **Keep working** on what the permission can't change, with blocked deployments and approvals parked. Rerun a known failure only once evidence shows the state changed.

```text
Draft: The dev pipeline fails to pull `base-image` from `shared-registry`. Its principal `dev-pipeline` has no pull role on that registry. Could you grant `Pull` on `shared-registry` to `dev-pipeline`? The test pipeline already has it and pulls fine.
```

## Check

Check that the request names the principal, scope and exact grant, verifies or marks unverified the capability on both sides, and is four sentences or fewer.
