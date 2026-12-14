# Analysis implementation plan template

Use this template for `{Plans_Folder}/<analysis-id>.plan.md`, the single implementation plan of
the methods document `{Analysis_Methods_file}` with the same `<analysis-id>`, `analysis-<slug>`.
`engineer` owns the content; `implementation-coordinator` changes only the execution markers
and Blockers.
Write acceptance criteria with the EARS guide in
`{Agents_Folder}/references/EARS.md`.

```markdown
# Implementation plan: <analysis-id>

- **Methods document**: `<resolved {Analysis_Methods_file}, relative to the repository root>`
- **Version**: `vN`
- **Approval commit**: `<hash>` `docs(<analysis-id>): approve methods vN`

## Software and effective parameters

| Package | Version | Image | Digest | Effective parameters | Steps |
| --- | --- | --- | --- | --- | --- |
| `<package>` | `<resolved version, or pending image-build>` | `<image ID>` | `<sha256:...>, or registry` | `<name = value for each key parameter that the document does not fix, none, or pending image-build>` | `<M1, M2; or, for a support package, increment numbers or input checks>` |

## Images

| ID | For | Tier | Image | Contents |
| --- | --- | --- | --- | --- |
| `<ID>` | `<R, Python, Bash tests, or the names of the tools>` | `<1 registry, 2 BioContainers, 3 Seqera Containers, or 4 recipe>` | `<URI, or recipe path for tier 4>` | `<packages with versions, or for tier 4 without versions except those that the document fixes>; for a language image: tests: <framework>; lint: <linter>; <rmarkdown and Pandoc, if present>` |

## Configuration

| Key | Meaning | Real value | Test value |
| --- | --- | --- | --- |
| `INPUT_<NAME>` | <input from Input data> | `<Location in the methods document>` | `<synthetic file or folder in {Analysis_Test_Inputs_Folder}>` |
| `REF_<NAME>` | <reference resource from Input data> | `<Location in the methods document>` | `<reference subset in {Analysis_Test_Inputs_Folder}>` |
| `<KEY>` | <global parameter, with its comparison> | `<value in the methods document>` | `<value; when it differs, why>` |

## Input checks

- **Language**: `<R | Python | Bash>`

| Input | Technical requirement | Derived from |
| --- | --- | --- |
| `<INPUT_ or REF_ key, with column or field>` | <requirement> | `<step, and package::function when it names one>` |

## Test data

- **Generator seed**: `<integer>`

| Input | Generation rule | Planted signal |
| --- | --- | --- |
| `INPUT_<NAME>` | <format and structure, distributions, identifiers and their source, levels and units per level> | <signal that keeps every synthetic step from producing empty outputs, or none> |

| Resource | Subset rule | Source |
| --- | --- | --- |
| `REF_<NAME>` | <deterministic rule, with seed if sampled> | `<real resource at its Location, or nf-core test-datasets path>` |

## Seeds

| Step | Increment | Seed |
| --- | --- | --- |
| `<M3>` | `<n>` | `<integer>` |

## Edge-case decisions

| Step | Edge case | Decision | Results it may affect |
| --- | --- | --- | --- |
| `<M2>` | <case that the methods document does not decide> | <the decision> | <tables, figures, and reports of Results to report> |

## Removed

### Removed: `<old file>`, `<old file>`

- [ ] `tester: remove-tests`
- [ ] `coder: remove-code`

## Setup

- [x] `coder: renumber`
- [ ] `tester: image-check` (`<tier-4 image ID>`)
- [ ] `coder: image-build` (`<tier-4 image ID>`)
- [ ] `engineer: software-versions`
- [ ] `tester: test-setup`
- [ ] `coder: test-setup`
- [ ] `coder: real-config`
- [ ] `tester: real-input-check`

## Increments

### Increment 1: <title>

- **Kind**: `<computation | report>`
- **Language**: `<R | R Markdown | Python | Bash>`
- **Tool image**: `<image ID of the tools that a Bash increment calls, or none>`
- **Checks language**: `<R | Python for an increment with a Tool image, or none>`
- **Verification**: `<synthetic | post-run>`
- **Files**: `<NN>-<slug>.<ext>`
- **Methods**: `<M1, M2, or none>`
- **Results**: `<results from Results to report, or none>`
- **Depends on**: `<increment numbers or none>`
- **Acceptance criteria**: `<AC1, AC2>`
- **Execution**:
  - [ ] `tester: test`
  - [ ] `coder: implementation`

## Finalization

- [ ] `cleaner: analysis-refactor`
- [ ] `coder: run-script`
- [ ] `coder: full-validation`
- [ ] `reviewer: implementation-review`
- [ ] `dev-ops: code-documentation`

## Reports

### Report of increment <n>: <title>

1. `<exact heading>`: <results shown, files read from RESULTS_DIR or FIGURES_DIR, and any simple calculation>
2. `<exact heading>`: <content>

## Expected outputs

| Output | Increment | Folder | File name | Format | Columns and types | Rows | Result |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `<name>` | `<n>` | `<RESULTS_DIR, FIGURES_DIR, or REPORTS_DIR>` | `<file>` | `<format>` | `<name: type, ...> or not-applicable` | `<relative to an input, e.g. one per sample in INPUT_METADATA> or not-applicable` | `<result from Results to report, or none>` |

## Acceptance criteria

| ID | Criterion | Increment |
| --- | --- | --- |
| AC1 | `<EARS criterion>` | `<n>` |

## Blockers

None.
```

