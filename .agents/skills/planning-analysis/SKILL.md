---
name: planning-analysis
description: Create or update the single implementation plan for an approved analysis methods document, with its images, test data rules, increments, acceptance criteria, and Setup and Finalization phases. Use when engineer plans or replans a methods document after its approval commit. Do not use for specifications, unapproved documents, or code changes.
---

# Purpose

Turn an approved methods document into the implementation plan that `implementation-coordinator`
executes. Make only engineering decisions: every scientific decision comes from the document, and
when one is missing, stop instead of choosing it.

# Contract

Resolve global placeholders from `{Agents_file}`. Read:

- the methods document, `{Analysis_Methods_file}` with `<analysis-id>` as `analysis-<slug>`;
- `{Agents_Folder}/references/templates/analysis-methods.template.md` and
  `{Agents_Folder}/references/analysis-inputs.md`, which define how the document is written and
  read, including the omission rules of methods steps;
- the [implementation plan template](plan.template.md), which defines its format and content
  rules;
- the phase reference, `{Agents_Folder}/references/phases/common.md` and `analysis.md`, which
  defines the phases that the markers name;
- `{Analysis_Images_file}`.

Plan only an approved document. Find its last approval commit with read-only Git commands, and
stop when there is none or when the document differs from it in anything other than `Status`:

```bash
git log -1 --format='%H %s' --fixed-strings --grep='docs(<analysis-id>): approve methods v' -- <path>
git diff <commit> -- <path>
```

The implementation plan is `{Plans_Folder}/<analysis-id>.plan.md`. Update a single existing one
in place, create it when none exists, and stop when several candidates exist.

# Workflow

## 1. Choose the mode

- **New plan**: no implementation plan exists.
- **Same-version replanning**: the implementation plan's `Version` equals the document's.
- **New-version replanning**: the document has a new `Version`.
- **Software versions**: the `engineer: software-versions` phase. Do only what its entry in the
  phase reference states, with the template's rules for Software and effective parameters, and
  return without the other steps.

Write the document's `Version` and its last approval commit in the implementation plan's header;
in replanning, only after taking the diff below.

## 2. Read the methods

Read each methods step as its tool, inputs, non-default parameters, filters, model, and
multiple-testing correction, applying the omission rules. Check every step, result to report,
and input for the stop conditions below before planning. Decide the other edge cases that the
document leaves to you, as its Methods steps rules define them, and record them in Edge-case
decisions.

## 3. Define inputs and test data

From Input data and Global parameters, write Configuration. Derive the technical requirements
that the steps' functions impose on the inputs, and choose the language of the input checks and
their support packages, as the template's Input checks rules define them. Write the synthetic
data rules with planted signal, the reference subset rules, and the seeds.

Declare support packages as the template defines them, starting from the packages that the Tech
Stack of `{Agents_file}` declares, when present: in the line of the language, or for a report in
its R and Reports lines.

## 4. Plan increments and reports

Group the methods steps into computation increments in execution order, with the language,
support packages, and command-line tools of each, and, for an increment that calls tools, the
language of its checks, as the template defines them, and choose each increment's verification
mode. Plan each report of Results to report and the traceability report, with their support
packages; the package of the report output format that the Tech Stack declares, such as
`BiocStyle` for `BiocStyle::html_document`, is a support package of every report increment.

## 5. Select software and images

Use selecting-container-images for the languages of the increments, their checks, and the input
checks, and for the command-line tools of each increment that calls tools, with any version that
the document fixes, in a step or in Input data. From its records, fill Images and the Setup
image pairs; fill Software and effective parameters from the resolved versions and their
documentation, and with `pending image-build` where the template leaves a tier-4 value pending.

## 6. Write outputs and criteria

Write Expected outputs and formal EARS acceptance criteria, mapping each criterion to one
increment.

## 7. Write the execution sections

Write Removed, Setup, the Execution markers of each increment, and Finalization, as the template
defines them. In replanning, apply the rules below.

## 8. Check

Before returning, confirm that:

- every rule of the template holds, and every methods step, input, global parameter, and result
  to report is covered;
- every tier-1 to tier-3 image has its registry entry with its digest;
- `pending image-build` appears only where the template allows it, in Software rows of tier-4
  images, and `engineer: software-versions` is pending while any remains;
