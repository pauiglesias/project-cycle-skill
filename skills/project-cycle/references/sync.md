# Sync

The user asks to bring the project files up to date, for example "update the docs", "update the project files" or "sync status". You guide the update. You do not decide what happened: anything that cannot be read from the repository is asked.

## Steps

1. **Gather reality, read-only:**
   - the current branch, following the project's git rules;
   - the project instructions, for rules that conflict with the skill (`init.md`, "Rules that conflict with the skill"). Report them before the files, as a separate item;
   - the version in every version file;
   - every version tag on the stable branch, and the version branches not merged yet;
   - the full list of versions and dates in `CHANGELOG.md`, not only the latest ones.
2. **Compare it with each file** and list what is outdated or missing:
   - **`STATUS.md`:** the header fields (version, phase, branch, from), and whether **Done**, **Decisions**, **Now** and **Next step** are enough for someone else to continue (`status.md`).
   - **`CHANGELOG.md`:** a released version (a tag on `main`) without its block; a block whose version has no tag.
   - **`ROADMAP.md`:** only the states in the headings: a block whose version is released but not `shipped`, or has an open branch but is not `in progress`. Do not compare its entries with the changelog, and do not ask for blocks of versions that were not planned.
   - **`RELEASES.md`:** a deploy or publication the user mentions that has no row. You cannot detect them; ask.
3. **Present one item per file**, in this order: `RELEASES.md`, `CHANGELOG.md`, `ROADMAP.md`, `STATUS.md`. Each item shows its proposed change. Files that are up to date are named as such.
4. **Ask how to proceed:** all at once, or one by one. In one by one, for each file the user can:
   - **approve:** apply it;
   - **edit:** adjust it and show it again;
   - **skip:** leave it pending and mention it again in the next `status`.
5. **Report** what was applied and what stays pending.

## Rules

- `CHANGELOG.md` and `ROADMAP.md` are independent. Never change one to match the other.
- `RELEASES.md` never changes the other files, and the other files never change it.
- Never write past history you cannot confirm. Dates, deploys and what was shipped come from the repository or from the user.
