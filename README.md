# Project Cycle Skill

**Your coding agent forgets. Your project shouldn't.**

An [Agent Skill](https://agentskills.io) that takes your project from idea to tagged release, one approved step at a time, and keeps its status, changelog and roadmap up to date along the way.

[![Version](https://img.shields.io/github/v/tag/pauiglesias/project-cycle-skill?label=version)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-8A2BE2.svg)](https://agentskills.io)

Works with Claude Code, Codex CLI, Gemini CLI and any other agent that supports `SKILL.md` skills.

Open a new session, days later or with a different agent, and ask:

```text
You    What is the state of the project?

Agent  Version 1.3.0 is in development, in branch 1.3.0-email-digest.

       Done       Digest scheduler and sending, frequency setting
       Now        Email template
       Decisions  Reuse the existing mailer, no queue: volume is low
       Blockers   None
       Next step  Finish the template, test with real data, then close 1.3.0
```

The answer comes from a short file in your repository, not from the agent's memory or from exploring the code.

## Quick start

```sh
npx skills add pauiglesias/project-cycle-skill
```

Then tell your agent:

> Set up project-cycle in this project

It detects where your version number lives, asks what it cannot find out, and proposes every file before writing it. For user-wide, pinned or manual installation, see [docs/installation.md](docs/installation.md).

## Why

| Without it | With it |
|---|---|
| Every session starts by explaining the project again | `STATUS.md` holds what is done, what was decided and why, and what comes next |
| Switching agent or person loses the context | The handoff travels with the branch, in plain Markdown that anyone can read |
| The changelog is reconstructed from memory at the end | It is written from what was recorded while working |
| Ideas for later get lost in the conversation | They go to `ROADMAP.md`, and stay there even if they are postponed or discarded |
| Releases depend on remembering every step | The agent knows which step you are in and proposes the next one |

## Your project in time

```
CHANGELOG.md   ↑ past      what was shipped
STATUS.md      ● present   where the current version is, and how to continue it
ROADMAP.md     ↓ future    what is intended, nearest first
```

They are plain Markdown files, versioned with your code. The changelog follows the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. An optional fourth file, `RELEASES.md`, logs your deploys and publications.

This is what a `STATUS.md` looks like:

```markdown
# Status

- **Version:** 1.3.0 (unreleased)
- **Phase:** developing
- **Branch:** 1.3.0-email-digest
- **From:** main at v1.2.0
- **Updated:** 2026-12-21

## Now
- Email template

## Done in this cycle
- Digest scheduler and sending
- Frequency setting in the settings page

## Decisions
- Reuse the existing mailer, no queue: volume is low
- Weekly by default, daily as an option

## Blockers
- None

## Next step
- Finish the template, test with real data, then close 1.3.0

## Previous
- 1.2.0 shipped CSV export; users asked to get reports without logging in
- This cycle adds a periodic email digest instead of a public reports page
```

For a real one, see the [STATUS.md](STATUS.md) of this repository, which is managed with the skill itself.

## The cycle

```mermaid
flowchart LR
    plan --> start --> develop --> close --> verify --> release
    verify -. "needs more work" .-> develop
```

1. **Plan**: write the work in the roadmap, under a version.
2. **Start**: create the version branch and bump the version number everywhere it lives.
3. **Develop**: work as usual, while the agent keeps `STATUS.md` current.
4. **Close**: write the changelog and mark the version as shipped in the roadmap.
5. **Verify**: deploy it, or test it your own way, and confirm that it works.
6. **Release**: merge the verified commit into `main` and tag it.

Hotfixes, renumbering and prereleases are covered too. The full protocol is in [cycle.md](skills/project-cycle/references/cycle.md).

## Just talk to it

There are no commands to learn:

| You say | What happens |
|---|---|
| *"What is the state of the project?"* | A report of the current version, without changing anything |
| *"Add CSV export to the roadmap for 1.3.0"* | The entry is added to the roadmap |
| *"Start version 1.3.0"* | Branch and version bump |
| *"We're done, close the version"* | Changelog, roadmap and status |
| *"Tested, it works"* | The verified commit is recorded |
| *"Deployed to production just now"* | The deploy is logged |
| *"Merge and tag it"* | The release |
| *"Update the project files"* | Every file is reviewed against reality |

If your agent does not pick the skill up on its own, invoke it by name: `/project-cycle` in Claude Code, `$project-cycle` in Codex CLI.

## You stay in control

- **One step, one approval.** The agent explains each step of the cycle and waits. When a step touches several files, approve them all at once or one by one.
- **No commits or pushes on its own.** The merge and the tag of a release are local, and also need your approval.
- **Your rules win.** Git rules and other instructions in your `AGENTS.md` or `CLAUDE.md` override the skill's defaults.
- **No silent edits.** During development the agent updates `STATUS.md` without asking, and always tells you what changed. Roadmap and changelog changes that you ask for are applied directly and shown to you.

## FAQ

**How is it different from semantic-release or similar tools?**
Those automate releases in CI, usually from commit messages. This one guides you and your agent through the whole version, from the plan to the tag, and keeps the context needed to continue it. It needs no CI and no commit convention.

**Do I need git?**
For branches, merges and tags, yes. Without git, the skill only maintains the project files.

**Does it publish to npm or create GitHub Releases?**
Not as part of the cycle. A release ends with a local merge and tag; pushing and publishing are separate actions, only when you ask for them.

**Can the files be in another language, or outside the root?**
Yes to both. See [docs/configuration.md](docs/configuration.md).

**Does it support monorepos?**
Not with independently versioned projects: it handles one versioned project per repository, with a single release line. Both limits are in the [roadmap](ROADMAP.md).

## Documentation

- [Installation](docs/installation.md): user-wide, pinned and manual installation, per agent
- [Configuration](docs/configuration.md): what setup does, and every setting
- [The skill itself](skills/project-cycle/SKILL.md): principles, modes and references

## License

[MIT](LICENSE)
