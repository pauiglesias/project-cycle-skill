# Version cycle

The steps from an intention in the roadmap to a tagged release on `main`. Each numbered step needs the user's approval before you run it.

## Naming

- **Branch:** `X.Y.Z-slug`. The slug is lowercase ASCII without accents, words separated by hyphens, and descriptive (2-4 words). Example: `1.0.3-login-fix`.
- **Alternative attempts:** if a branch does not convince the user, a new one is created from `main` with a numeric suffix: `1.0.3-login-fix-2`, `-3`… These are alternatives, not parallel branches: only one reaches `main`. Discarded attempts are **kept**, never deleted. Each attempt has its own `STATUS.md`. When one is discarded, propose writing the reason in it.
- **Tag:** `vX.Y.Z`, annotated, on the merge commit in `main`.

## Steps

### 1. Intention (mode `plan`)

The work exists as an item in `ROADMAP.md` under a target version. A spec in `docs/spec/` may describe it, but a spec alone commits nothing. The target version lives only in the roadmap.

### 2. Start (mode `start`)

1. Confirm the version number with the user (`references/versioning.md`). It is normally the first `planned` version in the roadmap.
2. Create the branch `X.Y.Z-slug` from `main` (`references/git.md`).
3. Bump the version in **every** file listed under "Version files" in the project instructions. Show the list of edits before applying them.
4. Mark the version `in progress` in `ROADMAP.md`.
5. Start the branch's `STATUS.md` for the new cycle: phase `developing`, branch, **From** (`main at vX.Y.Z`), target version, **Previous** (why this cycle exists, asking the user if the roadmap and specs do not say it), empty **Done** and **Decisions** (`references/status.md`).

### 3. Develop and test

Work happens in the version branch. Fixes found during the cycle are made **in this same branch**, never on `main`, and they do not change the version number.

Keep `STATUS.md` current as work progresses: propose adding finished tasks, decisions and blockers at natural points (`references/status.md`).

### 4. Close (mode `close`)

Propose it once development and testing are finished. The three edits below are separate items, to approve all at once or one by one.

1. Write the `CHANGELOG.md` entry from what was actually done, starting from **Done in this cycle** in `STATUS.md` (`references/changelog.md`).
2. Collapse the version in `ROADMAP.md` to its `shipped` line, keeping only the deviations (`references/roadmap.md`).
3. Update `STATUS.md`: phase `closed`, next step `deploy`.

### 5. Deploy

The user deploys, or you deploy only with explicit approval and following project instructions. There may be several deploys (staging, then production, redeploys).

For each deploy, propose these as separate items, to approve all at once or one by one:

- a row in `RELEASES.md` (`references/releases.md`);
- after the production deploy, `STATUS.md` with phase `deployed`.

Propose the release only after the user confirms that everything is deployed, correct and tested.

### 6. Release (mode `release`)

1. Check that the tree is clean and that the branch is the chosen one (`references/git.md`).
2. Switch to `main` and merge with `--no-ff`. If `STATUS.md` conflicts, the branch's version wins.
3. Create the annotated tag `vX.Y.Z` on the merge commit.
4. If the release date (the merge to `main`) differs from the date written at close, propose fixing it in `CHANGELOG.md` and `ROADMAP.md`. `RELEASES.md` plays no part in this date.
5. Propose resetting `STATUS.md` on `main` to `idle`: current version `X.Y.Z`, a **Last cycle** pointer to the kept branch and the tag, next step = next `planned` version in the roadmap (`references/status.md`, "On `main`").
6. Keep the branch.

## Hotfixes

- **A bug in the version being developed:** fix it in the open branch. No new version, no extra step.
- **An urgent bug in production while nothing else is open:** it is a normal cycle with a patch bump (`X.Y.Z+1-slug` from `main`). If the roadmap has no block for that version, insert one in its ordered position.
- **An urgent bug in production while another version branch is open:**
  1. Run the patch cycle from `main` as above, through release.
  2. Then propose merging `main` into the open branch so that it carries the fix. Expect conflicts in the version files and in `STATUS.md`: the open branch keeps its own version number and its own `STATUS.md`. Note the merge in its **Decisions**.
  3. Ask before renumbering the open version. A pending `1.3.0` stays `1.3.0` after a `1.2.1` hotfix.

## What does not consume a version

Changes only to documentation, specs, `ROADMAP.md`, `STATUS.md`, `RELEASES.md`, `AGENTS.md` or `CLAUDE.md` do not consume a version. They go directly to `main` or inside the active branch, following the project's commit rules.
