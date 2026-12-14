# Analysis inputs reference

Rules for the Input data section of an analysis methods document. 

## Principles

- Describe only what the analysis uses, with its shape. Do not describe columns, fields, slots, or
  files that no methods step uses, nor the values of a used column that the analysis does not
  use, such as identifiers of other probe types or levels that no step uses. Input checks accept
  them.
- Never record counts, such as rows, variants, genes, or samples. The only count allowed is the
  number of levels of a column whose levels identify people.
- Never record per-record values, measurements, sample or patient identifiers, or free text taken
  from the data. Describe identifiers by their pattern.
- Record what the user knows about the data, not what the methods require of it. Technical
  requirements derived from the methods, such as integer counts for DESeq2 or a sorted and indexed
  BAM, belong to the implementation plan, where `engineer` turns them into input checks.
- Use the formats and the vocabulary below. When a format, type, or relation is missing, propose
  a new one with its description, for a format the structure items to describe as a family
  does, and use it, described in the section, only with the user's authorization; never write
  "other". Never change the methods to fit these lists.
- The section may be written by the user, by `data-analyst`, or with `defining-analysis-inputs`,
  at any time before the document is authorized.

## Section layout

One subsection per input, headed by its key, followed by a subsection with the relations between
inputs.

```markdown
### `INPUT_<NAME>`

- **Content**: <one sentence with the biological meaning>
- **Location**: `<path to one file or one folder>`; <for a folder: relative pattern read, and what is ignored>
- **Format**: <format>, <compression, or uncompressed>
- **Structure**: <items of the format's family or description>
- **Constraints**: <vocabulary below, per used column or field>

### `REF_<NAME>`

- **Content**: ...
- **Location**: ...
- **Format**: ...
- **Structure**: ...
- **Constraints**: ...
- **URL**: <URL of the file, in URL mode only>
- **Version**: <release or version of the resource, optional; required for a software package>
- **Source**: <provider, optional>
- **Assembly**: <genome assembly, when the resource is tied to one>

### Relations between inputs

- <`INPUT_A` column or field>: <relation> <`INPUT_B` column or field>
```

## Fields

| Field | Rule |
| --- | --- |
| Key | `INPUT_<NAME>` for the user's data, `REF_<NAME>` for a reference resource such as a genome, an annotation, or a public database. `<NAME>` uses upper-case letters, digits, and underscores, and is unique in the document. |
| Content | One sentence that states what the data are, with their biological meaning. |
| Location | The exact path of one file or one folder, never a list. Absolute paths and paths relative to the repository root, where scripts run, are accepted; agents prefer relative paths when they write one. A small fixed set of distinct files is one input per file. For a folder, give the relative pattern of the files read, for example `<sample>/quant.sf`, and what is ignored. For a reference resource, as its mode below states. |
| Format | One format from the list below, or a new one as the principles say, with its compression, for example `TSV, gzip`, `VCF, bgzip`, or `BAM`. |
| Structure | The items of the format's family, below, or of its description. |
| Constraints | Constraints from the vocabulary below for each used column or field. Missing values are always declared. |
| URL, Version, Source, Assembly | Reference resources only, as their modes below state. Version and Source are optional. |

## Reference resources

A reference resource is real data, never replaced by synthetic data in tests, in one of these
modes:

- **Local file**, recommended: the user downloads it beforehand and gives its Location.
- **URL**: URL gives the file, which the implementation downloads to its Location.
- **Software package**: data shipped inside a package, such as an annotation package, with
  Format software package. Location names the package and the object used, and Version the
  package version, fixed in the document.

The implementation records the md5 of each file used and detects a changed file, which needs a
new `Version` of the document. A query to a remote service at run time is not an input: the
methods step that makes it states it.

## Formats and their structure

| Family | Formats | Structure |
| --- | --- | --- |
| Tables | TSV, CSV | Whether there is a header; what one row represents; the key column; each used column with its type and meaning. |
| Matrices | MTX; TSV or CSV whose cells all hold one kind of value, such as a count matrix | What rows and columns are, each with its identifier pattern; the type of the values. |
| Genomic formats | VCF, BCF, BAM, CRAM, FASTQ, FASTA, GTF, GFF3, BED, UCSC chain | Only the specific features the analysis uses, as the user knows them: assembly, or the source and target assemblies of a UCSC chain, `chr` prefix on chromosome names, single-end or paired-end, sorted and indexed, and the INFO or FORMAT fields used. |
| Object containers | RDS, RData, h5ad, software package | For each object used: its name, when the container holds several; its class; and its content used: a table with the Tables items, as a TSV; a Bioconductor object, such as a SummarizedExperiment, with the `colData` or `rowData` columns used. |

## Vocabulary

**Types**: `integer`, `float`, `string`, `boolean`, `categorical`, `date`. A `categorical` column
declares the levels that the analysis uses. A column whose levels identify people, such as a
patient column in a paired design, is an identifier: record its ID pattern and its number of
levels instead of its levels.

**Constraints**, which describe the data; the input checks verify only what writing-code's
analysis profile lists:

