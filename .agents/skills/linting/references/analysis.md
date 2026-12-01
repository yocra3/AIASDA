# Analysis lint environments

Where each file of the implementation plan of an analysis methods document is linted. Run each
check under the container execution rules in `{Agents_file}`, in the images of the
implementation plan's Images table, each the `{Analysis_Images_file}` entry of its ID.

- Each file: in the language image of its language, R Markdown in the R image, and Bash, also a
  script that runs in a tool image, in the Bash test image.
- `run-tests.sh`, the image checks, and `run-analysis.sh`, which run on the host: on the host or
  in the Bash test image.
