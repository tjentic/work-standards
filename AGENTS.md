# Working on work standards

Read [README.md](README.md).

`work` holds generic skills for working at any employer; anything specific to the employer Tommy works at now goes in the private `company` publisher.

This repository is public and its sources are private. Before a change leaves your machine, including a pull request description, check it for an employer's name, internal addresses, wiki spaces, teams, projects, customers and colleagues, and for credentials or tokens. Strip any you find; a skill must read the same at any employer. Examples use `example.invalid` addresses.

Write each convention in full in the skill that applies it, `plugins/work/skills/conventions/<name>/SKILL.md`. A procedure that needs judgement goes in `skills/tasks/<name>/`. Frontmatter holds only `name` and `description`, and `name` equals the folder. Write each rule as [template:writing](https://github.com/tommystandards/plugin-template/blob/main/plugins/template/skills/conventions/writing/SKILL.md) says. A deterministic step is not a skill: it is TJentic's, so list it as a gap instead of writing it.

CI runs the plugin-template check. To run it locally, check out [plugin-template](https://github.com/tommystandards/plugin-template) at the commit pinned in `.github/workflows/skills.yml` and run:

```sh
uv run --locked python plugins/template/skills/tasks/new-skill/scripts/check_skills.py /path/to/work-standards --select documentation --select template
```

## Merging

Until TJentic merges pull requests itself, agents merge their own once the required checks pass: merge the exact head that passed (`gh pr merge <number> --merge --match-head-commit <sha>`), and delete the branch only after the pull request shows `MERGED`. The grant itself is `merge = "agents"` in `.tjentic/config.toml`. Remove this section once TJentic reads that file. Source: Tommy, 2026-11-30.
