---
name: ask-the-team
description: Use to draft a question to the team that owns a genuinely undecided requirement, behaviour, wording, scope or design, before the unclear part is built.
---

# Ask the team

Draft a question for the owners of an undecided requirement, following `work:ask`.

1. **Use the evidence first.** Read the story, its acceptance criteria, parent and neighbouring stories, design frames, code, conventions, recorded decisions, discussion and history. Render the design when layout, wording, controls, states or flow are in question. An answer there settles it. Name only sources you reached.
2. **Ask only the owner's decisions.** Make routine engineering choices, such as naming, structure, layering and test shape, yourself. Ask when two reasonable people could build different observable behaviour from the requirements: behaviour, wording and scope go to their owner, visual decisions to the design owner, and an open technical direction to its owner.
3. **Draft the decision.** Lead with the screen, field or action the user sees and the decision needed, in a few sentences, one story per draft. When both options are genuinely open, give two concrete options, a recommendation and one reason. For an addition the specification never asks for, ask whether it is in scope before building it.
4. **Keep safe work moving.** Draft before building the unclear part. Continue what the answer can't change, leave the undecided behaviour unbuilt, hold any existing version of it back from delivery until the decision, and keep your evidence and costs for the follow-up.

```text
Hi team, on the Orders search page, should archived orders show in the results? Either hide them, or show them with an `Archived` tag. I'd hide them, since the story only mentions active orders.
```

## Check

Check that only the owner can settle the question, it gives two options and a recommendation when both are open, and the unclear behaviour stays unbuilt.
