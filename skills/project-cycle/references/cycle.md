# Version cycle

The steps from an intention in the roadmap to a tagged release on the stable branch. Each numbered step needs the user's approval before you run it.

`main` in this skill means the project's stable branch: `main` by default, or the one set under "Stable branch" in the project instructions.

## Prerequisites and scope

- The branch, merge and tag steps need a git repository with at least one commit on the stable branch. Without git, only the project files are maintained, and `start`, `release`, `hotfix` and `renumber` are unavailable (`init.md`).
- One versioned project per repository, with a single release line: versions are released in ascending order. Monorepos with independently versioned projects, and maintenance of older release lines, are out of scope.

## Naming

- **Branch:** `X.Y.Z-slug`. The slug is lowercase ASCII without accents, words separated by hyphens, and descriptive (2-4 words). Example: `1.0.3-login-fix`.
- **Alternative attempts:** if a branch does not convince the user, a new one is created from `main` with a numeric suffix: `1.0.3-login-fix-2`, `-3`… These are alternatives, not parallel branches: only one reaches `main`. Discarded attempts are **kept**, never deleted. When one is discarded, propose setting its `STATUS.md` phase to `discarded` with the reason.
- **Tag:** `vX.Y.Z`, annotated, on the merge commit in `main`. Prerelease tags are the exception (`versioning.md`).

## Steps

### 1. Intention (mode `plan`)

The work exists as an item in `ROADMAP.md` under a target version. A spec in `docs/specs/` may describe it, but a spec alone commits nothing. The target version lives only in the roadmap.

### 2. Start (mode `start`)

1. Confirm the version number with the user (`versioning.md`). It is normally the first `planned` version in the roadmap. Check that it is free: no tag `vX.Y.Z` and no other branch `X.Y.Z-*` apart from this cycle's own attempts.
2. Create the branch `X.Y.Z-slug` from `main` (`git.md`).
3. Bump the version in **every** file listed under "Version files" in the project instructions. Show the list of edits before applying them.
4. Mark the version `in progress` in `ROADMAP.md`, if it has a block there.
5. Start the branch's `STATUS.md` for the new cycle (`status.md`): version `X.Y.Z (unreleased)`, phase `developing`, branch, **From** (`main at vX.Y.Z`), **Previous** (why this cycle exists, asking the user if the roadmap and specs do not say it), empty **Done** and **Decisions**.

### 3. Develop and test

Work happens in the version branch. Fixes found during the cycle are made **in this same branch**, never on `main`, and they do not change the version number.

Keep `STATUS.md` current as work progresses: add finished tasks, decisions and blockers at natural points, without asking but always telling the user what changed (`status.md`).

### 4. Close (mode `close`)

Propose it once development and testing are finished. The three edits below are separate items, to approve all at once or one by one.

1. Write the `CHANGELOG.md` entry from what was actually done, starting from **Done in this cycle** in `STATUS.md`, and mention any technical debt from the roadmap or from `STATUS.md` that was solved (`changelog.md`). Its date is provisional until release.
2. Mark the version `shipped` in the heading of its `ROADMAP.md` block, if it has one, keeping all its entries. Offer to mark those that were not done. If **Decisions** in `STATUS.md` holds `debt:` entries that are still pending and are not in the roadmap, propose adding them to `[Unscheduled]`, because `STATUS.md` is reset at release (`roadmap.md`).
3. Update `STATUS.md`: phase `closed`, next step: verification.

Set the phase to `closed` only once the changelog edit is applied. If the user skips it, keep the phase `developing` and add the pending edit to **Blockers**, so that the next session does not continue from an incomplete close.

**Close is provisional.** Until the release, everything written at close lives only in the branch. If verification fails or more work is needed, **reopen**: propose phase `developing`, edit the changelog block in place, set the roadmap block back to `in progress`, and note the reopening in **Decisions**. If the version is abandoned, mark it `discarded: <reason>` in `ROADMAP.md`, remove its changelog block, and set the branch's phase to `discarded`.

### 5. Verify (mode `deploy`)

The version is verified before it is released. How depends on the project:

- **With deploy environments** (an "Environments" section in the project instructions): the user deploys, or you deploy only with explicit approval and following project instructions. There may be several deploys (staging, then production, redeploys). For each deploy that **has happened**, propose a row in `RELEASES.md` with the deployed commit (`releases.md`).
- **Without deploy environments** (libraries, packages, skills), or when the user prefers not to deploy this version: the user verifies it their own way (tests, review, a trial install) and confirms it.

