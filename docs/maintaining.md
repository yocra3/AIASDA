# Maintaining the framework

How this repository is organized and how its agents, skills, templates and references are
changed.

## Repository layout

- `.agents/`: the neutral agent sources (`agents/`), shared skills (`skills/`), references
  (`references/`, including the phase reference `phases/`, the shared templates `templates/`, and
  the framework principles), the framework configuration (`config/`, with the model of each
  agent profile in `model-profiles.md`), the agent generator (`scripts/generate_agents.py`), and
  the version marker (`VERSION`). The `AGENTS.md` template lives in the `project-bootstrap` skill.
- `.codex/`: Codex configuration and the 12 custom agents (`agents/*.toml`), generated from
  `.agents/agents`.
- `.claude/`: Claude Code settings and the agents (`agents/*.md`), generated from
  `.agents/agents`. `.claude/skills` is a symbolic link to `.agents/skills`.
- `docs/`: the [analysis workflow](analysis-workflow.md), the
  [programming workflow](programming-workflow.md), [installation](installation.md), this
  document, and the generated [catalog](catalog.md) of agents, skills, templates and references.
  It is not installed in projects.
- `AGENTS.md`, and `CLAUDE.md`, which imports it: the instructions for agents that work on this
  repository. They are repository-only and not installed in projects.
- `CHANGELOG.md`: the changelog of AIASDA, with every change and the upgrade notes for
  installed projects. It is repository-only and not installed in projects.

## Included profiles

The definitions are kept in one piece. They include Nextflow, Groovy and nf-core profiles and
skills (`writing-code`, `linting`, `planning-specs`, `generating-specs`, `testing-unit`,
`nfcore-component-reuse`, `importing-nf-core`), and the analysis workflow (`data-analyst`, the
analysis methods template, the input data reference `.agents/references/analysis-inputs.md`, the
`defining-analysis-inputs`, `planning-analysis`, `selecting-container-images` and
`building-container-images` skills, and the `analysis.md` profiles), plus general R, R Markdown,
Python and Bash coding guidelines usable by any workflow. Language and framework profiles live in
each skill's `references/` folder; remove the ones a target project does not need.

## Changing agents and skills

Each agent has one neutral source, `.agents/agents/<name>.md`, whose frontmatter declares the
`name`, `description`, model `profile`, reasoning `effort`, the `skills` it may use, the Codex
`sandbox_mode`, and the Claude Code `tools`, as the
[agent template](../.agents/references/templates/agents.template.md) shows; its body holds the
instructions. Edit the source, never the generated files, then regenerate the Codex and Claude
Code agents and, in this repository only, the catalog:

```bash
python3 .agents/scripts/generate_agents.py          # write the generated files
python3 .agents/scripts/generate_agents.py --check  # only list the files that are out of date
```

Agent names use hyphens everywhere; only the generated Codex agents keep the underscore form in
their `name` field (`implementation_coordinator`), as Codex's own examples do.

`craftsman` makes these changes with the `maintaining-framework` skill, following
[`.agents/references/framework-principles.md`](../.agents/references/framework-principles.md).
Record each change in the Unreleased section of the root `CHANGELOG.md` as its net change from
the last released version, upgrade notes included.