- **Range**: minimum and maximum with their comparison, for example `>= 0`; only when a method
  requires it.
- **Unique**: no value repeats in the column or field.
- **ID pattern**: a regular expression of the identifiers that the analysis uses, for example
  `^cg[0-9]{8}$` for CpG probes when other probe types exist; for a path column of a manifest,
  the pattern of its paths.
- **Missing values**: always declared, as `allowed` or `not allowed`.

**Relations between inputs**:

- **Same set**: both hold the same identifiers.
- **Inclusion**: every identifier of one exists in the other.
- **Same order**: both list the same identifiers in the same order; only when a method requires it.
- **Partial overlap**: the identifiers of the two inputs may partly overlap.

## Manifests

A manifest is a table whose column holds paths to other files, such as a samplesheet with paths to
FASTQ files. Describe it as a table. Each path column is a used column of type `string`, with the
format and compression of the files it points to and the structure items of that format's family
or description, and its ID pattern as a constraint. Paths are values: record the pattern, never
the paths. As in Location, the paths may be absolute or relative to the repository root. The input
checks verify that the listed paths they read exist and that those files meet their declared
format.

```markdown
### `INPUT_SAMPLESHEET`

- **Content**: Raw RNA-seq reads of each sample.
- **Location**: `data/rnaseq/samplesheet.csv`
- **Format**: CSV, uncompressed
- **Structure**: Table with a header; one row per sample; key column `sample`.
  - `sample`: `string`, sample identifier.
  - `fastq_1`, `fastq_2`: `string`, paths to the read 1 and read 2 files of the sample. Files:
    FASTQ, gzip; paired-end.
- **Constraints**: `sample` unique, ID pattern `^S[0-9]{3}$`, missing values not allowed.
  `fastq_1`, `fastq_2` unique, ID pattern `^data/rnaseq/fastq/S[0-9]{3}_R[12]\.fastq\.gz$`,
  missing values not allowed.
```

## Example

```markdown
### `INPUT_COUNTS`

- **Content**: Gene-level RNA-seq read counts per sample.
- **Location**: `data/rnaseq/counts.tsv.gz`
- **Format**: TSV, gzip
- **Structure**: Matrix with a header. Rows are genes, ID pattern `^ENSG[0-9]{11}$`, in the first
  column `gene_id`; columns are samples, ID pattern `^S[0-9]{3}$`. Values are `integer`.
- **Constraints**: `gene_id` unique. Values: range `>= 0`; missing values not allowed.

### `INPUT_METADATA`

- **Content**: Experimental condition of each sample.
- **Location**: `data/rnaseq/samples.csv`
- **Format**: CSV, uncompressed
- **Structure**: Table with a header; one row per sample; key column `sample_id`.
  - `sample_id`: `string`, sample identifier.
  - `condition`: `categorical`, treatment received; levels `control`, `treated`.
- **Constraints**: `sample_id` unique, ID pattern `^S[0-9]{3}$`, missing values not allowed.
  `condition` missing values not allowed.

### `REF_ANNOTATION`

- **Content**: Gene annotation used to name genes and keep protein-coding genes.
- **Location**: `refs/gencode.v44.annotation.gtf.gz`
- **Format**: GTF, gzip
- **Structure**: `chr` prefix on chromosome names; attributes `gene_id` and `gene_type` used.
- **Constraints**: `gene_id` ID pattern `^ENSG[0-9]{11}\.[0-9]+$`; missing values not allowed.
- **Version**: GENCODE release 44
- **Source**: GENCODE
- **Assembly**: GRCh38

### Relations between inputs

- `INPUT_COUNTS` sample columns: same set as `INPUT_METADATA` `sample_id`.
- `INPUT_COUNTS` `gene_id`: inclusion in `REF_ANNOTATION` `gene_id` without its version suffix.
```

## Completeness criteria

The section is complete when all of these hold:

1. Every input has a unique `INPUT_<NAME>` or `REF_<NAME>` key and the fields Content, Location,
   Format, Structure, and Constraints.
2. Content states the biological meaning of the input.
3. Location is one file or one folder; a folder states the relative pattern read and what is
   ignored.
4. Format is one from the list or a new one with its description, and states its compression.
5. Structure has every item of its family or description, and every used column or field has a
   type, from the vocabulary or a new one with its description, and a meaning.
6. Missing values are declared as `allowed` or `not allowed` for every used column, field, or
   matrix value.
7. Every `categorical` column has the levels that the analysis uses or, when its levels identify
   people, its ID pattern and number of levels.
8. Every reference resource tied to one assembly has Assembly, a UCSC chain states its source and
   target assemblies in Structure, and a software package resource has its Version.
9. Every pair of inputs whose identifiers the analysis matches has a relation, from the vocabulary
   or a new one with its description.
10. The section records nothing the principles above forbid and has no pending values, such as
    `TBD`, `?`, unfilled placeholders, or the `[Pending Pn]` markers that the methods template
    allows at `Draft`.
11. Every path column of a manifest states the format and compression of the files it points to,
    the structure items of that format's family or description, and its ID pattern.
