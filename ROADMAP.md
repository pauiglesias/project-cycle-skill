# Roadmap

What this project intends to do, nearest first. Entries are never moved or deleted, only marked.
What was actually shipped is in [CHANGELOG.md](CHANGELOG.md).

## [1.0.0] - in progress
### Add
- Write the skill core: router, modes and principles
- Write the references: cycle, versioning, changelog, roadmap, status, releases, sync, git, init
- Provide templates for the four project files and the AGENTS.md snippet
- Apply the skill to this repository (dogfooding)
- Document installation per agent (Claude, Codex, Gemini) in the README
- Provide an install script with symlinks per agent - discarded: replaced by npx skills
- Support installation via npx skills, with manual symlinks as fallback
- Add the MIT license and the SKILL.md `license` field
- Apply the corrections from adversarial review 1 - spec: docs/reviews/2026-12-22-adversarial-review-1.md
- Review the skill and test it on a real project
### Change
- Improve the README, the first thing users will see

## [1.1.0] - planned
### Add
- Show a short summary of STATUS.md (version, phase, now, next step) when a Claude Code session starts, with an optional hook

## [Unscheduled]
- Package as a Claude Code plugin
- Add evals for mode triggering
- Provide an example project with the four files filled in
- Support monorepos with independently versioned projects (tag namespaces per project)
- Support maintenance of older release lines
- Show a short summary of STATUS.md (version, phase, now, next step) when a Claude Code session starts, with an optional hook - postponed → 1.1.0
