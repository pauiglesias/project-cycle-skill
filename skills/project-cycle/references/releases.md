# RELEASES.md

The deploy log: one row per manual deploy, to any environment, newest first. It records what happened operationally. It is independent from `CHANGELOG.md` and `ROADMAP.md`: adding a row never changes them.

## Structure

```markdown
# Releases

| Date | Version | Environment | Ref | Note |
|---|---|---|---|---|
| 2026-12-10 18:42 +01:00 | 1.2.0 | production | 1.2.0-csv-export | |
| 2026-12-10 11:05 +01:00 | 1.2.0 | staging | 1.2.0-csv-export | |
| 2026-12-03 09:30 +01:00 | 1.1.0 | production | v1.1.0 | rollback after 1.1.1 failure |
```

## Columns

- **Date:** `YYYY-MM-DD HH:MM ±HH:MM`, the local time with its UTC offset.
- **Version:** the version that was deployed, as written in the version files.
- **Environment:** one of the project's environments (see "Environments" in the project instructions), in English and lowercase.
- **Ref:** what was deployed: the branch (before release) or the tag `vX.Y.Z` (after release). It tells alternative attempts (`-2`, `-3`) apart.
- **Note:** optional and short, in the project language: a redeploy, a rollback, a partial deploy, a failure.

## Rules

- **Newest first.** A new row goes right under the table header.
- **Append-only.** Never edit or delete past rows. To correct a mistake, add a row with a note.
- **Every manual deploy is a row**, including redeploys and rollbacks. A rollback is a row with the version that was put back and the note `rollback`.
- **Time:** use the time the user gives. If the user says the deploy is happening now, take the current local time from the system clock and show it before writing. Never invent a time.
- **Do not edit other files from here.** After writing the row, the deploy may change the phase in `STATUS.md` (see `cycle.md`, step 5). Propose that change separately, as its own item, so the user can approve all at once or one by one.

## Mode `deploy`

1. Ask for, or confirm, the environment, the version, the ref and the time.
2. Show the row and write it after approval.
3. If the deploy is part of the cycle (a production deploy of the open version), propose the `STATUS.md` update and the next step: verification, then `release`.
