# HUD — troubleshooting

Work down the list. Each step rules something out, and they are ordered by how
often they are the answer.

![A healthy populated Hand Viewer, useful as an import diagnostic](Images/hand-viewer.png)

## 1. Is anything being imported?

If Bulk Import reports a failed, partial or skipped hand, open its file in the
[[Parser Debugger|Parser-Debugger]]. The debugger shows which parser ran, the
first step that failed, and what each step added to the hand.

Open *Import → HUD and Auto Import* and watch the **Log** panel while a hand
finishes at the table. If no hand appears there, the problem is import, not the
HUD, and nothing else on this page will help.

Then check *Database → Statistics*. If the hand count is not going up, the
importer is not reaching your database.

Common causes:

- The room is disabled in *Configure → Site Settings*.
- The hand-history path points at the wrong directory — at tournament summaries,
  say, rather than at hands.
- The client has not written the hand yet. It flushes when the hand is over, not
  as it happens.
- The room is not supported: [[Compatibility online Rooms|Compatibility-online-Rooms]].

## 2. Does the window title identify the table?

The HUD matches the table name from the hand history against the titles of your
open windows. Both halves of that have to work.

**One window must be one table.** On Winamax that means disabling the
[Playground](https://www.winamax.fr/winamax-mode-emploi_logiciel-poker_le-playground):
with it on, several tables share one window, one window has one title, and no
match is possible.

**The title must contain the room and table name.** Some clients let you shorten
or restyle window titles; if yours does, put them back to the default.

**Some formats need their own detection.** Winamax Expresso and Expresso Nitro
were fixed in 3.6.0 — their titles do not always carry the `(#nnnn)` table number
the old pattern required. If you are on 3.5.x and Expresso tables get no HUD,
that is the reason to upgrade.

## 3. Is this a Fast-Fold table?

Go Fast, Escape, Hold-Up, Zoom, Rush and similar pools do not work like ordinary
tables and use a separate engine. If those are the tables missing a HUD, go to
[[HUD — Fast-Fold tables|HUD-Fast-Fold-tables]] — the answer is there, not here.

## 4. Platform permissions

### Linux — Wayland

The HUD needs X11 to enumerate and follow windows. Under a Wayland session it
sees nothing at all.

```bash
./fpdb-xwayland.sh          # from the repository root
```

or set `FPDB_FORCE_X11=1`. Per-distribution and per-desktop notes:
[[Linux, X11 and Wayland|FPDB‐3-and-Different-Linux-Distributions,-X11-or-Wayland-Support-and-different-desktop-environment-(WIP)]].

### macOS

Three permissions may be involved, in *System Settings → Privacy & Security*:

| Permission | Needed for |
|---|---|
| **Screen Recording** | Seeing window titles and geometry at all |
| **Accessibility** | Reading window contents — Fast-Fold seat detection |
| **Automation** | Querying System Events when the AppleScript window fallback is used |

FPDB's **macOS Permissions…** action checks and opens the relevant settings
panes for missing grants. Grant them, then **restart FPDB** — macOS does not
apply Accessibility or Automation changes to an already-running process. See
[[macOS permissions and Gatekeeper|macOS-permissions-and-Gatekeeper]].

### Windows

Use the **PyInstaller** build. The PyOxidizer one does not currently run.

## 5. Is the HUD enabled for that room?

*Configure → Manage HUD Sites* has a switch per room. A room can be configured for
import and still have its HUD switched off.

## 6. The HUD is there, but the numbers are wrong

| Symptom | Cause |
|---|---|
| Your own block shows opponent-like numbers | The **Screen Name** in *Site Settings* does not match your login at the room, so fpdb does not know you are you. Fix it and rebuild the HUD cache. |
| Statistics disagree with the reports | Stale HUD cache. *Database → Rebuild HUD Cache*. |
| A player is absurdly loose or tight | Look at the hand count. Small samples produce extreme numbers; that is the sample, not the player. |
| History under an old nickname is missing | Add it to **Other Aliases** in *Site Settings*, comma separated. |
| Everything is empty on a brand-new table | Expected. You have no history against those opponents yet. |

## 7. The HUD is in the wrong place

- **Seats rotated wrongly** — set your favourite seat per table size in
  *Configure → Seat Settings*. That is what tells fpdb to rotate the table so you
  are at the bottom.
- **Blocks overlap the table** — drag them; positions are saved per table size.
- **Your own block is in the way** — turn off **Show hero HUD** in *HUD
  Preferences*. It is per profile.

## 8. Every stat block has vanished

If a table shows the HUD frame but no statistics at all, on every seat, and it
stays that way for the life of the table — that was a real bug, fixed in 3.6.0. A
HUD created before any statistics existed synthesised a ring of empty seats onto
the layout, and every later seat lookup resolved to that ring. Upgrade.

## Getting the logs

*Help → Log Messages* opens the log view. *Tools → Logger Dev Tool* gives finer
control over what is recorded, which is what you want when reproducing something
for an issue.

To watch the HUD's own output in a terminal, run its process separately:

```bash
python fpdb_3_legacy/HUD_main.pyw
```

## Reporting it

Open an [issue](https://github.com/jejellyroll-fr/fpdb-3/issues) with the required
FPDB version first, then include:

- FPDB version from *Help → About* (or the exact release tag/commit)
- operating system, and — on Linux — X11 or Wayland
- the room, the game format, and the exact window title of a table that fails
- the relevant part of the log
- whether classic tables work and only Fast-Fold ones fail, or the reverse

**Before attaching a screenshot or pasting a log, read
[[Screenshots and privacy|Screenshots-and-privacy]].** A table window shows other
people's screen names, and a log line shows your home directory.
