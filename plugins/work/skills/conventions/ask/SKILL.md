---
name: ask
description: Use before drafting any message to a person about work, including a short "let X know" or "tell Sam" inside another answer, to follow the shared rules for lookup, voice and sending.
---

# Messages to people

Owns the rules every drafted message to a person follows. The task that fits the recipient, `work:ask-person`, `work:ask-the-team` or `work:ask-infra`, adds its own rules on top.

## Agreed

### Before drafting

- Look up the named person with the available chat connector, and read the recent conversation, so the draft knows what they already know and does not repeat a settled question. If more than one person or employer is plausible, ask only for the detail that tells them apart. Never pick by guesswork. Why: a draft sent to the wrong person, or one that repeats what they know, costs more than the question. Source: [TJ Agents `work:ask`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/SKILL.md) (employer and recipient context).
- Use the chat tool, teams and roles that the repository's instructions, or the `company` plugin when the project selects it, record for this employer. If that information or the connector is unavailable, say so in a line and draft from the conversation and the repository evidence you already have. Never invent a directory match, a lookup, a message you read, a role or an access check. Why: a missing connector does not prevent a useful draft, and an invented fact misleads the reader. Source: [TJ Agents `work:ask`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/SKILL.md).

### Voice

- Put the question or update first, then only what the reader needs to act on it. No waffle, no restating, no sign-off. Write like a person: plain words, short paragraphs separated by blank lines, never one dense block. When the user supplies wording, keep it and change only what is wrong. Why: the reader should be able to act on the first lines. Source: [TJ Agents `work:ask`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/SKILL.md) (voice and handover).
- Quote the exact line when the point turns on what something says. Link each page, pull request or ticket inline where it is named, never one link for several and never `here`. Put backticks only around identifiers that exist; never invent one for an example. Why: a reader can check a link, and an invented identifier sends them looking for something that is not there. Source: [TJ Agents `work:ask`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/SKILL.md) (voice and handover).

### Handover

- Give the finished message on its own, ready to paste, not mixed into analysis. Do not append the analysis as a second deliverable. This holds for a message drafted during an investigation, a review or an implementation answer. Why: the user pastes the draft, and anything around it has to be cut first. Source: [TJ Agents `work:ask`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/SKILL.md) (voice and handover).

### Sending

- Draft by default. Never send a message, post a review or a reply, create a ticket or make any other write as a side effect. A write happens only when the current message from the user asks for it and makes the target and the content clear. "Let X know", "tell Sam", "message for Alex", "sort that message out" and a general instruction to finish the work authorise a draft, not a send. An earlier authorisation does not carry forward. Why: a sent message cannot be taken back, and the words are the user's. This is the one statement of the rule for every skill in this plugin. Source: [TJ Agents `work:ask`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/SKILL.md) (sending).

### Which task

- Use `work:ask-person` for a named person, `work:ask-the-team` for a genuine fork in a requirement, and `work:ask-infra` for a blocker in capability or infrastructure. Review findings use `work:draft-comment`, and replies on the user's own pull request use `dev:respond-comments`. Source: [TJ Agents `work:ask`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/SKILL.md) (routes).

```text
"tell Sam the PR is ready" -> work:ask-person: a draft, not sent.
```

## Check

For a drafted message, check that the lookup was real or said to be unavailable, that the point comes first, that every link is inline, and that nothing was sent without a current instruction.
