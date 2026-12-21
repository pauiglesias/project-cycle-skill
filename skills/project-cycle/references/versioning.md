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
- If the work planned for a version turns out to need a larger increment (a planned minor that becomes breaking), tell the user and propose renumbering the version in the roadmap (`renumbered → X.Y.Z`).

## Special cases

- **`0.y.z`**: initial development. Anything may change. Breaking changes bump minor, not major.
- **`1.0.0`**: the moment the project is declared stable and public. Propose it; never assume it.
- **Pre-releases**: `1.0.0-alpha`, `1.0.0-beta`, `1.0.0-rc.1`. Use them only if the user asks. They go in the version files and in the tag, but the branch keeps the base version (`1.0.0-slug`).

## Vocabulary

The user may say "bump the patch", "do a minor bump", "sube la versión patch" or "haz un minor bump". These all mean the increments in the table above.
