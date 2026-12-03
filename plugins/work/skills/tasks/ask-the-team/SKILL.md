---
name: ask-the-team
description: Use to draft a question to the team that owns a genuinely undecided requirement, behaviour, wording, scope or design, before the unclear part is built.
---

# Ask the team

Draft a question for the people who own an undecided requirement. The shared rules in `work:ask` apply first.

1. **Use the evidence first.** Read the story and its acceptance criteria, its parent and neighbouring stories, design frames, the source code and conventions, recorded decisions, the story's discussion and the history. Render a design when layout, wording, controls, states or flow are the question. An answer recorded in these sources is not an ambiguity. Name only sources you reached.
2. **Decide whether it is yours to decide.** Naming, structure, layering, test shape and other routine engineering choices are yours. Ask only when two reasonable people could build different observable behaviour from the requirements. Send behaviour, wording and scope to their owner, visual decisions to the design owner and an open technical direction to its owner.
3. **Draft the decision.** Lead with the screen, field or action the user sees and the decision you need. When both options are genuinely open, give two concrete options and a recommendation, one supporting reason, a few sentences and one story per draft. For an addition the specification never asks for, ask whether it belongs in scope instead of building it.
4. **Keep the safe work moving.** Draft before building the unclear part. Carry on with everything the answer cannot change, leave the undecided behaviour unbuilt, and hold back any existing version of it from delivery until the decision arrives. Keep the evidence and costs you found for the follow-up.

```text
Request: the story never says whether archived orders appear in search.
Draft:   Hi team, on the Orders search page, should archived orders show in the results? Either hide them, or show them with an `Archived` tag. I'd hide them, since the story only mentions active orders.
Sent:    no. The filter is not built until the answer arrives.
```

## Check

Check that the question is one only the owner can settle, that, when both options are genuinely open, it names two options and a recommendation, and that the unclear behaviour is not built meanwhile.
