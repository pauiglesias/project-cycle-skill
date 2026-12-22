# RELEASES.md

The deploy log: one row per manual deploy or publication that has happened, to any environment, newest first. It records what happened operationally. It is independent from `CHANGELOG.md` and `ROADMAP.md`: adding a row never changes them.

## Structure

```markdown
# Releases

| Date | Version | Environment | Ref | Note |
|---|---|---|---|---|
| 2026-12-10 18:42 +01:00 | 1.2.0 | production | 1.2.0-csv-export@a1b2c3d | |
| 2026-12-10 11:05 +01:00 | 1.2.0 | staging | 1.2.0-csv-export@a1b2c3d | |
| 2026-12-03 09:30 +01:00 | 1.1.0 | production | v1.1.0 | rollback after 1.1.1 failure |
```

## Columns

- **Date:** `YYYY-MM-DD HH:MM ±HH:MM`, the local time with its UTC offset.
- **Version:** the version that was deployed, as written in the version files.
- **Environment:** one of the project's environments (see "Environments" in the project instructions), in English and lowercase.
- **Ref:** exactly what was deployed. Before release, `branch@short-commit`: a branch moves, the commit does not, and it is what the release later checks against (`cycle.md`, step 6). After release, the tag `vX.Y.Z`. It also tells alternative attempts (`-2`, `-3`) apart.
- **Note:** optional and short, in the project language: a redeploy, a rollback, a partial deploy, a failure.

## Rules

- **Newest first, by the date of the event.** A new row normally goes right under the table header. A deploy logged late goes in its chronological position.
- **Append-only.** Never edit or delete past rows. To correct a mistake, add a row with a note.
- **Only what has happened.** A deploy the user is about to make is not logged until it is done and its outcome is known. Never log a planned or cancelled deploy.
- **Every manual deploy is a row**, including redeploys, failures and rollbacks. A rollback is a row with the version that was put back and the note `rollback`.
- **Time:** use the time the user gives. If the user says the deploy has just finished, take the current local time from the system clock and show it before writing. Never invent a time.
- **Do not edit other files from here.** After writing the row, the deploy may change the phase in `STATUS.md` (see `cycle.md`, step 5). Propose that change separately, as its own item, so the user can approve all at once or one by one.

## Projects without environments

If the project instructions have no "Environments" section, versions are verified without deploys (`cycle.md`, step 5) and `RELEASES.md` may stay empty. Publications made after the release (an npm or Composer package, a marketplace) can still be logged, with the tag as ref.

## Mode `deploy`

1. Confirm that the deploy has happened, and its outcome.
2. Ask for, or confirm, the environment, the version, the ref (`branch@short-commit`, read with git) and the time.
3. Show the row and write it after approval.
4. If the deploy is part of the cycle, propose the `STATUS.md` change separately: `verified at <short commit>` once the user confirms the version works, or a blocker if it failed (`cycle.md`, step 5).
