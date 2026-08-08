# HUD — installation and first run

The HUD is part of fpdb. There is nothing separate to download and nothing
separate to configure: it shares `HUD_config.xml` and the database with the main
application, and it starts with auto-import.

It **reads** from the database. Nothing it shows is computed from the table
window — the window only tells it where to draw.

Before starting: you need hands in the database. A HUD over an empty database
displays nothing and looks broken. Do [[Quickstart]] first.

![A populated HUD statistics dashboard in fpdb](Images/ring-player-stats.png)

## Starting it

1. *Import → HUD and Auto Import* (`Ctrl+A`).
2. Check the hand-history directories. They come from *Site Settings*; correct
   them here if they are wrong. Select a **directory**, never a single file.
3. **Time between imports (seconds)** — the default is fine. A shorter cycle
   gains nothing, because the client only writes a hand once the hand is over.
4. **Start Auto Import**.

That button starts the import loop *and* the HUD. Statistics appear over each
table as its first hand is imported — so the first hand of a session is the one
you play without a HUD.

To stop: **Stop Auto Import**.

## How it finds your tables

This is the part that goes wrong, so it is worth knowing.

The importer and the HUD are two processes talking over a local ZeroMQ socket:

1. The main process watches your auto-import directories and parses new hands.
2. It sends each imported hand to the HUD process over that socket.
3. The HUD process looks for an open window whose **title matches the table name
   in the hand history**.
4. On a match, it reads that table's statistics from the database and draws the
   overlay onto the window.

Everything hinges on step 3. **The window title must contain something that
identifies the table**, and it must identify *one* table.

That is why, on Winamax, you have to **disable the
[Playground](https://www.winamax.fr/winamax-mode-emploi_logiciel-poker_le-playground)**:
with it on, several tables share one window, one window has one title, and the
HUD cannot tell which table it is looking at. With it off, each table is its own
window and each window has its own title.

Fast-Fold pools break this differently and get their own engine — see
[[HUD — Fast-Fold tables|HUD-Fast-Fold-tables]].

## Requirements per platform

| Platform | What the HUD needs |
|---|---|
| **Linux** | X11. Under Wayland, run `./fpdb-xwayland.sh` or set `FPDB_FORCE_X11=1`. See [[Linux, X11 and Wayland\|FPDB‐3-and-Different-Linux-Distributions,-X11-or-Wayland-Support-and-different-desktop-environment-(WIP)]]. |
| **macOS** | Screen-recording permission to see windows, and accessibility permission for the features that read window contents (Fast-Fold seat detection). Grant both in *System Settings → Privacy & Security*. |
| **Windows** | Nothing extra. Use the PyInstaller build, not PyOxidizer. |

## What you get by default

Two rows and three columns per player:

| Stat | Meaning |
|---|---|
| **VPIP** | Voluntarily put money in pot — how often they play a hand |
| **PFR** | Preflop raise |
| **Fold Freq 1** | Flop fold frequency |
| **# Hands** | How many hands this player's numbers are based on |

That last one is the one to look at first. A 12% VPIP over nine hands is not a
nit, it is nine hands.

Clicking a stat block opens its popup, with the fuller set of statistics behind
the summary.

## Where to go next

| | |
|---|---|
| Change which stats are shown, and how they look | [[HUD — configuration from the GUI\|HUD-configuration-from-the-GUI]] |
| Play Go Fast, Escape, Zoom or Rush | [[HUD — Fast-Fold tables\|HUD-Fast-Fold-tables]] |
| Reuse a PokerTracker 4 layout you already have | [[HUD — importing a PokerTracker 4 layout\|HUD-importing-a-PokerTracker-4-layout]] |
| It does not appear | [[HUD — troubleshooting\|HUD-troubleshooting]] |
| Edit the XML by hand | [[HUD_config.xml reference\|How-to-Set-Up-and-Use-the-HUD-with-fpdb‐3-by-editing-HUD_config.xml]] |

## Running the HUD on its own

For debugging, the HUD process can be started separately:

```bash
python fpdb_3_legacy/HUD_main.pyw
```

It will sit waiting for hands on the socket. Useful when you want its log output
in a terminal rather than in the application's log view.
