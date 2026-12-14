# Changelog

Changelog of AIASDA (AI Agents for Scientific Data Analysis), the agent framework: every change
to this repository and the upgrade notes for the projects that install it. It is read in this
repository and is not installed in projects; a project records its own changes in its own root
`CHANGELOG.md`.

Versions follow semantic versioning. The installed version is in `.agents/VERSION`.

## 1.2.0 - 2026-12-14

Changes from the first implementation of an analysis on large real data: input checks read a
sample of each file and look only for the values the analysis uses, base images are pinned in a
form that Apptainer builds, data operations in methods steps name no tool, and `data-analyst`
guides a new methods document block by block.

### Added

- `data-analyst` creates a new methods document through a guided interview, one block at a
  time: aims and study design together, then the methods with the global parameters and
  references, the results to report, and the input data. Each block is written once the user
  accepts it, an unfinished document resumes at its first block not yet written, and a later
  block may reopen an earlier one. Changes to an existing document are discussed directly. The
  methods template's checks run at the end of the interview and after each revision.

### Changed

- Input checks read the header and at most the first 2,000 records of each file, and a shorter
  file whole. They check that each input exists and reads in its format with its used columns
  and fields, and that each column with an ID pattern or levels holds at least one value that
  matches; other values are accepted. For a manifest, they check the paths in the records read.
- Input data describes only the values that the analysis uses: an ID pattern covers the
  identifiers of interest, such as `^cg[0-9]{8}$` when other probe types exist, and a
  categorical column declares only the levels the analysis uses. Records with other values stay
  in the data until a methods step filters them.
- Missing values are declared as `allowed` or `not allowed`, without a notation.
- Synthetic test data hold values outside an ID pattern or levels when a methods step filters by
  them, so the tests exercise the filter.
- A methods step that only performs a data operation, such as filtering, joining, grouping and
  summarising, or counting, names no tool and states the operation in words; contract
  validation reports its tool as not applicable. Steps that use a computational or statistical
  method still name their tool as `package::function`.
- A tier-4 recipe pins its base image by digest only, with its tag in a comment on the line
  above, in Dockerfiles and Apptainer definition files alike. Apptainer rejects a reference with
  both a tag and a digest.

### Removed

- Input checks no longer verify type, range, missing values, uniqueness, the relations between
  inputs, the number of levels of an identifier column, or the minimum per level on the real
  inputs. These remain declared in Input data as a description of the data.

### Upgrade notes

- Reinstall the framework.
- In methods documents, replace `allowed as <notation>` with `allowed` when you next revise them;
  `reviewer` may report the old form against the completeness criteria.
- Existing implementation plans keep their exhaustive input checks until they are replanned; the
  sampled checks apply to new and replanned analyses.

## 1.1.0 - 2026-12-10

Changes from the first real use of `data-analyst`: the methods document starts from its aims
and study design, names its deliverables, and describes inputs and reference resources it could
not express before; user-facing agents can run as subagents from the chat; and the framework's
changelog is written at release.

### Added

- Pending markers: while a methods document or a specification is at `Draft`, each pending
  decision is written where it applies as `[Pending P1]`, `[Pending P2]`, and so on. None may
  remain at authorization; `validating-contracts` reports a remaining marker as blocking.
- Input data: the UCSC chain format, the Partial overlap relation, and the Object containers
  family, with RDS, RData, h5ad and software package, described by the name, class and used
  content of each object.
- Reference resources in three modes: a local file, recommended; a URL that the implementation
  downloads; and data shipped in a software package, whose version the methods document fixes.
  `run-analysis.sh` records the md5 of every reference file in the version's results folder on
  its first run and stops when one changes, because a changed resource needs a new methods
  version.
- A methods step may query a remote service at run time, with a warning that the query is not
  reproducible; the implementation records its date and the package version.
- Edge cases that the methods document leaves open, such as empty sets, ties or unmatched
  identifiers, are decided by `engineer`, recorded in the implementation plan's Edge-case
  decisions, and listed at the end of the reports whose results they may affect. A decision that
  changes which records enter the analysis goes back to the user instead.
- Every analysis has a traceability report with the record counts before and after each step
  that changes them, by stratum when there are strata.
- The MIT license.

### Changed

- `data-analyst`, `implementation-coordinator`, `product-owner` and `reviewer` no longer require
  running as a main session; they can run as subagents launched from the chat. Without
  AskUserQuestion, `data-analyst`, `product-owner`, `analyst` and `architect` stop and return
  their pending decisions or questions to the caller, `data-analyst` with each decision's
  explanation and references. The project instructions ask the main session to resume the same
  agent instance for the same document or task within a session.
- The methods document replaces Scientific question and Design with Aims and Study design, both
  required. Each model's formula, and, when it compares groups, each comparison with its
  direction and the reference level, are stated in the methods step that fits it. A categorical
  column declares its levels in Input data, and every level of a column that a step uses as a
  factor or stratum needs at least 3 units unless the step states another minimum.