## Phases

Every marker names its phase as `<agent>: <phase>`, one of the phases that
`{Agents_Folder}/references/phases/` defines for analysis plans: `common.md` for Removed, the
`synthetic` increments, and the shared Finalization phases, and `analysis.md` for the others.

## Content rules

- The implementation plan holds the engineering decisions only. Every scientific decision comes
  from the methods document; never add, choose, or change one here.
- It defines only what is specific to the analysis. Folders, file locations, configuration files,
  and provenance come from the Analysis layout in `{Agents_file}`; standard configuration keys,
  such as `ANALYSIS_ID`, `ANALYSIS_VERSION`, `RESULTS_DIR`, `FIGURES_DIR`, and `REPORTS_DIR`, come
  from the coding profile. Never copy a phase's general rules into it.
- Paths may be absolute or relative to the repository root. Write them relative to the repository
  root, and keep a path outside the repository absolute.
- `Version` always equals the methods document's `Version`. `Approval commit` is the approval
  commit it was last planned from.
- It has no change markers; its history is in Git.

## Software and effective parameters

- One row per package that a methods step uses, with its resolved version and the image that
  provides it.
- A support package is one that no methods step names and that an increment or its checks, a
  report, or the input checks need, such as for data handling, file input and output, figures,
  or the synthetic data generator. It gets one row, with the language image of its language,
  `Steps` = the increment numbers or `input checks` that use it, and `Effective parameters` =
  `none`. The user removes these rows for the manuscript.
- Digest is the image's digest for tiers 1 to 3, and `registry` for tier 4: `coder` records it in
  `{Analysis_Images_file}` under the image ID at `coder: image-build`.
- A row of a tier-4 image without a registry entry yet has Version and Effective parameters
  `pending image-build`, or only Version for a support package, whose Effective parameters are
  `none`. A version that the methods document fixes, and its effective parameters, are written at
  planning instead. `engineer: software-versions` replaces every `pending image-build` from the
  installed versions in the image's registry entry.
- Effective parameters lists, for each step, the values that the resolved version uses for the
  key parameters that the document leaves at their defaults, meaning those that can change the
  results, such as thresholds, test or fit types, filtering, and normalization. Take them from
  the documentation of that version. They record defaults and are never decisions.
- The table is the source for the manuscript. It is never copied into the methods document.

