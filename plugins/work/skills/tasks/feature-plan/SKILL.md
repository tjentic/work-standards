---
name: feature-plan
description: Use when starting, continuing or handing off a story that belongs to a Feature with several stories, to keep one shared plan that carries the agreed design and the order things go live.
---

# Feature plan

A large Feature is split into stories, each needing the whole picture: the agreed design, the seams between repositories and the order things go live. One plan per Feature carries it from session to session.

## The plan

Keep one plan per Feature on a Confluence page under the Feature, or in the user's personal space there. A session that holds only a story finds it by searching for its parent Feature's reference. The plan holds:

- the Feature's reference and canonical URL, and the design pages: the agreed design marked as the source of truth, with its version, and any walkthrough or review notes marked as explanation;
- the seams: who emits what, who reads it and what carries it;
- the cross-repository gates: what must be live before what;
- the stories in order, each with its item URL, repository, state, branch, pull request links and the gate it waits on;
- the open decisions and gates, each with who resolves it;
- `## Next Steps`: the next increment and what it needs.

The tracker owns item state. The plan records the state as last read, corrected when the tracker disagrees.

## Procedure

1. **Start every session.** Read the plan in full, the agreed design page it links (at least the sections the increment touches), then any walkthrough, which explains the design and does not replace it. Reconcile the Feature's child stories and the story's state with the tracker.
2. **Do one increment.** Do the next story's pull request or requests. A cross-repository gate orders deploys, not branches: wait for it, or note it in the pull request. A new story stays in the plan until it is refined, and gets a tracker item only when the user approves.
3. **Close the increment.** Update the plan in place: story state, pull request links, gates met, decisions resolved, findings that change a later story or seam, and `## Next Steps`. Then hand off the next increment, with every pointer naming the plan, the agreed design page and the next story.

```text
Task: the plan's next increment is story ORD-<id>, publish order events from the outbox.
Read: the Feature plan for order events, the agreed design at https://wiki.example.invalid/design/order-events, and story ORD-<id>.
Then: do the plan's `## Next Steps`.
```

## Check

Check that the plan was read in full before work began, that its story states match the tracker, and that the handoff names the plan, the agreed design and the next story.
