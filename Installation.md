# Installation

Two ways in: a prebuilt binary that bundles its own Python, or an install from
source. The binary is the shorter road and is what most people want; installing
from source is what you need to follow `development`, to run the tests, or to
contribute.

![fpdb running with its dark theme and a populated report](Images/ring-player-stats.png)

## Requirements

| | |
|---|---|
| Operating system | Linux, macOS, Windows |
| Python (source install only) | 3.11+, 3.13 recommended |
| Build tools (source install only) | a C compiler and CMake — see [Native equity engine](#native-equity-engine) |
| HUD | X11 on Linux (see [[Linux, X11 and Wayland\|FPDB‐3-and-Different-Linux-Distributions,-X11-or-Wayland-Support-and-different-desktop-environment-(WIP)]]); native window support on macOS and Windows |

## Prebuilt binaries

Builds for **macOS (Apple Silicon)**, **Windows x64** and **Linux x64** are
attached to every
[release](https://github.com/jejellyroll-fr/fpdb-3/releases/latest). They embed
their own Python runtime, so there is nothing to install first.

Each platform ships two of them:

| Build | What it is |
|---|---|
| `fpdb-pyoxidizer-*` | A single embedded interpreter. The smaller download. |
| `fpdb-pyinstaller-*` | A directory distribution. |

> **On Windows, take the PyInstaller build.** The PyOxidizer one does not
> currently run.

### macOS: getting past Gatekeeper

The macOS builds ship an ad-hoc signed `fpdb.app`, which Gatekeeper assesses as
a unit — but they are **not** signed with a Developer ID and **not** notarized,
so a download through a browser arrives quarantined and will be refused. Move the
bundle out of `~/Downloads` and clear the attribute:

```bash
mv ~/Downloads/fpdb.app /Applications/
xattr -dr com.apple.quarantine /Applications/fpdb.app
```

Extracting the archive with `tar` rather than double-clicking it in Finder avoids
the quarantine flag being set in the first place. The full explanation, including
what each part of Gatekeeper is actually checking, is in
[docs/macos-gatekeeper.md](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/macos-gatekeeper.md).

## Installing from source

```bash
git clone https://github.com/jejellyroll-fr/fpdb-3.git
cd fpdb-3
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e .[test]
```

Or, considerably faster:

```bash
uv pip install -e .[test]
```

Optional extras, on top of the base install:

| Extra | For |
|---|---|
| `.[linux]` | Linux window detection (`xcffib`) |
| `.[windows]` | Windows window detection (`pywin32`) |
| `.[macos]` | macOS |
| `.[postgresql]` | PostgreSQL — already a base dependency, see [[Databases]] |
| `.[mysql]` | MySQL / MariaDB (`mysqlclient`) |
| `.[test]` | The test suite, ruff and mypy |
| `.[build]` | Producing the binaries yourself (PyInstaller) |

### Native equity engine

Equity calculations — the all-in-or-fold analyses and the replayer's EV readouts
— run on
[pypoker-eval](https://github.com/jejellyroll-fr/poker-eval), a C extension. It
is a **required** dependency pinned to `v1.2.0`, and pip builds it from source
during the install above. That is why a C compiler and CMake are prerequisites,
and it is the most common reason a source install fails on a fresh machine.

Install them first if `pip install` stops on a build error:

```bash
# Debian / Ubuntu
sudo apt install build-essential cmake python3-dev

# Fedora
sudo dnf install gcc gcc-c++ cmake python3-devel

# macOS
xcode-select --install && brew install cmake
```

On Windows you need the *Build Tools for Visual Studio* (the "Desktop
development with C++" workload) and CMake.

Details in
[docs/EQUITY_ENGINE.md](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/EQUITY_ENGINE.md).

## Running it

```bash
uv run fpdb_3_legacy                    # full launcher (console script)
python fpdb_3_legacy/fpdb.pyw           # desktop GUI directly
python fpdb_3_legacy/HUD_main.pyw       # the HUD process on its own
```

To run against a configuration file other than the default one — a second
profile, or the demo database from
[[Screenshots and privacy|Screenshots-and-privacy]]:

```bash
python fpdb_3_legacy/fpdb.pyw -c /path/to/HUD_config.xml
```

### Linux and Wayland

The HUD needs X11 to find and follow table windows. Under a Wayland session,
force fpdb onto XWayland:

```bash
./fpdb-xwayland.sh        # from the repository root
```

or set `FPDB_FORCE_X11=1` in the environment. Desktop-environment specifics are
collected in
[[Linux, X11 and Wayland|FPDB‐3-and-Different-Linux-Distributions,-X11-or-Wayland-Support-and-different-desktop-environment-(WIP)]].

## First launch

On first run fpdb creates its configuration file, `HUD_config.xml`, from the
bundled example, and a SQLite database under it:

| Platform | Configuration directory |
|---|---|
| Linux, macOS | `~/.fpdb/` |
| Windows | `%APPDATA%\fpdb\` |

*Help → About* prints the exact file it loaded, which is the quickest way to
find out which configuration a running instance is actually using.

Nothing else is needed to start: go to [[Quickstart]].

## Profiling

Off by default. To record a session, set `FPDB_PROFILE=1`; fpdb writes a `.prof`
and a readable summary to `~/fpdb_profiles` when it exits.

```bash
FPDB_PROFILE=1 python fpdb_3_legacy/fpdb.pyw
```

## Running the tests

```bash
make test                 # main suite, excluding the GUI
make test-all             # including the GUI
make lint && make format
```
