---
name: importing-nf-core
description: Import an approved nf-core module or subworkflow with nf-core tools. Use only for implementation-plan items classified as import-nf-core; do not reimplement or modify imported components.
---

# Import nf-core components

Require the plan's exact component type, remote name, and pinned `nf-core/modules` commit SHA.
Stop if any value is missing or the remote cannot be checked.

From the repository root, which is the pipeline root of a Nextflow project, run exactly one
applicable command; when `{Agents_file}` states another pipeline folder, run it with
`--dir <that folder>`:

```console
nf-core modules install <module> --sha <commit-sha>
nf-core subworkflows install <subworkflow> --sha <commit-sha>
```

Do not use `--force` unless replacement is explicitly approved. Never hand-copy, reimplement, or
edit the installed component. Check that `modules.json` records, under the `nf-core/modules`
remote, the component with the pinned SHA and every component installed with it. If the pinned
component is unavailable or incompatible, stop instead of creating a local substitute.

Report the command, component and SHA, every changed file, the `modules.json` check, and blockers
to the caller. Do not implement consuming wiring or perform Git operations.
