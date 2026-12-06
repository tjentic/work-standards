---
name: visibility
description: Use when starting, continuing or wrapping up a piece of work, when the user starts another one, or when preparing a stand-up status or an end-of-day sweep, to keep work visible to the team and finish what is started.
---

# Work visibility

Owns keeping work visible to the team and finishing what is started. Every message follows `work:ask`.

- Before work expected to take longer than about a day, and before writing code, draft a short plan message to the lead or the colleague who owns the area, with `work:ask-person`.
- Offer to open a draft pull request on the first day, even as a skeleton, for a change to the employer's repository whose design the team has accepted. Open none for personal tooling or for work awaiting a decision.
- Offer a one-line daily status for stand-up or chat: what you are doing and what is unclear.
- Keep at most two pieces of work in progress, one main and one small. When the user starts a third, say so once and ask which to finish or drop.
- Offer an end-of-day sweep: list every pull request and tracker item the user owns, and say for each whether it is moving, blocked (on whom), waiting for review, not started, done or should be closed, with the reason. A dropped item with a stated reason is finished.
- Raise a grey area with its owner as `work:ask-the-team` or `work:ask-person` say.

## Check

Check that a plan was drafted before code on work longer than a day, a draft pull request was offered where one applies, no third piece of work is in progress unflagged, and every owned pull request and item has a stated outcome.
