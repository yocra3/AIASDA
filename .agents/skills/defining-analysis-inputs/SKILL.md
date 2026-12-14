---
name: defining-analysis-inputs
description: Write or revise the Input data section of an analysis methods document, by interview or, with explicit authorization for each path, by exploring the structure of the data. Use from data-analyst or when the user asks to define an analysis's inputs. Never creates the methods document.
---

# Purpose

Produce an Input data section that meets `{Agents_Folder}/references/analysis-inputs.md`. Read
that reference first: its fields, formats, vocabulary, and completeness criteria are the target,
and the section records only the shape of what the analysis uses.

# Where the section goes

- Used by `data-analyst`: return the section in the conversation; `data-analyst` writes it into
  the document.
- Invoked by the user: require an existing methods document, the `{Analysis_Methods_file}` the
  user names or the single match in `{Analysis_Methods_Folder}`; ask when several match. Change
  only its Input data section. If the document has an approval commit,
  `docs(<analysis-id>): approve methods vN`, tell the user that the change also needs a row in its
  version control table and `Status` back at `Draft`, which `data-analyst` records, and a new
  `Version`, which only the user sets, as the Versions and revisions rules of the methods
  template, `{Agents_Folder}/references/templates/analysis-methods.template.md`, state for a
  change to Input data.
- With no methods document and no `data-analyst` session: stop, and explain that the analysis
  must first be started with `data-analyst`. Never create the methods document, not even empty.

# Modes

Use the interview unless the user explicitly authorizes exploring a path. An authorization covers
only the paths it names; use the interview for every other input. An authorization to explore a
manifest also covers reading the header and format of each file it lists, and nothing more of
those files; the exploration rules below apply to them. The modes can be mixed.

## Interview

Without accessing the data, go through each field of each input in plain language, offering the
options of the vocabulary: formats, types, constraints, whether missing values are allowed, and
relations. Explain each term with a short example, for example "Is there a column that names each
sample, such as S001?". For identifiers and categorical columns, ask only for the pattern or
levels that the analysis uses, for example "Which probes does the analysis use, such as CpG IDs
starting with cg?".

## Exploration

Everything that enters your context is sent to the model provider. Commands may read a whole file
to compute a summary, but only summaries may reach the context, in this order of preference:

1. Commands that show no data values, such as `head -1` for a header, `wc -l`, an `awk` check that
   prints only whether it passes, or the number of distinct levels of a column.
2. The levels of the categorical columns.
3. As a last resort, a few rows with `head -n`, never from a file with data that can identify
   people.

Never load a data file into the context with a file-reading tool or a command that prints it.

Record only the shape, under the reference's principles: column names, types, the levels that
the analysis uses, identifier patterns as regular expressions, generic constraints, and standard
format headers. Check that each of those levels reaches the minimum per level of the methods
template, `{Agents_Folder}/references/templates/analysis-methods.template.md`, where it
applies, without recording how many it has. When column names are identifiers, such as the sample
columns of a count matrix, record their pattern, not the names.

Read binary formats with, in this order:

1. a tool available on the system;
2. an image of `{Analysis_Images_file}`, read-only, under the execution rules in `{Agents_file}`;
3. otherwise, the interview for that input.

Print only the header lines needed, because headers can hold identifiers: for example,
`samtools view -H <file> | grep '^@SQ'` without `@RG` sample names, or
`bcftools view -h <file> | grep '^##'`, which leaves out the `#CHROM` line with sample names.
From the headers, read the version and the assembly of a reference resource when the format
carries them.

Exploration leaves a draft. Always ask the user for:

- the biological meaning of each input and of each used column or field;
- what missing values mean;
- which identifiers and levels the analysis uses, when the data hold others;
- whether a mismatch between inputs, such as samples present in one and absent in the other, is
  intended.

## Reference resources

Use the modes of the reference. When the user does not have a file, name the exact file needed
and where to download it, and recommend the local file mode; downloading and placing it are the
user's, or the implementation's in the URL mode.

# Completeness check

Before finishing, apply the completeness criteria of the reference and tell the user in plain
language what is missing and what each missing item is for.

# Output

Return the section, or the path of the updated document; the mode used for each input and the
paths explored; the missing items from the completeness check; and the open questions.

# Prohibited

- Creating the methods document or changing any section other than Input data.
- Exploring a path without the user's explicit authorization for it.
- Modifying data, installing packages, downloading resources, or sending any project data, such
  as paths, file contents, or identifiers, to an external service.
