# Status

- **Version:** 1.0.0 (unreleased)
- **Phase:** developing
- **Branch:** 1.0.0-initial-release
- **From:** main at f83e027 (GitHub initial commit, no release yet)
- **Updated:** 2026-12-22

## Now
- Final review of the whole skill

## Done in this cycle
- Skill core: SKILL.md router with principles, configuration and modes
- References for every mode: cycle, versioning, changelog, roadmap, status, releases, sync, git, init
- Templates for the four project files and the AGENTS.md snippet
- Project files for this repo, with AGENTS.md as source of truth and CLAUDE.md pointing to it
- README with installation per agent; MIT license
- npx skills installation tested from the branch: Codex and Gemini via .agents/skills, Claude Code via symlink
- STATUS.md redesigned as the handoff of the cycle: Now, Done, Decisions, Blockers, Next step, Previous
- Always-on rule to propose STATUS.md updates after significant changes, in AGENTS.md and the snippet

## Decisions
- One skill with modes, in English, portable across agents: frontmatter with only standard fields
- Four project files: CHANGELOG (past), RELEASES (deploy log), STATUS (present), ROADMAP (future)
- CHANGELOG and ROADMAP mirrored; roadmap entries are marked in place, never moved or deleted
- Hybrid git: the cycle's operations live in the skill, always-on git rules in AGENTS.md
- Every step lists affected files separately: approve all at once or one by one
- Version lives in SKILL.md `metadata.version`
- Install script discarded: npx skills covers every agent
- STATUS.md is the handoff of the cycle: per branch, accumulates during the cycle, reset on main at release
- main stays at its initial commit until 1.0.0 is released
- STATUS update proposals must not depend on the skill being loaded: the rule lives in AGENTS.md

## Blockers
- None

## Next step
- Review the whole skill, then test it on a real project (init on a WordPress plugin, for example)

## Previous
- The version cycle lived as a CLAUDE.md template with docs in docs/claude/ (status, changelog, version cycle, git), copied into each project
- It was hard to reuse and maintain across projects, and it was tied to Claude
- This cycle turns it into an on-demand skill, portable across agents (Claude, Codex, Gemini) and open source, adding ROADMAP.md and RELEASES.md
