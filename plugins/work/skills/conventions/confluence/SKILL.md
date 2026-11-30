---
name: confluence
description: Use when creating, editing or fixing a Confluence page, including a design page and any diagram on it, through the Atlassian connector.
---

# Writing a Confluence page

Owns how a page is written to Confluence through the connector and how the result is checked. What a design page contains is `dev:design`, and the page's layout and diagrams follow the `page-layout` and `diagram` conventions of documentation-standards when the project selects them.

## Agreed

### Where and in what format

- Write straight into a page the user owns or was assigned. Confluence keeps every version, so the write can be undone: keep no local draft and do not ask whether to publish. Ask first only for someone else's page that nobody assigned. This covers content only: changing a page's type (a live doc to a page), its location, its access or its watchers needs an explicit request. Why: version history makes a write reversible, and a type or location change is not. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md).
- Read the content format guide the connector offers for the tool you will call, then write with `contentFormat: html`. Read pages in `html` too. Why: a markdown body becomes a wall of text without the native pieces below, and reading in `html` keeps macros and ids through a round trip. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md).

### Native pieces

- Use Confluence's own pieces for the page layout. Why: they render, collapse and link as readers expect. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md).

| Piece | For |
| --- | --- |
| Info panel (`panel-info`) | the summary a reader can stop at |
| Note panel (`panel-note`) | a caveat or warning |
| Custom panel (`panel-custom`) | colour-coded boxes, such as two concepts compared |
| Expand (`<details>`) | detail most readers skip: option tables, glossary, change log |
| Two-column layout | two concepts side by side |
| Status lozenge | the state of a risk, option or deliverable |
| Decision list | decisions made and still open |
| Task list | prerequisites; open questions with owners |
| Table of contents macro | a page with more than a few sections |

- Put a status lozenge on the line under a heading, never in it. Give a label-and-value table a header first column, never an empty header row. Why: a lozenge in a heading changes the heading's link target. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md).

### Code on a page

- Open each snippet with one comment saying what it does and its file, marked `TODAY:` for existing code or `SKETCH:` for code nobody has written. No line-by-line comments. Put a status lozenge on the line above each code block saying whose it is and whether it exists. A panel around a code block shows no colour, because the block paints its own background, and `diff` drops the syntax colours. Why: a reader must be able to tell real code from a proposal. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md).

```python
# TODAY: rejects an empty title (orders/validation.py)
if not title.strip():
    raise ValueError("title is empty")

# SKETCH: rejects a title over 80 characters (orders/validation.py)
if len(title) > 80:
    raise ValueError("title is too long")
```

### Links

- Make every reference a reader could follow a link. "See X", "risk 2" or "Q3" links to that section with `<a href="#Heading-text">`, using the heading's exact text with spaces as hyphens. A work item, pull request, ticket or page links to its URL. Open each URL once to confirm it resolves before you write it. Why: bare text leaves the reader to search. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md).
- On a live doc, section links do not jump, because it is always an editor and its headings have no ids. Never change a page's type, location or settings to work around this without asking. Why: a live doc is chosen for its live editing. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md).

```html
<h2>Open risks</h2>
<p>See <a href="#Open-risks">Open risks</a>; tracked in <a href="https://tracker.example.invalid/ABC-12">ABC-12</a>.</p>
```

### Diagrams

- Follow the organisation's diagram standard when it has one. For Mermaid, copy the shape of a Mermaid macro that already exists on a page of that site, with the diagram as its body and a fresh `date` where the sample has one. Never set a `macroId`: Confluence must create it, and a diagram under an invented id renders as an empty box. Why: only the site's own macro shape renders. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md).
- A rewrite keeps each existing macro's id, and the app caches its drawing by that id, so changed source can keep showing the old diagram. To force a redraw, write the page once without the diagram, then again with it, so Confluence creates a new id. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md).
- Confluence's dark mode lightens default text, so a fill with no `color` is unreadable. Set a text colour on every filled node. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md) (dark mode).
- A page with the subtype `live` shows its collaborative editor document, not the stored body the API reads. An API write is merged into that document, so a macro the write replaced stays beside its replacement and every diagram rewrite adds a duplicate. On a live page, write each diagram once, and change or remove an existing one in the editor, never by another API write. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md) (live docs).

### Checking the result

- After every write, read the page again in `html` and confirm the version advanced and still carries the change. Then look at the rendered page, through browser automation or by asking the user, before you say a layout, diagram or colour fix works. An empty or zero-height diagram block has failed, and the stored source does not prove what renders. On a live page the API read cannot see duplicates, so count the macros in the editor. If you could not see it, say so. Why: a stored page can differ from what the reader sees. Source: [TJ Agents `work:confluence`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/confluence/SKILL.md) (verify before claiming it is done).

## Check

After a write, check the version, the re-read, the rendered page, that every reference is a link and that no `macroId` was set.
