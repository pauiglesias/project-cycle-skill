# STATUS.md

The present: a snapshot of where the project is right now. It is overwritten, not accumulated. History lives in `CHANGELOG.md` and intention in `ROADMAP.md`. Do not repeat their content; point to them.

## Structure

```markdown
# Status

- **Version:** 1.2.0 (released 2026-12-10)
- **Phase:** developing
- **Branch:** 1.3.0-email-digest
- **Target:** [1.3.0] in ROADMAP.md
- **Updated:** 2026-12-21

## Now
- Email digest: sending works, template pending

## Blockers
- None

## Next step
- Finish the template, then close 1.3.0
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
- **Target:** the roadmap version being worked on, or `—`.
- **Updated:** the date of this snapshot.
- **Now / Blockers / Next step:** a few schematic lines each, in the project language.

## Mode `status` (read-only)

1. Read `STATUS.md`, the top of `CHANGELOG.md`, the nearest non-shipped block of `ROADMAP.md` and the latest rows of `RELEASES.md`.
2. Check consistency with reality, without changing anything:
   - the current branch, read with git following the project's rules;
   - the version in the version files;
   - whether the latest changelog version has its roadmap line.
3. Report: where the project is, the latest deploy per environment, any inconsistency found, any file update left pending, and the proposed next step.
4. If `STATUS.md` is outdated, propose the updated snapshot. Do not write it without approval.

## When to update

Propose an update at every phase change of the cycle (start, close, deploy, release), or when the user asks. Do not copy the deploy log here; `RELEASES.md` holds it.