## Images

- The Images table holds the language images, the Bash test image, and the tool images that
  selecting-container-images selects, one row each. The rules for every phase of
  `{Agents_Folder}/references/phases/analysis.md` state which image runs each script and check.
- A tier-4 image's Image is its recipe path in `{Analysis_Recipes_Folder}`, and its Contents give
  its requirements without versions, except those that the methods document fixes; `coder`
  chooses its base image and resolves the other versions when it builds it. It has one
  `tester: image-check` and `coder: image-build` pair in Setup.

## Configuration

- One row per `INPUT_<NAME>` and `REF_<NAME>` key of Input data, with the same key and its
  Location as Real value. Test values point to the synthetic inputs and reference subsets in
  `{Analysis_Test_Inputs_Folder}`.
- A reference resource shipped in a software package has no row and no reference subset: the
  scripts and tests load it from the package, a package of each increment that uses it, at the
  version that Input data fixes.
- One row per global parameter of the methods document, with its value as Real value. The Test
  value equals the Real value unless the synthetic data require another one; then Test value
  states why.

## Input checks

- Input checks check the Input data of the methods document and every technical requirement of
  this section.
- The Language is that of the input checks, the synthetic data generator, and the reference subset
  script: R or Python when an input format needs a reader package, which is then a support
  package of that language, such as `Rsamtools` or `pysam` for BAM; Bash only when none does.
- A technical requirement is what a step's functions require of an input that Input data does
  not state, such as integer counts for `DESeq2::DESeqDataSetFromMatrix`, a sorted and indexed
  BAM, or the same chromosome naming in two inputs. Derive it only from what the functions
  require.
- The input checks read only the first records of each file, as writing-code's analysis
  profile defines them. A technical requirement that holds over the full data, such as
  identifiers without duplicates, is an edge case of the step that needs it instead.

## Test data

- Synthetic inputs: one rule per `INPUT_<NAME>` key. The data have the format, compression, and
  structure of Input data and are plausible: reasonable distributions, real identifiers taken
  from the reference subsets, such as gene IDs from the annotation subset, every level with at
  least its minimum per level, and every relation between inputs. When a methods step filters by
  an ID pattern or the levels of Input data, they also hold values outside them, so that the tests
  exercise the filter. The generator sets the Generator seed.
- Planted signal: enough signal that no `synthetic` step produces empty outputs, for example a
  set of features with a large difference between the levels of each comparison. It is not a
  scientific decision: tests never check values.
- Reference subsets: one rule per `REF_<NAME>` key of Configuration that derives a small,
  deterministic subset of the real resource at its Location, such as one chromosome, or the
  nf-core test-datasets of that resource when they exist.

## Seeds

- One row per methods step with a random component, and the generator seed in Test data. The
  methods document never holds seeds.

## Edge-case decisions

- One row per edge case that the methods document leaves to `engineer`, as its Methods steps
  rules define them; `None.` when there is none.

## Increments

- Each increment produces one computation script or one report. `Files` lists file names only;
  their folders come from `{Analysis_Script_file}` and `{Analysis_Report_Source_file}`. A report
  increment's files are its `.Rmd` source and its render script, with the same `NN` and slug.
- `NN` in a file name is the increment number, two digits zero-padded (`01`, `02`, ...), and also
  the execution order: the user runs the scripts in `NN` order. An increment may depend only on
  earlier increments.
- A computation increment implements the methods steps in `Methods`, or has `Methods: none` when
  it only saves figures of Results to report from existing results. Every methods step belongs
  to exactly one computation increment, in execution order. A report increment has
  `Methods: none`.
- `Results` lists the results of Results to report that the increment produces as an output file
  or a report section. Every result is produced by at least one increment.
