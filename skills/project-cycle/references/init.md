# Init

Sets up the cycle in a project, new or existing. Every write needs approval. Propose, then apply.

## 1. Git prerequisites

Check, read-only:

- **No git repository:** the project files can still be kept, but the branch, merge and tag steps are unavailable. Offer `git init` (`git.md`). The user decides.
- **A repository without commits:** the stable branch needs a first commit before any version branch can start. Say so; the commit follows the project's commit rules.
- **The stable branch:** if it is not `main` (for example `master`), propose the "Stable branch" section.
- **Scope:** if the repository holds several independently versioned projects, say that the skill supports one versioned project per repository (`cycle.md`, "Prerequisites and scope"), and let the user decide whether to go on.

## 2. Project instructions

Read `AGENTS.md`, `CLAUDE.md` and `GEMINI.md` at the root. If one is only a pointer to another, treat the target as the source of truth and write there. Check the sections from `assets/agents-snippet.md`:

- **Language:** if missing, ask the user. The default is English.
- **Version files:** if missing, detect candidates (step 3).
- **Stable branch, Environments, Project files:** optional. Propose them only if step 1 or the user's answers need them. Ask whether the project is deployed to environments; if not, versions are verified without deploys.
- **Releases log:** ask whether the user wants `RELEASES.md`, an optional log of deploys and publications. If not, propose the line "Do not use `RELEASES.md` in this project." and do not create the file.
- **Version cycle:** the pointer to this skill and the always-on rules to update `STATUS.md` after significant changes, to apply the roadmap and changelog changes the user asks for without confirmation, to propose closing a finished version and to propose roadmap entries for work left for later.
- **Git rules:** if missing, offer the snippet's rules as a starting point. They are optional; the user decides.

Propose each missing section with its content filled in.

**Rules that conflict with the skill.** Project rules win, so an old or contradictory rule silently changes how the cycle works. Look for them in every instructions file, also when the project is already set up:

- **an outdated section of this skill:** its text differs in meaning from `assets/agents-snippet.md`, for example a "Version cycle" section that asks for approval before every `STATUS.md` update;
- **a rule from elsewhere that contradicts the cycle:** another versioning or changelog procedure, other places for the project files, a ban on merges or tags;
- **two instructions files that contradict each other.**

For each one, quote the rule and its file, say what it changes in the cycle, and let the user choose: update it, showing the exact edit, or keep it. If they keep it, follow it and do not insist. Filled-in values, stricter git rules the cycle can adapt to (`git.md`) and differences in wording are not conflicts: do not report them.

**Bridge files.** The always-on rules only work if every agent the user works with loads them. Claude Code reads `CLAUDE.md`, Gemini CLI reads `GEMINI.md` by default, and Codex reads `AGENTS.md`. For each agent the user uses whose file is missing, propose that file with the single line `@AGENTS.md`, as in `assets/agents-snippet.md`.

## 3. Detect the version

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

**No version file found:** propose creating a `VERSION` file at the root with the current version, and declaring it under "Version files". If the user refuses, the skill cannot bump the version: `start`, `release` and `renumber` ask the user for the number and leave the files alone.

## 4. Determine the current state

Do not assume a fresh project. Find out, and confirm with the user:

- the current branch, and whether it is the stable branch or a version branch (`X.Y.Z-slug`);
- the last released version: the latest tag `vX.Y.Z` on the stable branch, or the top of an existing changelog;
- whether a cycle is already open: version branches not merged yet, and the phase each one is in (`developing`, already closed, already verified);
- on a version branch, where it comes from (**From**) and why it exists (**Previous**).

## 5. Create the files

For each of `STATUS.md`, `CHANGELOG.md`, `ROADMAP.md` and `RELEASES.md`, at the root or in the configured directory:

- **Missing:** start from `assets/templates/`, filled with the state found in step 4. On a version branch, `STATUS.md` describes that branch's cycle (`status.md`), not the template's `idle`.
- **Existing in another format:** propose an adaptation. Never rewrite released history without approval. A changelog only needs its headings and section names aligned.
- **Existing in a different location than configured:** propose moving them, keeping their content.
- **An older status or roadmap file elsewhere** (for example `docs/claude/status.md`): propose migrating its content and removing or pointing the old file.

Do not invent past deploys or publications for `RELEASES.md`: start it empty unless the user provides them.

Propose the files as separate items, to approve all at once or one by one.

`ROADMAP.md` starts from the present: do not add blocks for versions already released, since their intention was not recorded. If a cycle is open, add its version as `in progress`, with the entries the user confirms were intended. Ask the user for the first intentions, or leave `[Unscheduled]` empty.

## 6. Check that git does not ignore them

In a git repository, once the files are written, run `git check-ignore` (`git.md`) on every file created or adapted in this mode: the project files, `AGENTS.md`, the bridge files and `VERSION`. An ignored file never reaches a commit, so it does not travel with its branch or reach the tag, and `git status` does not show it.

If any is ignored, name the file and the rule that ignores it, and let the user choose:

- **change the ignore rule**, proposing the exact edit;
- **use another directory** for the project files, updating the "Project files" section;
- **leave it ignored**, if it is on purpose: the file stays only on this machine.

Do not force-add files to get around the rule. If none is ignored, go on without mentioning it.

## 7. Report

Summarize what was created, what was proposed and not applied, any conflicting rule the user kept, any file left ignored by git, and the next step (usually `plan` or `start`, or the open cycle's next step).
