# Discovering minimal reference test data

Use these rules for the test inputs of Nextflow work, which Nextflow planning resolves.

Test data is a fixture for the smallest meaningful execution of a required
behavior. It is not a production-scale experiment or a biological benchmark.
Prefer one sample and a small genomic region over WGS or a complete cohort
unless the behavior under test specifically depends on genome-wide or
multi-sample properties.

Evaluate candidates per minimal test scenario and per input role. A file can
be a valid concrete input even when the same source does not provide every
other input or a precomputed expected output. Preserve useful candidates and
search separately for the remaining input roles.

Require coordination only within compatibility groups whose files are
interpreted together:

- When an index or other companion is required by the selected
implementation interface, it must correspond to its primary file.
- Aligned reads and their reference must agree on the genome build, contig
  names, and contig lengths required by the selected region.
- Intervals and variants must be compatible with the reference when they are
  used together.
- Files joined by sample, event, or another identifier must contain compatible
  identifiers.

Inputs outside the same compatibility group may come from different samples,
experiments, or repositories. For example, aligned reads and their selected reference must be
compatible; any indexes or other companions required by the selected
implementation must also correspond to their primary files.

Do not require a source dataset to provide a full expected-output oracle.
Existence, parseability, schema, channel cardinality, metadata propagation, and
other deterministic properties can be sufficient assertions for a functional
test. Require known biological events or exact annotation values only when the
specified behavior explicitly depends on them.

Search for each input role in the following order, and never add a test-data file to the
pipeline repository, whatever its source.

## Local repository

Explore data used for testing modules, subworkflows, and workflows in the current repository.
Inspect the metadata, headers, and other properties of candidate files to confirm that they
satisfy the required input role and compatibility group. Use the smallest compatible dataset.
Consider test data files defined as links to external repositories, such as Zenodo or
nf-core/test-datasets, to be part of the local repository.

## Public sources

Search public sources for the input roles that the local repository does not provide:
nf-core/test-datasets first, which is recommended, and then other public sources, such as
Zenodo. Search the project's own test-data sources, such as a dataset branch or record, as
`{Agents_file}` declares them, directly or in a file that it links. Inspect candidate metadata
or headers as needed, compare only the properties required for the input role and
compatibility group, and use the smallest compatible dataset; do not choose a dataset only
because a source names it.

## Locally generated inputs

Only when no public source provides a compatible input may it be generated locally, and only
with the user's commitment to publish it, given in the planning brief. Without that commitment,
stop and report the input role and the sources searched. Give a locally generated input its
generation command in Test data and artifacts, and state there that it is generated locally and
that the user committed to publish it.

## Record

For each selected file or compatibility group, document the search result or
rationale, repository, record URL or DOI, exact file URLs, required companion
files, input role, and the compatibility evidence that matters to the test.
State any still-missing input roles separately instead of rejecting compatible
files already found. Prefer small, stable inputs.
