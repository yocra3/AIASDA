# Installation

How to install AIASDA in a project, update it, and set the project up.

## Requirements

The external tools that the framework itself needs:

| Tool | Used by | When needed | If missing |
| --- | --- | --- | --- |
| Python 3.6 or later | `install.py` and the agent generator | Always | Required |
| Git | `install.py`; task branches and commits | Always | Required |
| Codex or Claude Code | Running the agents and skills | Always | Required |
| Apptainer or Docker | Analysis: every script, test and check runs in a container image, and `building-container-images` builds the tier-4 images. Nextflow: reference implementations run their tools with Apptainer | Analysis projects; Nextflow projects with reference implementations, Apptainer only | Required: no analysis or Nextflow reference implementation can run, and `coder: image-build` stops when the build tool or the build permissions are missing |
| Wave CLI `wave` | `selecting-container-images`, for Seqera Containers images (tier 3) | Optional, in analysis projects | The images that tier 3 would provide fall back to a recipe built in Setup (tier 4) |
| ToolUniverse CLI `tu` | `searching-tooluniverse-catalog`, for `data-analyst` | Optional, when `AGENTS.md` declares its path as `ToolUniverse_CLI` | `data-analyst` designs the methods without the ToolUniverse catalog |
| Nextflow | The Nextflow specification workflow: its nf-tests and `nextflow lint` | Nextflow projects | Required |
| nf-core tools `nf-core` | `nfcore-component-reuse` while planning new processing, `importing-nf-core`, and `linting` of the project's own modules, subworkflows and pipeline | Nextflow projects | `nfcore-component-reuse` and `importing-nf-core` stop; `linting` reports the nf-core checks as unavailable |

Each language's test framework and linter, such as testthat and lintr or pytest and ruff, are not
dependencies of the framework: the project's Tech Stack in `AGENTS.md` declares them, and they are
installed in the images of an analysis project and in the project's own environment otherwise.

## Install or update a project

```bash
./install.sh /path/to/target-repository            # install, or update an installed project
./install.sh --dry-run /path/to/target-repository  # only show what would change
```

This repository and the target must be Git repositories with no uncommitted changes in `.agents`,
`.claude` or `.codex`; otherwise the script stops, except that `--dry-run` accepts changes in the
target. It thus installs only committed files, and every change it makes in the target can be
reviewed with `git diff` and reverted with `git checkout`. It copies the three folders as they are,
including the generated agents, the agent sources and the generator, but not `docs/`, and links
`.claude/skills` to `.agents/skills`. When the project already has a `.claude/skills` folder, it
links each missing skill inside it instead, leaves the project's own skills alone, and removes the
links of skills that no longer exist. It records every installed file and its hash in
`.agents/.install-manifest.json`, so running it again updates the project:

- Files changed here and untouched in the target are updated. Files removed here, for example
  after a skill reorganization, are deleted.
- Files changed in both places are overwritten and listed as conflicts; restore the project's
  version with `git checkout -- <file>` if needed. Files changed or deleted only in the target
  are kept as they are.
- Files the manifest does not list, such as the project's own skills, are never touched.
  `.claude/settings.json` and `.codex/config.toml` are installed only when absent.
- `.agents/VERSION` holds the semantic version of these definitions and is always overwritten,
  even when the target changed it. The summary shows the source and installed versions with
  their commit hashes, for example `Source version: 0.9.0 (68f6dfc)`, and warns when the version
  being installed is lower than the installed one. The changelog of AIASDA, with the upgrade
  notes for installed projects, is this repository's root `CHANGELOG.md`, which is not installed.
- It shows a summary and asks before changing anything; `--yes` skips that confirmation.
- A project installed by an older version of the script has no manifest. Every file that differs
  is then overwritten as a conflict, and old files no longer in this repository are listed but
  not deleted.

A project with its own skills in `.agents/skills/` runs
`python3 .agents/scripts/generate_agents.py` after every install: the installed Codex agents are
generated without those skills, so every agent can use them in Codex until the agents are
regenerated.

## Set up the project

Run the `project-bootstrap` skill in the target repository. It generates `AGENTS.md`, the
briefing and the changelog, and asks for what it cannot resolve:

- the project's folders, among them `Specs_Folder` and `Plans_Folder`, where the lifecycle
  artifacts and the implementation plans of both workflows are stored;
- for each language of the Tech Stack, a test framework, a linter and recommended packages, and
  for R Markdown reports an output format, by default `BiocStyle::html_document`; accept, edit or
  decline each. `linting`, `testing-unit` and `selecting-container-images` use the declared
  toolchain. A Nextflow line in the Tech Stack, with the Nextflow version and by default nf-test
  and `nextflow lint`, makes the project a Nextflow project;
- for the analysis workflow, the Analysis layout keys, with defaults for all but
  `Analysis_Methods_Folder`, `Analysis_Recipes_Folder` and `Analysis_Images_Folder`, and the
  container execution rules: the engine that runs and builds images, Apptainer or Docker, how to
  run a command in an image, when an image is available, and the build permissions;
- the path of the ToolUniverse CLI, when you want `data-analyst` to search its catalog.

Then complete by hand what `project-bootstrap` does not do:

1. Add a `CLAUDE.md` that imports `AGENTS.md` with `@AGENTS.md`, plus the Claude Code note that
   skills are shared through `.claude/skills`. Run user-facing roles, `analyst`, `architect`,
   `product-owner`, `data-analyst`, `implementation-coordinator`, and `reviewer` for the manual
   contract validation, as the main session with `claude --agent <name>` or as subagents from the
   chat.
2. Create the folders that `AGENTS.md` declares.
3. Add to `.gitignore` the rendered reports, results, figures, test inputs, built images and test
   run outputs (the `results/` folder of each analysis's tests with the default layout), and, in
   a Nextflow project, the `results/` folders of `Nextflow_Reference_Folder`.
4. For the analysis workflow, deny Claude Code's `Read` tool on the folders that hold the real
   data and reference resources in the project's `.claude/settings.json`, with one rule per
   folder: `Read(/data/**)` for a folder inside the repository, relative to its root, and
   `Read(//absolute/path/**)` for an absolute path, for example
   `"deny": ["Read(/data/**)", "Read(//scratch/project/raw/**)"]`, so that file contents do not
   reach the model by accident. `project-bootstrap` recommends this rule but does not write it.
5. For a Nextflow project, name in `AGENTS.md`, or in a file that it links, any test-data source
   of the project's own, such as a dataset branch or record, which planning searches with the
   public test-data sources.
