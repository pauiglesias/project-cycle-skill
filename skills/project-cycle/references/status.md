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
- History before the cycle lives in `CHANGELOG.md`, intention in `ROADMAP.md`, deploys and publications in `RELEASES.md`. Do not copy them.
- **No contract with `ROADMAP.md`.** A cycle can drift from the plan: unplanned work, blockers, changes of direction. `STATUS.md` records what actually happens in the branch and is never kept in sync with the roadmap.
- **Lightweight**: one line per item, schematic, grouped when possible. The whole file should be readable in about a minute.

## Structure

```markdown
# Status

- **Version:** 1.3.0 (unreleased)
- **Phase:** developing
- **Branch:** 1.3.0-email-digest
- **From:** main at v1.2.0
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

- **Version:** the version of the current branch, exactly as written in the version files, with its state: `(unreleased)` while the cycle is open, `(released YYYY-MM-DD)` once released (written in the release step, just before the merge, so the tag carries it). On `main`, the last released version, or `0.0.0 (unreleased)` before the first release. The previous released version is in **From**.
- **Phase:** one of these values, which map to the cycle in `cycle.md`:

  | Phase | Meaning |
  |---|---|
  | `idle` | The stable branch. Version branches may be open elsewhere: `status` lists them |
  | `developing` | Work is ongoing in this version branch |
  | `closed` | Changelog written (provisional), waiting for verification |
  | `verified at <short commit>` | Deployed where applicable and confirmed working; that commit is what the release tags |
  | `released` | Historical: this branch was merged and tagged. The cycle is over |
  | `discarded` | Historical: this attempt was abandoned or renumbered; the reason is in **Decisions** |

- **Branch:** the open version branch, or `main`.
- **From:** where this branch was created: `main at vX.Y.Z`, or `main at <short commit>` before the first release. For an alternative attempt, also name the attempt it replaces: `main at v1.2.0, replaces 1.3.0-email-digest`. Written once, at `start`. On `main`, `—`.
- **Updated:** the date of this snapshot.
- **Now:** what is in progress at this moment.
- **Done in this cycle:** what is finished in this branch, from the user's point of view. At `close`, this is the raw material for the `CHANGELOG.md` entry.
- **Decisions:** what was decided in this cycle and why, one line each. Include what was tried and abandoned when it explains the direction taken.
- **Blockers:** what prevents progress, or `None`.
- **Next step:** the concrete next action, so that whoever continues knows where to start. It is either the next step of the cycle, something the user has decided, or a suggestion of the agent. A suggestion ends with `(proposed)`, until the user accepts it: `Test with real data (proposed)`.
- **Previous:** where this cycle comes from and why it exists, in two to four lines: what there was before, what need or problem led to this version, and the direction chosen. **From** says where the branch was created; **Previous** says why. It is the last section: context to read once, after the current state. Written at `start`, from the roadmap entry, its spec or the user's words, and kept for the whole cycle. In an alternative attempt, also say why the previous attempt did not work.

All prose goes in the project language.

## When to update it

The agent keeps the file current whenever there is a significant change; it does not wait to be asked. A change is significant when, without it, `STATUS.md` would no longer let someone else continue the cycle: something finished, decided, abandoned, blocked or unblocked, or a new direction. Typo fixes, small refactors and intermediate steps of a task are not significant.

**Without asking**, in a version branch in phase `developing`, at natural points and grouping what is pending into one edit:

- when a task is finished: add it to **Done** and refresh **Now** and **Next step**;
- when the user decides or abandons something: add it to **Decisions**;
- when technical debt is taken on or found: add it to **Decisions** with the same mark as in the roadmap (`CSV parser made by hand - debt: fails with files over 10 MB`). At `close` it is mentioned in the changelog if solved, or proposed for the roadmap if still pending;
- when a blocker appears or disappears;
- when the user is about to stop, switch branch or hand over, if anything is not yet written down.

**Always tell the user.** Right after the edit, say that `STATUS.md` has changed and what was added, changed or removed, in a line or two. Write only what has happened or what the user has decided, never your own suggestions. The one exception is **Next step**: you may suggest one, marked `(proposed)`, and say in the notice that it is your suggestion. Never replace a next step the user has decided with your own while it is still pending. If the user disagrees, correct it. This does not include committing.

**With approval**, showing the change first:

- every phase change of the cycle (start, close, reopening, verification, release, discard, renumber);
- the reset on `main`, and any other edit outside phase `developing`;
- rewriting or restructuring the file beyond recording progress.

This behavior must work even when the skill is not loaded, so `init` proposes the matching always-on rule for `AGENTS.md`, and bridge files (`CLAUDE.md`, `GEMINI.md`) for the agents that do not read it (see `assets/agents-snippet.md`).

## Branches and conflicts

- **The current branch always wins.** When `STATUS.md` conflicts in a merge (for example when bringing a hotfix from `main` into an open branch), keep the current branch's version. Add the merge to **Decisions** if it matters (`Merged main with hotfix 1.2.1`).
- **`STATUS.md` travels with its branch only if it is committed.** Before switching branch, if `STATUS.md` has uncommitted changes, warn the user. Do not commit on your own.
- **Alternative attempts** (`-2`, `-3`) start from `main` with their own cycle: `From` names the attempt they replace. When an attempt is discarded, propose phase `discarded` in its `STATUS.md` and `Attempt discarded: <reason>` in **Decisions**, so whoever returns to that branch knows it is not to be continued, and why.
- **Historical branches.** A branch in phase `released` or `discarded` is not a cycle to continue. Never propose its next step; point to the active cycles instead.

## On `main`

`main` is the delicate place: every version branch starts from its `STATUS.md`, and every release merges into it.

- **On `main`, `STATUS.md` only changes at `init` and at `release`.** While a version branch is open, do not edit it on `main`; it would conflict with the branch.
- **At `release`**, the branch's `STATUS.md` is first finalized in the branch (`released`, with the release date), then the merge brings it to `main`; in the merge, the branch's version wins. The tag `vX.Y.Z` therefore keeps the full, final status of the cycle that produced it, and the kept branch reads as historical.
- **Right after the tag**, propose resetting `STATUS.md` on `main` to `idle`. This is a documentation-only change and does not consume a version:

  ```markdown
  # Status

  - **Version:** 1.3.0 (released 2026-12-28)
  - **Phase:** idle
  - **Branch:** main
  - **From:** —
  - **Updated:** 2026-12-28

  ## Last cycle
  - 1.3.0 in branch 1.3.0-email-digest (kept), tag v1.3.0

  ## Next step
  - Start the next version planned in ROADMAP.md
  ```

  The detail of the cycle is not lost: it stays in the kept branch and in the tag.

## Mode `status` (read-only)

1. Read `STATUS.md`: it is the answer. Read the latest rows of `RELEASES.md`, if the project uses it, for the latest deploy or publication per environment. Read `ROADMAP.md` or `CHANGELOG.md` only if the user asks about the plan or the history.
2. Check consistency with reality, without changing anything:
   - the current branch, read with git following the project's rules: it must match **Branch**;
   - the version in the version files: it must match **Version**;
   - whether `STATUS.md` has uncommitted changes;
   - on `main`, the version branches not merged yet (`git.md`, "Read-only checks"): they are the open cycles.
3. Report where the project is: what is done, what is in progress, the decisions, the next step, the latest deploy or publication per environment, the **Updated** date (so the user can judge whether the snapshot is current), and any inconsistency found.
   - On `main`, list the open cycles: `idle` describes the stable branch, not the whole project.
   - On a `released` or `discarded` branch, say it is historical and name the active cycles.
4. If `STATUS.md` is outdated or incomplete against the rule above, propose the update. This mode is read-only: do not write it without approval.
