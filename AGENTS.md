# AGENTS.md

Instructions for agents working in this repository: the `project-cycle` skill, in `skills/project-cycle/`.

## Language

Write the project files (`STATUS.md`, `CHANGELOG.md`, `ROADMAP.md`, `RELEASES.md`) and the skill itself in English. Structural keywords (section names, states, phases, environments, headings, table headers, and marks such as `postponed`, `discarded`, `note`, `debt` or `(proposed)`) stay in English.

## Version files

The project version lives in these places. Keep them all in sync when bumping:

- `skills/project-cycle/SKILL.md` → frontmatter `metadata.version`

## Version cycle

The version cycle, `STATUS.md`, `CHANGELOG.md`, `ROADMAP.md` and `RELEASES.md` are managed with the `project-cycle` skill. Follow `skills/project-cycle/SKILL.md` even when the skill is not installed.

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
- Write commit messages short and concrete. Use several `-m` flags for multiple lines; never use heredocs or command substitution.
- `main` stays at its initial commit until `1.0.0` is complete. Work happens in `1.0.0-initial-release`.
