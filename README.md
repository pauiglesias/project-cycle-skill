# project-cycle-skill

An [Agent Skill](https://agentskills.io) that guides an AI coding agent through a project's version cycle, step by step and with your approval. It also keeps three project files that describe the project in time, plus an optional log of deploys and publications.

It works with any agent that supports `SKILL.md` skills: Claude Code, Codex CLI, Gemini CLI and others.

## Requirements and scope

- **git**, with at least one commit on the stable branch (`main` by default, configurable), for the branch, merge and tag steps. Without git, the skill only maintains the project files.
- **A version source**: the files where the version number lives (`package.json`, a plugin header…), or a `VERSION` file that `init` can create.
- **One versioned project per repository, with a single release line.** Monorepos with independently versioned projects, and maintenance of older release lines, are not supported yet.

## The project files

| File | Time | Holds |
|---|---|---|
| `CHANGELOG.md` | past | What was shipped. Newest first, [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. |
| `RELEASES.md` | past | Optional. The deploys and publications that happened: date and time, version, environment, exact commit or tag. |
| `STATUS.md` | present | The handoff of the current cycle: where it comes from and why, what is done, decisions, what's going on, next step. Enough to continue the project without exploring the code. |
| `ROADMAP.md` | future | What is intended, nearest first. Entries are never moved or deleted, only marked. |

`CHANGELOG.md` and `ROADMAP.md` share a similar format (`Added`/`Add`, `Fixed`/`Fix`…), but they are independent: one tells what was done, the other what was intended.

`RELEASES.md` is a simple log, and the least important of the four. It is not a copy of the Releases of GitHub, GitLab or similar platforms, and the skill does not create them. To do without it, add this line to the project's `AGENTS.md` or `CLAUDE.md`, and the agent will not ask about it: "Do not use `RELEASES.md` in this project."

```
CHANGELOG.md   ↑ past     (top = most recent)
STATUS.md      ● present
ROADMAP.md     ↓ future   (top = nearest)
```

When a version ships, its roadmap block keeps all its entries: only its state changes. Deviations and notes can be added to the entries at any time. Technical debt is a roadmap entry with a `debt:` mark that states its cost, and the changelog mentions it when it is solved.

## The cycle

1. **plan**: the work is an entry in `ROADMAP.md` under a target version.
2. **start**: create the branch `X.Y.Z-slug` from `main` and bump the version in every version file.
3. **develop**: work and fix inside the branch.
4. **close**: write the changelog, mark the version as shipped in the roadmap and update the status. This is provisional until the release: the version can be reopened.
5. **verify**: deploy to your environments (each deploy is logged in `RELEASES.md` with its exact commit), or verify the version your own way. The verified commit is recorded.
6. **release**: check that the branch is still the verified commit, write the final release date, merge with `--no-ff` into `main` and create the annotated tag `vX.Y.Z`. The branch is kept, marked as released. An interrupted release can be resumed.

There are also `init` (set up a project), `status` (read-only report), `hotfix`, `renumber` and `sync` (review every file against reality) modes. Prereleases (`-rc.N`) are tagged on the version branch and never reach `main`.

The agent proposes each step and waits for your approval. Changes you ask for in the roadmap or the changelog are applied directly, and you are shown the result. When a step touches several files, you approve them all at once or one by one. The skill never commits or pushes on its own.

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

Do not link the skill into both `~/.gemini/skills/` and `~/.agents/skills/`: Gemini CLI gives `.agents/skills/` precedence, so one copy would silently shadow the other and you could end up running a version you did not expect.

### Check

Paths change between agent versions, so check that the skill is found: `/skills` in Claude Code and Codex, `/skills list` in Gemini CLI.

## Setting up a project

Ask the agent to set up the project cycle, for example *"set up project-cycle in this project"*. The `init` mode does the following:

- checks the git prerequisites and the stable branch;
- reads `AGENTS.md` / `CLAUDE.md` / `GEMINI.md`;
- detects where the version lives (`package.json`, WordPress plugin header, `readme.txt`, `pyproject.toml`…);
- proposes the missing configuration sections, and warns about project rules that conflict with the skill or come from an older version of it;
- determines the current state (last release, open cycles) and creates the project files from it;
- checks that git does not ignore the files it created.

The configuration lives in the project's `AGENTS.md`, because some of these rules must be active even when the skill is not loaded. Agents that do not read `AGENTS.md` by default get a bridge file with the single line `@AGENTS.md`: `CLAUDE.md` for Claude Code, `GEMINI.md` for Gemini CLI. See [`skills/project-cycle/assets/agents-snippet.md`](skills/project-cycle/assets/agents-snippet.md):

| Section | Purpose |
|---|---|
| `## Language` | Language of the project files. Default: English. Structural keywords and marks stay in English. |
| `## Version files` | Every place where the version number lives, kept in sync on each bump. |
| `## Stable branch` | Optional. Default: `main`. |
| `## Environments` | Optional. Deploy environments for `RELEASES.md`. Without it, versions are verified without deploys. |
| `## Project files` | Optional. A directory for the project files instead of the root. |
| `## Releases log` | Optional. Include it only to turn `RELEASES.md` off. |
| `## Version cycle` | The pointer to the skill and the always-on rule to update `STATUS.md` after significant changes, telling the user each time, to apply the roadmap and changelog changes the user asks for without confirmation, to propose closing the version when its work is finished, and to propose roadmap entries for work the user leaves for later. |
| `## Git rules` | Optional, always-on git rules: commit policy, staging, history. Project rules override the skill's defaults. |

## Usage

Just talk to the agent:

- *"What is the state of the project?"* → `status`
- *"Add CSV export to the roadmap for 1.3.0"* → `plan`
- *"Start version 1.3.0"* → `start`
- *"We're done, close the version"* → `close`
- *"Deployed to production just now"* or *"Tested, it works"* → `deploy` (verification)
- *"Published to npm just now"* → `deploy` (logs it)
- *"Merge and tag it"* → `release`
- *"Update the project files"* → `sync`

You can also invoke the skill explicitly: `/project-cycle` in Claude Code, `$project-cycle` in Codex CLI. Implicit activation depends on each agent and version: some recent Codex versions list skills by name only, so a vague request may not trigger it. When in doubt, invoke it explicitly.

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
