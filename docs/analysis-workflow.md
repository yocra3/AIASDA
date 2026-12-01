# Analysis workflow

How an analysis methods document becomes tested analysis code that the user runs on the real
data. The rules common to both workflows are in the [README](../README.md#workflows); the phases
are defined in [`.agents/references/phases/`](../.agents/references/phases/).

## Sequence

1. `data-analyst` writes the methods document with the user, as a main session, and leaves it at
   `Draft`. It proposes each decision and explains it in plain language, and can search the
   [ToolUniverse](https://github.com/mims-harvard/ToolUniverse) catalog when the project declares
   `ToolUniverse_CLI` in `AGENTS.md`.
2. Recommended: the user validates it by running `reviewer` as the main session, and revises it
   with `data-analyst` until no blocking finding remains.
3. The user explicitly authorizes `implementation-coordinator` to execute the named methods
   document. The coordinator delegates `reviewer: contract-validation` on the current branch.
   With blocking findings, the document stays at `Draft`, no branch is created, and the findings
   go back to the user. Without them, the coordinator creates the task branch and commits the
   approval, `docs(<analysis-id>): approve methods vN`.
4. `engineer: planning` writes the single implementation plan with planning-analysis, which also
   selects the container images. The coordinator commits the plan, with the registry entries
   that `engineer` added, `docs(<analysis-id>): plan methods vN`, and then, before running it,
   checks that the plan's `Version` equals the document's.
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

## Documents

- The methods document, `{Analysis_Methods_file}` in `{Analysis_Methods_Folder}`, holds the
  scientific decisions and reads like the methods section of a paper: the question, the design,
  one short paragraph per methods step with its tool as `package::function` and every
  non-default value, the results to report, the input data, the global parameters, the
  references, and a version control table. `data-analyst` owns it.
- Input data follows `.agents/references/analysis-inputs.md`: fixed fields and a closed
  vocabulary. The user writes it, or `defining-analysis-inputs` helps by interview or, with
  explicit authorization for each path, by exploring the structure of the data. Only summaries of
  that structure reach the agent's context, never data values.
- The implementation plan, `{Plans_Folder}/<analysis-id>.plan.md`, holds the engineering
  decisions: the Software and effective parameters table, the images, the configuration, the
  input checks, the synthetic data and reference subset rules, the seeds, the increments, the
  reports, the expected outputs, and formal acceptance criteria. `engineer` stops and reports a
  scientific gap in the methods document instead of filling it.
- Paths come from the Analysis layout of the project's `AGENTS.md`; the test framework, linter,
  recommended packages and report format of each language from its Tech Stack; and the coding and
  testing conventions from the `analysis.md` profiles of writing-code and testing-unit.

## Phases

The coordinator delegates every phase with agent-delegation: the phase's entry, pasted verbatim
from the phase reference, follows the rules for every phase of analysis plans and is followed by
the analysis rules of that phase, when it has them.

| Section | Phases | Purpose |
| --- | --- | --- |
| Removed | `tester: remove-tests`, `coder: remove-code` | At a new version, remove the tests and files of a removed increment; the test support code, `run-tests.sh` included, changes only in the following Setup. |
| Setup | `coder: renumber` | At a new version that renumbers increments, rename their files. |
| Setup | `tester: image-check`, `coder: image-build`, per tier-4 image | The image check in RED, then the base image, the resolved versions, the pinned recipe, the build, and the registry entry with the installed versions. |
| Setup | `engineer: software-versions` | After the last image pair, fill the plan's `pending image-build` versions and effective parameters of the tier-4 software. |
| Setup | `tester: test-setup`, `coder: test-setup` | The setup tests in RED, then the test support code and the test inputs to GREEN. |
| Setup | `coder: real-config`, `tester: real-input-check` | The real configuration, then the input checks on the real inputs. |
| Increments, `synthetic` | `tester: test`, `coder: implementation` | Formal output checks in RED, then the increment's script on the test inputs to GREEN. |
| Increments, `post-run` | `tester: post-run-checks`, `coder: post-run-implementation` | Checks that run only after the user's full run, then the script, validated with lint and syntax checks only. |
| Finalization | `cleaner: analysis-refactor`, `coder: run-script`, `coder: full-validation`, `reviewer: implementation-review`, `dev-ops: code-documentation` | Refactor all analysis code once, write `run-analysis.sh`, run the full validation, review read-only, and add comments to the computation and render scripts, shared functions, report sources, and `run-analysis.sh`. |

The delegations that are not plan markers, the retries, and the stops follow the
[programming workflow](programming-workflow.md#phases).

The coordinator commits each Removed entry, each increment, each Finalization phase, and the plan
after each replanning, with the registry entries that `engineer` added,
`docs(<analysis-id>): replan methods vN`. In Setup it commits
`coder: renumber`, `engineer: software-versions`, `coder: real-config`, and
`tester: real-input-check` each on its own, and each RED and GREEN pair together: each
`tester: image-check` with its `coder: image-build`, and `tester: test-setup` with
`coder: test-setup`, so a phase that ends in RED is never committed alone. The changes of
`<agent>: validation-fix` are committed once the `coder: full-validation` that follows them
passes. A validation fix checks only what it changed: with `run-tests.sh increment <NN>` for an
increment that runs on synthetic data, with lint and syntax checks for a `post-run` increment,
and with `run-tests.sh setup` for a lint fix in the test support code. At `Coded` without the
user's approval, a resumed coordinator runs the pending phases in plan order, keeping `Coded`.

## Test data and test support code

Agents never compute on the real data.

- Every script runs, inside its image, on synthetic data with the format of the real
  data, made by a versioned generator with planted signal, and on deterministic subsets of the
  real reference resources.
- The test support code is the test configuration, the execution runner `run-tests.sh`, the
  reference subset script, the synthetic data generator, and the input checks. `tester` writes
  only tests and their static data; in Setup it writes the setup tests of that code in RED, and
  `coder` then writes the code and creates the test inputs until GREEN. Once GREEN, the code is
  frozen: only a Setup phase changes it. A lint finding in it may be fixed without changing its
  behavior; any other change, or a functional failure, goes to `engineer: replanning`, which
  resets both `test-setup` phases, and `tester: real-input-check` when the input checks change.
- `run-tests.sh` records the exit status of every script it runs in `exit-status.tsv` of the
  test run folder, which the checks of successful execution read, and, just before and after each
  render script, the files of the results and figures folders with their checksums, which the
  report checks compare to show that rendering created or modified none. No check renders a
  report itself.
- On the user's real data, agents run only the input checks, which report failures without
  values. The reference subset script reads the real reference resources, read-only, to derive
  their subsets.
- The same code runs on the test and real data, through two configuration files.
- Tests check form, not results: files, formats, columns, row counts relative to an input,
  provenance files, and report sections. They never check statistics or other values.

`run-tests.sh`, in `{Analysis_Test_Code_Folder}`, runs on the host and starts each script and
check in its image:

| Mode | What it runs | Used by |
| --- | --- | --- |
| `increment <NN>` | Increment `NN`'s scripts and checks, reusing the earlier increments' outputs. | RED and GREEN of `tester: test` and `coder: implementation`. |
| `synthetic [NN]` | The full run from scratch: setup tests, input checks, then every `synthetic` increment with its checks, up to `NN` when given. | `cleaner: analysis-refactor`, `coder: full-validation`, and `synthetic <NN>` to locate an `increment <NN>` failure. |
| `setup` | Only the setup tests. | `coder: test-setup`. |
| `input-check` | Only the input checks, on the real inputs. | `tester: real-input-check`. |
| `post-run` | Only the output checks, on the outputs of the user's full run. | The user, after the full run. |

## Container images

- An analysis has one language image per language, such as R or Python, with the methods and support
  packages of that language, the test framework and linter of the Tech Stack, and rmarkdown and
  Pandoc in the R image for reports; every script, check and lint of that language runs in it, the
  input checks included. Each command-line tool that a methods step runs, such as an aligner or
  METAL, has a tool image with only that tool, and tools that one step uses together, such as `bwa`
  piped into `samtools`, share one; a tool image runs only the Bash script of the increment that
  calls its tools. That increment's checks are in R or Python, whichever `engineer` chooses so that
  a support package of the language image reads the tools' output format, such as `Rsamtools` or
  `pysam` for BAM. A Bash test image, with the Bash test framework and linter, such as bats and
  shellcheck, runs the other Bash scripts, checks and lint.
- The input checks, the synthetic data generator and the reference subset script are in R or
  Python, with the support packages that read the input formats, and in Bash only when no format
  needs a reader package.
- Images come, in this order, from the project registry (`{Analysis_Images_file}`),
  BioContainers, Seqera Containers, or a recipe (tier 4): language images mostly from Seqera
  Containers or a recipe, tool images mostly from BioContainers, Seqera Containers or the
  registry. `engineer` selects them while planning, with selecting-container-images; without the
  Wave CLI, Seqera Containers images go to tier 4. When the Tech Stack declares a language
  version, such as `R 4.4`, the language image must have it.
- Image IDs are `<language>-v<N>`, `bash-v<N>` for the Bash test image, or `<tool>-v<N>`, such as
  `r-v1`, `metal-v1` or `bwa-samtools-v1`. A new version of an image gets the next `N` and a new
  registry entry; a committed entry never changes.
- The plan gives a tier-4 image only its requirements, without versions except those that the
  methods document fixes. Its Software rows keep `pending image-build` until the image is built.
- `coder` builds each tier-4 image in Setup, after `tester` writes its image check, which checks
  that every requirement is present and that the versions the document fixes match. It pins the
  latest stable release of the base image of the ecosystem, such as `rocker/r-ver` or `python`,
  and the latest stable package versions in the recipe, so that a rebuild gives the same image,
  and records the installed versions in the registry entry, from which
  `engineer: software-versions` fills the plan's pending versions and effective parameters. The
  native package manager resolves compatible versions and dependencies; when it finds no
  combination with the versions that the methods document fixes, the build stops for the user,
  who decides whether to split the image. A failed image check after the build is retried as
  [agent-delegation](../.agents/skills/agent-delegation/SKILL.md#failure-routing) details.
- An image check runs only while its image is built; once it passes, the image is assumed correct,
  and no agent, `run-tests.sh` or `run-analysis.sh` runs it again. It stays in the repository as the
  record of the image's requirements.
- When an image lacks a package, the script's error or `coder`'s report goes to a replanning,
  which declares the package and plans a new version of the image, such as `r-v2` after `r-v1`,
  that every increment of its language or tool then uses, with its versions in the Software table.
  A replanning also plans a new version when the user asks, when the user fixes a new version of a
  package in the methods document, a methods change under its revision rules, for example after a
  script fails on an incompatible version, and when an image file built from a recipe is lost,
  which it replaces with a new tier-4 version, so that `engineer: software-versions` runs again,
  as for every added tier-4 image, new or a new version. A new version alone resets no completed
  increment: `coder: full-validation` reruns them in it, and only an increment whose own packages,
  methods or tool image change is implemented again. An unavailable registry image of tiers 1 to
  3 stops for the user, without replanning: the user pulls it again by its digest.
- Recipes are versioned in `{Analysis_Recipes_Folder}`; built images are not.

## Versions and revisions

- The user sets the document's `Version`; agents only suggest a new one. The implementation plan
  keeps the same `Version`.
- A change after an approval reopens the document at `Draft`, through `data-analyst`, and needs a
  new authorization, validation, and approval commit. Each content change adds a row to the
  cumulative version control table, whose approved rows never change.
- Within a version, only new steps at the end whose output no existing step uses, changes to the
  results to report, references, and wording fit. A change to how results are computed, such as
  removing or modifying a methods step, a global parameter that a step uses, Design, or Input
  data, needs a new `Version`, as does a new step that is not last or a reused or renumbered step
  ID. Contract validation reports such a change within a version as blocking, and `engineer`
  stops and suggests a new `Version` when a same-version diff needs it.
- `engineer` replans from the diff since the approval commit. Within a version it only appends
  increments. At a new version it moves removed increments to Removed, renumbers the increments
  from `01` (`coder: renumber` renames their files), and resets the markers of every modified
  increment, of Finalization, and of the Setup phases that the change affects.
- Every version runs again from the start into new, empty output folders named after it (`vN`);
  no output of another version is reused.

## The user's full run

- `run-analysis.sh [FROM [TO]]` runs on the host with the real configuration. On every run it
  first checks that the images it needs are available and runs the input checks; then it runs
  every computation and render script in the range, `post-run` increments included, in `NN`
  order, each in its image. Without arguments it runs everything; `FROM` and `TO` are inclusive
  `NN` bounds.
- Its outputs go to the version folders of the Analysis layout.
- After the full run, the user runs `run-tests.sh post-run`; the coordinator reports these
  pending checks and their commands.
- Agents never interpret results or draft conclusions; reports state only what each table or
  figure shows.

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
