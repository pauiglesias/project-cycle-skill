# Init

Sets up the cycle in a project, new or existing. Every write needs approval. Propose, then apply.

## 1. Project instructions

Read `AGENTS.md` and `CLAUDE.md` at the root. If one is only a pointer to the other, treat the target as the source of truth and write there. Check the sections from `assets/agents-snippet.md`:

- **Language:** if missing, ask the user. The default is English.
- **Version files:** if missing, detect candidates (step 2).
- **Environments:** optional. Ask which deploy environments exist (for example `staging`, `production`) and propose the section.
- **Project files:** optional. If absent, the files go at the root. Mention the option only if the user wants them elsewhere, or if the files already exist in another directory.
- **Version cycle:** the pointer to this skill and the always-on rule to propose `STATUS.md` updates after significant changes.
- **Git rules:** if missing, offer the snippet's rules as a starting point. They are optional; the user decides.

Propose each missing section with its content filled in.

## 2. Detect the version

Look for where the version lives. Common places:

| Stack | Place |
|---|---|
| Node | `package.json` → `"version"` |
| PHP / Composer | `composer.json` → `"version"` (often absent) |
| WordPress plugin | main plugin file header `Version:`; `readme.txt` `Stable tag:`; a `define('…_VERSION', …)` constant |
| WordPress theme | `style.css` header `Version:` |
| Python | `pyproject.toml` → `version`; `__version__` |
| Rust | `Cargo.toml` → `version` |
| Other | `VERSION` file, app manifests, constants |

Also list git tags and branches, read-only and following the project's git rules. This is the one moment where reading tags to infer history is part of the task.

Report every occurrence and any mismatch between them. The user confirms the current version and the list of version files.

## 3. Create the files

For each of `STATUS.md`, `CHANGELOG.md`, `ROADMAP.md` and `RELEASES.md`, at the root or in the configured directory:

- **Missing:** start from `assets/templates/`, filled with the confirmed version.
- **Existing in another format:** propose an adaptation. Never rewrite released history without approval. A changelog only needs its headings and section names aligned.
- **Existing in a different location than configured:** propose moving them, keeping their content.
- **An older status or roadmap file elsewhere** (for example `docs/claude/status.md`): propose migrating its content and removing or pointing the old file.

Do not invent past deploys for `RELEASES.md`: start it empty unless the user provides them.

Propose the files as separate items, to approve all at once or one by one.

Seed `ROADMAP.md` with a `shipped` line for each version present in `CHANGELOG.md`, so that the mirror is complete from the start. Ask the user for the first intentions, or leave `[Unscheduled]` empty.

## 4. Point the instructions to the skill

Propose a line in `AGENTS.md`/`CLAUDE.md` such as:

> Version cycle, `STATUS.md`, `CHANGELOG.md`, `ROADMAP.md` and `RELEASES.md` are managed with the `project-cycle` skill.

## 5. Report

Summarize what was created, what was proposed and not applied, and the next step (usually `plan` or `start`).
