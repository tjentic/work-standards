# Work standards

Skills for working at any employer, published as the `work` plugin.

`work` holds generic skills for working at any employer; anything specific to the employer Tommy works at now goes in the private `company` publisher.

```mermaid
---
config:
  markdownAutoWrap: false
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    Dev([Developer]):::outside
    subgraph Pub[work-standards]
        Skills[The work plugin's conventions and tasks]:::inside
    end
    Repo[An employer's repository]:::outside
    Company[company publisher, private]:::outside

    Dev -->|1 selects work in the clone's personal layer| Repo
    Skills -->|2 loads skills into the agent working there| Repo
    Company -->|3 adds the current employer's own setup| Repo

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

| # | What moves |
| --- | --- |
| 1 | The developer selects `work` for the clone, so the employer's repository never carries the selection |
| 2 | The client loads the skills the developer selected |
| 3 | The private `company` plugin, when selected, adds what is specific to the current employer |

## Using the skills

Each skill lives in full in its own folder. A convention is a rule set, and a task is a procedure that needs judgement. A project's own instructions take precedence.

| Skill | Kind | What it covers |
| --- | --- | --- |
| [`work:ask`](plugins/work/skills/conventions/ask/SKILL.md) | Convention | Lookup, voice, handover and sending rules for every message to a person |
| [`work:confluence`](plugins/work/skills/conventions/confluence/SKILL.md) | Convention | Writing a Confluence page through the connector, and checking it |
| [`work:designs`](plugins/work/skills/conventions/designs/SKILL.md) | Convention | Floors that raise a change's level at an employer, where its requirements and design live, linking the product owner's PRD, and who accepts them |
| [`work:personal-tooling`](plugins/work/skills/conventions/personal-tooling/SKILL.md) | Convention | Keeping your own agent tooling out of an employer's repository |
| [`work:visibility`](plugins/work/skills/conventions/visibility/SKILL.md) | Convention | Planning before long work, a draft pull request on day one, daily status, two pieces of work at a time and an end-of-day sweep |
| [`work:ask-person`](plugins/work/skills/tasks/ask-person/SKILL.md) | Task | Draft a message to a named person |
| [`work:ask-the-team`](plugins/work/skills/tasks/ask-the-team/SKILL.md) | Task | Draft a question to the owner of an undecided requirement |
| [`work:ask-infra`](plugins/work/skills/tasks/ask-infra/SKILL.md) | Task | Draft a request for infrastructure or access |
| [`work:draft-comment`](plugins/work/skills/tasks/draft-comment/SKILL.md) | Task | Draft review findings on someone else's code |
| [`work:pr-screenshots`](plugins/work/skills/tasks/pr-screenshots/SKILL.md) | Task | Capture screenshots for a pull request that changes the interface |
| [`work:feature-plan`](plugins/work/skills/tasks/feature-plan/SKILL.md) | Task | Keep one shared plan for a Feature with several stories |

Requirements and design before code are the `design` plugin's, from [design-standards](https://github.com/tjentic/design-standards); `work:designs` adds only what changes at an employer, and a page on Confluence also follows `work:confluence`. Replying to reviewers on your own pull request is `dev:respond-comments`, in [dev-standards](https://github.com/tjentic/dev-standards).

## What is not here

- **Anything specific to one employer**, such as its stack, tracker, deployment, teams or delivery rules, goes in the private `company` publisher. This repository is public, so it names no employer, internal address, team, project, customer or colleague.
- **Deterministic steps** are not skills. Putting a draft on the clipboard, rendering a diagram into Confluence, attaching screenshots, creating a pull request, posting a review and linking a work item are TJentic's, not an agent's to remember.

## Layout

This repository follows the [publisher layout](https://github.com/tjentic/plugin-template#how-a-publisher-is-laid-out). The `work` plugin lives at `plugins/work/`, with conventions in `skills/conventions/` and tasks in `skills/tasks/`. Both plugin manifests list both folders. CI runs the plugin-template check on every change.

Select `work@tjentic` from the [tjentic marketplace](https://github.com/tjentic/marketplace) in each employer clone's personal layer, such as TJentic's Git-excluded `.git/tjentic/`, so the employer's repository never carries it.

## Contributing

Follow the [plugin scope rule](https://github.com/tjentic/plugin-template/blob/main/plugins/template/skills/conventions/plugin-scope/SKILL.md) to decide whether something belongs here. Write each rule in full in its own skill, as [template:writing](https://github.com/tjentic/plugin-template/blob/main/plugins/template/skills/conventions/writing/SKILL.md) says.
