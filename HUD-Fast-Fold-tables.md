# HUD — Fast-Fold tables

*Introduced in 3.6.0; reliability hardening in 3.7.0.*

Fast-Fold is the format where folding moves you to a new table instead of ending
your hand: Winamax **Go Fast**, **Escape** and **Hold-Up**, PokerStars **Zoom**,
partypoker **FastForward**, GGPoker **Rush**.

The classic HUD cannot follow it, and the reason is worth understanding before
you set it up.

![HUD statistics and profile controls in fpdb's dark theme](Images/ring-player-stats.png)

## Why it needs a different engine

**The table changes on every fold.** A hand history is written when the hand
ends, imported a second or two later, and read back after that. By the time the
classic HUD has it, the hero has already been moved to a different table with
different players. A HUD driven by hand histories alone is always showing the
table you just left.

**Every window on a pool writes under the same table name.** Four Escape windows
open on the same pool produce hand histories that all name the same table. To the
classic HUD that is one table, so four windows' worth of hands keyed a single HUD
and overwrote each other's seats.

3.6.0 splits the work. **The client's log and the table window drive the display;
the hand histories bring the statistics** — which is the one thing only they can
do.

- The log says which window a hand belongs to, and when the hero folds or the pot
  is awarded.
- The window says who is sitting where.
- Together they key one HUD per window, created *before* any hand is imported —
  so the overlay is up when the table is dealt, not a hand later.

## Requirements

| | |
|---|---|
| **Room** | Winamax, today. The engine recognises Go Fast, Hold-Up, Escape, Splash, Zoom and Rush table titles, but only the Winamax log reader is implemented. |
| **The client must be running** | The engine tails the Winamax application log. No client, no log, no Fast-Fold HUD. |
| **macOS** | Screen Recording, Accessibility and, when the System Events fallback is used, Automation. See [[macOS permissions and Gatekeeper|macOS-permissions-and-Gatekeeper]]. |
| **Windows, Linux** | Works, with a caveat — see below. |

### Where the log lives

The engine finds it by itself; these are the directories it looks in:

| Platform | Path |
|---|---|
| macOS | `~/Library/Application Support/winamax/logs` |
| Linux | `~/.config/winamax/logs`, then `~/.winamax/logs` |
| Windows | `%APPDATA%\Winamax\logs`, then `%LOCALAPPDATA%\Winamax\logs` |

It tails the most recently modified `.log` file in there, and reads back through
the tail on startup so hands already waiting to be imported are matched to the
right window.

### macOS versus the rest

The Winamax client is an Electron application, so its table is a web page, and
Chromium will build an accessibility tree for it on request. That tree carries
every player's name **with its on-screen position** — which is the seat, directly,
with no inference, no waiting for anyone to act, and separately per window.

That reader is macOS-only. On Windows and Linux the engine falls back to the
**log-derived ring**: the order players act in, anchored on the hero. It works,
and the right statistics land on the right players — but the ring's starting
point moves with the button, so it is an order rather than a seating plan, and
players are laid out clockwise from the hero rather than at the exact chairs the
client drew them in.

If your Fast-Fold blocks sit slightly off their players on Windows or Linux, that
is why, and it is not a misconfiguration. In 3.7.0 the lifecycle also prevents
duplicate renderers, removes stale overlays, and reports the process holding the
HUD lock.

## Setting it up

### 1. Import a profile

Two profiles ship with the release, in `hud-packages/`:

| File | For |
|---|---|
| `fastfold_nlhe.fpdbhud` | No-Limit Hold'em |
| `fastfold_plo.fpdbhud` | Pot-Limit Omaha |

*Configure → HUD Preferences → 📥 Import HUD*, and pick the file.

Each package carries a profile, its popups, **and a rule** that applies it only
where `speed="fast"`. That rule is the important part: without it the profile
would have to be bound to `holdem` itself, and every ordinary Hold'em cash table
would get it too. With it, your normal tables keep the profile they already use.

Import **merges** the rules into the ones you have rather than replacing them.

### 2. Start as usual

*Import → HUD and Auto Import* → **Start Auto Import**. There is no Fast-Fold
switch: the engine recognises the tables by title and takes over for those.

### What the profile shows, and why

These profiles are deliberately preflop-heavy. On a Fast-Fold table you meet an
opponent for a single hand and you decide before the flop, so the reads that pay
are preflop ones you can take in at a glance:

- **Row 1** — who they are, and how much to trust the rest of the block: name,
  hand count, VPIP, PFR. Sample size sits next to the name because most of these
  opponents are new to you, and a number over five hands is worth more than a
  precise-looking one over two.
- **Row 2** — the raising war, which decides most Fast-Fold hands: 3-bet, fold to
  3-bet, steal, fold to steal.
- **Rows 3–4** — how they enter pots and defend, plus the postflop summary.

Postflop detail is not gone, it is in the `fastfold_postflop` popup: c-bets by
street, fold-to-c-bet, aggression frequencies and factor, WWSF, WTSD, W$SD.

## Behaviour you should expect

- The overlay **comes down** when you fold, when the pot is awarded, and when
  nobody but you is left in the window. An overlay left up over an empty felt is
  worse than no overlay.
- **Mucked-cards windows are skipped** on Fast-Fold tables. They replay a
  showdown at a table you left before it finished.
- Statistics are read on the database worker, not on the interface thread, so a
  Fast-Fold HUD cannot stall the importer no matter how fast the pool runs.

## If it does not appear

Work through [[HUD — troubleshooting|HUD-troubleshooting]] first, then the
Fast-Fold-specific causes:

| Symptom | Cause |
|---|---|
| No HUD at all on Fast-Fold tables, classic tables fine | The client is not running, or its log directory is not where the engine looks. |
| HUD appears but with no stats | Normal on the first table of a session — you have no history against those opponents yet. Check the hand count in the block. |
| Blocks sit on the wrong players, macOS | Accessibility permission not granted; the engine has silently fallen back to the log ring. |
| Blocks sit slightly off, Windows or Linux | Expected — the log-ring fallback, see above. |
| An ordinary cash table got the Fast-Fold profile | A profile rule matching too widely. Check `speed` on your rules in *HUD Preferences*. |

## Other rooms

The title patterns already cover Zoom and Rush, and the engine itself is
room-agnostic — it needs a source that says *which window a hand belongs to* and
*when the hero left*. What is missing for other rooms is a reader for their
client's log. That is the piece to write if you want to extend this; see
[[Architecture]].
