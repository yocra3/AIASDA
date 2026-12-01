---
name: agent-delegation
description: Brief a delegate with the instructions of its phase from the phase reference, check the evidence it returns, and route its failures. Use from implementation-coordinator for every delegation of an implementation plan phase, contract validation, planning, or replanning. Do not use to run a phase yourself.
---

# Purpose

Give each delegate the exact instructions of its phase and the context it needs, so that it
decides nothing that the contract, the implementation plan, and the phase reference do not
state, and turn its result into the coordinator's next action: record the phase, retry it, or
stop.

# Phase reference

Resolve `{Agents_Folder}` from `{Agents_file}`. The phase reference is
`{Agents_Folder}/references/phases/`:

- `common.md`: the phases of both plan types and the delegations that are not plan markers:
  `reviewer: contract-validation`, `engineer: planning`, `engineer: replanning`, and
  `<agent>: validation-fix`;
- `specs.md`: the phases that only specification plans use;
- `nextflow.md`: the Nextflow-only phases of specification plans, and the Nextflow rules of some
  other phases;
- `analysis.md`: analysis plans, with the analysis rules of some common phases.

Find each entry by its ID, `<agent>: <phase>`, which a plan marker names without its argument.
Stop and report when no entry matches a marker.

# Brief

Send the delegate, in this order:

1. The contract path and, when it exists, the implementation plan path.
2. What the phase acts on: the step, increment, Removed entry, or plan section, and the marker as
   the plan writes it, with any argument, such as the image ID of `tester: image-check`.
3. The phase instructions, pasted verbatim from the phase reference, never summarized or
   reworded:
   - for a phase of `tester`, `coder`, or `cleaner`, including an `<agent>: validation-fix`, the
     "Rules for every phase" section of `specs.md` or `analysis.md`, by the plan type, then the
     entry, then the phase's rules for its plan type when they exist: its analysis rules in
     `analysis.md` for an analysis plan, or its Nextflow rules in `nextflow.md` for a step that
     has `tester: reference-validation` and for an `<agent>: validation-fix` in a specification
     plan that has such a step;
   - for a phase of `engineer`, `reviewer`, or `dev-ops`, including contract validation, planning,
     and replanning, the entry only.
4. The earlier evidence that the entry uses, such as tester's exact command and RED result for
   the coder phase that follows it, tester's image check command for `coder: image-build`, the
   `full-validation` report for `reviewer: implementation-review`, the failures or review
   findings routed for `<agent>: validation-fix`, or the evidence that requires
   `engineer: replanning`.
5. On a retry, the previous attempt's failure, with its commands and messages, and the retry
   number.
6. On resume after a stop, the user's direction that resolves it, such as the commitment to
   publish a locally generated test input of a Nextflow specification.

Add no instruction that changes what the entry requires. For `reviewer: contract-validation`,
send only the contract path, the request to validate it, and the entry.

# Result

Require back the evidence that the entry lists, with exact commands and results, and each stop
of the entry or any other condition that prevents the phase as written, reported and not
resolved.

- A result without the entry's evidence, or with changes outside the phase's scope, is a failure
  of the phase.
- A reported stop is never retried; return it to the coordinator's stop handling, except the
  stops that Failure routing routes.

# Failure routing

- Retry each phase at most twice, run at most two rounds of `<agent>: validation-fix` for
  `full-validation` failures, and repair the blocking findings of
  `reviewer: implementation-review` once, as an attempt of its own. When these are exhausted,
  return the last failure to the coordinator as a stop.
- Route code, lint, and GREEN failures to coder, and failed refactoring to cleaner, as a retry of
  that agent's phase for the same step, increment, or section, with the failure. A failed image
  check at the end of `coder: image-build` is a GREEN failure.
- When coder stops because a test, check, validation, or snapshot that tester wrote does not
  reproduce its RED, is invalid, or contradicts the contract or the implementation plan, retry
  the tester phase that wrote it, for the same step, increment, or section, with coder's report
  as the failure. tester either corrects it and returns that phase's evidence, and coder's phase
  then runs again, or confirms it valid with its reasons, and with a run that shows a valid RED
  when the RED did not reproduce, which makes it a stop that you return to the coordinator with
  both reports.
- A stop that only needs a change of the implementation plan goes to `engineer: replanning` with
  that evidence; then run the phases that the replanning leaves pending. It needs one when the
  scope, dependencies, phase order, technical decisions, or acceptance-criterion mapping of the
  implementation plan must change; when the frozen test support code of an analysis must change
  or fails functionally; when the image of an analysis lacks a package, with the script's error
  or coder's report as evidence, or when the image file of an image built from a recipe, as for
  tier 4, is lost; the replanning plans a new version of that image. Two image stops are not
  one, and go to the coordinator: an unavailable image pulled from a registry by its digest, of
  tiers 1 to 3, is an environment stop, which the user resolves by pulling it again by that
  digest, without replanning; and a script's error that
  shows an incompatible version of a package, in an image of any tier, is a stop for the user,
  who fixes the version in the methods document, a methods change under its revision rules,
  after which a replanning plans a new version of the image.
- Route each `full-validation` failure by file, as `<agent>: validation-fix`, by the phase that
  changed the file: tests, image checks, and their static data to tester; a file that a cleaner
  phase changed after coder's last change to it, `cleaner: refactor` in a specification plan or
  `cleaner: analysis-refactor` in an analysis plan, to cleaner; any other file to coder,
  including a lint finding in the frozen test support code of an analysis. A functional failure
  in that frozen code goes instead to `engineer: replanning`, which resets `tester: test-setup`
  and `coder: test-setup`, and also `tester: real-input-check` when the change affects the input
  checks; run the phases that it leaves pending. Then run `coder: full-validation` again.
- When any blocking finding of `reviewer: implementation-review` is about the contract itself,
  return them all to the coordinator as a stop. Otherwise route a finding that needs a change of
  the implementation plan to `engineer: replanning`, and any other by the file it concerns, as
  `<agent>: validation-fix`, with the routing of `full-validation` failures above; a missing test
  or check goes to tester. Then run the phases that a replanning left pending, and
  `coder: full-validation` and `reviewer: implementation-review` again. A blocking finding of
  that second review is a stop that you return to the coordinator.
- Never route a failure in an imported nf-core component to an agent: return it to the
  coordinator as a stop, for the user to decide how to resolve it.
