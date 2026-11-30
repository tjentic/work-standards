---
name: ask-the-team
description: Use to draft a question to the team that owns a genuinely undecided requirement, behaviour, wording, scope or design, before the unclear part is built.
---

# Ask the team

Draft a question for the people who own an undecided requirement. The shared rules in `work:ask` apply first.

1. **Use the evidence first.** Read the story and its acceptance criteria, its parent and neighbouring stories, any design frames, the source code and repository conventions, recorded decisions, the story's discussion and the history. Render a design when layout, wording, controls, states or flow are the question. An answer already recorded in these sources is not an ambiguity. Do not say you checked a source you could not reach. Why: a question the sources already answer wastes the owner's time. Source: [TJ Agents `work:ask-the-team`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/the-team/SKILL.md).
2. **Decide whether it is yours to decide.** Naming, structure, layering, test shape and other routine engineering choices are yours. Ask the team only when two reasonable people could build different observable behaviour from the requirements you have. Send behaviour, wording and scope to their owner, visual decisions to the design owner and an open technical direction to its owner. Asking the user to choose a requirement is not asking its owner. Source: [TJ Agents `work:ask-the-team`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/the-team/SKILL.md).
3. **Draft the decision.** Lead with the screen, field or action the user sees and the decision you need. When both options are genuinely open, give two concrete options and a recommendation. Give at most one supporting reason, keep to a few sentences, and cover one story per draft. If the specification never asks for an addition, do not build it and invite a veto: ask whether it belongs in scope, without defending a built version. Never turn the question into a report about branches or review state. Source: [TJ Agents `work:ask-the-team`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/the-team/SKILL.md).
4. **Keep the safe work moving.** Draft before building the unclear part. Carry on with everything the answer cannot change, and leave the undecided behaviour unbuilt. If it already exists, hold that part back from delivery until the decision arrives. Do not pick an option to avoid waiting, and do not add a source comment as a substitute for the answer. Keep the evidence and the costs you found for the follow-up. Why: building the unclear part commits the team to a guess. Source: [TJ Agents `work:ask-the-team`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/the-team/SKILL.md).

```text
Request: the story never says whether archived orders appear in search.
Draft:   Hi team, on the Orders search page, should archived orders show in the results? Either hide them, or show them with an `Archived` tag. I'd hide them, since the story only mentions active orders.
Sent:    no. The filter is not built until the answer arrives.
```

## Check

Check that the question is one only the owner can settle, that, when both options are genuinely open, it names two options and a recommendation, and that the unclear behaviour is not built meanwhile.
