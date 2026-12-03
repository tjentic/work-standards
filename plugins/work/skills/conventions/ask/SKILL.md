---
name: ask
description: Use before drafting any message to a person about work, including a short "let X know" or "tell Sam" inside another answer, to follow the shared rules for lookup, voice and sending.
---

# Messages to people

Owns the rules every drafted message to a person follows. The task that fits the recipient, `work:ask-person`, `work:ask-the-team` or `work:ask-infra`, adds its own rules on top.

## Before drafting

- Look up the named person with the available chat connector and read the recent conversation, so the draft does not repeat a settled question. If more than one person or employer is plausible, ask only for the detail that tells them apart.
- Use the chat tool, teams and roles that the repository's instructions, or the `company` plugin when selected, record for this employer. If that information or the connector is unavailable, say so in a line and draft from the conversation and repository evidence you have. Report the lookups, messages, roles and access checks that happened.

## Voice

- Put the question or update first, then only what the reader needs to act on it, ending at the last useful sentence. Use plain words and short paragraphs separated by blank lines. Keep wording the user supplies and change only what is wrong.
- Quote the exact line when the point turns on what something says. Link each page, pull request or ticket inline where it is named, one link per item, with the item as the link text. Put backticks around identifiers that exist.

## Handover

- Give the finished message on its own, ready to paste, apart from any analysis, including when it was drafted during an investigation, a review or an implementation answer.

## Sending

- Draft by default. A write, such as sending a message, posting a review or reply or creating a ticket, happens only when the user's current message asks for it and makes the target and content clear. "Let X know", "tell Sam", "message for Alex", "sort that message out" and a general instruction to finish the work authorise a draft. An earlier authorisation does not carry forward. This is the one statement of the rule for every skill in this plugin.

## Which task

- Use `work:ask-person` for a named person, `work:ask-the-team` for a genuine fork in a requirement, and `work:ask-infra` for a blocker in capability or infrastructure. Review findings use `work:draft-comment`, and replies on the user's own pull request use `dev:respond-comments`.

```text
"tell Sam the PR is ready" -> work:ask-person: a draft, not sent.
```

## Check

For a drafted message, check that the lookup was real or said to be unavailable, that the point comes first, that every link is inline, and that nothing was sent without a current instruction.
