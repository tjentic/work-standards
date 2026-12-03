---
name: feature-plan
description: Use when starting, continuing or handing off a story that belongs to a Feature with several stories, to keep one shared plan that carries the agreed design and the order things go live.
---

# Feature plan

Keep one plan per Feature on a Confluence page under the Feature, or in the user's personal space there, found from a story by searching for its parent Feature's reference. It holds:

- the Feature's reference and canonical URL; the agreed design page, marked as the source of truth, with its version; any walkthrough or review notes, marked as explanation;
- the seams: who emits what, who reads it and what carries it;
- the cross-repository gates: what must be live before what;
- the stories in order, each with its item URL, repository, state, branch, pull requests and the gate it waits on;
- open decisions and gates, each with who resolves it;
- `## Next Steps`: the next increment and what it needs.

Record each item's state as last read from the tracker, which owns it, and correct it when they disagree.

1. **Start every session** by reading the plan in full, the agreed design (at least the sections the increment touches), then any walkthrough, which defers to the design. Reconcile the Feature's child stories and the story's state with the tracker.
2. **Do one increment:** the next story's pull requests. A cross-repository gate orders deploys, not branches: wait for it or note it in the pull request. Keep a new story in the plan until it is refined, and create its tracker item only once the user approves.
3. **Close the increment** by updating the plan in place: story states, pull requests, gates met, decisions resolved, findings that change a later story or seam, and `## Next Steps`. Hand off the next increment pointing to the plan, the agreed design and the next story.

## Check

Check that the plan was read in full first, its story states match the tracker, and the handoff names the plan, the agreed design and the next story.
