---
name: project-cycle
description: Manage a project's version cycle and its project files, STATUS.md (present), CHANGELOG.md (past), ROADMAP.md (future) and the optional RELEASES.md (log of deploys and publications). Use when the user asks for the state of the project or of its current version, or asks about versions, releases, the roadmap, the changelog or deploys - planning, postponing or discarding roadmap items, starting, bumping, renumbering, closing, verifying or releasing a version, logging a deploy or publication, merging the version branch and tagging, doing a hotfix - or wants these files updated or set up. Not for the status of a single coding task or for other documentation.
license: MIT
compatibility: Branch, merge and tag steps need git. Works with any agent that supports Agent Skills.
metadata:
  version: 1.0.0
---

# Project Cycle

An assisted, step-by-step protocol to develop, close, verify and release versions. It also keeps three project files that describe the project in time, plus an optional log of deploys and publications. They live at the project root by default, or in the directory set in the project instructions (see "Project configuration"):

| File | Time | Edited by | Holds |
|---|---|---|---|
| `CHANGELOG.md` | past | prepending a version block | what was shipped (the fact) |
| `RELEASES.md` | past | adding a row, by date | optional: deploys and publications, when, what and where |
| `STATUS.md` | present | accumulating during the cycle, reset at release | the handoff of the current cycle: enough to continue the project |
| `ROADMAP.md` | future | marking in place | what is intended (the intent) |

`CHANGELOG.md` and `ROADMAP.md` share a similar format, but they are independent: the roadmap stays faithful to what was intended, also after a version ships, and the changelog tells what was done. `RELEASES.md` is independent too: logging a deploy or publication never changes the changelog or the roadmap.

The `release` mode is local: it finalizes the documents, merges and tags. Pushing, publishing to a registry or creating a Release in GitHub, GitLab or similar is a separate action: do it only if the user explicitly asks. `RELEASES.md` is not a copy of the platform's Releases.

Scope: one versioned project per repository, with a single release line (`references/cycle.md`, "Prerequisites and scope").

## Principles

- **`STATUS.md` answers "what is the state of the project?".** Alone, without history or code exploration, it must let anyone (the user, another person, another agent) continue the current cycle with a clear direction. Each branch carries its own. Keep it complete by updating it as work progresses (`references/status.md`).
- **You guide, the user decides.** At any moment, say which step of the cycle the project is in and propose the next one. The user does not need to remember the protocol. The order of the tasks within `developing` is not part of the protocol: you may suggest it, but present it as your own suggestion, never as something the skill requires.
- **One step, one approval.** Proposing is not executing. Before each step, explain what you will do and wait for explicit approval. Approval of one step does not carry over to the next.
- **All at once or one by one.** When a step touches several project files, list each affected file with its proposed change. The user approves them all together or goes file by file, approving, editing or skipping each one. A skipped edit that a later step depends on is recorded under **Blockers** in `STATUS.md`, and that step does not go on until it is resolved.
- **Project rules win.** Read `AGENTS.md`, `CLAUDE.md` and `GEMINI.md` at the project root, if present, before acting. Their rules override the defaults in this skill, including git rules. If one of them prevents the current step from working as described here, follow it, but tell the user once: quote the rule, say what it changes, and offer to review it (`references/init.md`, "Rules that conflict with the skill").
- **Never edit the project files silently.** Propose the exact change (a diff or the new lines) and apply it only after approval. There are two exceptions, and in both you always tell the user what changed:
  - `STATUS.md` during development: record progress without asking (`references/status.md`).
  - A change to `ROADMAP.md` or `CHANGELOG.md` that the user asks for: the request is the approval. Apply it following the rules of the file, without asking for confirmation, and show the resulting lines. Propose and wait only if the user asks for your opinion, or if the request can be read in ways that lead to different results. This covers only what was asked: your own proposals and the steps of the cycle (`close`, `release`…) still need approval.
- **Never invent facts.** Dates, deploys, verifications and what was shipped come from the repository or from the user.
- **`main` holds only what is stable.** Development, fixes and testing happen in the version branch. Only what is verified and approved reaches the stable branch.

## Project configuration

Look for these sections in `AGENTS.md`, `CLAUDE.md` or `GEMINI.md`:

| Section | Required | Default when absent |
|---|---|---|
| **Version files**: every place where the version number lives (`package.json`, a WordPress plugin header, `readme.txt` `Stable tag:`, a PHP constant, a `VERSION` file…), all updated together | for `start`, `release`, `renumber` | none: propose it before those modes (`references/init.md`) |
| **Language**: the language of the prose in the project files. Structural keywords (section names, states, phases, environments, headings, table headers, and marks such as `postponed`, `discarded`, `note`, `debt` or `(proposed)`) stay in English, which keeps the files consistent and parseable | no | English |
| **Stable branch** | no | `main` |
| **Environments**: deploy environments, such as `staging` and `production` | no | none: versions are verified without deploys |
| **Project files**: a directory, relative to the project root, where the project files live together, such as `docs/project/` | no | the root |
| **Releases log**: the line "Do not use `RELEASES.md` in this project." turns that file off. Then never create it, propose rows or ask about it, and leave it out of any step that mentions it | no | the file is used |
| **Git rules**: how git must be invoked | no | the defaults in `references/git.md` |

Every mention of `main` means the stable branch, and every mention of the project files means their configured location. Do not propose `init` or new sections only because an optional section is absent: its default applies.

## Modes

Infer the mode from the request. If unclear, read `STATUS.md` and report where the cycle is before proposing anything.

| Mode | When | Read before acting |
|---|---|---|
| `init` | Setting up the files or the configuration in a project | `references/init.md`, `references/status.md` |
| `status` | "What is the state of the project?", "where are we with this version?" (read-only) | `references/status.md` |
| `plan` | Add, retarget, postpone or discard roadmap items | `references/roadmap.md` |
| `start` | Begin a version: branch and version bump | `references/cycle.md`, `references/versioning.md`, `references/git.md`, `references/status.md` |
| `close` | Development and testing done: write the changelog, update the roadmap and status | `references/cycle.md`, `references/changelog.md`, `references/roadmap.md`, `references/status.md` |
| `deploy` | A deploy or publication has happened, or the user confirms the version works (verification) | `references/cycle.md`, `references/releases.md`, `references/status.md` |
| `release` | Verified: finalize the documents, merge to `main` and tag | `references/cycle.md`, `references/git.md`, `references/changelog.md`, `references/roadmap.md`, `references/status.md` |
| `hotfix` | A fix, either inside the open version or urgently on top of `main` | `references/cycle.md`, `references/git.md` |
| `renumber` | An open version must change its number | `references/cycle.md`, `references/git.md`, `references/roadmap.md`, `references/status.md` |
| `sync` | "Update the project files": review each file against reality | `references/sync.md` |

Read only the references the current step needs. If a step reaches an operation governed by another reference, read that one too.

## Git within this skill

This skill uses only the git operations the cycle cannot do without: create and switch branches, merge with `--no-ff`, create annotated tags, and abort a conflicted merge. It runs them only in their step and with approval. Read `references/git.md` before any of them.

Commits, pushes and general git behavior follow the project's rules. Without project rules, do not commit or push on your own: report pending changes and wait.

## Templates

- `assets/templates/`: starting points for `init` (`STATUS.md`, `CHANGELOG.md`, `ROADMAP.md`, `RELEASES.md`).
- `assets/agents-snippet.md`: the recommended sections for the project's `AGENTS.md`/`CLAUDE.md`, and the bridge files for agents that do not read `AGENTS.md`.
