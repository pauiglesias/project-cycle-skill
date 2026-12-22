---
name: project-cycle
description: Manage a project's version cycle and its four project files, STATUS.md (present), CHANGELOG.md (past), ROADMAP.md (future) and RELEASES.md (deploy log). Use when the user asks about project status or what comes next, wants to plan, postpone or discard work in the roadmap, start or bump a version, close a version, record a deploy to an environment, merge to main and tag, do a hotfix, bring the project files up to date, or set them up in a project.
license: MIT
metadata:
  version: 1.0.0
---

# Project Cycle

An assisted, step-by-step protocol to develop, close, deploy and release versions. It also keeps four project files that describe the project in time. They live at the project root by default, or in the directory set in the project instructions (see "Project configuration"):

| File | Time | Edited by | Holds |
|---|---|---|---|
| `CHANGELOG.md` | past | prepending a version block | what was shipped (the fact) |
| `RELEASES.md` | past | prepending a row | every manual deploy: when, what, where |
| `STATUS.md` | present | accumulating during the cycle, reset at release | the handoff of the current cycle: enough to continue the project |
| `ROADMAP.md` | future | marking in place | what is intended (the intent) |

`CHANGELOG.md` and `ROADMAP.md` are two sides of the same coin: same structure, same section names and same version order. Only the tense and the reading direction change. `RELEASES.md` is independent: logging a deploy never changes the changelog or the roadmap.

## Principles

- **`STATUS.md` answers "what is the state of the project?".** Alone, without history or code exploration, it must let anyone (the user, another person, another agent) continue the current cycle with a clear direction. Each branch carries its own. Keep it complete by proposing updates as work progresses (`references/status.md`).
- **You guide, the user decides.** At any moment, say which step of the cycle the project is in and propose the next one. The user does not need to remember the protocol.
- **One step, one approval.** Proposing is not executing. Before each step, explain what you will do and wait for explicit approval. Approval of one step does not carry over to the next.
- **All at once or one by one.** When a step touches several project files, list each affected file with its proposed change. The user approves them all together or goes file by file, approving, editing or skipping each one. A skipped file stays pending: mention it again at the next step or in `status`.
- **Project rules win.** Read `AGENTS.md` and `CLAUDE.md` at the project root, if present, before acting. Their rules override the defaults in this skill, including git rules.
- **Never edit the project files silently.** Propose the exact change (a diff or the new lines) and apply it only after approval.
- **`main` holds only what is stable.** Development, fixes and testing happen in the version branch. Only what is deployed, tested and approved reaches `main`.

## Project configuration

Look for these sections in `AGENTS.md` or `CLAUDE.md`:

- **Language**: the language of the prose in the project files. Default: English. Structural keywords stay in English in every language: section names (`Added`, `Fix`…), states (`planned`, `shipped`…), phases, environments, headings and table headers. Keeping them fixed keeps the files mirrored and parseable.
- **Version files**: every place where the version number lives (`package.json`, a WordPress plugin header, `readme.txt` `Stable tag:`, a PHP constant…). All of them must be updated together.
- **Environments** (optional): the deploy environments in use, such as `staging` and `production`. If absent, ask on the first deploy and propose adding the section.
- **Git rules**: how git must be invoked in this project.
- **Project files** (optional): a directory, relative to the project root, where the four files live together, such as `docs/project/`. If absent, they live at the root. Every mention of these files in this skill and its references means the configured location.

If a section is missing, run the `init` mode, or propose the missing section from `assets/agents-snippet.md`.

## Modes

Infer the mode from the request. If unclear, read `STATUS.md` and propose the natural next step.

| Mode | When | Read before acting |
|---|---|---|
| `init` | Setting up the files or the configuration in a project | `references/init.md` |
| `status` | "What is the state of the project?", "where are we?", "what's next?" (read-only) | `references/status.md` |
| `plan` | Add, retarget, postpone or discard roadmap items | `references/roadmap.md` |
| `start` | Begin a version: branch and version bump | `references/cycle.md`, `references/versioning.md`, `references/git.md` |
| `close` | Development and testing done: write the changelog, update the roadmap and status | `references/cycle.md`, `references/changelog.md`, `references/roadmap.md`, `references/status.md` |
| `deploy` | A manual deploy to any environment was made or is about to be made | `references/releases.md`, `references/status.md` |
| `release` | Deployed and verified: merge to `main` and tag | `references/cycle.md`, `references/git.md` |
| `hotfix` | A fix, either inside the open version or urgently on top of `main` | `references/cycle.md` |
| `sync` | "Update the project files": review each file against reality | `references/sync.md` |

Read only the references the current step needs.

## Git within this skill

This skill uses only the git operations the cycle cannot do without: create and switch branches, merge with `--no-ff`, and create an annotated tag. It runs them only in their step and with approval. Read `references/git.md` before any of them.

Commits, pushes and general git behavior follow the project's rules. Without project rules, do not commit or push on your own: report pending changes and wait.

## Templates

- `assets/templates/`: starting points for `init` (`STATUS.md`, `CHANGELOG.md`, `ROADMAP.md`, `RELEASES.md`).
- `assets/agents-snippet.md`: the recommended sections for the project's `AGENTS.md`/`CLAUDE.md`.
