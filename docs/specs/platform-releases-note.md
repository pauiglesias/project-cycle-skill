# Clarify what RELEASES.md holds, and that it is not platform Releases

Branch `1.0.0-initial-release` · 2026-12-22 · **Status:** in discussion, see [review 2](../reviews/2026-12-22-adversarial-review-2.md)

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

## Decisions

### Keep the name `RELEASES.md`

It is the name that covers both deploys and publications. `DEPLOYS.md` would never have a row in a project like this one.

### Do not add a column about deploys

The table keeps its five columns. Two meanings were considered for a yes/no column (`Deploy`, `Deployment`, `Deployed`), and both add complexity for little information:

- **Whether the row is a deploy or a publication.** `Environment` already tells: `production` is a deploy, `npm` is a publication. A `Type` column (`deploy` / `publication`) has the same redundancy.
- **Whether the version was ever deployed**, since some intermediate versions are not. The absence of a row already tells, as long as no deploy is left unlogged (next decision).

Reopen this only if real use shows a need that `Environment` and `Note` cannot cover.

### A version without a deploy gets no row

In projects with environments, some versions are released without being deployed. They get no row: the file holds only deploys and publications that have happened. The note of the next deploy can tell that it includes them (`includes 1.1.0`).

So that a missing row is not a forgotten deploy, the agent asks at the end of `release` whether there is one to log.

### Keep the column name `Environment`

It also holds publication channels. `Target` would be slightly more accurate, but `Environment` is more familiar and matches the "Environments" section of the project instructions.

### "Release" is a concept, not a platform record

`RELEASES.md` answers "when and where did this version become available?". It does not mirror the releases registered in GitHub or any other platform. A platform Release page announces a version that is already available, so it gets no row and needs no note.

What counts is availability, not the page. If a project distributes its files only as attachments of a platform Release, such as an installer, that is the moment the version becomes available, and it is logged as any other publication.

### Without a registry, the publication is the push

When a project is installed straight from its repository, like this skill, a version becomes available when the stable branch and its tag are pushed. That push is the publication to log, with the host of the repository as the channel. For example:

| Time | Event | Can others install 1.0.0? | Row |
|---|---|---|---|
| 18:00 | Merge to `main` and tag `v1.0.0`, locally | No | No |
| 18:20 | Push of `main` and the tag | Yes | Yes: `github` |
| 18:30 | GitHub Release page created (optional) | Yes, as before | No |

Here `github` means the repository the version is installed from, as `npm` means the registry. It does not refer to the GitHub Releases feature.

## Goals

- Treat deploys and publications as equals in the description and rules of `RELEASES.md`.
- State that neither the file nor the `release` mode creates platform Releases or synchronizes with them.
- Keep an agent from publishing a platform Release unless the user explicitly asks.

## Non-goals

- Adding support for creating platform Releases.
- Changing the steps of the `release` mode, apart from asking at the end about a deploy that was not logged.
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

The name and the table format do not change. Besides the project's environments, the column accepts, in lowercase, the channel of a publication, such as `npm` or `packagist`, or the repository host, such as `github`, when the project is installed from its repository.

```markdown
| Date | Version | Environment | Ref | Note |
|---|---|---|---|---|
| 2026-12-10 19:05 +01:00 | 1.2.0 | npm | v1.2.0 | |
| 2026-12-10 18:42 +01:00 | 1.2.0 | production | 1.2.0-csv-export@a1b2c3d | includes 1.1.0 |
```

### 4. The question about a missing deploy

In `references/cycle.md`, at the end of the `release` mode: after the tag, if the project has environments and the version has no row in `RELEASES.md`, ask whether it was deployed. If it was, propose the row with the user's data (`references/releases.md`). If not, write nothing.

### 5. Publications without a registry

In `references/releases.md`, define a publication as the moment a version becomes available to others, and add that:

- in a project installed from its repository, it is the push of the stable branch and the tag, logged with the host as the channel once the user confirms it has happened;
- a platform Release page is not logged, unless it is the only place the files are distributed from.

In `references/cycle.md`, step 5, extend "Packages published from the tag" to cover projects installed from their repository.

## Open questions

- Findings C2 to C7 of [review 2](../reviews/2026-12-22-adversarial-review-2.md), and those Codex adds.

## Alternatives considered

- **Do nothing.** No cost, but both problems remain.
- **Rename to `DEPLOYS.md`.** Rejected: it leaves out publications, and so every project without environments.
- **Rename to `DELIVERIES.md`.** Rejected: it covers both, but is less familiar and adds nothing over `RELEASES.md`.
- **Log versions released without a deploy, with `none` as their environment.** Rejected: it could state something false when a deploy was not logged, and it adds a special value for something the note of the next deploy already tells.
- **Two files, one for deploys and one for publications.** Not proposed: a fifth project file for a distinction that `Environment` already makes.
- **Say the file and platform Releases are "unrelated".** Less precise: both concern the same versions and tags. "Independent" says what matters, that neither creates nor updates the other.

## Acceptance criteria

- The table of `RELEASES.md` has no column about deploys, and `Environment` keeps its name.
- In a project with environments, releasing a version that has no row leads the agent to ask whether it was deployed. If it was not, nothing is written. If it already has a row, or the project has no environments, the agent does not ask.
- `SKILL.md` and `README.md` each contain the independence note once, and no other file repeats it.
- No file of the skill describes `RELEASES.md` as holding only deploys.
- In a project without environments, an agent following the skill can log a publication without treating it as an exception.
- In a project installed from its repository, the push of the stable branch and the tag is logged as a publication. A platform Release page of the same version adds no row.
- Asked to release a version, the agent does not create a platform Release or offer it as a step of the cycle.
- Asked explicitly to publish a platform Release, the agent may do so, following the project's rules.