- Results to report has three groups, Tables, Figures and Reports, each with a required minimum.
  Without further detail, tables hold the complete result and figures plot the data as they are;
  anything that changes what a figure shows is stated in the document.
- The lists of formats, types and relations of `analysis-inputs.md` are open: a missing one is
  proposed with its description and used only with the user's authorization, and the methods are
  never changed to fit the lists. Version and Source of a reference resource are optional, and
  Source names only the provider.
- `releasing-version` writes the new version's changelog section from the commits since the
  previous release; in this repository the version raises the second position by default. A
  framework change no longer edits this changelog, and the project changelog template no longer
  has an Unreleased heading.

### Removed

- Design variables in Input data, with their reference level and minimum replicates.

### Upgrade notes

- Reinstall the framework.
- Rerun `project-bootstrap` to refresh `AGENTS.md`, or edit it by hand: in the Analysis workflow
  section, remove the sentence that `data-analyst` and `implementation-coordinator` run as main
  sessions and the words "as a main session" after `reviewer`; in Behavior Guidelines, add the
  bullet "When an agent runs as a subagent, resume the same agent instance for the same document
  or task within a session instead of launching a new one".
- Methods documents written with 1.0.0 do not follow the new template: revise them with
  `data-analyst` before their next authorization, replacing Scientific question and Design with
  Aims and Study design, moving each model's design into its methods step, and splitting Results
  to report into Tables, Figures and Reports. Their implementation plans gain the Edge-case
  decisions and the traceability report at their next planning or replanning.

## 1.0.0 - 2026-12-01

Restructuring of the analysis workflow and of agent generation: an analysis is approved as a
readable methods document, one implementation workflow executes specifications and methods
documents alike, and the agents of every environment are generated from neutral sources. The
repository is renamed AIASDA (AI Agents for Scientific Data Analysis), and the documentation is
rewritten for the user, who sees what the workflow does and decides; the agent rules stay in
`.agents/`.

### Added

- `implementation-coordinator` delegates contract validation to `reviewer` after the user's
  authorization and before the approval commit; a contract with blocking findings stays at
  `Draft`. `reviewer` can also validate a contract as a main session, which is recommended before
  authorizing.
- The analysis methods template, `analysis-methods.template.md`, and the input data reference,
  `.agents/references/analysis-inputs.md`, with fixed fields, a closed vocabulary and
  completeness criteria.
- Skills `defining-analysis-inputs`, `validating-contracts`, `planning-analysis`,
  `building-container-images` and `reviewing-implementation`.
- Synthetic test data from a versioned generator, reference subsets of the real resources, which the
  reference subset script reads read-only, input checks that also run on the real inputs at the
  start of every `run-analysis.sh` run and in `tester: real-input-check`, the only reading of the
  user's `INPUT_<NAME>` data by agents, and image checks of tier-4 images. An image check runs only
  when its image is built, in `tester: image-check` and `coder: image-build`, and stays in the
  repository as the record of the image's requirements; no other phase and no mode of `run-tests.sh`
  runs it. When an image later lacks a package, the script's error or `coder`'s report goes to
  `engineer: replanning`, which declares the package and plans a new version of the image, such as
  `r-v2` after `r-v1`, that every increment of its language or tool then uses. An incompatible
  version of a package, in an image of any tier, stops for the user, who fixes the version in the
  methods document, a methods change under its revision rules; the replanning that follows plans a
  new version of the image. A lost image file built from a recipe goes to `engineer: replanning`,
  which plans a new tier-4 version of the image, with its `tester: image-check` and
  `coder: image-build` pair, and resets `engineer: software-versions`. An unavailable registry
  image of tiers 1 to 3 stops for the user without replanning: the user pulls it again by its
  digest.
- Container images per analysis: one language image per language, such as R or Python, with the
  methods and support packages of that language, its declared test framework and linter, and
  rmarkdown and Pandoc in the R image for reports, which runs every script, check and lint of that
  language, the input checks included; one tool image per command-line tool, such as an aligner
  or METAL, or per set of tools that one methods step uses together, such as `bwa` piped into
  `samtools`, with only those tools, which runs only the Bash script of the increment that calls
  them; and a Bash test image with the declared Bash test framework and linter for the other Bash
  scripts, checks and lint. The checks of an increment that calls tools are in R or Python, its
  `Checks language`, which `engineer` chooses so that a support package of that language image
  reads the tools' output format, such as `Rsamtools` or `pysam`. The input checks, the synthetic
  data generator and the reference subset script are in R or Python, with the support packages
  that read the input formats, and in Bash only when no format needs a reader package. Image IDs
  are `<language>-v<N>`, `bash-v<N>` or `<tool>-v<N>`, such as `r-v1`, `metal-v1` or
  `bwa-samtools-v1`, and each new version of an image gets the next `N`.
