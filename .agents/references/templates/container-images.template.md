# Container image registry template

Use this template for `{Analysis_Images_file}`, the project's registry of the container images
that analysis scripts and checks run in. An implementation plan names an image by its ID.

```markdown
# Container images

## <ID, e.g. r-v1 or metal-v1>

- **Image**: `<image URI, or path to the image file in {Analysis_Images_Folder}>`
- **Digest**: `sha256:<digest>`
- **Source**: `<BioContainers | Seqera Containers | recipe>`
- **Recipe**: `<path to the recipe in {Analysis_Recipes_Folder}, or not-applicable>`
- **Contents**: `<each tool and version>` for a tool image; otherwise `<language and version>`;
  `<key packages with versions>`; tests: `<framework>`; lint: `<linter>`; `<rmarkdown and Pandoc
  versions, if present>`
```

## Rules

- One entry per image, with a unique ID: `<language>-v<N>` for a language image, such as `r-v1`,
  `bash-v<N>` for the Bash test image, and `<tool>-v<N>` for a tool image, such as `metal-v1`,
  with its tools joined by hyphens when it has several, such as `bwa-samtools-v1`.
  `N` is one more than the highest `N` of that name in the registry.
- Add an entry only once the image exists and its digest is known: the manifest digest of a
  registry image, or the sha256 of a local image file.
- `engineer` adds the entries of the images it selects from BioContainers and Seqera Containers
  while planning, tiers 2 and 3; tier-1 images already have their entry.
- `coder` adds the entry of a tier-4 image after building it in `coder: image-build`, with the
  image ID of the implementation plan and the sha256 of the image file.
- Contents record the versions installed in the image, never requested ones; for a tier-4 image,
  every item of its Contents in the implementation plan, with the version read in the built
  image.
- Never modify or remove an entry once it is committed. A new version or a rebuild of an image
  gets the next `N` and a new entry.
- Recipes are versioned in `{Analysis_Recipes_Folder}`. Built image files are kept in
  `{Analysis_Images_Folder}`, which Git ignores.
