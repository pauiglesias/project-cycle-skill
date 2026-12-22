# project-cycle-skill

An [Agent Skill](https://agentskills.io) that guides an AI coding agent through a project's version cycle, step by step and always with your approval. It also keeps four project files that describe the project in time.

It works with any agent that supports `SKILL.md` skills: Claude Code, Codex CLI, Gemini CLI and others.

## The four project files

| File | Time | Holds |
|---|---|---|
| `CHANGELOG.md` | past | What was shipped. Newest first, [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. |
| `RELEASES.md` | past | Every manual deploy: date and time, version, environment, ref. |
| `STATUS.md` | present | The handoff of the current cycle: where it comes from and why, what is done, decisions, what's going on, next step. Enough to continue the project without exploring the code. |
| `ROADMAP.md` | future | What is intended, nearest first. Entries are never moved or deleted, only marked. |

`CHANGELOG.md` and `ROADMAP.md` are two sides of the same coin: same version blocks, same sections (`Added`/`Add`, `Fixed`/`Fix`…). Only the tense and the reading direction change.

```
CHANGELOG.md   ↑ past     (top = most recent)
STATUS.md      ● present
ROADMAP.md     ↓ future   (top = nearest)
```

When a version ships, its roadmap block collapses to one line. Only the deviations stay, that is, what was postponed or discarded. The roadmap keeps what the changelog cannot tell.

## The cycle

1. **plan**: the work is an entry in `ROADMAP.md` under a target version.
2. **start**: create the branch `X.Y.Z-slug` from `main` and bump the version in every version file.
3. **develop**: work and fix inside the branch.
4. **close**: write the changelog, collapse the roadmap block and update the status.
5. **deploy**: log each manual deploy in `RELEASES.md`.
6. **release**: merge with `--no-ff` into `main` and create the annotated tag `vX.Y.Z`. The branch is kept.

There are also `init` (set up a project), `status` (read-only report), `hotfix` and `sync` (review every file against reality) modes.

The agent proposes each step and waits for your approval. When a step touches several files, you approve them all at once or one by one. The skill never commits or pushes on its own.

## Installation

### With `npx skills` (recommended)

[`skills`](https://github.com/vercel-labs/skills) is a multi-agent installer. It detects which agents you have (Claude Code, Codex, Gemini CLI, Cursor, OpenCode…) and installs the skill for them:

```sh
npx skills add pauiglesias/project-cycle-skill        # in the current project
npx skills add pauiglesias/project-cycle-skill -g     # for your user, in every project
npx skills add pauiglesias/project-cycle-skill@v1.0.0 # pin a released version
```

Use `-a <agent>` to target specific agents (for example `-a claude-code -a codex`). Update with `npx skills update` and remove with `npx skills remove`.

### Manually

Clone the repository and link the skill folder into your agent's skills directory. A symlink keeps it updated with `git pull`.

```sh
git clone https://github.com/pauiglesias/project-cycle-skill.git
cd project-cycle-skill
```

| Agent | User-level directory | Project-level directory |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex CLI | `~/.agents/skills/` (older versions: `~/.codex/skills/`) | `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` |

`~/.agents/skills/` is a shared location read by Codex, Gemini CLI and other agents, so one link covers them all. Claude Code needs its own.

```sh
# Claude Code
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/project-cycle" ~/.claude/skills/project-cycle

# Codex CLI, Gemini CLI and other agents reading ~/.agents/skills
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/project-cycle" ~/.agents/skills/project-cycle
```

Do not link the skill into both `~/.gemini/skills/` and `~/.agents/skills/`: Gemini CLI would find it twice.

### Check

Paths change between agent versions, so check that the skill is found: `/skills` in Claude Code and Codex, `/skills list` in Gemini CLI.

## Setting up a project

Ask the agent to set up the project cycle, for example *"set up project-cycle in this project"*. The `init` mode does the following:

- reads `AGENTS.md` / `CLAUDE.md`;
- detects where the version lives (`package.json`, WordPress plugin header, `readme.txt`, `pyproject.toml`…);
- proposes the missing configuration sections;
- creates the four files.

The configuration lives in the project's `AGENTS.md` (or `CLAUDE.md`), because some of these rules must be active even when the skill is not loaded. See [`skills/project-cycle/assets/agents-snippet.md`](skills/project-cycle/assets/agents-snippet.md):

| Section | Purpose |
|---|---|
| `## Language` | Language of the project files. Default: English. Structural keywords stay in English. |
| `## Version files` | Every place where the version number lives, kept in sync on each bump. |
| `## Environments` | Optional. Deploy environments for `RELEASES.md`. |
| `## Project files` | Optional. A directory for the four files instead of the root. |
| `## Git rules` | Optional, always-on git rules: commit policy, staging, history. Project rules override the skill's defaults. |

## Usage

Just talk to the agent:

- *"Where are we?"* → `status`
- *"Add CSV export to the roadmap for 1.3.0"* → `plan`
- *"Start version 1.3.0"* → `start`
- *"We're done, close the version"* → `close`
- *"Deployed to production just now"* → `deploy`
- *"Merge and tag it"* → `release`
- *"Update the project files"* → `sync`

You can also invoke the skill explicitly: `/project-cycle` in Claude Code, `$project-cycle` in Codex CLI.

## Repository layout

```
skills/project-cycle/
├── SKILL.md            # entry point: principles, configuration, modes
├── references/         # one file per topic, loaded only when a step needs it
└── assets/
    ├── agents-snippet.md
    └── templates/      # STATUS.md, CHANGELOG.md, ROADMAP.md, RELEASES.md
```

This repository manages itself with the skill. See [STATUS.md](STATUS.md) and [ROADMAP.md](ROADMAP.md).

## License

[MIT](LICENSE)