- Container images in four tiers: the project registry, BioContainers, Seqera Containers and a
  recipe that `coder` builds in Setup, with one `tester: image-check` and `coder: image-build` pair
  per recipe-built image. Language images come mostly from Seqera Containers or a recipe, and tool
  images mostly from BioContainers, Seqera Containers or the registry. When the Tech Stack declares
  a language version, such as `R 4.4`, a language image of tiers 1 to 3 qualifies only with that
  version of the language, and a tier-4 image is built on it. The plan gives a tier-4 image only its
  requirements, with no base image and no versions except those that the methods document fixes, and
  its Software rows say `pending image-build`. The image check requires every requirement and the
  fixed versions. `building-container-images` chooses the base image of the ecosystem from its
  reference `base-images.md`, such as `rocker/r-ver` with a dated Posit Package Manager snapshot,
  `bioconductor/bioconductor_docker`, `python` or `mambaorg/micromamba`, at its latest stable
  release, pinned by tag and digest; resolves the latest stable package versions with the native
  package manager, never development, pre-release or floating ones, which also resolves their
  compatibility; pins them in the recipe; and records the installed versions in the registry entry.
  It stops when a fixed version is not available, and when the package manager finds no compatible
  combination with the fixed versions, for the user to decide whether to split the image. When the
  image check fails after the build, `coder: image-build` is retried like a failed GREEN, and the
  retry may overwrite the uncommitted files of the failed attempt; a committed entry is never
  changed, and a rebuilt image gets the next `N`. `engineer: software-versions` then fills the
  pending versions and effective parameters from that entry, and a replanning that adds a tier-4
  image, new or a new version, resets it.
- Project keys `Analysis_Recipes_Folder`, `Analysis_Images_Folder` and the container execution
  rules in the `AGENTS.md` template.
- The Tech Stack of the `AGENTS.md` template declares, per language, with its version when the
  project requires one, the test framework, the linter and the recommended packages for support
  tasks, and one output format for the project's R Markdown reports, with the rule to name any
  other package in the implementation plan; its free text keeps only the technologies without a
  language line, such as Apptainer or Docker, or a database. Nextflow has its own language line,
  always with its version, such as `Nextflow 25.04`, whose toolchain and version `linting`,
  `testing-unit` and `writing-code` use.
  `project-bootstrap` proposes the blueprint's defaults, which the user accepts, edits or
  declines: R testthat, lintr with styler, and individual tidyverse packages, readxl, arrow,
  ggplot2, patchwork, scales, ggrepel, future and furrr;
  Python pytest, ruff, pandas, numpy, pyarrow, matplotlib and seaborn; Bash bats and shellcheck;
  Nextflow nf-test, and `nextflow lint` with the nf-core tools lint of the project's own
  components; reports `BiocStyle::html_document` with knitr, DT and kableExtra. `linting` and
  `testing-unit` use the declared linter and test framework, otherwise those of their profiles,
  and the checks and setup tests of an analysis use only the declared test framework;
  `selecting-container-images` requires the declared test framework and linter in each language
  image, and `planning-analysis` stops when a language has none; `planning-analysis` declares the
  support packages of each language starting from the declared packages, with the package of the
  report format in the R image when there is a report; and `writing-code` renders reports in the
  declared format, otherwise `html_document`, always self-contained.
- Project key `Nextflow_Reference_Folder` for Nextflow projects, by default
  `{Project_Folder}/reference-data/<spec-slug-id>/`, read by `planning-specs`, which stops
  without it only when a component needs a reference implementation, `writing-code` and
  `testing-unit`: `coder`'s reference generation scripts and `tester`'s validation scripts go in
  its versioned `scripts/`, instead of
  `{Specs_Folder}/<spec-slug-id>.reference/` or, as `planning-specs` said,
  `{Plans_Folder}/<spec-slug-id>.reference/`; the generated inputs, outputs and manifests go in
  its `results/`, ignored by Git.
- The phase reference, `.agents/references/phases/` (`common.md`, `specs.md`, `nextflow.md` and
  `analysis.md`): one entry per phase of the implementation plans and per delegation that is not
  a plan marker, with its meaning, skill, steps, evidence and stops. `planning-specs` and
  `planning-analysis` read it, and delegates receive their entry verbatim.
