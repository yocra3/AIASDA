# Framework principles

Design rules of the agent framework that `craftsman` keeps when it changes agents, skills,
templates, references, or their documentation; the maintaining-framework skill gives the
procedures that apply them.

1. **Behavior lives in a skill or a template.** Agents and skills never read another skill's
   private files. Material that only one skill uses, such as a template or a list of sources,
   stays in that skill; material shared by several skills or agents goes in
   `{Agents_Folder}/references/`, and a shared template in its `templates/` folder. Framework
   configuration, such as the model profiles, goes in `{Agents_Folder}/config/`. Project
   decisions, such as the toolchain or the folder layout, go in `{Agents_file}`.
2. **Each rule lives in one place.** Other files point to it instead of repeating it. When
   content moves, search for every reference to it and fix the ones left dangling.
3. **Skill or phase.** A skill holds substantial knowledge of its own, is used by several phases
   or agents, or makes sense outside an implementation plan. A procedure that only chains other
   skills inside the coordinator's flow is a phase.
4. **One source of phases.** `{Agents_Folder}/references/phases/` defines every phase and every
   delegation that is not a plan marker. Skill profiles hold conventions only, such as how code
   or tests are written. Agents do not describe phase procedures; only
   `implementation-coordinator` names markers, for its commit points, status, and stops.
5. **Common agent structure.** Every agent definition has the sections Role, Goal, Skills, its own
   sections, Boundaries, and Output, in that order. Available tools are declared only in the
   frontmatter of its source.
6. **`{Agents_file}` is brief.** The `AGENTS.md` template holds its content, the blueprint the
   values and defaults, and the project-bootstrap skill when to include each part.
7. **Documentation is for the user and follows every change.** In the AIASDA repository only,
   `README.md` and `docs/` describe, briefly, what the user sees, does, and decides. They never
   restate agent-facing rules, such as phases, delegation, commits, retries, internal file
   formats, image tiers, or test modes, which live only in `{Agents_Folder}/`; a document may
   summarize a behavior that the user experiences, without its mechanics. `README.md` gives the
   overview, the rules of both workflows that the user must know, and the analysis workflow's
   summary figure; each workflow's document in `docs/` gives the steps that the user sees and the
   detailed figure; `docs/maintaining.md` is the only document for maintainers. Each change
   updates the CHANGELOG's Unreleased section and, only where it changes what the user sees,
   does, or decides, these documents; the README figure changes only when the steps that the
   user sees change.
8. **The CHANGELOG starts from the last release.** Every entry of the CHANGELOG's Unreleased
   section, the upgrade notes included, describes the net change from the last released version,
   never an intermediate state of the unreleased cycle. A change made and then reverted or
   renamed within the cycle appears only in its final form, or not at all. The upgrade notes say
   what an installed project must do to move from the last released version to the new one.
9. **Hyphenated names.** Agent, skill, and file names use hyphens, such as
   `implementation-coordinator`, in file names and in text. Only a generated file uses another
   form, when its environment requires it.
