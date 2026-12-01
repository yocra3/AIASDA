# AIASDA

AI Agents for Scientific Data Analysis (AIASDA) is a framework of agents, skills, and templates
designed to support scientists in writing code and performing data analysis, with Claude Code or
Codex.

## Rationale and design

AI models are currently powerful enough to implement and develop end-to-end analyses.
Nonetheless, this power can be overwhelming for non-expert users. Frequently, AI steers the
analytical process, making decisions that belong to the user and taking the analysis in an
undesired direction.

We have designed AIASDA to overcome these issues. AIASDA is an agentic framework that explicitly
defines the decisions that the user makes and those that the AI makes. Our design ensures that
the user stays in control:

- You write and approve the methods; agents only implement them.
- Agents never read your real data, apart from checking its format, and never interpret results.
- Every script is tested on synthetic data before you run it, and runs in a container image with
  pinned versions.
- Every decision is recorded in documents and commits that you can review and revise.

## Workflows

The agents support two workflows: one for data analysis and one for programming. In both, a
person approves a contract, either an analysis methods document or a specification. Then, a team
of AI agents runs the implementation autonomously. With this approach, a person approves the
exact contract before any code is written, which reduces the variability of the code and ensures
that it follows the user's expectations and decisions. In both workflows:

- Only you approve the contract. Agents never assume your approval, and no code is written before
  it.
- Before authorizing a contract, you can validate it yourself, which is recommended:
  `claude --agent reviewer <path to the contract>`. It explains each finding in plain language
  and ends with a verdict; validating does not approve the contract, your authorization does.
- `implementation-coordinator` works on its own task branch and commits only work whose tests
  pass. It never pushes, merges or tags; you do that, or ask for it separately.
- When an agent finds an ambiguity or missing data, or a failure remains after its repairs, the
  coordinator stops and reports it instead of guessing.

### Analysis workflow

`data-analyst` writes a methods document with the user, which reads like the methods section of
a paper. `engineer` plans it with container images, synthetic test data rules and formal
acceptance criteria. Agents run every script only on synthetic data and reference subsets, and on
the real data only the input checks; tests check form, never results. The user runs the full
analysis, and agents never interpret results. The figure summarizes the steps that the user
sees; the detailed sequence and its figure are in
[docs/analysis-workflow.md](docs/analysis-workflow.md).

```mermaid
flowchart TD
    DA["data-analyst<br/>methods document: Draft"] -. recommended .-> MV["reviewer<br/>manual validation"]
    MV -.-> HA
    DA --> HA{{"User authorizes<br/>the methods document"}}
    HA --> IC
    subgraph IC ["implementation-coordinator"]
        direction TB
        RV["reviewer validates<br/>the methods document"] --> EN["engineer plans<br/>the implementation"]
        EN --> TC["tester and coder<br/>implement it with TDD<br/>on synthetic data"] --> FR["final review"]
    end
    IC --> UR{{"User reviews the implementation,<br/>runs the full analysis on the real data<br/>and the post-run checks"}}
    UR --> VE["methods document: Verified"]
    VE -. on request .-> DO["dev-ops<br/>release: Released"]
```

### Programming workflow

For software, such as tools or Nextflow pipelines, `product-owner` writes a specification with
testable acceptance criteria, optionally from a PRD by `analyst` and an ADD by `architect`. The
same agents plan and implement it with TDD, and a full validation and an independent
implementation review close the work before the user's review. The sequence and its figure are
in [docs/programming-workflow.md](docs/programming-workflow.md).

## Quick start

From this repository, install the framework in your project, which must be a Git repository:

```bash
./install.sh /path/to/project
```

Then, in the project:

1. Run the `project-bootstrap` skill (`/project-bootstrap` in Claude Code) and answer its
   questions. Complete the setup steps it does not do, listed in
   [docs/installation.md](docs/installation.md#set-up-the-project).
2. Write the methods document with `data-analyst`:
   `claude --agent data-analyst`.
3. Recommended: validate it with `reviewer`, and revise it with `data-analyst` until no blocking
   finding remains: `claude --agent reviewer <path to the methods document>`.
4. Authorize its implementation: run `claude --agent implementation-coordinator` and ask it to
   execute the methods document.
5. Review the implementation, run the full analysis on the real data with `run-analysis.sh`,
   and then the post-run checks with `run-tests.sh post-run`.

## Requirements

- Python 3.6 or later and Git.
- Claude Code or Codex.
- Apptainer or Docker, for the analysis workflow.

Optional tools, and those of Nextflow projects, are listed in
[docs/installation.md](docs/installation.md#requirements).

## Documentation

- [Analysis workflow](docs/analysis-workflow.md) and
  [programming workflow](docs/programming-workflow.md): the detailed sequences, documents and
  phases.
- [Installation](docs/installation.md): requirements, installing and updating a project, and
  setting it up.
- [Maintaining the framework](docs/maintaining.md): repository layout and how agents and skills
  are changed.
- [Catalog](docs/catalog.md): every agent, skill, template and reference.
- [Changelog](CHANGELOG.md): every change and the upgrade notes for installed projects.
