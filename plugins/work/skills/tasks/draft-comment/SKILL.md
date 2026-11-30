---
name: draft-comment
description: Use to draft review findings on someone else's code, review comments or pull request feedback that the user will paste under their own name, including every finding from a code review.
---

# Draft a review comment

Draft comments on someone else's code for the user to paste. Replies on the user's own pull request use `dev:respond-comments`.

1. **Verify the finding.** Read the actual code, its callers, the data shape and the repository's conventions before you assert a defect. For a claim that something is absent, list the places you searched; a search hit alone is not evidence. Check the proposed fix against the pull request's purpose and its observable behaviour. Keep confirmed facts apart from inference, and do not invent measurements, counts or access to sources. Why: a wrong finding under the user's name costs them credibility. Source: [TJ Agents `work:draft-comment`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/draft-comment/SKILL.md).
2. **Write the point and one option.** Use plain prose with no headings, lists, blockquotes or fence around the draft. State the concrete problem and one option, then stop. Name a user-visible field, action or screen when that explains the defect better than a class name. Put backticks around identifiers, types, files and flags. Add one fact and its consequence only if the finding cannot be understood without it. Do not add a defence, an invitation to ignore the comment or a tail on what the option buys. Source: [TJ Agents `work:draft-comment`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/draft-comment/SKILL.md).
3. **Match the register.** A definite defect gets a statement, and a genuine choice may get a question. Keep the user's short register and any wording they supplied; do not manufacture typos. Avoid em dashes, corporate polish and gratuitous compliments. Add a short code snippet when the option is a specific implementation or the snippet says it in fewer words than prose; a subjective point needs none. Source: [TJ Agents `work:draft-comment`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/draft-comment/SKILL.md).
4. **One comment per finding.** Give each distinct finding its own comment, and group repeated instances of the same mistake in one. Anchor it to the line that makes the point understandable, and link the design evidence when it helps; never invent a link. A review body is short: a verdict and one steer. Source: [TJ Agents `work:draft-comment`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/draft-comment/SKILL.md).
5. **Hand over in pairs.** Give each finding a `COMMENT:` then an `EXPLANATION:`. The pasteable draft goes under `COMMENT:`, and its evidence goes under `EXPLANATION:`, outside the pasteable text. Keep the explanation short. Open it with the reviewed code verbatim in a fenced block under a clickable path and line (the base code for a removal), then any replacement the comment does not already carry. Put the consequential findings first, and say plainly if nothing blocks. Why: the user pastes the comment and checks it against the evidence. Source: [TJ Agents `work:draft-comment`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/draft-comment/SKILL.md).
6. **Leave the review to the user.** Writes follow the sending rule in `work:ask`. Never submit a review, approve, request changes or resolve a thread. Before changing a pending review that already exists, read its live text and keep the user's edits; do not rebuild it from stale drafts. Creating the pending review is TJentic's tool, not a step for the agent. Why: a review under the user's name is their decision. Source: [TJ Agents `work:draft-comment`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/draft-comment/SKILL.md) (handover and posting).

```text
Input:    two findings; the first removes src/Orders/OrderService.cs:42.
Handover: COMMENT: then EXPLANATION: for finding 1, then the same for finding 2.
Evidence: the base version of src/Orders/OrderService.cs:42 for finding 1.
Posting:  not authorised, so drafts only.
```

## Check

Check that each finding was verified against the code, has one option, comes as a `COMMENT:` and `EXPLANATION:` pair, and that nothing was posted.
