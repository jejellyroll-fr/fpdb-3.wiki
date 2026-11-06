# Packs, and moving from another tracker

New in 3.10.0.

## Get packs

*Tools ▸ Get packs* lists the HUD packages and stat packs of the
[fpdb-3-packs](https://github.com/jejellyroll-fr/fpdb-3-packs) gallery, checks
each package before it installs, and installs, updates or uninstalls it.
**Share yours…** writes one of your HUD profiles or stat packs as a folder ready
to submit to the gallery.

![Tools ▸ Get packs](Images/pack-gallery.png)

## Moving from PokerTracker 4 or Holdem Manager 3

*Import ▸ From Another Tracker…* walks you through it: which tracker, where it
keeps the hand histories it imported, what the folder holds, then the import.
Nothing is written before the last step. It is still **experimental**: the
acceptance run against large exports compared with the source tracker
([#616](https://github.com/jejellyroll-fr/fpdb-3/issues/616)) has not been done.

![The tracker migration wizard](Images/tracker-migration.png)

A PokerTracker 4 HUD layout can be brought over too, as an `.fpdbhud` package:
see [[HUD — importing a PokerTracker 4 layout|HUD-importing-a-PokerTracker-4-layout]].

The full guide: [Moving from PokerTracker 4 or Holdem Manager 3](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/migrate-from-pt4-hm3.md).
