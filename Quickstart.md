# Quickstart

From a fresh install to your first statistics. Assumes fpdb starts — if it does
not, go back to [[Installation]].

The order matters: **tell fpdb who you are, import some history, then read it.**
The HUD comes after, on [[HUD — installation and first run|HUD-installation-and-first-run]],
because a HUD with an empty database has nothing to display.

![Imported demo hands in the dark-theme Hand Viewer](Images/hand-viewer.png)

## 1. Tell fpdb who you are

*Configure → Site Settings*.

For each room you play, fill in:

- **Screen Name** — your login at that room, spelled exactly as the room spells
  it. This is what makes you the hero. Get it wrong and every report will treat
  you as one more opponent.
- **Other Aliases** — old nicknames and extra accounts, comma separated, so
  history played under a previous name still counts as yours.
- **Hand History** — the directory the client writes hand histories into.
- **Tournament** — the directory it writes tournament summaries into, when the
  room writes them separately.

**🔍 Auto-Detect Paths** fills the two directories in for you, and
**🔍 Auto-Detect All Visible Sites** does it for every room it can find installed.
Start with those and correct what they get wrong.

The search is recursive, so a parent directory is enough — you do not have to
find the exact folder. On Winamax for Linux, for instance,
`~/.config/winamax/documents/accounts` covers every account under it.

Turn off the rooms you do not play, in the same dialog. A room left enabled with
no path is a room that will report an error on every import cycle.

*Save Changes*.

## 2. Import your history

*Import → Bulk Import* (`Ctrl+B`).

Bulk import is the one-off catch-up pass: point it at your existing archive and
let it run. It lists your **Configured Import Directories** — the paths from
step 1 — and you can add another with **Browse…**.

Two options worth knowing before you start a large import:

- **Move imported files to:** and **Move failed files to:** — leave both empty
  for the first run. They move the source files after processing, which is
  useful for a routine but unhelpful while you are still finding out which files
  parse.

A large archive takes a while. The progress bar reports files, not hands, so it
moves in jumps.

**If nothing imports**, the cause is almost always one of three things: the room
is disabled in *Site Settings*, the path points at a directory of tournament
summaries rather than hand histories, or the room is not one fpdb supports —
check [[Compatibility online Rooms|Compatibility-online-Rooms]].

## 3. Read the results

Once hands are in, the reports have something to show.

| Menu | What you get |
|---|---|
| *Cash → Ring Player Stats* (`Ctrl+P`) | The core table: one row per player, VPIP, PFR, aggression, winrate. Start here. |
| *Cash → Graphs* (`Ctrl+G`) | Your results over time, in currency or big blinds. |
| *Cash → Session Stats* (`Ctrl+S`) | Your play cut into sessions rather than hands. |
| *Cash → Opponents Report* (`Ctrl+O`) | The same statistics, aimed at the people you played against. |
| *Cash → Hand Viewer* | The hands themselves, filterable, and the way into the replayer. |
| *Tournament → …* | The tournament equivalents of all of the above. |

Every report has a filter panel: date range, stakes, game type, seat count,
number of hands. A player row that looks absurd is usually a player with eleven
hands — raise the minimum-hands filter and the noise goes away.

[[Reports and graphs|Reports-and-graphs]] goes through each of them.

## 4. Keep it up to date

*Import → HUD and Auto Import* (`Ctrl+A`).

Auto import watches the same directories and imports new hands as the client
writes them, on a cycle you set with **Time between imports (seconds)**. The
default is fine; there is no benefit to a shorter one, because the client only
flushes a hand when the hand is over.

**Start Auto Import** also starts the HUD. That is the same button for both, so
if all you want is the import, that is still the button — the HUD simply finds
no table windows and does nothing.

## Next

- Put the HUD on your tables: [[HUD — installation and first run|HUD-installation-and-first-run]]
- Move off SQLite before the database gets big: [[Databases]]
- Have fpdb write your player notes: [[Auto Notes|Auto-Notes]]
- Set the interface to your language: *View → Language*
