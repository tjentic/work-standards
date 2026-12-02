---
name: feature-plan
description: Use when starting, continuing or handing off a story that belongs to a Feature with several stories, to keep one shared plan that carries the agreed design and the order things go live.
---

# Feature plan

A large Feature is split into stories. Each story is separate work, usually one or two pull requests, but each needs the whole picture: the agreed design, the seams between repositories and the order things go live. One plan per Feature carries that picture from session to session. A session that reads only its story, or only a walkthrough of the design, misses the decisions the design page holds. Source: [TJ Agents `company:feature-plan`](https://github.com/tj-agents/company/blob/db2ceba8edfd88aeb3210fea50bed8a1685caa79/plugins/company/skills/feature-plan/SKILL.md).

## The plan

Keep one plan per Feature, never in an employer repository or in a tracker item. Keep it on a Confluence page under the Feature, or in the user's personal space there. Why: the employer's information stays on the employer's systems, a machine-local plan is lost with the machine, and a personal repository would hold employer data. Source: Tommy, 2026-12-02. A session that holds only a story finds the plan by searching for its parent Feature's reference. The plan holds:

- the Feature's reference and its canonical URL, and the design pages: the agreed design marked as the source of truth, with its version, and any walkthrough or review notes marked as explanation;
- the seams: who emits what, who reads it and what carries it;
- the cross-repository gates: what must be live before what, because Git cannot stack across repositories;
- the stories in order, each with its item URL, repository, state, branch, pull request links and the gate it waits on;
- the open decisions and gates, each with who resolves it;
- `## Next Steps`: the next increment and what it needs.

The tracker owns item state. The plan records the state as last read, and you correct it when the tracker disagrees. Why: two copies of a state drift, and the tracker is the one the team reads. Source: [TJ Agents `company:feature-plan`](https://github.com/tj-agents/company/blob/db2ceba8edfd88aeb3210fea50bed8a1685caa79/plugins/company/skills/feature-plan/SKILL.md) (the feature plan).

## Procedure

1. **Start every session.** Read the plan in full. Read the agreed design page it links, at least the sections the increment touches, then any walkthrough: a walkthrough explains the design and does not replace it. Read the Feature in the tracker and reconcile its child stories with the plan's. Read the story and reconcile its state. Why: the plan can be stale, and the design holds the decisions. Source: [TJ Agents `company:feature-plan`](https://github.com/tj-agents/company/blob/db2ceba8edfd88aeb3210fea50bed8a1685caa79/plugins/company/skills/feature-plan/SKILL.md) (start every session).
2. **Do one increment.** Do the next story's pull request or requests. A cross-repository gate orders deploys, not branches: wait for it, or note it in the pull request. A new story stays in the plan until it is refined, and gets a tracker item only when the user approves creating it. Source: [TJ Agents `company:feature-plan`](https://github.com/tj-agents/company/blob/db2ceba8edfd88aeb3210fea50bed8a1685caa79/plugins/company/skills/feature-plan/SKILL.md) (do one increment).
3. **Close the increment.** Update the plan in place: story state, pull request links, gates met, decisions resolved, findings that change a later story or seam, and `## Next Steps`. Then hand off the next increment. Every pointer in the handoff names the plan, the agreed design page and the next story. Why: the next session starts from the plan, not from memory. Source: [TJ Agents `company:feature-plan`](https://github.com/tj-agents/company/blob/db2ceba8edfd88aeb3210fea50bed8a1685caa79/plugins/company/skills/feature-plan/SKILL.md) (close the increment).

```text
Why:  the plan's next increment is story ORD-<id>, publish order events from the outbox.
Read: the Feature plan for order events, the agreed design at https://wiki.example.invalid/design/order-events, and story ORD-<id>.
Then: do the plan's `## Next Steps`.
```

## Check

Check that the plan was read in full before work began, that its story states match the tracker, and that the handoff names the plan, the agreed design and the next story.
