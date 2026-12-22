# Test the skill on real projects

Branch `1.0.0-initial-release` · 2026-12-22 · **Status:** planned

**Created by:** Claude Code (Opus 5.6)

## Goal

Check that the skill helps in real use before closing 1.0.0. The criterion is that of the skill itself: a guide, simple and tolerant to mistakes. What matters most is where it **bothers**: unnecessary questions, repeated steps, long texts.

It also measures the context cost (finding 34 of [review 1](../reviews/2026-12-22-adversarial-review-1.md)).

## Setup

Link the skill, do not copy it: corrections made here are then seen at once in the test project. From the root of this repository:

```sh
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/project-cycle" ~/.claude/skills/project-cycle
```

For Codex, the same link in `~/.agents/skills/`. The plain `npx skills add` of the README does not work yet: it installs from `main`, which stays at its initial commit until the release.

## Test 1: an existing project

The most valuable one, because `init` has to understand what is already there. It is done in a separate clone, without its remote (`git remote remove origin`), so merges and tags are harmless.

Ideally, a WordPress plugin that:

- has its version in several places (header, `readme.txt`, constant);
- already has some release;
- uses the old `CLAUDE.md` template with `docs/claude/`, to test the migration too.

Speak normally, without naming the skill, to see whether it activates on its own:

| Step | Request | What to check |
|---|---|---|
| 1 | "Set up the version cycle in this project", refusing `RELEASES.md` | Finds every version file and the last release. Asks about `RELEASES.md` once, and proposes the line that turns it off |
| 2 | "Add [a small improvement] to the roadmap for the next version" | The entry goes under the right version |
| 3 | "Start that version", then make a small change | Creates the branch, updates every version file and starts `STATUS.md` |
| 4 | In a new session: "What is the state of the project?" | **The key test:** `STATUS.md` alone is enough to continue |
| 5 | "It's done, close the version" | Changelog and roadmap match what was done |
| 6 | "Tested, it works" | The version is verified without requiring a deploy |
| 7 | "Merge and tag it" | Merge and tag are correct, `STATUS.md` is reset on `main`, and nothing is pushed or published |

`RELEASES.md` must not be mentioned again after step 1. At the end, `/context` shows how much the skill takes up.

## Test 2: a new, minimal project

The same steps from an empty project, this time keeping `RELEASES.md`. It checks how the skill starts from scratch, without git or a version file, and that logging a deploy or publication is quick.

## Results

For each problem, note the step, what happened and what was expected. Fix what bothers or misleads in real use. Do not add rules for rare cases.

The test is done when both cycles reach the tag, step 4 works without further explanations, and the context cost is written down with a decision: leave it as is or reduce it.

Pending.

## Open questions

- Which existing project to use.
