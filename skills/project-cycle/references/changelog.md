# CHANGELOG.md

The past: what was shipped, newest first. Format based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). It is independent from `ROADMAP.md`, which holds the intention (`roadmap.md`).

## Structure

```markdown
# Changelog

## [1.2.0] - 2026-12-10
### Added
- CSV export
### Fixed
- Timezone in alerts

## [1.1.0] - 2026-11-02
### Added
- Alert deduplication
```

## Rules

- One block per released version, with the heading `## [X.Y.Z] - YYYY-MM-DD`.
- New versions go **on top**: descending order, most recent first.
- Sections, always in this order and in English: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`. Use only those that apply.
- Entries are short and in the past tense, written from the user's point of view, in the project language. No implementation details, no commit references. When the reason for a change matters to understand it, add it briefly in the same entry (`Removed the legacy importer: nobody used it since CSV import arrived`). Take the reason from **Decisions** in `STATUS.md` or from the user; never guess it.
- **Solved technical debt is mentioned**, even if it is internal. When writing the block, look at the `debt:` entries in `ROADMAP.md` and in **Decisions** of `STATUS.md`, and check whether the work done in the branch covers any of them. Confirm it with the user, and describe the effect in `Changed` or `Fixed`, ending with `(technical debt)`, which is prose and goes in the project language: `Replaced the CSV parser: files over 10 MB no longer fail (technical debt)`. This only reads those files, it does not change them. Leave out debt that was both introduced and solved in this same cycle: it never reached a release.
- No `[Unreleased]` block: that role belongs to `ROADMAP.md`.
- The block written at `close` is provisional: it can change in the branch until the release, and its date is set to the release date in the release step, before the merge (`cycle.md`). After the release, never rewrite it, except to correct a factual error, when the user asks for it or approves it.
- Optional: comparison links at the bottom (`[1.2.0]: https://…/compare/v1.1.0...v1.2.0`), only if the project already uses them.

## When to write

Only in the `close` step of the cycle, with approval, or when the user asks for a change: then apply it without asking for confirmation and show the resulting lines, unless the user asks for your opinion. Write it from what was actually done in the branch, not from the roadmap's intention. The two may differ, and neither is changed to match the other.
