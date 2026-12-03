---
name: confluence
description: Use when creating, editing or fixing a Confluence page, including a design page and any diagram on it, through the Atlassian connector.
---

# Writing a Confluence page

Owns how a page is written to Confluence through the connector and how the result is checked. What a design page contains is `design:approach`, and the page's layout and diagrams follow the `page-layout` and `diagram` conventions of documentation-standards when the project selects them.

## Where and in what format

- Write straight into a page the user owns or was assigned, and publish it as you go. Ask first only for someone else's page that nobody assigned.
- Changing a page's type (a live doc to a page), location, access or watchers needs an explicit request.
- Read the content format guide the connector offers for the tool you will call, then read and write with `contentFormat: html`.

## Native pieces

Use Confluence's own pieces for the page layout.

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

- Put a status lozenge on the line under a heading. Give a label-and-value table a header first column.

## Code on a page

- Open each snippet with one comment saying what it does and its file, marked `TODAY:` for existing code or `SKETCH:` for code nobody has written. Put a status lozenge on the line above each block saying whose it is and whether it exists.
- Put the code block directly on the page and use the language's own syntax colouring: a panel around it shows no colour, and `diff` drops the syntax colours.

```python
# TODAY: rejects an empty title (orders/validation.py)
if not title.strip():
    raise ValueError("title is empty")

# SKETCH: rejects a title over 80 characters (orders/validation.py)
if len(title) > 80:
    raise ValueError("title is too long")
```

## Links

- Make every reference a link. "See X", "risk 2" or "Q3" links to that section with `<a href="#Heading-text">`, the heading's exact text with spaces as hyphens. A work item, pull request, ticket or page links to its URL, opened once to confirm it resolves.
- On a live doc, section links do not jump, because its headings have no ids. Keep its type, location and settings as they are.

```html
<h2>Open risks</h2>
<p>See <a href="#Open-risks">Open risks</a>; tracked in <a href="https://tracker.example.invalid/ABC-12">ABC-12</a>.</p>
```

## Diagrams

- Follow the organisation's diagram standard when it has one. Otherwise draw Mermaid, as the `diagram` convention of documentation-standards says, showing the mechanism the page explains. A tool of TJentic's builds the macro that puts the diagram on the page.
- Set a text colour on every filled node, because dark mode lightens default text.
- On a page with the subtype `live`, change or remove an existing diagram in the editor. An API write merges into the editor document and adds a duplicate beside the old diagram.

## Checking the result

- After every write, read the page again in `html` and confirm the version advanced and carries the change.
- Look at the rendered page, through browser automation or by asking the user, before saying a layout, diagram or colour fix works. An empty or zero-height diagram block has failed. On a live page, count the macros in the editor. If you could not see it, say so.

## Check

After a write, check the version, the re-read, the rendered page, and that every reference is a link.
