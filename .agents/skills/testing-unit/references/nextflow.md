# Nextflow component testing with nf-test

Use this profile with the applicable nf-core testing conventions. Run nf-test with the Nextflow
version that the Nextflow line of the Tech Stack in `{Agents_file}` declares. Resolve paths,
required plugins and execution profiles from the repository.

Run every nf-test with `nf-test test <test-path> --ci` and the repository options, never with
`--update-snapshot`, so that a missing or different snapshot fails instead of being written.

## Reference validations

Validations of reference outputs check the properties that the implementation plan's Reference
outputs entry of the component states, on the inputs of its Test data and artifacts. Write them
as versioned scripts in `scripts/` of `{Nextflow_Reference_Folder}`, which read the generated
files in its `results/`: Bash with `set -euo pipefail`, or Python for structured parsing, each
with explicit arguments and a non-zero exit status on a failed validation.

Validate declared filenames, provenance where relevant, formats, cardinality, metadata associations, semantic properties, tolerances, failure behavior and reproducibility. A successful command or nonempty file is insufficient when content is specified.

The test harness may run on the host, but commands exercising reference behavior must use the exact execution environment pinned by the plan. Do not fall back to undeclared host tools.

## Production nf-tests

Use process tests for new local modules and workflow tests for local subworkflows or wiring. Create missing tests or extend existing coverage; preserve unrelated coverage. Stub tests verify declared outputs and wiring but do not replace real functional tests.

Test inputs required by the final nf-test must be reproducibly available from a clean checkout.
With verified reference outputs, use exact snapshots derived from them for stable results.
Without reference outputs, write no snapshot: state every expectation as an explicit assertion in
the `.nf.test`, never as a snapshot of the production component's own output. Use nf-test-native
assertions or projections for properties, formats, cardinality, metadata association and
numerical tolerances. Follow the snapshot rules of the nf-core testing guidelines below only with
reference outputs; otherwise assert the same content explicitly.

The final production test exercises only the production component and its normal test inputs.
It does not materialize or read reference outputs or oracle artifacts, or execute
reference-generation, oracle-validation or projection helper scripts. Persist expected results
only through the normal `.nf.test.snap` file and explicit assertions in the `.nf.test`.

For the nf-tests of the project's own nf-core-style modules and subworkflows, never of imported
nf-core components, also follow the nf-core
[module testing guidelines](nf-core/testing-modules.md) or
[subworkflow testing guidelines](nf-core/testing-subworkflows.md).

## References

- [nf-test snapshots](https://www.nf-test.com/docs/assertions/snapshots/)
- [nf-test comparison mode](https://www.nf-test.com/docs/cli/test/#--ci)