When the user confirms that the version works, propose phase `verified at <short commit>` in `STATUS.md`. That commit is what the release will merge and tag.

- **Failed or partial deploy, or rollback:** log it in `RELEASES.md` with a note. The phase stays `closed`, or goes back from `verified` to `closed`, with the problem under **Blockers**. Fixing it means reopening (step 4).
- **Publications** (npm, Composer, PyPI, the repository itself…): they normally happen after the release, from the tag. Log them in `RELEASES.md` once the user confirms them. They do not change the phase.

### 6. Release (mode `release`)

Propose it only in phase `verified`. Every sub-step first checks whether it is already done, so an interrupted release can be resumed by running `release` again.

1. **Checks** (`git.md`):
   - the tree is clean and the branch is the chosen one, not a discarded attempt;
   - the tag `vX.Y.Z` does not exist yet, or already points to this release's merge commit (resume);
   - the branch head is the verified commit, or differs from it only in the project files (`STATUS.md`, `CHANGELOG.md`, `ROADMAP.md`, `RELEASES.md`). Otherwise the code changed after verification: stop and go back to step 5;
   - if another version branch with a lower number is still open, warn: releases go in ascending order;
   - in projects with environments, ask once whether any deploy of this version is missing from `RELEASES.md`. If not, write nothing.
2. **Finalize in the branch**, so that the tag carries final documents. Separate items:
   - the release date in the `CHANGELOG.md` heading;
   - `STATUS.md`: version `X.Y.Z (released YYYY-MM-DD)`, phase `released`.

   These edits must be committed before the merge. Say so and wait, following the project's commit rules.
3. **Merge:** switch to `main` and merge with `--no-ff`. When asking for approval, say explicitly that this creates a merge commit. If the branch is already merged into `main`, skip this. On conflicts, see `git.md`.
4. **Tag:** create the annotated tag `vX.Y.Z` on the merge commit. If it already exists there, skip this.
5. **Reset `STATUS.md` on `main`** to `idle` (`status.md`, "On `main`").
6. **Keep the branch.** If other version branches are open, propose merging `main` into them so they carry this release, and verifying them again before their own release.

## Hotfixes

- **A bug in the version being developed:** fix it in the open branch. No new version, no extra step.
- **An urgent bug in production while nothing else is open:** it is a normal cycle with a patch bump (`X.Y.Z+1-slug` from `main`). It does not need a block in the roadmap.
- **An urgent bug in production while another version branch is open:**
  1. Run the patch cycle from `main` as above, through release. The hotfix takes the next free version number.
  2. Then propose merging `main` into the open branch so that it carries the fix (conflicts: `git.md`). Note the merge in its **Decisions**.
  3. If the open branch's number is now taken or no longer above the released one (an open `1.2.1-improvements` after a `1.2.1` hotfix), propose renumbering it. Otherwise it keeps its number: a pending `1.3.0` stays `1.3.0` after a `1.2.1` hotfix.

## Renumbering (mode `renumber`)

When an open version must change its number (a planned minor turns out to break compatibility, or a hotfix took its number):

1. In the current branch, propose `STATUS.md` phase `discarded` with the decision `Renumbered → X'.Y'.Z'`. It must be committed before the next step; say so and wait.
2. Create the branch `X'.Y'.Z'-slug` from the current branch (`git.md`). The old branch is kept.
3. Bump the version in every version file.
4. In `ROADMAP.md`, if the version has a block, mark it `renumbered → X'.Y'.Z'`, keeping its entries, and add the new block, with the pending entries, in its ordered position.
5. In the new branch's `STATUS.md`: the new version, the phase it had before renumbering, **From** `renumbered from X.Y.Z-slug`. Keep **Done**, **Decisions** and **Previous**, and add the renumbering to **Decisions**.

## Several open version branches

They are allowed, with these rules:

- they are released in ascending version order;
- after each release, `main` is merged into the remaining open branches, which must then be verified again;
- `status` on `main` lists them (`status.md`).

## What does not consume a version

Changes only to documentation, specs, `ROADMAP.md`, `STATUS.md`, `RELEASES.md`, `AGENTS.md`, `CLAUDE.md` or `GEMINI.md` do not consume a version. They go inside the active branch or, when no cycle is open, directly to `main`, following the project's commit rules.
