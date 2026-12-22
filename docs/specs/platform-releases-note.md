# Clarify what RELEASES.md holds, and that it is not platform Releases

Branch `1.0.0-initial-release` · 2026-12-22 · **Status:** draft, for discussion

**Created by:** Claude Code (Opus 5.6)

## Problem

### The word "release" collides with platform Releases

GitHub, GitLab and similar platforms have a feature called Releases: a public page attached to a git tag, with notes and downloadable files. This skill uses the same word for two other things, and nothing in it explains the difference.

1. **The file `RELEASES.md`.** The name suggests a copy of the platform's Releases page. It is a log of manual deploys and publications, where one version can appear several times (staging, production, rollback).
2. **The `release` mode.** A user may expect it to publish a GitHub Release, or an agent may do so on its own initiative. The mode finalizes the documents, merges to the stable branch and creates the tag. It does not publish anything on a platform.

The second case matters more: publishing is visible to other people and may notify them.

### The file is described mostly as a deploy log

"Deploy" and "publication" are different things:

- a **deploy** puts a version in an environment, and can happen many times;
- a **publication** makes a version available to others, normally once per channel.

`RELEASES.md` accepts both, but `SKILL.md` calls it a "deploy log", its template says "Every manual deploy of this project", and `references/releases.md` says it "may stay empty" without environments. Libraries, packages and skills, like this one, have no deploys, only publications. For them the file looks like it does not apply.

## Decision

**Keep the name `RELEASES.md`.** It is the name that covers both deploys and publications. `DEPLOYS.md` would never have a row in a project like this one.

## Goals

- Treat deploys and publications as equals in the description and rules of `RELEASES.md`.
- State that neither the file nor the `release` mode creates platform Releases or synchronizes with them.
- Keep an agent from publishing a platform Release unless the user explicitly asks.

## Non-goals

- Adding support for creating platform Releases.
- Changing the steps of the `release` mode.
- Making the file a list of versions: that is `CHANGELOG.md`.

## Proposal

### 1. Independence note

In `skills/project-cycle/SKILL.md`, after the paragraph that ends "`RELEASES.md` is independent: logging a deploy never changes the changelog or the roadmap":

> `RELEASES.md` and the `release` mode are independent of the Releases feature of GitHub, GitLab or similar platforms: the skill neither creates platform releases nor synchronizes with them. Publish one only if the user explicitly asks.

In `README.md`, after the paragraph below the table of the four project files, the first sentence of that note.

It is not repeated in `references/releases.md`, which is not among the references for the `release` mode, or in the template, which would copy it into every project.

### 2. Deploys and publications as equals

| File | Change |
|---|---|
| `SKILL.md`, frontmatter description | "deploy log" becomes "log of deploys and publications" |
| `SKILL.md`, `deploy` mode | Also covers logging a publication |
| `references/releases.md` | Define both terms. "Every manual deploy is a row" becomes "every manual deploy or publication is a row". Replace "may stay empty" with: without environments, the file holds only publications |
| `assets/templates/RELEASES.md` and this repository's `RELEASES.md` | "Every manual deploy of this project" becomes "Every manual deploy or publication of this project" |

### 3. The `Environment` column

A publication has no environment. Allow the column to hold the channel instead, such as `npm`, `packagist` or `github`, in lowercase. The table format does not change:

```markdown
| Date | Version | Environment | Ref | Note |
|---|---|---|---|---|
| 2026-12-10 19:05 +01:00 | 1.2.0 | npm | v1.2.0 | |
| 2026-12-10 18:42 +01:00 | 1.2.0 | production | 1.2.0-csv-export@a1b2c3d | |
```

## Open questions

### 1. Is a `Deploy` column needed, with just yes or no?

It would say whether each row is a deploy (`yes`) or a publication (`no`).

- **For:** the kind of row is explicit, without knowing the project's environments, and easy to filter.
- **Against:** it mostly repeats `Environment`: `production` is a deploy, `npm` is a publication. In most projects every row would have the same value. `no` does not say what the row is. It is one more value to fill in, and it can contradict `Environment`.

| Option | Result |
|---|---|
| A. No new column | `Environment` tells them apart. Simplest |
| B. `Deploy`: `yes` / `no` | Explicit, but `no` needs explaining |
| C. `Type`: `deploy` / `publication` | Explicit and self-explanatory, with the same redundancy |

**Suggested:** A. If real use shows rows that `Environment` leaves unclear, C rather than B.

If a column is added, do it before `1.0.0`: past rows are never edited, so a later change needs an exception to that rule.

### 2. Should `Environment` be renamed?

If it also holds channels, `Target` would be more accurate. `Environment` is more familiar and matches the "Environments" section of the project instructions.

### 3. What counts as a publication when there is no registry?

This skill is installed from its GitHub repository, so a version becomes available when the stable branch and the tag are pushed. Is that push the publication to log, with `github` as the channel?

### 4. Is a platform Release a row of its own?

With the decision above it can be one. If the push of question 3 is already logged, a GitHub Release of the same version may be a second row or only a note.

## Alternatives considered

- **Do nothing.** No cost, but both problems remain.
- **Rename to `DEPLOYS.md`.** Rejected: it leaves out publications, and so every project without environments.
- **Rename to `DELIVERIES.md`.** Rejected: it covers both, but is less familiar and adds nothing over `RELEASES.md`.
- **Two files, one for deploys and one for publications.** Not proposed: a fifth project file for a distinction that one column can make.
- **Say the file and platform Releases are "unrelated".** Too strong, since a platform Release may be logged as a publication. "Independent" is accurate.

## Acceptance criteria

- `SKILL.md` and `README.md` each contain the independence note once, and no other file repeats it.
- No file of the skill describes `RELEASES.md` as holding only deploys.
- In a project without environments, an agent following the skill can log a publication without treating it as an exception.
- Asked to release a version, the agent does not create a platform Release or offer it as a step of the cycle.
- Asked explicitly to publish a platform Release, the agent may do so, following the project's rules.
