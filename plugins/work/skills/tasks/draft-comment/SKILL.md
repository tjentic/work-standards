---
name: draft-comment
description: Use to draft review findings on someone else's code, review comments or pull request feedback that the user will paste under their own name, including every finding from a code review.
---

# Draft a review comment

Draft comments on someone else's code for the user to paste. Replies on the user's own pull request use `dev:respond-comments`.

1. **Verify the finding.** Read the code, its callers, the data shape and the repository's conventions before asserting a defect. For a claim that something is absent, list the places you searched. Check the proposed fix against the pull request's purpose and observable behaviour. Keep confirmed facts apart from inference, and report only measurements, counts and sources you actually have.
2. **Write the point and one option.** Use plain prose with no headings, lists, blockquotes or fence. State the concrete problem and one option, then stop. Name a user-visible field, action or screen when that explains the defect better than a class name. Put backticks around identifiers, types, files and flags. Add one fact and its consequence only if the finding cannot be understood without it.
3. **Match the register.** A definite defect gets a statement, and a genuine choice may get a question. Keep the user's short register and any wording they supplied. Use plain punctuation and no corporate polish. Add a short code snippet when the option is a specific implementation or the snippet says it in fewer words; a subjective point needs none.
4. **One comment per finding.** Group repeated instances of the same mistake in one. Anchor it to the line that makes the point understandable, and link design evidence that exists. A review body is a verdict and one steer.
5. **Hand over in pairs.** Give each finding a `COMMENT:` then an `EXPLANATION:`. The pasteable draft goes under `COMMENT:`; its evidence goes under `EXPLANATION:`, outside the pasteable text. Keep the explanation short: the reviewed code verbatim in a fenced block under a clickable path and line (the base code for a removal), then any replacement the comment does not already carry. Put the consequential findings first, and say plainly if nothing blocks.
6. **Leave the review to the user.** Writes follow the sending rule in `work:ask`, so submit, approve, request changes and resolve nothing. Before changing a pending review that already exists, read its live text and keep the user's edits. Creating the pending review is TJentic's tool.

```text
Input:    two findings; the first removes src/Orders/OrderService.cs:42.
Handover: COMMENT: then EXPLANATION: for finding 1, then the same for finding 2.
Evidence: the base version of src/Orders/OrderService.cs:42 for finding 1.
Posting:  not authorised, so drafts only.
```

## Check

Check that each finding was verified against the code, has one option, comes as a `COMMENT:` and `EXPLANATION:` pair, and that nothing was posted.
