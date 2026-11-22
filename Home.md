# fpdb-3

fpdb-3 imports your hand histories, stores them in a database you own, and puts
statistics back in front of you — as a real-time HUD over the table, and as
reports, graphs and a hand replayer afterwards.

It is free software (AGPL v3), it runs on Linux, macOS and Windows, and it keeps
everything on your machine: there is no account, no upload, and no server.

**Current release: 3.10.0** — see [[Release notes 3.10.0|Release-notes-3.10.0]], and download it from
the [latest release](https://github.com/jejellyroll-fr/fpdb-3/releases/latest).

See [[Credits]] for the project history and contributors from the original
FPDB project through the Python 3 continuation.

![fpdb ring-player dashboard in the dark theme](Images/ring-player-stats.png)

## Start here

| If you want to… | Go to |
|---|---|
| Install it, from a binary or from source | [[Installation]] |
| Get your first hands imported and read your first stats | [[Quickstart]] |
| Read what is new in 3.10.0 | [[Release notes 3.10.0|Release-notes-3.10.0]] |
| Move over from PokerTracker 4 or Holdem Manager 3 | *Import ▸ From Another Tracker…* (experimental) |
| See the project history and contributors | [[Credits]] |
| Know whether your room is supported | [[Compatibility online Rooms\|Compatibility-online-Rooms]] |
| Get the HUD onto your tables | [[HUD — installation and first run\|HUD-installation-and-first-run]] |
| Move off SQLite to PostgreSQL or MySQL | [[Databases]] |
| Understand a failed or partial hand-history parse | [[Parser Debugger\|Parser-Debugger]] |
| Fix a HUD that will not show up | [[HUD — troubleshooting\|HUD-troubleshooting]] |

## What it does

**Import.** Hand-history converters for 26 rooms. Which of them are covered by
golden-master tests, which are kept only for reading old archives, and which are
switched off is recorded in
[PARSER_SUPPORT.md](https://github.com/jejellyroll-fr/fpdb-3/blob/development/PARSER_SUPPORT.md);
the per-room, per-format detail is in
[[Compatibility online Rooms|Compatibility-online-Rooms]]. Rooms that write no
hand-history file at all — SwC Poker, iPoker — are read by live capture instead.

**HUD.** A stat overlay on the table window, with draggable multiblock layouts,
positional panels, popups and a per-profile hero toggle. Since 3.6.0 it also
follows Fast-Fold pools, where the table you are sitting at changes on every
fold. In 3.7.0 the FastHUD lifecycle adds single-renderer ownership, duplicate
HUD interlocks, stale-overlay cleanup, deterministic seat rotation and lock-owner
diagnostics.

**macOS permissions.** The HUD may need Screen Recording to read table-window
metadata, Accessibility to inspect seats and position overlays, and Automation
to query System Events. FPDB has a **macOS Permissions…** action that checks and
requests the missing grants. See [[macOS permissions and Gatekeeper|macOS-permissions-and-Gatekeeper]].

**Analysis.** Ring and tournament player stats, opponents report, session stats,
cash and tournament graphs, a hand replayer with equity and pot-odds readouts, a
leak detector, and a player profiler.

**Tournaments and ICM.** Since 3.10.0: payout structures, ICM equities, all-in
$EV and bubble factor, an ICM-adjusted line in the tournament graph, and
knockout bounties priced in the replayer, the reports and the HUD.

**Research and study.** Since 3.10.0, every decision is stored with the
situation it was taken in, and two screens query it: the Research Browser compares
you with the field situation by situation, down to the hands behind each number,
and the Study Explorer works through NLHE 6-max, PLO and MTT study packs. Hands
can be exported for a solver review or sent to PreflopAdvisor. See
[[Research and study|Research-and-study]].

![Every decision by situation in the Research Browser](Images/research-frequencies.png)

**Coming from another tracker.** Since 3.10.0, a wizard imports hands exported
from PokerTracker 4 and Holdem Manager 3, and a PT4 HUD layout becomes an fpdb
HUD package. It is still experimental. See
[[Packs, and moving from another tracker|Packs-and-moving-from-another-tracker]].

**Packs.** *Tools ▸ Get packs* installs HUD packages and stat packs from the
[fpdb-3-packs](https://github.com/jejellyroll-fr/fpdb-3-packs) gallery, and you
can share your own.

![Tools ▸ Get packs](Images/pack-gallery.png)

**Auto Notes.** A rule engine that writes player notes for you, with a visual
workbench for building the rules.

**Your data.** SQLite by default, PostgreSQL and MySQL/MariaDB supported, all
three selectable from the GUI, with a migration engine to move between them.

**Your language.** 14 locale catalogues ship with the application, and
*View → Language* shows how much of each is translated. French is complete;
[[help translate|Translations]] the others.

## Related projects

- [poker-eval](https://github.com/jejellyroll-fr/poker-eval) — the C hand evaluator behind fpdb's equity calculations.
- [PreflopAdvisor](https://github.com/jejellyroll-fr/PreflopAdvisor) — PLO and PLO8 Monker preflop simulations; fpdb sends replayed hands to it for a solver review.
- [fpdb-3-packs](https://github.com/jejellyroll-fr/fpdb-3-packs) — the HUD package and stat pack gallery.
- [PokerKit](https://github.com/uoftcprg/pokerkit) — defines the PHH hand-history format fpdb imports.
- [FPDB on SourceForge](https://sourceforge.net/projects/fpdb/) — the original Free Poker Database.

## Getting help, and helping

- Bugs and feature requests: [issues](https://github.com/jejellyroll-fr/fpdb-3/issues)
- Code: [[Branches and releases|How-to-contribute:-a-Gitflow‐inspired-struture]], then [[Architecture]]
- A room that does not import: [[Adding a room parser|Adding-a-room-parser]]
- Your language is missing or wrong: [[Translations]]

If you post a screenshot, log, hand history or capture in an issue, please read
[[Screenshots and privacy|Screenshots-and-privacy]] first — a table window shows
other people's screen names. Every issue and feature request must also include
the FPDB version concerned; use **Help → About** to copy it.
