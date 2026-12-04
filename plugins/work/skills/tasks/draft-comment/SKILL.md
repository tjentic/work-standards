---
name: draft-comment
description: Use to draft review findings on someone else's code, review comments or pull request feedback that the user will paste under their own name, including every finding from a code review.
---

# Draft a review comment

Draft comments on someone else's code for the user to paste.

1. **Verify the finding.** Before asserting a defect, read the code, its callers, the data shape and the repository's conventions. For a claimed absence, list where you searched. Check the fix against the pull request's purpose and observable behaviour. Keep facts apart from inference, and cite only measurements, counts and sources you have.
2. **Write the point and one option** in one plain paragraph, then stop. Name the user-visible field, action or screen when it explains the defect better than a class name. Add one fact and its consequence only when the finding needs it. State a definite defect; a genuine choice may be a question. Keep the user's short register and wording, with plain punctuation. Put backticks around identifiers, types, files and flags. Add a short snippet when the option is a specific implementation or the snippet is shorter than prose; a subjective point gets none.
3. **Write one comment per finding,** grouping repeats of a mistake, anchored to the line that makes it understandable and linking existing design evidence. A review body is a verdict and one steer.
4. **Hand over in pairs:** `COMMENT:`, the pasteable draft, then a short `EXPLANATION:` outside it: the reviewed code verbatim in a fenced block under a clickable path and line (the base code for a removal), then any replacement the comment lacks. Put consequential findings first, and say plainly if nothing blocks.
5. **Leave the review to the user.** Submitting, approving, requesting changes and resolving threads are the user's. Before changing an existing pending review, read its live text and keep the user's edits. Where the harness provides a tool that creates the pending review, use it; hand the drafts over as step 4 says either way.

## Check

Check that each finding was verified against the code, has one option, comes as a `COMMENT:` and `EXPLANATION:` pair, and nothing was posted, submitted, approved or resolved.
