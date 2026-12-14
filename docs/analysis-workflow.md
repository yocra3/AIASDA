# Analysis workflow

This document explains how an analysis is developed with AIASDA, from the methods document to tested
code that the user runs on the real data. The user writes, with `data-analyst`, a methods document
(`{Analysis_Methods_file}` in `{Analysis_Methods_Folder}`) that holds the scientific decisions and
reads like the methods section of a paper: the aims, the study design, one short paragraph per
methods step with the tool of a computational or statistical method as `package::function` and
every non-default value, the tables, figures and reports to deliver, the input data, the global
parameters, the references, and a version control table.

## Sequence

1. `data-analyst` writes the methods document with the user and leaves it at `Draft`, where
   `[Pending P1]`, `[Pending P2]`, ... mark the decisions still open. It proposes each decision
   and explains it in plain language, and can search the
   [ToolUniverse](https://github.com/mims-harvard/ToolUniverse) catalog when the project declares
   `ToolUniverse_CLI` in `AGENTS.md`. For a new analysis, it guides the user block by block: the
   aims and study design, the methods, the results to report, and then the input data.
2. Recommended: the user validates it with `reviewer`, and revises it with `data-analyst` until
   no blocking finding remains.
3. The user explicitly authorizes `implementation-coordinator` to execute the named methods
   document. The coordinator delegates `reviewer: contract-validation` on the current branch.
   With blocking findings, the document stays at `Draft`, no branch is created, and the findings
   go back to the user. Without them, the coordinator creates the task branch and commits the
   approval, `docs(<analysis-id>): approve methods vN`.
4. `engineer: planning` writes the single implementation plan with planning-analysis, which also
   selects the container images. `engineer`'s decisions on edge cases, such as empty sets or
   ties, appear at the end of the reports. The coordinator commits the plan, with the registry
   entries that `engineer` added, `docs(<analysis-id>): plan methods vN`, and then, before running
   it, checks that the plan's `Version` equals the document's.
5. The coordinator runs the plan's phases in order: Removed, Setup, the increments in `NN` order,
   and Finalization, committing each one when it is green.
6. When every phase before Finalization is complete, the document is `Coded`. Finalization
   refactors the code, writes `run-analysis.sh`, runs a full validation and an implementation
   review, and adds comments.
7. The user reviews the implementation, runs the full analysis on the real data, and runs the
   `post-run` checks. With all three, the document is `Verified`.
8. On request, `dev-ops` releases a version, which sets `Released`.

```mermaid
flowchart TD
    DA["data-analyst<br/>methods document: Draft"] -. recommended .-> MV["reviewer<br/>manual validation"]
    MV -.-> HA
    DA --> HA{{"Human authorization<br/>to execute the named methods document"}}
    HA --> IC["implementation-coordinator"]
    IC --> RV["reviewer: contract-validation"]
    RV -- "blocking findings:<br/>stays Draft, no branch" --> DA
    RV -- "no blocking findings" --> AP["task branch and approval commit<br/>methods document: Approved"]
    AP --> EN["engineer: planning<br/>implementation plan, images, test data rules<br/>methods document: Planned"]
    EN --> PC["plan commit"]
    PC --> RM["Removed entries<br/>tester: remove-tests, coder: remove-code"]
    RM --> SE["Setup, committed after each phase or RED and GREEN pair<br/>coder: renumber, tier-4 images, software versions,<br/>test support code, real configuration, input checks on the real data"]
    SE --> INC
    subgraph INC ["For each increment, in NN order"]
        direction LR
        T["synthetic: tester: test<br/>formal checks: RED"] --> C["coder: implementation<br/>script on synthetic data: GREEN"] --> CM["commit"]
        PT["post-run: tester: post-run-checks<br/>checks that run after the user's full run"] --> PI["coder: post-run-implementation<br/>lint and syntax checks only"] --> CM
    end
    INC --> CO["methods document: Coded"]
    CO --> FI["Finalization<br/>refactor, run script, full validation,<br/>implementation review, comments"]
    FI --> US{{"User<br/>implementation review, full run on real data,<br/>post-run checks"}}
    US --> VE["methods document: Verified"]
    VE -. on request .-> DO["dev-ops<br/>release: Released"]
```

## Revising the methods document

The first version of a methods document rarely covers everything. The user can revise it with
`data-analyst` at any time; a revision after its approval reopens it at `Draft` and needs a new
authorization. The user sets the document's `Version`:

- A change to how results are computed, such as the input data, a global parameter, or
  modifying or removing a step, needs a new version. A new version runs every step again from
  the start, into new output folders.
- New steps at the end, whose output no existing step uses, and changes to the results to
  report, the references or the wording fit in the same version; only the new steps are
  implemented.

Each content change adds a row to the document's version control table. The outputs of each
version go to their own folders, named after it (`vN`), so no output of another version is reused.

## What agents do with your data

Agents never compute on your real data. They write and test every script on:

- synthetic data with the format of your data;
- small, deterministic subsets of the reference resources, such as a genome or an annotation,
  which a script derives from them read-only.

On your real data, agents only run the input checks, which confirm on the first records of each
file that the data has the structure that the methods document declares and report failures
without values. You declare only the identifiers and levels that the analysis uses. While you
define the inputs, `defining-analysis-inputs` can explore the structure of the data, only with your
authorization for each path. To keep file contents from reaching the model by accident, deny Claude
Code's `Read` tool on the data folders, as [Installation](installation.md#set-up-the-project)
describes.

The same code runs on the test data and on the real data, through two configuration files. Tests
check the form of the outputs, such as files, formats, columns, row counts and report sections,
never statistics or other values. Agents never interpret results or draft conclusions; reports
state only what each table or figure shows. Every analysis also has a traceability report with
the number of records before and after each step that changes it, such as a filter or a join.

## Container images

Every script, test and check runs in a container image, so that the software and its versions
are fixed and recorded. An analysis has one image per language, such as R or Python, with the
packages that the methods use, and one image per command-line tool, or per set of tools that one
step uses together.

`engineer` chooses each image while planning, in this order: the project's image registry
(`{Analysis_Images_file}`), BioContainers, Seqera Containers, or a recipe that `coder` writes
with pinned versions and builds during Setup. The recipes are versioned in the repository; the
built images are not. Building needs Apptainer or Docker and the permission to build images,
Apptainer `fakeroot` or access to the Docker daemon; without it, `coder` stops and states what to
ask your administrator for. When an image lacks a package, or you fix a new version of one, a
new version of the image is planned, such as `r-v2` after `r-v1`.

## The user's full run

- `run-analysis.sh [FROM [TO]]` runs on the host with the real configuration. On every run it
  first checks that the images it needs are available and runs the input checks; then it runs
  every computation and render script in the range, `post-run` increments included, in `NN`
  order, each in its image. Without arguments it runs everything; `FROM` and `TO` are inclusive
  `NN` bounds. A changed reference resource stops the run and needs a new version of the methods
  document.
- Its outputs go to the version folders of the Analysis layout.
- After the full run, the user runs `run-tests.sh post-run`; the coordinator reports these
  pending checks and their commands.

## Status ownership

| Transition | Owner | When |
| --- | --- | --- |
| new → `Draft` | `data-analyst` | The methods document is written. |
| `Draft` → `Approved` | `implementation-coordinator` | After the user's authorization and a contract validation without blocking findings, in the approval commit. |
| `Approved` → `Planned` | `engineer` | After planning; the coordinator commits it with the plan. |
| `Planned` → `Coded` | `implementation-coordinator` | Every phase before Finalization is complete. |
| `Coded` → `Verified` | `implementation-coordinator` | The user approves the implementation review, after the full run and green `post-run` checks. |
| `Verified` → `Released` | `dev-ops` | During a requested release that includes the document. |
| any → `Draft` | `data-analyst` | A revision after an approval. |

`reviewer` never changes a status, and no transition can be skipped.
