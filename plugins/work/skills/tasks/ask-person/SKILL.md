---
name: ask-person
description: Use to draft a short chat message or DM to a named person, such as "tell Sam", "let X know", "message for Alex" or wording for a colleague, including inside an investigation or another answer.
---

# Ask a person

Draft a short message to a named person. The shared rules in `work:ask` apply first: lookup, voice, handover and sending.

1. **Find the person.** Resolve the name through the available chat connector, read the recent exchange, and use the recipient's own words for things. If the connector is unavailable, work from the conversation and state that no lookup happened. Ask who they mean only when the ambiguity stops you writing a useful draft.
2. **Write it.** Lead with the question or the useful update, then the concrete fact they need and at most one supporting reason, in a few short paragraphs.
3. **Keep it specific.** Say only what this person can answer or do. A decision about a requirement goes to `work:ask-the-team`, and a request needing infrastructure authority goes to `work:ask-infra`.
4. **Draft side requests too.** A "let someone know" during another task still gets this task and a separate pasteable draft.

```text
Request: let Sam know the auth design and worker rollout pages are ready.
Draft:   Hey Sam, [auth design](https://wiki.example.invalid/pages/101) and [worker rollout](https://wiki.example.invalid/pages/102) are ready for review.
Sent:    no.
```

## Check

Check that the draft leads with the ask, has at most one supporting reason, and is a draft the user can paste, not a sent message.
