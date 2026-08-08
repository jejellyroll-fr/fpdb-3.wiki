# Release notes — 3.6.0

The headline of this release is that **the HUD now works on Fast-Fold tables**.
Everything else in it is smaller, and most of it is Winamax-shaped too.

Download: [releases](https://github.com/jejellyroll-fr/fpdb-3/releases/latest).
Upgrading from 3.5.x needs no migration; back up your database anyway
([[Databases]] explains how).

![The 3.6.0 hand replayer in the dark theme](Images/hand-replayer.png)

## The HUD on Fast-Fold tables

Fast-Fold pools — Winamax **Go Fast**, **Escape** and **Hold-Up**, and their
equivalents elsewhere — broke every assumption the classic HUD is built on:

- **The table changes on every fold.** By the time a hand history is written,
  imported and read back, it describes players the hero has already left behind.
  A HUD driven by hand histories alone always shows the previous table.
- **Every window on a pool writes under the same table name.** Hands from four
  Escape windows all keyed a single HUD and overwrote each other's seats.

3.6.0 splits the job in two. **Display is driven by the client's own log and by
the table window; hand histories are left to do the one thing only they can do,
which is bring the statistics.**

Concretely:

- A new reader tails the Winamax client log to learn which window a hand belongs
  to, and to know when the hero folds or the pot is awarded.
- Seats are read off the table window itself — the log records no seat, button
  or position anywhere, and the window carries every player's name at the
  position it draws them, complete from the moment the table is dealt and
  separately for each window.
- The HUD is created **from the log, before any hand is imported**, so it is up
  the moment the table is dealt rather than one hand late.
- The overlay comes down when the hero folds, when the pot is awarded, and when
  nobody but the hero is left in the window.
- Statistics are read on the database worker rather than on the GUI thread, so a
  Fast-Fold HUD cannot stall the importer.
- Mucked-cards windows are skipped on Fast-Fold tables: they replay a showdown at
  a table the hero left before it finished.

Two importable profiles ship with the release, `fastfold_nlhe.fpdbhud` and
`fastfold_plo.fpdbhud`. They carry a rule that applies them **only** to
Fast-Fold tables, so your ordinary cash tables keep the profile they already use.

Full instructions: [[HUD — Fast-Fold tables|HUD-Fast-Fold-tables]].

This also fixed a latent bug that was not Fast-Fold specific: a HUD created with
no statistics yet synthesised a ring of empty seats onto the layout, and every
later seat lookup resolved to that ring — hiding every stat block for as long as
the table lived.

## Winamax

- **Escape and Splash Pot / Drop Pot** hand histories now parse. The special-pot
  header regexes were written for `Hold-up to Pot: total …` exactly; they now
  accept the Escape, Splash and Drop variants, in any of the spellings the client
  uses, case-insensitively.
- **Expresso and Expresso Nitro table detection** is fixed. The window-title
  pattern required a `(#nnnn)` table number that these tables do not always
  carry, so the HUD never matched their windows.
- **Go Fast, Escape and Splash tables are recognised by title**, which is what
  routes them to the Fast-Fold engine.

The compatibility matrix is updated accordingly — see
[[Compatibility online Rooms|Compatibility-online-Rooms]].

## Hand replayer

The replayer now shows a decision card when it is **the hero's turn to act**,
above the table:

- **Pot odds** — the price of calling, as a percentage and as a ratio
  (`pot odds 28.6% (2.5:1)`).
- **Call Eq** — the hero's equity in the spot, with the **edge** against the pot
  odds in percentage points, signed. A positive edge is a call that shows a
  profit at those odds.
- **Push Eq** — the same equity read as a shove; labelled **Push/All-in Eq**
  when someone is already all in.

The equity numbers come from the native equity engine, and are cached per board
and per set of known cards, so stepping back and forth through a hand does not
recompute them.

Two fixes went with it:

- The card is drawn **only on hero turns**. It previously appeared on every
  frame, including opponents' actions, where the numbers meant nothing.
- **Stud and Draw hands** fall back to a usable game category instead of failing
  to resolve one, so the replayer opens them.

## HUD player notes

The note popup showed truncated note text and clipped evidence columns. Both are
now sized to their content, so a note written by the
[[Auto Notes|Auto-Notes]] rule engine is readable in full without resizing the
popup.

## Upgrading

Nothing to do beyond installing the new version. If you play Fast-Fold, import
the profile that matches your game — [[HUD — Fast-Fold tables|HUD-Fast-Fold-tables]]
— and note that the Fast-Fold HUD reads the Winamax client log, so the client
has to be running and writing one.

## Known limitations

- Fast-Fold seat reading uses the table window, and on macOS that means the
  accessibility permission has to be granted to fpdb. See
  [[HUD — troubleshooting|HUD-troubleshooting]].
- **CoinPoker remains switched off** in this release. The converter, its capture
  pipeline and its table detection are all still in the tree, and re-enabling it
  is a one-line change — but it is off, so the room does not appear in site
  preferences, filters, auto-import or the HUD.
