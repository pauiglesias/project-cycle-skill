# ROADMAP.md

The future: what is intended, from the present onwards. It is a faithful record of the intention, and it stays that way after the version ships. What was actually done is told by `CHANGELOG.md`. The two share a similar format, but they are independent: they may differ, and neither is adjusted to match the other.

```
CHANGELOG.md   ↑ past     (top = most recent, going down = older)
STATUS.md      ● present
ROADMAP.md     ↓ future   (top = nearest, going down = further away)
```

## Structure

```markdown
# Roadmap

## [1.2.0] - shipped
### Add
- CSV export - note: shipped without column selection
- Bulk edit - postponed → 1.4.0
### Fix
- Timezone in alerts

## [1.3.0] - in progress
### Add
- Email digest - spec: docs/specs/email-digest.md
### Fix
- Slow dashboard query

## [1.4.0] - planned
### Add
- Bulk edit
### Remove
- Legacy importer - discarded: still used by client X

## [Unscheduled]
- Multi-language UI
- Replace the hand-made CSV parser - debt: fails with files over 10 MB
- Public API - discarded: out of scope
```

## Rules

- **Flat and sequential.** Version blocks are in ascending semver order. `[Unscheduled]` is always last and is the only block without a version.
- **Sections**, in this order and in English: `Add`, `Change`, `Deprecate`, `Remove`, `Fix`, `Security`. They are the imperative of the changelog's `Added`, `Changed`… `[Unscheduled]` has no sections: it is a flat list of ideas.
- **Entries are short and schematic**: one line, in the imperative, in the project language. Use an optional ` - spec: <path>` to link a spec.
- **Nothing is moved, deleted or reworded to fit what happened.** This includes shipped versions: their blocks keep every entry. Only the state in the heading changes, and marks are added at the end of entries. New entries and new version blocks are inserted in their ordered position.

## Version states

These go in the block heading, after ` - `:

| State | Meaning |
|---|---|
| `planned` | Intended, not started |
| `in progress` | Its branch exists |
| `shipped` | Set at `close`, provisional until the release. The date is in `CHANGELOG.md`. |
| `discarded: <reason>` | Will not be done; the block stays |
| `renumbered → X.Y.Z` | Its content continues under another version |

## Item marks

These go at the end of an entry, after ` - `. They are optional and can be added at any time, also after the version ships. An entry without a mark is simply what was intended: in a `shipped` block it does not claim that it was done. The marks stay in English; the text after them goes in the project language (`debt: falla con archivos de más de 10 MB`).

| Mark | Meaning |
|---|---|
| `postponed → X.Y.Z` | Moved to another version, or `→ Unscheduled`. Also add the entry to the destination block. |
| `discarded: <reason>` | Will not be done. Always give a reason, even a short one. |
| `note: <text>` | A short remark, such as how the result differed from the intention |
| `debt: <cost>` | Technical debt: what fails, slows down or gets blocked until it is solved. It goes before any other mark, and is copied with the entry when it moves to another version. |

## Technical debt

Debt is an entry like any other, with the `debt:` mark. It normally starts in `[Unscheduled]` and is scheduled into a version like the rest.

- **Who proposes it:** the user or the agent. The agent proposes it when it takes a shortcut itself, or when it finds existing debt that affects the task at hand. It does not go looking for more. As it is a proposal, it is written after approval, unless the user asked for it.
- **Only with a concrete cost.** If nobody can say what it causes, it is not debt: do not add it.
- **When it is solved**, the changelog says so (`changelog.md`). The roadmap entry is not removed or changed. If it was solved while still in `[Unscheduled]`, the user may want a `note: solved in X.Y.Z`, so that it does not look pending: offer it once, it is optional.
- **"What technical debt do we have?"**: list the `debt:` entries that are still pending, leaving out the discarded ones and those the changelog says were solved.

## When a version closes

At `close`, change the state in the block's heading to `shipped`. The entries stay as they were written.

If some entries were clearly not done, name them and offer once to mark them `postponed` or `discarded`, so that postponed work also appears in its new version. The user may decline or do it later: it does not hold up the close.

Do not add entries for work that was done without being planned. A version that was never planned (an urgent hotfix, say) needs no block here.

## Planning operations (mode `plan`)

- **Add an idea:** append it to `[Unscheduled]`, unless the user gives a target version. Propose it also when the user mentions work for later in passing. Do not add ideas of your own, except technical debt (see above).
- **Schedule:** mark the entry `postponed → X.Y.Z` in `[Unscheduled]` and add it to the version block, creating the block if needed in its ordered position, with state `planned`.
- **Retarget:** use `postponed → X.Y.Z` and add the entry to the destination.
- **Discard:** use `discarded: <reason>`.
- **Shipped blocks are history.** Never add, schedule or retarget entries into a `shipped` block. Adding marks to its entries is fine.
- **Link a spec:** use ` - spec: <path>`. A spec can exist without a roadmap entry; it becomes intent only when it is added here.

When the user asks for one of these operations, apply it without asking for confirmation and show the resulting lines. If the user asks for your opinion, or the change is your own proposal, show the lines first and wait for approval.
