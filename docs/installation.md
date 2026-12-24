# Installation

## With `npx skills` (recommended)

[`skills`](https://github.com/vercel-labs/skills) is a multi-agent installer. It detects which agents you have (Claude Code, Codex, Gemini CLI, Cursor, OpenCode…) and installs the skill for them:

```sh
npx skills add pauiglesias/project-cycle-skill        # in the current project
npx skills add pauiglesias/project-cycle-skill -g     # for your user, in every project
npx skills add pauiglesias/project-cycle-skill@v1.0.0 # pin a released version
```

Use `-a <agent>` to target specific agents (for example `-a claude-code -a codex`). Update with `npx skills update` and remove with `npx skills remove`.

## Manually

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

## Check

Paths change between agent versions, so check that the skill is found: `/skills` in Claude Code and Codex, `/skills list` in Gemini CLI.

Implicit activation depends on each agent and version: some recent Codex versions list skills by name only, so a vague request may not trigger it. When in doubt, invoke it explicitly: `/project-cycle` in Claude Code, `$project-cycle` in Codex CLI.

Next: [set up a project](configuration.md).
