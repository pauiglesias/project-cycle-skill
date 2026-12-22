# Status

- **Version:** 1.0.0 (unreleased)
- **Phase:** developing
- **Branch:** 1.0.0-initial-release
- **From:** main at f83e027 (GitHub initial commit, no release yet)
- **Updated:** 2026-12-22

## Now
- Discussing what RELEASES.md holds and its independence from platform Releases, in the draft spec [docs/specs/platform-releases-note.md](docs/specs/platform-releases-note.md)
- Review 2, on that spec: Claude's opinion written, Codex's review pending, in [docs/reviews/2026-12-22-adversarial-review-2.md](docs/reviews/2026-12-22-adversarial-review-2.md)

## Done in this cycle
- Skill core: SKILL.md router with principles, configuration and modes
- References for every mode: cycle, versioning, changelog, roadmap, status, releases, sync, git, init
- Templates for the four project files and the AGENTS.md snippet
- Project files for this repo, with AGENTS.md as source of truth and CLAUDE.md pointing to it
- README with installation per agent; MIT license
- npx skills installation tested from the branch: Codex and Gemini via .agents/skills, Claude Code via symlink
- STATUS.md redesigned as the handoff of the cycle: Now, Done, Decisions, Blockers, Next step, Previous
- Always-on rule to propose STATUS.md updates after significant changes, in AGENTS.md and the snippet
- Adversarial review completed: 34 findings (1 critical, 25 important, 8 minor), documented in [docs/reviews/2026-12-22-adversarial-review-1.md](docs/reviews/2026-12-22-adversarial-review-1.md)
- Review 1 corrections applied: 32 of 34 findings fixed, decisions recorded in the review document
- GEMINI.md bridge added; ROADMAP entries rewritten in the imperative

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
- Phases are idle, developing, closed, verified at <commit>, released, discarded; close is provisional until release
- Verification replaces deploy for projects without environments, like this one; release checks the verified commit
- Release writes final dates and `released` status in the branch before the merge, so the tag carries them
- Scope for 1.0.0: one versioned project per repository, single release line
- Review findings 19 (STATUS freshness) and 34 (context cost) left open on purpose; see the review document
- Provisional, until the spec is settled: RELEASES.md keeps its name and columns and logs when and where a version became available (deploys and publications), not platform Releases
- A version released without a deploy gets no row in RELEASES.md: the agent asks at release whether a deploy is missing from the log. A `none` value was discarded, as it could state something false
- Projects installed from their repository log the publication as `repository`, not `github`, which would read as a GitHub Release. Codex still has to validate this and the previous decision

## Blockers
- None

## Next step
- Get Codex's review 2, settle the spec (open points: C2, C3, C4, C6 and C7 of that review) and apply it to the skill, then test the skill on a real project (init on a WordPress plugin, for example), then measure context cost (finding 34)

## Previous
- The version cycle lived as a CLAUDE.md template with docs in docs/claude/ (status, changelog, version cycle, git), copied into each project
- It was hard to reuse and maintain across projects, and it was tied to Claude
- This cycle turns it into an on-demand skill, portable across agents (Claude, Codex, Gemini) and open source, adding ROADMAP.md and RELEASES.md
