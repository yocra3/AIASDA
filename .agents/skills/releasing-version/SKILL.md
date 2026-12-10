---
name: releasing-version
description: Prepare version, changelog, and release documentation when the user explicitly requests a release. Do not merge, push, or tag unless separately requested.
---

# Prepare a Release

Resolve `{Root_Folder}`, `{Project_Folder}`, `{Specs_Folder}`, `{Analysis_Methods_Folder}` when
the project has an analysis workflow, and other release paths from the global project
instructions before editing.

1. Review changes since the previous release, the newest dated section of
   `{Root_Folder}/CHANGELOG.md`, and determine the version using [sem-ver.md](./sem-ver.md) plus
   project policy. In the AIASDA repository only, where the framework is developed, the version
   source is `.agents/VERSION`, and the default raises the second position (1.0.0 to 1.1.0)
   unless the user states another version.
2. Identify the specifications and the analysis methods documents in `{Analysis_Methods_Folder}`
   included in the release. Require them to be `Verified`, then change them to `Released`; do not
   skip or regress states, and change nothing else in them, such as a methods document's
   `Version`.
3. Update the configured version source. In `{Root_Folder}/CHANGELOG.md`, write the new
   version's section from the commits since the previous release
   (`git log <previous release>..HEAD`) as the net change from it, never an intermediate state,
   with upgrade notes, when users must act, that say what they must do to move from it.
4. Update only documentation whose behavior, setup, or public contracts changed. Use
   `documenting-code` when a changed public API requires source or generated documentation.
5. Run the release validation commands defined by the project.
6. Create a local release commit with the `commit-changes` skill only when the release request
   authorizes it.
7. Report the version, changelog entries, released specification and methods document paths,
   documentation, validation, and remaining delivery actions.

Merging, pushing, tagging, publishing packages, and rewriting history require separate explicit
authorization and are not part of this skill by default.
