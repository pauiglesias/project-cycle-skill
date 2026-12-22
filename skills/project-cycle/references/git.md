# Git in the cycle

This skill only carries the git rules the version cycle cannot do without. Everything else (commit policy, staging, history browsing, message style, attribution) belongs to the project's instructions in `AGENTS.md`/`CLAUDE.md`.

**Precedence:** if the project defines how to invoke git (for example `git -C <dir>`, or a mandatory `-- .` suffix on read commands), adapt every command below to those rules.

`main` below means the project's stable branch (`cycle.md`).

## Authorized operations

Run these only in their cycle step and after the user approves that step:

```sh
git switch -c X.Y.Z-slug main                # start: create the version branch
git switch -c X'.Y'.Z'-slug                  # renumber: new branch from the current one
git switch main                              # release: go to main
git merge --no-ff X.Y.Z-slug -m "Merge X.Y.Z-slug"   # creates a merge commit: say so when asking
git tag -a vX.Y.Z -m "vX.Y.Z"                # on the merge commit
git tag -a vX.Y.Z-rc.N <commit> -m "vX.Y.Z-rc.N"     # prerelease, on the verified commit of the branch
git merge main                               # bring a release into an open branch (creates a merge commit)
git merge --abort                            # give up a conflicted merge
git init                                     # init only, in a project without git
```

## Read-only checks

The cycle steps need a few read-only checks. They are used only to decide whether a step can go on, not to explore history:

- current branch, `status`, list of branches and tags;
- whether a branch is already merged: `git merge-base --is-ancestor X.Y.Z-slug main`;
- which version branches are not merged yet: `git branch --no-merged main`;
- the commit a ref points to: `git rev-parse --short <ref>`;
- which files changed since the verified commit: `git diff --name-only <commit> HEAD`;
- which files git ignores: `git check-ignore <files>` prints only the ignored ones, and nothing if there are none. For those, `git check-ignore -v <file>` shows the rule and where it is (a `.gitignore`, `.git/info/exclude` or the user's global file).

If the project's rules forbid any of these, ask the user to run them or to confirm the answer.

## Mandatory checks

Before `switch`, `merge` or `tag`:

1. **Clean tree.** These operations affect the whole repository, so check the status of the whole repository, even if the project usually restricts git read commands to a subdirectory. The status is used only to decide whether to continue, not to explore. If there are pending changes, stop, report them, and wait for the user's instructions.
2. **Right branch.** The branch to merge is the one the user chose, not a discarded attempt. Name it explicitly when asking for approval.
3. **Right place for the tag.** The tag goes on the merge commit in `main`, right after the merge. If the tag already exists elsewhere, stop and report it.

Before any branch switch, even outside these steps: if `STATUS.md` has uncommitted changes, warn the user that they will not stay with their branch. Do not commit on your own.

## Merge conflicts

Do not take one side of a project file wholesale: it can drop valid records. Resolve each file by its meaning, show the resolution, and apply it after approval:

| File | Resolution |
|---|---|
| `STATUS.md` | The current branch's version wins. At release, the version branch's wins over `main`'s. |
| `CHANGELOG.md` | Keep the version blocks of both sides, in their order. |
| `RELEASES.md` | Keep the rows of both sides, ordered by date. |
| `ROADMAP.md` | Keep the blocks and marks of both sides. If the same entry has different marks, ask. |
| Version files | The current branch keeps its own version number. |
| Code | Show the conflict and ask; never guess. |

Once resolved, finishing the merge creates its commit: say so and wait for approval. If the user prefers to give up, `git merge --abort` returns to the state before the merge.

## Never, unless the user explicitly asks

- Commit on your own. If a step leaves changes uncommitted (version bump, changelog, finalized documents), say so and wait. If the project's rules allow proposing commits, you may propose one.
- Push branches or tags.
- Delete branches, including discarded attempts.
- Rewrite history: `rebase`, `reset`, `commit --amend` on shared commits, `--force`.
- Add attribution trailers to merge or tag messages, unless the project's rules ask for them.

Commit messages, when the user asks for a commit, follow the project's rules. Use `-m` flags; avoid heredocs and command substitution.
