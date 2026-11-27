# Nextflow reference implementation

Use this profile for the independent reference implementation of a Nextflow component: the
scripts that generate its test prerequisites and reference outputs. The result is an independent
reference implementation and concrete review data, not production Nextflow code.

## Location and languages

- Write generation scripts in `scripts/` of `{Nextflow_Reference_Folder}`, and generated inputs,
  outputs and manifests in its `results/`. Never stage or commit `results/`.
- The validations of the reference outputs in `scripts/` are tester's: run them, never change
  them.
- Prefer Bash for orchestration and command execution. Use Python for structured parsing or
  non-trivial transformations that would be fragile in shell. Keep both small, deterministic and
  parameterized; do not embed generated data in scripts.

## Reproducible execution

- Bash scripts use `set -euo pipefail`, quoted paths, explicit inputs and outputs, and fail before
  overwriting existing reference files. Python scripts expose explicit arguments and return a
  non-zero status on failure.
- Materialize the inputs that the implementation plan resolves with versioned Bash or Python
  scripts.
  Verify source revisions and checksums before use, fetch required companion files, and never
  modify user-supplied originals.
- Use the exact plan-selected image with Apptainer. Accept an existing SIF or pull its pinned
  OCI/Docker URI to `results/`. Do not use mutable tags such as `latest` or fall back to
  host-installed tools.
- Execute tools with `apptainer exec --cleanenv`; bind inputs read-only and outputs read-write:

  ```bash
  apptainer exec --cleanenv \
      --bind "${input_dir}:/inputs:ro" \
      --bind "${output_dir}:/outputs:rw" \
      "${image_path}" tool --input /inputs/example --output /outputs/result
  ```

- Record the path, checksum and provenance of every generated file, the Apptainer version, pinned
  image URI or digest, SIF checksum, tool versions, parameters, seeds and the exact reproduction
  command in a manifest in `results/`, the only record of the generated files. Use multiple
  pinned images when a subworkflow's tools do not share a container.
- Implement the specified behavior independently with the underlying tools. Do not invoke, copy or
  translate the module or subworkflow being developed.
