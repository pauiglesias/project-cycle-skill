<!--
Recommended sections for the project's AGENTS.md (or CLAUDE.md).
These rules must be always on, so they live in the project instructions, not in the skill.
Replace the <placeholders> and drop what does not apply.

Bridge files: agents that do not read AGENTS.md by default need their own file
pointing to it, with this single line:

    @AGENTS.md

- CLAUDE.md for Claude Code
- GEMINI.md for Gemini CLI (or set "context.fileName" to include AGENTS.md in its settings)
-->

## Language

Write the project files (`STATUS.md`, `CHANGELOG.md`, `ROADMAP.md`, `RELEASES.md`) in <English>. Structural keywords (section names, states, phases, environments, headings, table headers, and marks such as `postponed`, `discarded`, `note`, `debt` or `(proposed)`) stay in English.

## Version files

The project version lives in these places. Keep them all in sync when bumping:

- `<path>` → `<field>`
- `<path>` → `<field>`

## Stable branch

<!-- Optional. Omit when it is `main`. -->
`<master>`

## Environments

<!-- Optional. The environments the project is deployed to, as logged in RELEASES.md.
Omit when the project is not deployed (libraries, packages): versions are then verified without deploys. -->
- `staging`
- `production`

## Project files

<!-- Optional. Omit to keep the files at the project root. -->
`STATUS.md`, `CHANGELOG.md`, `ROADMAP.md` and `RELEASES.md` live in `<docs/project/>`.

## Releases log

<!-- Optional. Include only to turn RELEASES.md off, and drop it from the other sections. -->
Do not use `RELEASES.md` in this project.

## Version cycle

The version cycle, `STATUS.md`, `CHANGELOG.md`, `ROADMAP.md` and `RELEASES.md` are managed with the `project-cycle` skill.

During development, in a version branch, update `STATUS.md` without asking after any significant change (a task finished, a decision the user has taken or abandoned, a blocker), so that it alone lets someone else continue the cycle. Always tell the user that the file has changed and what was added, changed or removed. If **Next step** is your own suggestion, mark it `(proposed)`.

When the user asks for a change to `ROADMAP.md` or `CHANGELOG.md`, apply it without asking for confirmation and show the resulting lines. Propose it first only if the user asks for your opinion or the request is ambiguous.

Phase changes, resetting `STATUS.md`, the steps of the cycle and any other edit to the project files still need approval: show the change first.

When the work planned for the version seems finished and tested, propose closing it with the skill, which writes the changelog.

When the user mentions work for later, outside the current version, propose adding it to `ROADMAP.md`: under `[Unscheduled]`, or under a version if they name one. Do not add ideas of your own, except technical debt: if you take a shortcut, or find debt that affects the task, propose it with its cost (`- <entry> - debt: <what it causes>`).

## Git rules

- Never commit unless the user explicitly asks. Finishing a task is not permission. Do not suggest or ask about committing.
- Stage files with explicit paths. Never use `git add .`, `git add -A` or unbounded globs.
- Do not browse history (`log`, `blame`, `reflog`, `bisect`, old revisions) unless the user asks. Inspecting the current state (`status`, `diff`) is fine.
- Do not push unless the user asks.
- Do not add attribution trailers (`Co-Authored-By` or similar) unless the user asks.
- Write commit messages short and concrete. Use several `-m` flags for multiple lines; never use heredocs or command substitution.
<!-- Optional, for a project that lives inside a larger repository. Branches and tags still apply to the whole
repository, so this is only safe when that repository holds a single versioned project. -->
- Always run git as `git -C <project-dir> …`, never `cd … && git …`.
- Append `-- .` to every read command (`status`, `diff`, `log`) to restrict it to the project directory.
- Before committing, compare `git diff --cached --name-only` with `git diff --cached --name-only -- .`. If they differ, files outside the project are staged: abort and tell the user.