- `Version` equals the document's and the approval commit is the last one.

Leave the document's `Status` unchanged; the caller owns lifecycle transitions.

# Replanning

Replan from the diff between the approval commit in the implementation plan's header and the
current document, `git diff <that commit> -- <path>`, not from the version control table.
Replanning for implementation evidence, with no document change, follows the same rules.

- Map each changed step, input, global parameter, and result to the items that use it, and
  propagate the change, directly or transitively through `Depends on`, to every increment whose
  methods, inputs, images, outputs, or criteria must change. Unchanged increments keep their
  markers, also when renumbered.
- Keep the chosen images and their versions. Plan a new version of an image, with the next `N` of
  the registry template, only when the user asks; when the document fixes a new version of one of
  its packages, since nothing else changes a version; when it lacks a package, such as a support
  package, which you then declare, with the script's error or coder's report as evidence; or when
  the image file of an image built from a recipe is lost. Select the new version with
  selecting-container-images, from the old requirements with the change, at tier 4 for a lost
  image file. It replaces the old ID everywhere in the implementation plan, so every increment of
  its language or tool uses it, with its digest, versions, and effective parameters as the
  template's rules give them for its tier. A new version alone modifies no increment, and the
  reset Finalization's `coder: full-validation` reruns the completed ones in it; an image change
  modifies only the increments whose own packages, methods, or `Tool image`, other than by a new
  version, change. Remove the old version's Images row and, for tier 4, its Setup pair; its
  registry entry and image check stay.
- Reset to pending:
  - the Execution markers of every modified increment;
  - every Finalization marker;
  - `tester: test-setup`, `coder: test-setup`, `coder: real-config`, and
    `tester: real-input-check` when Input data, the global parameters, Configuration, the input
    checks, the test data rules, or `Version` change;
  - `tester: test-setup` and `coder: test-setup` when implementation evidence shows that the
    frozen test support code must change or fails functionally, and also
    `tester: real-input-check` when the change affects the input checks;
  - `coder: renumber` when a new version changes some increment number;
  - `engineer: software-versions` when a tier-4 image, new or a new version, is added, with its
    new, pending `tester: image-check` and `coder: image-build` pair.
- Within a version, only append: new increments go at the end, with the next `NN`, and no
  increment is removed or renumbered.
- At a new version, move each removed increment from Increments to Removed, as one entry with all
  its old files and pending removal markers. Then renumber the increments consecutively from `01`
  in execution order, and update the headings, `Depends on`, the `Increment` columns, Seeds,
  Reports, and each increment's `Files`. Renumbering alone does not modify an increment;
  `coder: renumber` renames its files.
- Delete Removed entries whose markers are complete.

# Stop conditions

Stop and report to the caller, citing the document section, step, or input key, without editing
the document or choosing for it, when:

- the document leaves open a decision that affects the results, such as a comparison without its
  direction, a filter without its threshold or comparison, a model without its formula, or a
  step that produces p-values without its correction method and scope;
- implementing a step needs a choice that the text does not state and that is not a default
  value, such as which annotation field maps identifiers, how replicates are aggregated, or an
  edge case whose decision changes which records enter the analysis;
- within the same `Version`, the diff contains a change that requires a new `Version` under the
  methods template's revision rules, such as a removed or modified step, or a change needs an
  increment inserted before an existing one, such as a new dependency of an increment on a later
  one; suggest a new version, which only the user sets;
- the document has no approval commit or differs from it, or several implementation plans
  match, or an existing one has no approval commit in its header;
- the Tech Stack of `{Agents_file}` declares no test framework or linter for the language of an
  increment, of its checks, or of the input checks.

A package version that no image of tiers 1 to 3 provides is not a stop here: its image goes to
tier 4, whose build stops when a version that the document fixes cannot be installed.

For a scientific gap, say in plain language what the document must state, not which value to
choose.

# Output

Return the implementation plan path, whether it was created or updated, the mode, `Version` and
approval commit, the registry entries added, the tier-4 images and their Setup phases, the
markers reset, the Removed entries added, the Software and effective parameters table, the
edge-case decisions, and any stop with its cited section.