- Skill `agent-delegation` for `implementation-coordinator`: what each delegate's brief holds, the
  evidence required back, retries and failure routing, with `full-validation` failures fixed as
  `<agent>: validation-fix` by the agent whose phase changed the file, `cleaner` for the files that
  a refactoring phase changed last. A validation fix checks only what it changed, rerunning the
  failing tests or checks and linting its changes, since `coder: full-validation` runs again
  afterwards, and its changes are committed once that `coder: full-validation` passes. After two
  rounds of validation fixes, a `coder: full-validation` that still fails stops for the user. A stop
  goes to `engineer: replanning` only when the scope, dependencies, phase order, technical decisions
  or acceptance-criterion mapping of the plan must change, when the frozen test support code of an
  analysis must change or fails functionally, when the image of an analysis lacks a package, with
  the script's error or `coder`'s report as evidence, or when the image file of an image built from
  a recipe is lost. A test that `coder` reports as invalid, or whose RED does not reproduce, goes
  back to `tester`'s phase, and becomes a stop only when `tester` confirms it valid, with a valid
  RED when it did not reproduce. The blocking findings of `reviewer: implementation-review` get one
  automatic repair: each goes by file as `<agent>: validation-fix`, or to `engineer: replanning`
  when it needs a plan change, and then `coder: full-validation` and the review run again; a finding
  about the contract itself, or a blocking finding of the second review, stops for the user. The
  changes of the repair are committed when its `coder: full-validation` passes, before the review
  runs again.
- `planning-specs` records the specification's approval commit in the plan header, stops when the
  specification has none or differs from it in anything other than `Status`, and replans from the
  diff since that commit: it resets the markers of affected steps and of Finalization, appends new
  steps, and adds Removed entries for removed steps or criteria.
- Neutral agent sources, `.agents/agents/<name>.md`, one per agent: the frontmatter holds the
  name, the description, the model profile, the reasoning effort, the skills the agent may use,
  the Codex sandbox and the Claude Code tools, and the body the instructions. The generator
  `.agents/scripts/generate_agents.py` writes `.claude/agents/*.md`, `.codex/agents/*.toml`, and
  `docs/catalog.md` from them; `--check` lists out-of-date files. It rejects a source whose
  `skills` differ from the skills its Skills section names, or whose profile is unknown.
- Configuration file `.agents/config/model-profiles.md`: the Codex and Claude Code model of each
  profile, `high`, `medium` and `low`. It replaces the model equivalence of `README.md`. The
  generated catalog shows each agent's profile and skills.
- Reference `.agents/references/framework-principles.md` and skill `maintaining-framework`, which
  `craftsman` follows for every framework change.
- Repository-only files, not installed in projects: `docs/analysis-workflow.md`,
  `docs/programming-workflow.md`, `docs/installation.md` and `docs/maintaining.md`, the
  documentation of the workflows, installation and maintenance;
  `docs/catalog.md`, the generated catalog of agents, skills, templates, and references;
  `eval/README.md`, the design of an evaluation kit, not yet implemented; and `AGENTS.md`, with
  `CLAUDE.md` importing it, the instructions for agents that work on this repository.

### Changed

- `builder` is renamed `implementation-coordinator` and coordinates specifications and methods
  documents. It runs the phases that the implementation plan declares, Finalization included,
  and manages only the statuses; on a `Verified` or `Released` contract it does nothing. On
  resume at `Coded` without the user's approval, it runs the pending phases in plan order,
  keeping `Coded`.
- Analysis plans become two documents: a methods document with the scientific decisions, written
  by `data-analyst` with the user, and an implementation plan in `{Plans_Folder}`, written by
  `engineer` with `planning-analysis`, with the images, test data rules, seeds, increments,
  outputs and acceptance criteria.
- A methods document records its changes in a version control table; changes to how results are
  computed need a new `Version`, which only the user sets, as do a new step that is not last in
  execution order and a reused or renumbered step ID; `validating-contracts` blocks such a change
  within a version.
- Both contracts use the statuses `Draft`, `Approved`, `Planned`, `Coded`, `Verified` and
  `Released`. An analysis reaches `Verified` after the user's implementation review, full run
  and `post-run` checks, and `releasing-version` also releases methods documents.
- `engineer` selects the container images while planning, with `selecting-container-images`, instead
  of `data-analyst`. It adds the registry entries of the images it selects, `coder` those of the
  tier-4 images it builds, and each entry gets a `Source` field; its Contents record the versions
  installed in the image. Each language image also provides the support packages, those that no
  methods step names, that the implementation plan declares for its language, in Software rows
  with `Effective parameters` `none`. A replanning plans a new version of an image also on the
  user's request; the new version replaces the old one everywhere in the plan, and the old
  version's registry entry and image check stay. A new version alone resets no completed
  increment; `coder: full-validation` reruns them in it.
- `selecting-container-images` records a BioContainers image, tier 2, always as
  `docker://quay.io/biocontainers/<conda-name>:<tag>`, also for Apptainer, with the tag's
  `manifest_digest` from the Quay API; it no longer uses the Singularity images of the Galaxy
  depot, whose digest was the sha256 of the downloaded file.
