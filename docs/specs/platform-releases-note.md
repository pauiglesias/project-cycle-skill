# Make RELEASES.md a simple, optional log, independent of platform Releases

Branch `1.0.0-initial-release` · 2026-12-22 · **Status:** applied

**Created by:** Claude Code (Opus 5.6)

## Problem

- **The word "release" is ambiguous.** GitHub, GitLab and similar platforms have a feature called Releases. `RELEASES.md` can look like a copy of it, and an agent in the `release` mode could publish one on its own initiative.
- **The file is described as a deploy log.** Libraries, packages and skills, like this one, have publications, not deploys, so the file looks like it does not apply to them.
- **Not every project needs it.** The core of the skill is `STATUS.md`, `CHANGELOG.md` and `ROADMAP.md`. A project without interest in this log should not be asked about it.

## Guiding criterion

The skill is a guide, and `RELEASES.md` is a simple log. It has to help more than it bothers, so it tolerates mistakes: a missing row breaks nothing and can be added later. No rules are added for rare cases.

## Decisions

- **Optional.** The line "Do not use `RELEASES.md` in this project." in the project instructions turns it off: the agent does not create it, propose rows or ask about it. `init` asks once whether to keep it, and proposes that line if not.
- **Same name, same five columns.** The name covers both deploys and publications.
- **Deploys and publications are logged the same way**, whether manual or automated. A failure is a row with a note.
- **Log what the user confirms**, with the version and ref of what was deployed or published, whatever the current branch is.
- **The channel of a publication goes in `Environment`:** `npm`, `packagist`… When users install from the repository itself, `repository`. The name of the host, such as `github`, would read as a GitHub Release.
- **One question at release.** In projects with environments, before the merge, the agent asks whether any deploy is missing from the log. If not, nothing is written.
- **Environments do not force a deploy.** A version is verified when the user confirms that it works.
- **`release` is local:** documents, merge and tag. Pushing or publishing, platform Releases included, is a separate action, only on explicit request.

## Discarded

- **Renaming the file** to `DEPLOYS.md` or `DELIVERIES.md`: the first leaves out publications, the second adds nothing.
- **A column or a `none` value for versions without a deploy:** the note of the next deploy can tell (`includes 1.1.0`), and `none` could state something false.
- **Tracking pending publications in `STATUS.md`:** it needs reconciling between branches, too much for a reminder.
- **Moving rows to the stable branch when a branch is discarded:** the branch is kept, so its rows are still there if needed.

## Acceptance criteria

- With the opt-out line, no mode creates `RELEASES.md`, proposes rows or asks about them, and the rest of the cycle works the same.
- No file of the skill describes `RELEASES.md` as holding only deploys.
- A project without environments can log a publication without treating it as an exception.
- Asked to release a version, the agent does not push, publish or offer a platform Release.
