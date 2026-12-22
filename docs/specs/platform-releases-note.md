# Clarify that releases here are not platform Releases

Branch `1.0.0-initial-release` · 2026-12-22 · **Status:** draft, for discussion

**Created by:** Claude Code (Opus 5.6)

## Problem

GitHub, GitLab and similar platforms have a feature called Releases: a public page attached to a git tag, with notes and downloadable files. This skill uses the same word for two other things, and nothing in it explains the difference.

1. **The file `RELEASES.md`.** The name suggests a list of published versions, or a copy of the platform's Releases page. It is a log of manual deploys and publications, where one version can appear several times (staging, production, rollback).
2. **The `release` mode.** A user may expect it to publish a GitHub Release, or an agent may do so on its own initiative. The mode finalizes the documents, merges to the stable branch and creates the tag. It does not publish anything on a platform.

The second case matters more: publishing is visible to other people and may notify them.

## Goals

- State that neither the file nor the mode creates, updates or reads platform Releases.
- Keep an agent from publishing a platform Release unless the user explicitly asks.
- Say it once for agents and once for people, without repeating it across the skill.

## Non-goals

- Adding support for creating platform Releases.
- Changing the format or rules of `RELEASES.md`, or the steps of the `release` mode.

## Proposal

### `skills/project-cycle/SKILL.md`

Add a paragraph after the one that ends "`RELEASES.md` is independent: logging a deploy never changes the changelog or the roadmap":

> `RELEASES.md` and the `release` mode are independent of the Releases feature of GitHub, GitLab or similar platforms: the skill neither creates platform releases nor synchronizes with them. Publish one only if the user explicitly asks.

### `README.md`

Add one sentence after the paragraph below the table of the four project files:

> `RELEASES.md` and the `release` step are independent of the Releases feature of GitHub, GitLab or similar platforms: the skill neither creates platform releases nor synchronizes with them.

### Places left unchanged

| File | Reason |
|---|---|
| `references/releases.md` | It is not among the references for the `release` mode, where the note is needed most. `SKILL.md` already covers every mode. |
| `assets/templates/RELEASES.md` | Its header already says what the file holds, and the note would be copied into every project. |

## Alternatives considered

- **Do nothing.** No cost, but both confusions remain.
- **Say they are "unrelated".** Too strong: `references/releases.md` allows logging publications made after the release, so a platform Release could reasonably be one (see open question 1). "Independent" is accurate in either case.
- **Rename `RELEASES.md` to `DEPLOYS.md`.** Removes the first confusion at its root. However, it touches most of the skill, fits package publications less well, and still leaves the `release` mode to be clarified. If the name is going to change, doing it before `1.0.0` is published is cheapest.

## Open questions

Both are undecided.

1. **Should a platform Release be logged as a row in `RELEASES.md`?** This depends on what the file is meant to hold. "Deploy" and "release" cover different things, regardless of GitHub or any other platform: a deploy puts a version in an environment and can happen many times; a release makes a version available, normally once. Today the file mixes both, as "every manual deploy or publication". Options:
   - keep both in one file, where a platform Release is one more publication, logged with the tag as its ref;
   - restrict the file to deploys, and leave publications, including platform Releases, out of it.
2. **Is `RELEASES.md` the right name, or should it be renamed before `1.0.0`?** It follows from question 1: `DEPLOYS.md` fits a file that holds only deploys, but falls short if it also holds publications. To be discussed.

The proposed note is valid with either answer to question 1. If the file is renamed, the note only needs to mention the `release` mode.

## Acceptance criteria

- `SKILL.md` and `README.md` each contain the note once, and no other file repeats it.
- Asked to release a version, an agent following the skill does not create a platform Release or offer it as a step of the cycle.
- Asked explicitly to publish a platform Release, the agent may do so, following the project's rules.
