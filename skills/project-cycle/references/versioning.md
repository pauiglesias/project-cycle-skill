# Versioning

The project follows [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html): `MAJOR.MINOR.PATCH`.

## Choosing the increment

| Change | Increment | Example |
|---|---|---|
| Bug fix, no new functionality | patch | `1.0.2` → `1.0.3` |
| New functionality or improvement, backwards compatible | minor | `1.0.3` → `1.1.0` |
| Incompatible change (API, broken visible behavior) | major | `1.4.2` → `2.0.0` |
| Only documentation, specs or agent instructions | none | — |

- A minor bump resets patch to 0. A major bump resets minor and patch to 0.
- When a version mixes kinds of change, the largest one decides.
- If the work planned for a version turns out to need a larger increment (a planned minor that becomes breaking), tell the user and propose renumbering it (`cycle.md`, "Renumbering").

## Special cases

- **`0.y.z`**: initial development. Anything may change. Breaking changes bump minor, not major.
- **`1.0.0`**: the moment the project is declared stable and public. Propose it; never assume it.
- **Pre-releases**: `1.0.0-alpha`, `1.0.0-beta`, `1.0.0-rc.1`. Use them only if the user asks. They do not reach `main`, which only holds stable versions:
  - they live in the version branch, which keeps the base version in its name (`1.0.0-slug`);
  - each prerelease sets the full version in the version files (`1.0.0-rc.1`), is verified like a release, and is tagged `v1.0.0-rc.1` on its verified commit in the branch (`git.md`), with a `RELEASES.md` row if it is published or deployed;
  - successive prereleases (`-rc.2`…) continue in the same branch;
  - the final version sets `1.0.0` in the version files and follows the normal close, verify and release steps;
  - `CHANGELOG.md` and `ROADMAP.md` only record the final version.

## Vocabulary

The user may say "bump the patch", "do a minor bump", "sube la versión patch" or "haz un minor bump". These all mean the increments in the table above.
