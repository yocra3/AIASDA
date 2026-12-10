# Programming workflow

This document explains how software, such as a tool or a Nextflow pipeline, is developed with
AIASDA, from a specification to committed, reviewed code. `product-owner` writes, with the user, one
specification per work item (`{Specs_Folder}/<spec-slug-id>.spec.md`), with the product decisions
and testable acceptance criteria in EARS format. It can start from a Product Requirements Document
(PRD) by `analyst` and an Architecture Design Document (ADD) by `architect`, both optional, in
`{Project_Folder}`.

## Sequence

1. Optionally, `analyst` writes the project's PRD and `architect` its ADD. Both describe the
   whole project.
2. `product-owner` writes one specification per work item, with testable acceptance criteria in
   EARS format, and leaves it at `Draft`, where `[Pending P1]`, `[Pending P2]`, ... mark the
   decisions still open.
3. Recommended: the user validates it with `reviewer`, and revises it with `product-owner` until
   no blocking finding remains.
4. The user explicitly authorizes `implementation-coordinator` to execute the named
   specification. The coordinator delegates `reviewer: contract-validation` on the current
   branch. With blocking findings, the specification stays at `Draft`, no branch is created, and
   the findings go back to the user. Without them, the coordinator creates the task branch with
   start-task and commits the approval, `docs(<spec-slug-id>): approve specification`.
5. `engineer: planning` writes the single implementation plan with planning-specs, and an ER
   model with data-modeling when persistent data change. The coordinator commits them,
   `docs(<spec-slug-id>): plan specification`.
6. The coordinator runs the phases that the plan declares, in plan order: the Removed entries,
   then each step, then Finalization, committing each one when it is green.
7. When every phase before Finalization is complete, the specification is `Coded`. Finalization
   runs a full validation and an independent implementation review. Blocking review findings
   get one automatic repair, then a new validation and review.
8. The user reviews the implementation. On the user's approval, the specification is
   `Verified`.
9. On request, `dev-ops` documents code or releases a version, which sets `Released`.

```mermaid
flowchart TD
    AN["analyst: PRD"] -. optional .-> PO
    AR["architect: ADD"] -. optional .-> PO
    PO["product-owner<br/>specification: Draft"] -. recommended .-> MV["reviewer<br/>manual validation"]
    MV -.-> HA
    PO --> HA{{"Human authorization<br/>to execute the named specification"}}
    HA --> IC["implementation-coordinator"]
    IC --> RV["reviewer: contract-validation"]
    RV -- "blocking findings:<br/>stays Draft, no branch" --> PO
    RV -- "no blocking findings" --> AP["task branch and approval commit<br/>specification: Approved"]
    AP --> EN["engineer: planning<br/>implementation plan and ER model<br/>specification: Planned"]
    EN --> PC["plan commit"]
    PC --> RM["Removed entries<br/>tester: remove-tests, coder: remove-code"]
    RM --> INC
    subgraph INC ["For each implementation plan step"]
        direction LR
        T["tester: test<br/>RED"] --> C["coder: implementation<br/>GREEN"] --> CL["cleaner: refactor<br/>REFACTOR"] --> CM["commit"]
    end
    INC --> CO["specification: Coded"]
    CO --> FI["Finalization<br/>coder: full-validation, fixes committed,<br/>reviewer: implementation-review,<br/>one repair of blocking findings"]
    FI --> HR{{"Human implementation review"}}
    HR --> VE["specification: Verified"]
    VE -. on request .-> DO["dev-ops<br/>documentation, release: Released"]
```

## Nextflow projects

A project whose Tech Stack has a Nextflow line is a Nextflow project. In it:

- Before planning new processing, `engineer` looks for local and nf-core modules and subworkflows
  that already provide it. nf-core components are imported with nf-core tools at a pinned
  version, never rewritten or edited; an error traced to one stops the work, and you decide how to
  resolve it.
- Each new component that produces files gets a reference implementation: reference outputs,
  generated independently and validated, against which its nf-tests compare. It lives in
  `{Nextflow_Reference_Folder}`.
- Test inputs come from the repository or from public sources, nf-core/test-datasets first. Only
  when none has one is it generated locally, with your commitment to publish it. Test-data files
  are never committed to the pipeline repository.

## Revisions

You can revise a specification with `product-owner` at any time. A change after its approval
reopens it at `Draft` and needs a new authorization. `engineer` then replans only what changed:
the affected steps run again, new steps are added, and the tests and code of removed steps or
criteria are removed.

## Status ownership

| Transition | Owner | When |
| --- | --- | --- |
| new → `Draft` | `product-owner` | The specification is written. |
| `Draft` → `Approved` | `implementation-coordinator` | After the user's authorization and a contract validation without blocking findings, in the approval commit. |
| `Approved` → `Planned` | `engineer` | After planning; the coordinator commits it with the plan. |
| `Planned` → `Coded` | `implementation-coordinator` | Every phase before Finalization is complete. |
| `Coded` → `Verified` | `implementation-coordinator` | The user approves the implementation review. |
| `Verified` → `Released` | `dev-ops` | During a requested release that includes the specification. |
| any → `Draft` | `product-owner` | A revision after an approval. |

`reviewer` never changes a status, and no transition can be skipped.