- `implementation-coordinator` validates a `Draft` contract on the current branch and creates the
  task branch only when validation reports no blocking findings, just before the approval commit,
  `docs(<spec-slug-id>): approve specification` or `docs(<analysis-id>): approve methods vN`.
  `start-task` keeps all of a contract's work on its task branch: when that branch is already
  active, pending changes that belong to the contract and its implementation plan, such as
  Blockers entries, no longer block; unrelated pending changes still do.
- `implementation-coordinator` commits the implementation plan after planning, with the
  `Planned` status, any ER model and the image registry entries that `engineer` added, as
  `docs(<spec-slug-id>): plan specification` or `docs(<analysis-id>): plan methods vN`, and the
  plan after each replanning, with the registry entries that `engineer` added, as
  `docs(<spec-slug-id>): replan specification` or `docs(<analysis-id>): replan methods vN`. In
  analysis Setup it commits after `coder: renumber`, each `tester: image-check` and
  `coder: image-build` pair, `engineer: software-versions`, the `tester: test-setup` and
  `coder: test-setup` pair, `coder: real-config` and `tester: real-input-check`, instead of once
  for the whole section; a phase that ends in RED is never committed alone.
- `commit-changes` follows Conventional Commits 1.0.0: blank lines between header, body and
  footers; the types `feat`, `fix`, `test`, `perf`, `refactor`, `style`, `docs`, `build`, `ci`,
  `chore` and `revert`, each with its meaning; as scope, the contract identifier for every commit
  of a contract and otherwise the area that changes; a header of at most 72 characters, ideally
  about 50, and a body wrapped at 72; and a `BREAKING CHANGE:` footer, besides `!`, that says
  what an upgrader must do. `releasing-version` also counts that footer as a major change.
- In specification plans, each step's Execution is a checkbox list of phase markers, the only
  progress record, instead of a free-form `agent:phase` sequence: `tester: test`,
  `coder: implementation` and `cleaner: refactor` by default, `coder: direct-implementation` for
  a step that no test can observe, and for Nextflow `coder: import-nf-core` for an import and
  `tester: reference-validation` and `coder: reference-generation` before the default phases of a
  component with reference outputs. The default phases replace `tester: production-test`,
  `coder: production-implementation` and `cleaner: production-refactor`, and Nextflow rules are
  added to their briefs in such a step, and to the briefs of `<agent>: validation-fix` in a plan
  with such a step. The Nextflow profile of `testing-unit` runs every nf-test with `--ci`, never
  `--update-snapshot`, in every step, not only in a step with reference outputs; only such a step
  has snapshots, derived from its reference outputs, and the nf-tests of other steps state their
  expectations as explicit assertions.
- `planning-specs` plans Nextflow per specification, not per project: a specification that changes
  no Nextflow code gets no Nextflow planning, and only one that needs new processing uses
  `nfcore-component-reuse`, only for that processing. A reference implementation becomes the default
  for every new local component that produces files, instead of only for a new component that
  requires reference outputs, and gets its own step. The plan's Component design classifies an
  internal change to an existing local component as `modify-local`, which, like a `local-wiring`
  change, gets the default phases, with explicit assertions, and no reference implementation.
  `generating-specs` loads its Nextflow profile when the specified behavior will be implemented with
  Nextflow or nf-core.
- The Test data and artifacts table of a specification plan lists only the test inputs, with the
  roles `input`, `companion` and `prerequisite`, the source of each input, its public URL or DOI,
  `repository: <path>` for data already in the repository, `derived from <boundary>` for a
  prerequisite built from another row, or that it is generated locally with the user's commitment to
  publish it, and the checksum of each source file, with a note for compatibility evidence that is
  not obvious; the roles `reference-output`, `intermediate` and `output` and the
  `pending-reference-generation` checksum are removed. A new Reference outputs section states, for
  each component with a reference implementation, the required outputs, their independence from
  production and the properties to validate, such as format, cardinality, metadata associations and
  tolerances, without paths or checksums; `tester: reference-validation` writes its validations from
  it. The generated files, with their paths, checksums, provenance, containers and reproduction
  command, are recorded only in the manifest that `coder` writes in `results/` of
  `Nextflow_Reference_Folder`.
- The `Pipeline root` header field of specification plans is removed: `importing-nf-core` runs
  nf-core tools from the repository root, the pipeline root of a Nextflow project, or with
  `--dir` in another pipeline folder that `AGENTS.md` states.
- Nextflow test inputs come from the repository or from public sources, nf-core/test-datasets first.
  Only when none provides one may an input be generated locally, with the user's commitment to
  publish it: without it `planning-specs` stops, and with it the plan's Source column and
  `implementation-coordinator`'s report record the input. Test-data files are never committed to the
  pipeline repository. `planning-specs/test-data.md` keeps only these general rules: the
  project-specific sources it listed, the nf-core/test-datasets `modules` branch and example paths,
  the Sarek test data and a Zenodo record, are removed, and a project declares its own sources in
  `AGENTS.md`, directly or through a link.
