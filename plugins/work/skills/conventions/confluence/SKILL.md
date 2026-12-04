---
name: confluence
description: Use when creating, editing or fixing a Confluence page, including a design page and any diagram on it, through the Atlassian connector.
---

# Writing a Confluence page

Owns how a page is written to Confluence through the connector and checked. A design page's contents are `design:approach`; its layout and diagrams follow documentation-standards' `page-layout` and `diagram` conventions when selected.

- Write straight into a page the user owns or was assigned, publishing as you go; ask first for anyone else's. Change a page's type (a live doc to a page), location, access or watchers only on an explicit request.
- Read the connector's content format guide for the tool you call, then read and write with `contentFormat: html`.

## Layout

| Piece | For |
| --- | --- |
| Info panel (`panel-info`) | the summary a reader can stop at |
| Note panel (`panel-note`) | a caveat or warning |
| Custom panel (`panel-custom`) | colour-coded boxes, such as two concepts compared |
| Expand (`<details>`) | detail most readers skip: option tables, glossary, change log |
| Two-column layout | two concepts side by side |
| Status lozenge | a risk, option or deliverable's state, on the line under its heading |
| Decision list | decisions made and open |
| Task list | prerequisites; open questions with owners |
| Table of contents macro | a page with more than a few sections |

Give a label-and-value table a header first column.

## Code

Put each code block directly on the page, outside any panel, in its language's syntax colouring rather than `diff`, under a status lozenge saying whose it is and whether it exists. Open it with a comment saying what it does and its file, marked `TODAY:` for existing code or `SKETCH:` for unwritten code.

## Links

Make every reference a link. Link a section ("see X", "risk 2") with `<a href="#Heading-text">`, the heading's exact text with spaces as hyphens. Link a work item, pull request, ticket or page to its URL, opened once to confirm it resolves. On a live doc, where section links don't jump, keep its type, location and settings.

## Diagrams

- Follow the organisation's diagram standard, or else draw Mermaid as the `diagram` convention says, showing the mechanism the page explains. Where the harness provides a tool that builds the macro putting it on the page, use it; otherwise give the user the diagram source to add or to replace an existing diagram with, say which section and diagram it belongs to and say the page does not yet show it.
- Set a text colour on every filled node.
- On a `live` page, change or remove an existing diagram in the editor; an API write adds a duplicate.

## After a write

Re-read the page in `html` and confirm the version advanced and carries the change. Before saying a layout, diagram or colour fix works, see the rendered page through browser automation or the user, or say you could not. An empty or zero-height diagram block has failed; on a live page, count the macros in the editor.

## Check

After a write, check the version, the re-read, the rendered page and that every reference is a link.
