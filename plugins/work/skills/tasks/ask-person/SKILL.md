---
name: ask-person
description: Use to draft a short chat message or DM to a named person, such as "tell Sam", "let X know", "message for Alex" or wording for a colleague, including inside an investigation or another answer.
---

# Ask a person

Draft a short message to a named person. The shared rules in `work:ask` apply first: lookup, voice, handover and sending.

1. **Find the person.** Resolve the name through the available chat connector, read the recent exchange, and use the recipient's own words for things. If the connector is unavailable, work from the conversation you have and do not claim a lookup. Ask who they mean only when the ambiguity stops you writing a useful draft. Why: the recipient reads a draft in their own terms more easily. Source: [TJ Agents `work:ask-person`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/person/SKILL.md).
2. **Write it.** Lead with the question or the useful update. Include the concrete fact they need and at most one supporting reason, then stop after a few short paragraphs. Why: the reader should find the ask in the first lines. Source: [TJ Agents `work:ask-person`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/person/SKILL.md).
3. **Keep it specific.** Say only what this person can answer or do. A decision about a requirement goes to `work:ask-the-team`, and a request that needs infrastructure authority goes to `work:ask-infra`. Source: [TJ Agents `work:ask-person`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/person/SKILL.md).
4. **Still draft when it is a side request.** A "let someone know" during another task still gets this task and a draft, not a "Message for X" block inside the answer. Why: a draft buried in an answer cannot be pasted. Source: [TJ Agents `work:ask-person`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/ask/person/SKILL.md).

```text
Request: let Sam know the auth design and worker rollout pages are ready.
Draft:   Hey Sam, [auth design](https://wiki.example.invalid/pages/101) and [worker rollout](https://wiki.example.invalid/pages/102) are ready for review.
Sent:    no.
```

## Check

Check that the draft leads with the ask, has at most one supporting reason, and is a draft the user can paste, not a sent message.