- Specification acceptance criteria have stable IDs, `AC1`, `AC2`, and so on, instead of
  checkboxes; an update keeps the ID of every existing criterion and never reuses a removed one,
  `validating-contracts` blocks a criterion without an ID or with a shared one, and the plan's
  Acceptance criteria coverage and Removed entries cite them.
- The changelog moves from `.agents/CHANGELOG.md` to the root `CHANGELOG.md` of AIASDA and is
  no longer installed in projects.
- Specification plans also get a Removed section, with `tester: remove-tests` and
  `coder: remove-code`, and a Finalization section with `coder: full-validation` and
  `reviewer: implementation-review`. Tasks are plain bullets, the specification flow says "step"
  throughout, and each acceptance criterion maps to exactly one step, the one whose tests verify
  it.
- The Blockers section of the implementation plans belongs to `implementation-coordinator`, which
  records each stop there and clears resolved entries on resume.
- Analysis `synthetic` increments use the same `tester: test` and `coder: implementation` phases
  as specification steps, and the analysis Finalization review is
  `reviewer: implementation-review`, with the `reviewing-implementation` skill. Its analysis
  rules block costly, inferential or model-based computation in a report that the report's entry
  in Reports does not list, and a statistical test or model in a computation script that no
  methods step states; a descriptive table, file or figure that the methods document does not ask
  for and that changes no required result is non-blocking, with the recommendation to remove it
  or add it to Results to report, either in a revision of the current `Version` or in a new
  `Version`, as the user decides.
- The Nextflow reference implementation profile of `writing-code` applies to the
  `coder: reference-generation` phase.
- Skill profiles keep only conventions: their phase procedures, such as the Phases sections of the
  `analysis.md` profiles of `writing-code` and `testing-unit`, and the phase sections and the
  snapshot order of the Nextflow testing profile, move to the phase reference. `testing-unit` holds
  the only general definition of valid RED, and phase entries add only their own cases.
- Only the `linting` skill lints, in the steps of the phases that write or change code or tests,
  and each of those phases returns its lint results; `writing-code`, `documenting-code` and
  `importing-nf-core` no longer lint on their own. Where each analysis file is linted, which the
  `analysis.md` profiles of `writing-code`, `documenting-code` and `validating-changes` each
  stated, is now only in the analysis profile of `linting`. `linting` adds `nextflow lint` for
  Nextflow scripts and configuration, and the Python docstring check that `documenting-code`
  ran, only when a task adds or changes docstrings.
- `writing-code` and `documenting-code` no longer run tests. `documenting-code` runs only
  documentation checks, such as the documentation build, doctests or `R CMD check --no-tests`,
  and only outside an implementation plan, whose phase instructions decide the checks.
- Imported nf-core components are never linted, when imported, by a later phase, or by
  `coder: full-validation`: a component in nf-core is assumed to have passed nf-core lint.
  `importing-nf-core` checks instead that `modules.json` records the pinned SHA, and
  `nf-core modules lint` and `nf-core subworkflows lint` lint only the project's own components.
  Agents never edit an imported component: an error traced to one, such as a failing test, stops
  the workflow, and the user decides how to resolve it, such as with another version or a patch.
- Test support code moves from `tester` to `coder`. `tester` writes only tests and their static
  data, except the data that `coder`'s own phases generate, the analysis test inputs and the
  Nextflow reference outputs, which `coder` never edits by hand and regenerates only with its
  phase's scripts; in Setup, `tester: test-setup` writes the setup tests of the reference subset
  script, the synthetic data generator, the input checks and the test configuration in RED, and
  `coder: test-setup` writes them and the execution runner, and creates the test inputs, to GREEN.
  Once GREEN, they are frozen: only a Setup phase changes them, and a `full-validation` failure in
  them is fixed only when it is a lint finding, without changing behavior; a functional failure goes
  to replanning, which resets `tester: test-setup` and `coder: test-setup`, and also `tester:
  real-input-check` when the change affects the input checks. `coder: remove-code` leaves the test
  support code unchanged; `coder: test-setup` rewrites `run-tests.sh`, its script list included, in
  the following Setup.
- The analysis execution runner is `run-tests.sh` in `{Analysis_Test_Code_Folder}`, with the
  modes `increment <NN>` (one increment's scripts and checks, reusing the earlier increments'
  outputs), `synthetic [NN]` (the full run from scratch, with the setup tests and the input
  checks), `setup` (the setup tests only), `post-run` and `input-check`. An
  increment's RED and GREEN use `increment <NN>`, and `synthetic <NN>` locates a failure; only
  `cleaner: analysis-refactor` and `coder: full-validation` use the full run. A validation fix
  checks a `synthetic` increment with `increment <NN>`, a `post-run` increment with lint and
  syntax checks only, and a lint fix in the test support code with `setup`. The runner records
  the exit status of every script and render script that it runs in `exit-status.tsv` of
  `Analysis_Test_Run_Folder`, which the checks of successful execution read, and, before and
  after each render script, the files of the results and figures folders with their checksums,
  which the report checks compare to fail when rendering created or modified one; no check
  renders a report itself.