- A methods step that runs command-line tools, alone or together, such as `bwa` piped into
  `samtools`, belongs to a Bash increment whose script calls only those tools, with their image as
  `Tool image`. The increment's output checks are in its `Checks language`, R or Python, chosen so
  that a support package of that language reads the tools' output format, such as `Rsamtools` or
  `pysam` for BAM. Every other increment has `Tool image: none` and `Checks language: none`, and its
  checks are in its `Language`.
- Use `synthetic` unless a step cannot run on synthetic data even with planted signal, for
  example an external tool that needs full references or large resources. A `synthetic`
  increment must not depend on a `post-run` increment; declare such an increment `post-run` too.
- Execution per increment:
  - `synthetic`: `tester: test`, then `coder: implementation`.
  - `post-run`: `tester: post-run-checks`, then `coder: post-run-implementation`.

## Reports

- Each report of Results to report, and the traceability report, is one report increment with
  one entry here: a numbered list, in order, where each item is the exact section heading
  followed by its content. `engineer` decides the sections from the report's description.
- The traceability report is part of every plan, though Results to report does not list it. For
  every step that changes the number of records, such as a filter, a join between inputs, a
  deduplication, or a selection, it gives the counts before and after: for a matrix, both
  dimensions; for a table, the rows and the number of unique values of each identifier column
  used; by stratum when the analysis has strata. The computation increments of these steps write
  the counts as Expected outputs.
- A report ends with a section that lists the rows of Edge-case decisions that may affect its
  results; with none, it has no such section.
- Reports read only files in `RESULTS_DIR` and `FIGURES_DIR`. They may compute only simple
  calculations, descriptive and deterministic on existing results, such as counts, proportions,
  means, or the first N, and may draw figures inline. Anything inferential or model based, such
  as a test, p-values, a fit, or clustering, belongs to a computation increment that implements
  its methods step. Every definitive figure is saved in `FIGURES_DIR` by a computation increment.

## Expected outputs and acceptance criteria

- Expected outputs list only the analysis's own outputs, never provenance files. An increment
  whose methods step queries a remote service has an output with the date of the query.
  `RESULTS_DIR`, `FIGURES_DIR`, and `REPORTS_DIR` resolve to the methods version's
  `{Analysis_Results_Version_Folder}`, `{Analysis_Figures_Version_Folder}`, and
  `{Analysis_Reports_Version_Folder}`.
- Acceptance criteria are formal only: file existence, format, column names and types, row
  counts relative to an input, successful execution, report rendering, and report sections.
  Never write a provenance criterion.
  Name outputs by their configuration folder, for example `RESULTS_DIR/de-results.tsv`. Never
  depend on analysis results, such as a number of significant genes, or on the size of the test
  data, such as a fixed number of rows.
- A report's criterion refers to its entry in Reports, for example "contains the sections of the
  report of increment 4, in order", instead of listing the headings again.
- Every acceptance criterion maps to exactly one increment, and every increment has at least one.

## Removed, Setup, and Finalization

- The section order Removed, Setup, Increments, Finalization is the execution order.
- Setup phases, in order: `coder: renumber`; one `tester: image-check` and `coder: image-build`
  pair per tier-4 image, in the order of the Images table; `engineer: software-versions`;
  `tester: test-setup`; `coder: test-setup`; `coder: real-config`; `tester: real-input-check`.
  Omit the image pairs and `engineer: software-versions` when there is no tier-4 image. The
  `coder: renumber` marker is complete except at a new version in which some increment number
  changes.
- The Removed section holds one entry per increment removed at a new version, with the phases
  `tester: remove-tests` then `coder: remove-code`; it is empty when nothing has been removed.
  An entry lists all the increment's old files, for example
  `Removed: 04-report.Rmd, 04-report.sh`, and takes no number in the increment sequence.
- Finalization always has the five phases of the template, in that order.

## Blockers

- Blockers belong to `implementation-coordinator`: one entry per stop, written as
  `- **<cited section, step, increment, or phase>**: <stop condition, as reported>`, or `None.`.
  `engineer` writes `None.` in a new implementation plan and never changes Blockers.
