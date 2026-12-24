# Configuration

## Requirements and scope

- **git**, with at least one commit on the stable branch (`main` by default, configurable), for the branch, merge and tag steps. Without git, the skill only maintains the project files.
- **A version source**: the files where the version number lives (`package.json`, a plugin header…), or a `VERSION` file that the setup can create.
- **One versioned project per repository, with a single release line.** Monorepos with independently versioned projects, and maintenance of older release lines, are not supported yet.

## Setting up a project

Ask the agent, for example *"set up project-cycle in this project"*. The `init` mode does the following, proposing every change before writing it:

- checks the git prerequisites and the stable branch;
- reads `AGENTS.md` / `CLAUDE.md` / `GEMINI.md`;
- detects where the version lives (`package.json`, WordPress plugin header, `readme.txt`, `pyproject.toml`…);
- proposes the missing configuration sections, and warns about project rules that conflict with the skill or come from an older version of it;
- determines the current state (last release, open cycles) and creates the project files from it;
- checks that git does not ignore the files it created.

## Settings

The configuration lives in the project's `AGENTS.md`, because some of these rules must be active even when the skill is not loaded. The full text of each section is in [`agents-snippet.md`](../skills/project-cycle/assets/agents-snippet.md).

| Section | Purpose |
|---|---|
| `## Language` | Language of the project files. Default: English. Structural keywords and marks stay in English. |
| `## Version files` | Every place where the version number lives, kept in sync on each bump. |
| `## Stable branch` | Optional. Default: `main`. |
| `## Environments` | Optional. Deploy environments for `RELEASES.md`. Without it, versions are verified without deploys. |
| `## Project files` | Optional. A directory for the project files instead of the root. |
| `## Releases log` | Optional. Include it only to turn `RELEASES.md` off. |
| `## Version cycle` | The pointer to the skill and the always-on rules: keep `STATUS.md` current, apply the roadmap and changelog changes you ask for, propose closing a finished version, and propose roadmap entries for work left for later. |
| `## Git rules` | Optional, always-on git rules: commit policy, staging, history. Project rules override the skill's defaults. |

### Bridge files

Agents that do not read `AGENTS.md` by default need a file with the single line `@AGENTS.md`: `CLAUDE.md` for Claude Code, `GEMINI.md` for Gemini CLI. The setup proposes them.

### Working without `RELEASES.md`

`RELEASES.md` is a simple, optional log of deploys and publications: date, version, environment, and exact commit or tag. It is not a copy of the Releases of GitHub, GitLab or similar platforms. To do without it, add this to the project instructions, and the agent will not ask about it:

```markdown
## Releases log

Do not use `RELEASES.md` in this project.
```