- `full-validation` becomes the `coder: full-validation` phase instead of a skill. Criterion: a
  skill holds substantial knowledge of its own, is used by several phases or agents, or makes
  sense outside a plan; a procedure that only chains other skills inside the coordinator's flow is
  a phase.
- Renamed project keys: `Analysis_Plans_Folder` to `Analysis_Methods_Folder`,
  `Analysis_Plan_file` to `Analysis_Methods_file` (`<analysis-id>.methods.md`) and
  `Analysis_Test_Subset_Folder` to `Analysis_Test_Inputs_Folder`. The `subset` verification mode
  becomes `synthetic`, and `PLAN_VERSION` and the provenance row `plan_version` become
  `ANALYSIS_VERSION` and `analysis_version`.
- The `AGENTS.md` template holds only the content of `AGENTS.md`: every `Analysis_*` key,
  `Analysis_Methods_Folder` included, is in its Analysis layout section, its Analysis workflow
  section only says which agents run as main sessions and to validate with `reviewer` before
  authorizing. The blueprint holds the values and defaults, and `project-bootstrap` decides when
  to include each section and key.
- `.codex/agents` is no longer the source of the agents: the Codex and Claude Code agents are
  both generated from the neutral sources.
- `craftsman` is neutral between environments: it uses the skill-creator skill and the official
  documentation of each environment instead of Codex-only skills, and edits the neutral sources
  with `maintaining-framework`, which replaces its procedure for keeping `.claude/agents` in sync.
  It no longer suggests prompt optimizers as research aids; sending repository content to
  external services, installing packages, or adopting external prompts or skills still requires
  an explicit user request and a review of provenance and fit.
- Every agent follows the common structure of the agent template, `agents.template.md`: Role,
  Goal, Skills, the agent's own sections, Boundaries, and Output, with tools only in the
  frontmatter. Agents no longer describe phase procedures: `tester`, `coder`, `cleaner`, and
  `engineer`, `reviewer` and `dev-ops` when delegated, follow the phase instructions of the
  delegation and return the evidence they request, and the descriptions of `tester` and `cleaner`
  no longer name phases. Only `implementation-coordinator` names markers, for its commit points,
  status and stops; it stops on its own conditions and on any stop that a delegate reports from
  its phase entry and that `agent-delegation` does not route to a retry or to replanning; the
  phase entry holds the phase-specific stops, such as a failed `tester: real-input-check` or
  missing image-build permissions. `product-owner`, `analyst` and `architect` leave to their
  skills the procedures that the skills state, such as one specification per work item, and keep
  a clarification gate that asks the skill's questions with AskUserQuestion and waits for the
  answers. The topics of those questions are in the skills: `generating-prd` also asks about
  priorities, constraints and success criteria, and `generating-add` about boundaries, data
  ownership, interfaces and operations.
- Each agent's Skills section lists every skill it may use, and in Codex every other skill is
  disabled for it: `reviewer`, for example, can use only `validating-contracts` and
  `reviewing-implementation`. `project-bootstrap`, `push-changes` and `merging-default` belong to
  no agent and run only in the main session. Claude Code subagents cannot restrict skills, so
  there the Skills section is the only restriction. `dev-ops` makes the local release commit of
  an authorized release with `commit-changes`, as `releasing-version` now states.
- Models follow three profiles: `high` (`gpt-6.2-sol`, `claude-opus-5-5`) for `analyst`,
  `architect`, `craftsman`, `data-analyst`, `engineer`, `implementation-coordinator`,
  `product-owner` and `reviewer`; `medium` (`gpt-6.2-sol`, `claude-sonnet-5-5`) for `coder`,
  `tester` and `cleaner`; and `low` (`gpt-6-luna`, `claude-haiku-5-5`) for `dev-ops`. In Codex,
  every agent that used `gpt-6-sol` now uses `gpt-6.2-sol`, and `cleaner` moves from
  `gpt-6-luna` to `gpt-6.2-sol`; Claude Code models and efforts are unchanged.
- Agent names are hyphenated in every text, such as `implementation-coordinator`, and the analysis
  Finalization marker is `dev-ops: code-documentation`. The generated Codex agents keep the
  underscore form in their `name` field.
- `dev-ops: code-documentation` documents only the computation and render scripts, shared
  functions, report sources and `run-analysis.sh` of an analysis, never its test support code or
  tests.
