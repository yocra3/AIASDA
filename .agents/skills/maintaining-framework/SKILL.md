---
name: maintaining-framework
description: Change the framework's agents, skills, templates, references, or phase entries, regenerate the agents of every environment and the catalog, and keep references and documentation in sync. Use from craftsman for every framework change. Do not use for product code or project documents.
---

# Purpose

Apply a requested framework change so that every environment gets the same behavior, no
reference is left dangling, and the documentation describes the result. Follow the principles in
`{Agents_Folder}/references/framework-principles.md`; resolve `{Agents_Folder}` from
`{Agents_file}`. Read
`references/research-sources.md` only when the user requests external workflow research or the
repository does not provide enough evidence for a proposal.

# Agents

- Edit only the neutral source `{Agents_Folder}/agents/<name>.md`. Never edit
  `.claude/agents/*.md` or `.codex/agents/*.toml`: they are generated, and a hand edit is lost.
- A source's frontmatter follows the skeleton of
  `{Agents_Folder}/references/templates/agents.template.md`, with these field rules; its body is
  the agent's instructions, the same in every environment.
  - `name` is hyphenated and equal to the file name; `description` states the agent's
    responsibility and activation boundary in one line.
  - `profile` gives the model of each environment from the table in
    `{Agents_Folder}/config/model-profiles.md`; change a model there, not in a source. `effort`
    is written as Codex `model_reasoning_effort` and Claude Code `effort`.
  - `skills` lists exactly the framework skills that the body's `# Skills` section names, also
    those the agent uses through another skill. The generator disables in Codex every other skill
    of `{Agents_Folder}/skills/`, so a new skill is disabled for every agent until a source lists
    it. Claude Code subagents cannot restrict skills in their frontmatter, so there the
    restriction lives only in the Skills section.
  - `codex.sandbox_mode` is `workspace-write` only when the agent edits files, otherwise
    `read-only`. `claude.tools` lists the agent's tools (principle 5).
- Create or reformat an agent with `{Agents_Folder}/references/templates/agents.template.md`,
  whose skeleton gives the frontmatter and the sections of principle 5 and whose writing rules
  apply to every agent. In the body, say when to use a tool in the section where it is used, and
  what context to read in Role, or in Skills when the skill already says it. Keep phase
  procedures in the phase entries (principle 4): a delegated agent follows the phase instructions
  of its delegation and returns the evidence they request. To remove an agent, delete its source
  and its two generated files.
- Regenerate from the repository root:

  ```bash
  python3 {Agents_Folder}/scripts/generate_agents.py
  ```

  It writes `.claude/agents/<name>.md` and `.codex/agents/<name>.toml` from each source, with the
  name each environment expects, and `docs/catalog.md` only in the AIASDA repository, where the
  catalog exists, or with `--catalog`; the catalog, like `docs/`, is not installed. It lists,
  and never changes, agent files without a source, such as a project's own agents. It rejects a
  source whose `skills` differ from its Skills section or whose `profile` is not in the table.
- Review the regenerated files with read-only `git diff -- .claude/agents .codex/agents docs`.
  Every difference must follow from the change to the sources; report any other. When the
  generator rejects a source, fix the source; do not edit the generator only to make it pass.
- As the final verification, run the generator with `--check`, which writes nothing and exits
  non-zero when a generated file is out of date, and parse every generated `.toml` and
  `.codex/config.toml` with Python 3.11 or later, whose standard library has `tomllib`; the
  default `python3` may lack it:

  ```bash
  python3.11 -c "import glob, tomllib; [tomllib.load(open(f, 'rb')) for f in glob.glob('.codex/agents/*.toml') + ['.codex/config.toml']]"
  ```

# Skills

- Use the skill-creator skill of the current environment for the structure, frontmatter
  `description`, and validation of a skill.
- A skill that must run only on explicit request also gets `agents/openai.yaml` with
  `allow_implicit_invocation: false`. An agent may use a skill only when its source lists it in
  `skills`.
- A skill's private files are read only by that skill; move material that another skill or
  agent needs to `{Agents_Folder}/references/`, as principle 1 says.

# Phase entries

Each phase or delegation that is not a plan marker has one entry in the file of
`{Agents_Folder}/references/phases/` for its plan type: `common.md`, `specs.md`, `nextflow.md`,
or `analysis.md`. The coordinator pastes entries verbatim into a delegate's brief, so write each
entry to the delegate, complete on its own, in this format:

```markdown
## `<agent>: <phase>`

- **Meaning**: <one line>. <For a delegation that is not a plan marker: "Not a plan marker:
  delegated <when>.">
- **Skill**: <the skill the delegate uses, or none>.
- **Steps**:
  1. <exact step, including when to lint with the linting skill>
- **Evidence**: <what the delegate returns>.
- **Stops**: <its own stop conditions, "none of its own", or "the skill's stops">.
```

- Rules that apply to every phase of a plan type go in its "Rules for every phase" section.
- A rule of a common phase that holds only for one plan type goes in that type's rules of other
  phases, under the phase ID, not in the entry.
- The plan templates of planning-specs and planning-analysis name the markers and their order;
  update them, `agent-delegation`, and the CHANGELOG when an ID changes.

# References and documentation

- After moving, renaming, or removing content, search the repository for its old names, paths,
  and section titles, and fix every dangling reference.
- In the AIASDA repository only, where the framework is developed, update the Unreleased section
  of the repository's root `CHANGELOG.md`, which is not installed in projects, rewriting any
  entry that the change supersedes so that it states the net change from the last released
  version. Update the documentation only where the change alters what the user sees, does, or
  decides; a change to an agent-facing rule that the user does not experience leaves it as it
  is. The documentation describes only that experience and never copies rules from
  `{Agents_Folder}/`:
  - `README.md`: what AIASDA is, its rationale, the rules common to both workflows that the user
    must know, in its Workflows section, the analysis workflow's summary and only figure, a short
    paragraph on the programming workflow, the quick start, the short requirements, and the list
    of documents.
  - `docs/analysis-workflow.md` and `docs/programming-workflow.md`: the steps that the user sees
    in each workflow, with its detailed figure.
  - `docs/installation.md`: the requirements, installation and update, and project setup.
  - `docs/maintaining.md`, the only document for maintainers: the repository layout and how the
    framework is changed.

  In a project that installs the framework, skip this step: these documents describe the
  framework and change only upstream.
- In the AIASDA repository, regenerating the agents also regenerates `docs/catalog.md` from
  the agent and skill descriptions and the first sentence of each template and reference; keep
  that sentence a description of the file.

# Output

Return the changed, created, and deleted files, the generator's output and `--check` result, the
dangling references fixed and left, and the documentation updated.
