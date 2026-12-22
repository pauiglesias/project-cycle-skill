# STATUS.md

The handoff document of the current version cycle: a quick, lightweight reference to the state of the project.

## The rule that matters most

**`STATUS.md` alone must be enough to know the state of the project and to continue it with a clear direction**, without browsing history and without exploring the code.

- When the user asks "what is the state of the project?", the answer comes from `STATUS.md`.
- If the project is handed over to another person or agent, they know from this file exactly what is being done in this cycle: where it comes from and why, what is done, what is in progress, what was decided and why, and what comes next.
- Every branch carries its own `STATUS.md`. Switching to a branch gives the full picture of that branch's cycle.

Judge every update against this rule. If a newcomer could not continue the work with what is written here, the file is incomplete.

## Scope

- It describes **the current cycle**, not the whole project. It accumulates during the cycle and is reset when the cycle ends (see "On `main`" below).
- History before the cycle lives in `CHANGELOG.md`, intention in `ROADMAP.md`, deploys in `RELEASES.md`. Point to them; do not copy them.
- **Lightweight**: one line per item, schematic, grouped when possible. The whole file should be readable in about a minute.

## Structure

```markdown
# Status

- **Version:** 1.2.0 (released 2026-12-10)
- **Phase:** developing
- **Branch:** 1.3.0-email-digest
- **From:** main at v1.2.0
- **Target:** [1.3.0] in ROADMAP.md
- **Updated:** 2026-12-21

## Now
- Email template

## Done in this cycle
- Digest scheduler and sending
- Frequency setting in the settings page

## Decisions
- Reuse the existing mailer, no queue: volume is low
- Weekly by default, daily as an option

## Blockers
- None

## Next step
- Finish the template, test with real data, then close 1.3.0

## Previous
- 1.2.0 shipped CSV export; users asked to get reports without logging in
- This cycle adds a periodic email digest instead of a public reports page
```

## Fields

- **Version:** the last released version (the top of `CHANGELOG.md`) and its date. Before the first release, write `0.0.0 (unreleased)`. This field never shows the version in development; that one is in **Target**.
- **Phase:** one of these values, which map to the cycle in `cycle.md`:

  | Phase | Meaning |
  |---|---|
  | `idle` | On `main`, no version open |
  | `developing` | A version branch is open and work is ongoing |
  | `closed` | Changelog written, waiting for deploy |
  | `deployed` | Deployed, waiting for verification and release |

- **Branch:** the open version branch, or `main`.
- **From:** where this branch was created: `main at vX.Y.Z`, or `main at <short commit>` before the first release. For an alternative attempt, also name the attempt it replaces: `main at v1.2.0, replaces 1.3.0-email-digest`. Written once, at `start`. On `main`, `—`.
- **Target:** the roadmap version being worked on, or `—`.
- **Updated:** the date of this snapshot.
- **Now:** what is in progress at this moment.
- **Done in this cycle:** what is finished in this branch, from the user's point of view. At `close`, this is the raw material for the `CHANGELOG.md` entry.
- **Decisions:** what was decided in this cycle and why, one line each. Include what was tried and abandoned when it explains the direction taken.
- **Blockers:** what prevents progress, or `None`.
- **Next step:** the concrete next action, so that whoever continues knows where to start.
- **Previous:** where this cycle comes from and why it exists, in two to four lines: what there was before, what need or problem led to this version, and the direction chosen. **From** says where the branch was created; **Previous** says why. It is the last section: context to read once, after the current state. Written at `start`, from the roadmap entry, its spec or the user's words, and kept for the whole cycle. In an alternative attempt, also say why the previous attempt did not work.

All prose goes in the project language.

## When to propose updates

The agent proposes updates; it does not wait to be asked. Propose them at natural points, grouping what is pending into one proposal:

- at every phase change of the cycle (start, close, deploy, release);
- when a task is finished: add it to **Done** and refresh **Now** and **Next step**;
- when something is decided or abandoned: add it to **Decisions**;
- when a blocker appears or disappears;
- when the user is about to stop, switch branch or hand over, if anything is not yet written down.

As always, show the change and apply it only after approval.

## Branches and conflicts

- **The current branch always wins.** When `STATUS.md` conflicts in a merge (for example when bringing a hotfix from `main` into an open branch), keep the current branch's version. Add the merge to **Decisions** if it matters (`Merged main with hotfix 1.2.1`).
- **`STATUS.md` travels with its branch only if it is committed.** Before switching branch, if `STATUS.md` has uncommitted changes, warn the user. Do not commit on your own.
- **Alternative attempts** (`-2`, `-3`) start from `main` with their own cycle: `From` names the attempt they replace. When an attempt is discarded, propose adding the reason to its `STATUS.md` (**Phase** stays, **Decisions** gets `Attempt discarded: <reason>`), so whoever returns to that branch understands why it was abandoned.

## On `main`

`main` is the delicate place: every version branch starts from its `STATUS.md`, and every release merges into it.

- **On `main`, `STATUS.md` only changes at `init` and at `release`.** While a version branch is open, do not edit it on `main`; it would conflict with the branch.
- **At `release`**, the merge brings the branch's `STATUS.md` to `main`. In the merge, the branch's version wins. The tag `vX.Y.Z` therefore keeps the full status of the cycle that produced it.
- **Right after the tag**, propose resetting `STATUS.md` on `main` to `idle`. This is a documentation-only change and does not consume a version:

  ```markdown
  # Status

  - **Version:** 1.3.0 (released 2026-12-28)
  - **Phase:** idle
  - **Branch:** main
  - **From:** —
  - **Target:** [1.4.0] in ROADMAP.md
  - **Updated:** 2026-12-28

  ## Last cycle
  - 1.3.0 in branch 1.3.0-email-digest (kept), tag v1.3.0

  ## Next step
  - Start 1.4.0
  ```

  The detail of the cycle is not lost: it stays in the kept branch and in the tag.

## Mode `status` (read-only)

1. Read `STATUS.md` first: it is the answer. Then read the top of `CHANGELOG.md`, the nearest non-shipped block of `ROADMAP.md` and the latest rows of `RELEASES.md`, only to complete or cross-check it.
2. Check consistency with reality, without changing anything:
   - the current branch, read with git following the project's rules: it must match **Branch**;
   - the version in the version files;
   - whether the latest changelog version has its roadmap line;
   - whether `STATUS.md` has uncommitted changes.
3. Report where the project is: what is done, what is in progress, the decisions, the next step, the latest deploy per environment, and any inconsistency found.
4. If `STATUS.md` is outdated or incomplete against the rule above, propose the update. Do not write it without approval.