- The repository is renamed AIASDA, AI Agents for Scientific Data Analysis, from AI_agents.
- The documentation is written for the user: it describes what the user sees, does and decides,
  and no longer restates agent-facing rules, such as phases, delegation, commits or test modes,
  which `.agents/` holds; framework principle 7 fixes this audience and structure. `README.md`
  becomes a short overview centered on the analysis workflow, with its rationale, the rules
  common to both workflows that the user must know, a summary figure of the steps that the user
  sees, a paragraph on the programming workflow, and a quick start. The requirements,
  installation, updating and project setup move to `docs/installation.md`, whose requirements
  table lists the framework's external tools, who uses each, when it is needed and what happens
  without it; and the repository layout, the included profiles and how agents and skills are
  changed to `docs/maintaining.md`, the only document for maintainers.
  `docs/analysis-workflow.md` and `docs/programming-workflow.md` describe the steps that the user
  sees in each workflow, with its detailed figure.
- Skill `coding-spec` is renamed `writing-code`, with the same conventions, and its folder
  `nextflow_guidelines/` is renamed `nextflow-guidelines/`. `planning-specs/test_data.md` is
  renamed `test-data.md`, and `testing-unit/references/nf-core/testing_modules.md` and
  `testing_subworkflows.md` are renamed `testing-modules.md` and `testing-subworkflows.md`; the
  Nextflow profile of `testing-unit` applies them only to the nf-tests of the project's own
  nf-core-style modules and subworkflows, never of imported components.
- Shared templates live in `.agents/references/templates/`: `agents.template.md` and
  `container-images.template.md` move there from `.agents/templates/`, which is removed, and
  `spec.template.md` from `generating-specs`, now with the limits of at most 3 user stories and
  9 acceptance criteria that `generating-specs` and `validating-contracts` apply; the new
  `analysis-methods.template.md` is there too.
  The EARS guide moves from `generating-specs` to `.agents/references/EARS.md`, since
  `validating-contracts` and `planning-analysis` also read it. Material that only one skill uses
  stays in that skill, such as a plan template, and `craftsman`'s research sources,
  `.agents/references/craftsman-sources.md`, move into `maintaining-framework` as
  `references/research-sources.md`.

### Removed

- `analysis-coordinator`; its work moves to `implementation-coordinator` and the phases of the
  implementation plan.
- The analysis plan template, `analysis-plan.template.md`.
- Skill `validating-changes`; its rules are the `coder: full-validation` phase.
- `.claude/scripts/generate_agents.py`, replaced by `.agents/scripts/generate_agents.py`.
- `CLAUDE_CODE_SUBAGENT_MODEL`, and its `env` block, from `.claude/settings.json`: every
  generated Claude Code agent sets its own model. The file keeps its `permissions.deny` rules.
- `default_subagent_model` and `default_subagent_reasoning_effort` from `.codex/config.toml`:
  every generated Codex agent sets its own model and reasoning effort. The file keeps `[agents]`
  with `enabled` and `max_concurrent_threads_per_session`.
- `.agents/CODEX.md`; its content is in `README.md`, `docs/`, and the generated catalog.
- From the `AGENTS.md` template: the base analysis folder keys `Analysis_Scripts_Folder`,
  `Analysis_Tests_Folder`, `Analysis_Reports_Folder`, `Analysis_Results_Folder`,
  `Analysis_Figures_Folder` and `Analysis_Test_Data_Folder`, which no skill or agent reads and
  which the blueprint keeps only to compose the Analysis layout defaults; `Custom_Agents_Folder`;
  the `feat`, `fix` and `chore` prefixes, which `start-task` and `commit-changes` define; and the
  line "Replace template values with verified project information."
- The seed reproducibility check of analyses: the acceptance criterion of seed reproducibility on
  test data, the second run that compared its results, and the project key
  `Analysis_Test_Rerun_Folder` that held that run. Seeds stay: the plan's Seeds and the seeding
  of the scripts and the synthetic data generator.

### Upgrade notes

- Reinstall the framework. The installer deletes the files that this version removes or renames,
  unless the project modified them.
- The analysis plans, specifications and specification plans of 0.9.0 are not migrated to the new
  formats.
- Rerun `project-bootstrap` to refresh `AGENTS.md`: its keys, Tech Stack and agent names changed.
- A project with its own skills in `.agents/skills/` runs
  `python3 .agents/scripts/generate_agents.py` after every install; until then, every generated
  Codex agent can use those skills.

## 0.9.0 - 2026-11-20

First versioned state: the agent definitions of commit `68f6dfc` plus the version marker.

### Added

- `.agents/VERSION`, the version of the agent definitions, and this changelog.
- `install.py` shows the source and installed versions with their commit hashes, records the
  version in `.agents/.install-manifest.json`, warns when the version being installed is lower
  than the installed one, and always overwrites `.agents/VERSION` in the target.

### Upgrade notes

- No action is needed. Projects installed before this version have a manifest without a version,
  so this install shows no downgrade warning; it records the version for the next one.
