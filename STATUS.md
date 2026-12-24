# Status

- **Version:** 1.0.0 (unreleased)
- **Phase:** developing
- **Branch:** 1.0.0-initial-release
- **From:** main at f83e027 (GitHub initial commit, no release yet)
- **Updated:** 2026-12-24

## Now
- Trying the skill in real use on another machine, installed from GitHub: the problems found there are fixed here. It is not yet the formal test planned in [docs/specs/real-project-test.md](docs/specs/real-project-test.md)

## Done in this cycle
- Skill core: SKILL.md router with principles, configuration and modes
- References for every mode: cycle, versioning, changelog, roadmap, status, releases, sync, git, init
- Templates for the four project files and the AGENTS.md snippet
- Project files for this repo, with AGENTS.md as source of truth and CLAUDE.md pointing to it
- README with installation per agent; MIT license
- npx skills installation tested from the branch: Codex and Gemini via .agents/skills, Claude Code via symlink
- STATUS.md redesigned as the handoff of the cycle: Now, Done, Decisions, Blockers, Next step, Previous
- Always-on rule to update STATUS.md after significant changes, in AGENTS.md and the snippet
- Adversarial review completed: 34 findings (1 critical, 25 important, 8 minor), documented in [docs/reviews/2026-12-22-adversarial-review-1.md](docs/reviews/2026-12-22-adversarial-review-1.md)
- Review 1 corrections applied: 32 of 34 findings fixed, decisions recorded in the review document
- Review 2, on the RELEASES.md spec, done in two passes and closed: [docs/reviews/2026-12-22-adversarial-review-2.md](docs/reviews/2026-12-22-adversarial-review-2.md)
- RELEASES.md made optional and extended to publications: spec [docs/specs/platform-releases-note.md](docs/specs/platform-releases-note.md) applied to the skill
- GEMINI.md bridge added; ROADMAP entries rewritten in the imperative
- init checks that git does not ignore the files it creates, a problem found while testing the skill on another machine
- init and sync warn about project rules that conflict with the skill or come from an older version of it; the other modes warn only when a rule affects the current step
- Always-on rules to propose closing the version when its work seems finished, and to propose roadmap entries for work the user leaves for later, in AGENTS.md and the snippet
- Changes the user asks for in ROADMAP or CHANGELOG are applied without confirmation, in the skill, AGENTS.md and the snippet
- Technical debt: `debt:` mark in the roadmap and in STATUS, reviewed at close and mentioned in the changelog when solved
- README rewritten as a landing page: hook, example, quick start, why, cycle and FAQ. The detail moved to [docs/installation.md](docs/installation.md) and [docs/configuration.md](docs/configuration.md)

## Decisions
- The README sells and orients, the detail lives in `docs/`. It starts with a text example; a recorded demo (GIF) waits for a real session from the tests
- One skill with modes, in English, portable across agents: frontmatter with only standard fields
- Project files: CHANGELOG (past), STATUS (present) and ROADMAP (future) are the core; RELEASES (deploys and publications) is an optional, simple log
- The skill is a guide: as simple as possible and tolerant to mistakes. No rules for rare cases
- ROADMAP is the intention and stays faithful to it: a shipped version keeps all its entries, with optional marks and notes. It is independent from CHANGELOG (replaces the earlier mirror and collapse)
- The reasons behind decisions go in the changelog entry when they matter to understand the change, and in the roadmap for what was postponed or discarded. A separate DECISIONS.md was considered and rejected: one more file to maintain for little gain
- Technical debt has no file or section of its own: it is a roadmap entry with a concrete cost, proposed by the user or the agent. Solving it is told in the changelog and does not change the roadmap
- Hybrid git: the cycle's operations live in the skill, always-on git rules in AGENTS.md
- Every step lists affected files separately: approve all at once or one by one
- Version lives in SKILL.md `metadata.version`
- Install script discarded: npx skills covers every agent
- STATUS.md is the handoff of the cycle: per branch, accumulates during the cycle, reset on main at release
- main stays at its initial commit until 1.0.0 is released
- During development the agent updates STATUS.md without asking, and always tells the user what changed. Phase changes, the reset and the other project files still need approval, except the next point
- A change to ROADMAP or CHANGELOG that the user asks for is applied directly and shown afterwards: the request is the approval. The agent proposes first only if asked for its opinion or if the request is ambiguous. Its own proposals and the steps of the cycle still need approval
- Next step in STATUS.md may be a suggestion of the agent, marked `(proposed)` until the user accepts it. The skill sets the steps of the cycle, not the order of the tasks within developing
- Marks (postponed, discarded, note, debt, proposed) are keywords: never translated, only the text after them
- STATUS updates must not depend on the skill being loaded: the rule lives in AGENTS.md
- Phases are idle, developing, closed, verified at <commit>, released, discarded; close is provisional until release
- Verification replaces deploy for projects without environments, like this one; release checks the verified commit
- Release writes final dates and `released` status in the branch before the merge, so the tag carries them
- Scope for 1.0.0: one versioned project per repository, single release line
- Review findings 19 (STATUS freshness) and 34 (context cost) left open on purpose; see the review document
- RELEASES.md is turned off with one line in the project instructions, and then the agent never asks about it. It is not a copy of the platform's Releases
- A version released without a deploy gets no row in RELEASES.md: the agent asks once, before the merge, whether a deploy is missing from the log
- The release mode is local (documents, merge, tag): pushing or publishing is a separate action, only on explicit request
- Projects installed from their repository log the publication as `repository`, not `github`, which would read as a GitHub Release
- Tests use a symlink to the skill, not a copy, and a clone without remote of the existing project

## Blockers
- None

## Next step
- On the other machine, update the skill, open a new session and ask to sync the project files: it should detect the outdated "Version cycle" and "Language" sections of AGENTS.md (proposed)
- Choose the existing project (ideally a WordPress plugin), link the skill, clone the project and run test 1 of the spec; then test 2, on a new project. Context cost (finding 34 of review 1) is measured there

## Previous
- The version cycle lived as a CLAUDE.md template with docs in docs/claude/ (status, changelog, version cycle, git), copied into each project
- It was hard to reuse and maintain across projects, and it was tied to Claude
- This cycle turns it into an on-demand skill, portable across agents (Claude, Codex, Gemini) and open source, adding ROADMAP.md and RELEASES.md
