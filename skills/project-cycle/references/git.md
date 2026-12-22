# Git in the cycle

This skill only carries the git rules the version cycle cannot do without. Everything else (commit policy, staging, history browsing, message style, attribution) belongs to the project's instructions in `AGENTS.md`/`CLAUDE.md`.

**Precedence:** if the project defines how to invoke git (for example `git -C <dir>`, or a mandatory `-- .` suffix on read commands), adapt every command below to those rules.

## Authorized operations

Run these only in their cycle step and after the user approves that step:

```sh
git switch -c X.Y.Z-slug main                # start: create the version branch
git switch main                              # release: go to main
git merge --no-ff X.Y.Z-slug -m "Merge X.Y.Z-slug"
git tag -a vX.Y.Z -m "vX.Y.Z"                # on the merge commit
git merge main                               # hotfix: bring a released fix into an open branch
```

Read-only commands needed to know where the project is are allowed when a step needs them: current branch, `status`, the list of branches and tags.

## Mandatory checks

Before `switch`, `merge` or `tag`:

1. **Clean tree.** These operations affect the whole repository, so check the status of the whole repository, even if the project usually restricts git read commands to a subdirectory. The status is used only to decide whether to continue, not to explore. If there are pending changes, stop, report them, and wait for the user's instructions.
2. **Right branch.** The branch to merge is the one the user chose, not a discarded alternative (`-2`, `-3`…). Name it explicitly when asking for approval.
3. **Right place for the tag.** The tag goes on the merge commit in `main`, right after the merge.

Before any branch switch, even outside these steps: if `STATUS.md` has uncommitted changes, warn the user that they will not stay with their branch. Do not commit on your own.

In merge conflicts on the project files, the current branch's `STATUS.md` wins. At release, the version branch's `STATUS.md` wins over `main`'s.

## Never, unless the user explicitly asks

- Commit on your own. If a step leaves changes uncommitted (version bump, changelog), say so and wait. If the project's rules allow proposing commits, you may propose one.
- Push branches or tags.
- Delete branches, including discarded attempts.
- Rewrite history: `rebase`, `reset`, `commit --amend` on shared commits, `--force`.
- Add attribution trailers to merge or tag messages, unless the project's rules ask for them.

Commit messages, when the user asks for a commit, follow the project's rules. Use `-m` flags; avoid heredocs and command substitution.
