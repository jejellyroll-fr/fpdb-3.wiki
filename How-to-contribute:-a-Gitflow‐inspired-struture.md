# Branches and releases

A Gitflow-inspired structure, for better collaboration.

![One of the application surfaces covered by contributor tests](Images/hand-replayer.png)

## Branches

| Branch | Created from | Merged into | Holds |
|---|---|---|---|
| `main` | — | — | Stable, production-ready code. Releases are cut from it. |
| `development` | — | — | The integration branch. Everything else derives from it. |
| `feature/xxxx` | `development` | `development` | New work, once complete |
| `bugfix/xxxx` | `development` | `development` | Non-critical fixes |
| `hotfix/xxxx` | `main` | `main` **and** `development` | Critical production fixes |
| `release/xxxx` | `development` | `main` | Final tests and adjustments before a release |

The one to remember: **a hotfix goes back into both branches.** Merging it only
into `main` means the next release from `development` reintroduces the bug.

## Sending a change

1. Branch from `development`.
2. Make the change, with tests.
3. `make lint && make format && make test` before pushing.
4. Open a pull request against `development`.

Parser behaviour is locked by a golden-master corpus, so a change to a converter
is expected to come with a fixture — see [[Adding a room parser|Adding-a-room-parser]].

## Cutting a release

### 1. Bump the version — in three places

The version is written independently in three files, and **all three have to
move**:

| File | Field |
|---|---|
| `pyproject.toml` | `[project] version` |
| `pyproject.toml` | the second `version` further down the file |
| `fpdb_3_legacy/__init__.py` | `__version__` |

Then refresh the lockfile so `uv.lock` records the new version too.

A release where these disagree produces binaries that report the wrong version,
which is only discovered later, in a bug report.

### 2. Prepare the branch

Cut `release/x.y.z` from `development`, commit the bump (`chore(release):
prepare x.y.z`), and merge into `main` once it is verified. Keep `main` and
`development` in sync afterwards — the release commit has to exist on both.

### 3. Tag and publish

Tags are **`v`-prefixed**: `v3.6.0`, not `3.6.0`.

Publishing the GitHub release is what builds the binaries. CI runs on
`release: published`, builds PyInstaller and PyOxidizer distributions for Linux
x64, macOS ARM64 and Windows x64, and uploads them to the release with
`gh release upload --clobber`.

So: **create the release as a draft, then publish it.** Nothing is attached until
the publish event fires.

### 4. Write the release notes

Add a wiki page for the version, following
[[Release notes 3.6.0|Release-notes-3.6.0]], and update:

- the version stated on [[Home]],
- any row in [[Compatibility online Rooms|Compatibility-online-Rooms]] the
  release changes,
- [PARSER_SUPPORT.md](https://github.com/jejellyroll-fr/fpdb-3/blob/development/PARSER_SUPPORT.md)
  if a converter changed tier.

## What CI checks

`.github/workflows/ci.yml` runs on pushes and pull requests to `bigbang`, `main`
and `development`, on published releases, and on demand.

| Job | Checks |
|---|---|
| `quality` | Lint, formatting, types |
| `test` | The main suite |
| `native` | The native equity engine builds |
| `coverage` | Coverage against the tracked floors — it may rise, it may not fall |
| `database-integration` | The PostgreSQL and MySQL backends, not just SQLite |
| `interposer` | |
| `build`, `build-pyoxidizer` | The distributions, on all three platforms |

Coverage is a **ratchet**: floors are recorded in `coverage-baseline.json` and
re-seeded with `--update` only when a change genuinely raises them. An entry
leaves the baseline upwards, never downwards.

## Commit messages

Conventional commits: `feat(scope):`, `fix(scope):`, `test(scope):`,
`chore(scope):`, `style(ci):`. The scope is the area — `hud`, `winamax`,
`replayer`, `ci`.

The body is where the reasoning goes. The history of this project is used as
documentation; a commit that says *what* without *why* has thrown away the part
that was hard to reconstruct.
