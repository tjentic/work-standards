---
name: designs
description: Use when deciding whether work at an employer needs a design, especially a database migration.
---

# Designs at work

Owns which work at an employer needs a design even when it looks small. What a design contains, where it lives and when it is agreed is `dev:design`, and a design on Confluence also follows `work:confluence`.

## Agreed

- A migration of a database that other people or services depend on needs a design, however small it looks. The user may still skip it for one change by saying so, as `dev:design` allows. Why: at an employer a migration can lock a table in production, break a reader deployed separately or lose data nobody can rebuild, and the database can't be wiped and rebuilt as a personal project's can. Source: Tommy, 2026-12-01.

## Check

Before a migration of a shared database starts, check that a design was accepted or that the user skipped it.
