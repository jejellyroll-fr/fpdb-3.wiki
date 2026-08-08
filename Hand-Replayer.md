# Hand Replayer

The replayer plays a hand back action by action, with the cards, the pot, the
board and — when it is your turn — the arithmetic of the decision you were
facing.

Open it from *Cash → Hand Viewer* or *Tournament → Tourney Hand Viewer*: filter
to the hands you want, then open one.

![Hand Replayer stopped on a hero decision with pot odds](Images/hand-replayer.png)

## Controls

| Control | Does |
|---|---|
| **Start** / **End** | Jump to the first or last action |
| **Prev** / **Next** | Step one action at a time |
| **Play** | Run through the hand |
| **Hide Cards** | Hide hole cards — for reviewing a hand as you actually saw it |
| **Deck:** | Choose the card deck; the preview shows the current one |

**Hide Cards** is worth more than it looks. Reviewing a hand with everyone's
cards face up teaches you what you should have done knowing everything, which is
not a skill that transfers. Hide them, decide, then reveal.

## The decision card

*New in 3.6.0.*

When the replayer reaches **your turn to act**, a card appears above the table
with three readings of the spot. It is drawn only on hero turns — on an
opponent's action the numbers would describe a decision that is not yours.

### Pot odds

```
Hero call $4.50 · pot odds 28.6% (2.5:1)
```

The price of calling: what you must put in, as a share of the pot you would be
playing for, and the same thing as a ratio. **28.6% is the equity you need for
the call to break even.**

### Call Eq, and the edge

```
Call Eq 34.2% · edge +5.6 pts
```

**Call Eq** is your actual equity in the spot, computed by the native equity
engine from the known cards. **edge** is that equity minus the pot odds, in
percentage points, signed.

A positive edge is a call that shows a profit at those odds. A negative one is
not — and the size of the number tells you whether it was close or not close at
all.

### Push Eq

```
Push Eq 34.2%
```

The same equity read as a shove rather than a call. It is labelled
**Push/All-in Eq** when someone at the table is already all in.

> **Note.** Call Eq and Push Eq report the same underlying equity figure. The
> distinction is in how you read it — against the price of a call, or as the
> equity you take into the pot when the money goes in — not in the computation.

### What the numbers are, and are not

Equity here is **hand equity from the cards that are known**, not an
expected-value calculation of the whole decision. It does not model your
opponent's range, fold equity, future streets, or ICM. It answers "how often does
this hand win from here" and leaves the rest to you.

The numbers come from the native equity engine — the same one behind the AoF
analyses — and are cached per board and per set of known cards, so stepping back
and forth through a hand does not recompute them.

## Game coverage

Hold'em and Omaha throughout. **Stud and Draw** hands open too, since 3.6.0:
they previously failed to resolve a game category and would not open at all.

## If a hand will not open

- Check it imported cleanly — *Database → Statistics* and the import log.
- Equity readouts need the native equity engine, which is a required dependency
  built at install time. If it failed to build, the replayer still plays hands
  back but the decision card has no equity to show. See
  [[Installation#native-equity-engine|Installation]].
