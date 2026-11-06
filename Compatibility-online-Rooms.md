# Compatibility — online rooms

Can fpdb read your room? Find it in the table below: one line per room, one
icon per kind of game. The sections after it give the detail for the rooms
someone has actually tested.

For the test tier of each converter in the code (golden-covered, legacy,
disabled), see
[PARSER_SUPPORT.md](https://github.com/jejellyroll-fr/fpdb-3/blob/development/PARSER_SUPPORT.md).

![PokerStars.COM demo hands imported and displayed by fpdb](Images/hand-viewer.png)

**Last reviewed on 6 November 2026, against release 3.10.0.**

---

## Legend

| Icon | Meaning |
|:---:|---|
| ✅ | **Works** — a player confirmed it on real hands |
| 🧪 | **Converter tested** — fpdb's test suite reads sample hands from this room, but no player has reported on it yet |
| ❓ | **Should work, unconfirmed** — the room is on a network fpdb reads, nobody has tried |
| ⚠️ | **Partly** — works for some formats or platforms only (see the notes) |
| ❌ | **Not supported** — fpdb has no converter, or the room writes no hand history |
| ⛔ | **Disabled** — the code exists but is switched off in fpdb |
| — | Not offered by the room |

**Windows, macOS, Linux.** fpdb reads hand-history *files*, so import behaves
the same on every system. What changes from one OS to another is whether the
room ships a client for it, and whether the HUD can attach to its tables. When a
room is limited to one OS, the notes say so.

A ❓ is an invitation. If you play one of those rooms, tell us what you see in
an [issue](https://github.com/jejellyroll-fr/fpdb-3/issues) — turning a ❓ into
✅ or ❌ is a real contribution. If you attach a screenshot, please read
[[Screenshots and privacy|Screenshots-and-privacy]] first.

---

## At a glance

*Cash* = cash games, *SNG* = Sit & Go / Spin, *MTT* = multi-table tournaments,
*HUD* = live HUD at the tables.

### France, Spain, Portugal

| Room | Network | Cash | SNG | MTT | HUD | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| **Winamax** | Winamax | ✅ | ⚠️ | ❓ | ✅ | Floop not supported. [Details](#winamax) |
| **PokerStars** .fr / .es / .pt | PokerStars | ✅ | ✅ | ❓ | ✅ | [Details](#pokerstars) |
| **bet365** (since July 2026) | iPoker | ⚠️ | ❓ | ❓ | ⚠️ | Windows only. PLO cash verified. [Details](#bet365) |
| **PMU PLAY** (since 2025) | iPoker | ❓ | ❓ | ❓ | ❓ | |
| **partypoker.fr / bwin.fr** (since Sept 2025) | iPoker | ❓ | ❓ | ❓ | ❓ | |
| **Betclic** — current client | Betclic (in-house) | ❓ | ❓ | ❓ | ❌ | Room removed live stats ¹ |
| **Betclic** — archives up to Dec 2024 | iPoker | ✅ | ✅ | ✅ | — | Old files still import |
| **Unibet.fr** | Relax Gaming | ❌ | ❌ | ❌ | ❌ | No readable hand history ² |
| **Unibet** — archives (former client) | Unibet | 🧪 | 🧪 | 🧪 | — | |
| ~~Parions Sport Poker~~ | — | — | — | — | — | Closed March 2026; old files import as iPoker |

### International (.com)

| Room | Network | Cash | SNG | MTT | HUD | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| **PokerStars** .com | PokerStars | ✅ | ✅ | ❓ | ✅ | [Details](#pokerstars) |
| **GGPoker** / GGNetwork / GGPoker ON | GGPoker | 🧪 | 🧪 | 🧪 | ❓ | |
| **888poker** / 888 US | 888 (Pacific) | 🧪 | 🧪 | 🧪 | ❓ | |
| **partypoker** .com | PartyPoker | 🧪 | 🧪 | 🧪 | ❓ | |
| **iPoker** .com skins | iPoker | 🧪 | 🧪 | 🧪 | ❓ | |
| **ACR**, Chico Poker and other WPN skins | Winning Poker Network | 🧪 | 🧪 | 🧪 | ❓ | |
| **Ignition / Bovada / Bodog** | Bovada | 🧪 | — | — | ❓ | Cash only in the converter |
| **BetOnline** | BetOnline | 🧪 | 🧪 | 🧪 | ❓ | |
| **KingsClub** | KingsClub | 🧪 | 🧪 | 🧪 | ❓ | |
| **Cake** | Cake | 🧪 | 🧪 | 🧪 | ❓ | |

### Crypto

| Room | Network | Cash | SNG | MTT | HUD | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| **SWC Poker** | SWC | ✅ | ❓ | ✅ | ✅ | [Details](#swc-poker) |
| **CoinPoker** | CoinPoker | ⛔ | ⛔ | ⛔ | ⛔ | Switched off in fpdb |

### Italy

| Room | Network | Cash | SNG | MTT | HUD | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| **PokerStars.it** | PokerStars | ❓ | ⚠️ | ❓ | ⚠️ | Classic SNG verified on Windows. [Details](#pokerstarsit) |
| **iPoker.it** skins | iPoker.it | ❓ | ❓ | ❓ | ❓ | |

### Rooms fpdb cannot read

fpdb has **no converter** for these rooms. They are listed so you do not have
to wonder; if you want one of them, the way in is
[[Adding a room parser|Adding-a-room-parser]].

WPT Global · IDNPoker · Svenska Spel · PokerBaazi · Pokerdom · Adda52 ·
9stacks · Spartan Poker · Aconcagua Poker · WSOP US · SkyPoker · People's Poker ·
SNAI Poker · Betcoin Poker · Blockchain Poker · Kraken Poker · NoLimitCoin
Poker · Cubeia · First Fidelity · GamblerGames · Grand Poker · PokerMIRA ·
Pokio · Wwin · Unibet.fr (Relax Gaming ²)

### Old rooms (archives only)

These converters are kept so that old hand histories still import. They make
no claim about the rooms' current format:

Absolute · Betfair · Boss · Enet · Entraction · Everest · Everleaf · Full Tilt ·
Merge · Microgaming · OnGame · PKR

fpdb also imports **PokerTracker 4 exports** (Everest, iPoker, Merge and
Microgaming hands) — see [[Packs and moving from another tracker|Packs-and-moving-from-another-tracker]].

---

## Details by room

Only rooms with at least one player report are detailed here. Unless a note
says otherwise, each line was verified on Windows, macOS and Linux.

### Winamax

France, Spain, Portugal.

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Hold'em | ✅ | ✅ |
| Cash | Omaha | ✅ | ✅ |
| Cash | Omaha 5 cards | ✅ | ✅ |
| Cash | Stud 7 cards | ✅ | ✅ |
| Cash | Draw 5 cards | ✅ | ✅ |
| Cash | Escape Hold'em / Omaha | ✅ | ✅ ³ |
| Cash | Go Fast | ✅ | ✅ ³ |
| Cash | Splash Pot / Drop Pot | ✅ | ✅ ³ |
| Cash | Floop | ❌ | ❌ |
| SNG | Expresso / Nitro | ✅ | ✅ |
| SNG | Don | ❓ | ❓ |
| MTT | Standard | ⚠️ Linux only so far | ❓ |
| MTT | KO | ❓ | ❓ |
| MTT | Mystery | ❓ | ❓ |

### PokerStars

.com, and the ring-fenced .fr / .es / .pt pool.

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Hold'em | ✅ | ✅ |
| Cash | Omaha | ✅ | ✅ |
| Cash | Fusion (.fr/.es/.pt) | ✅ | ✅ |
| SNG | Spin & Go | ✅ | ✅ |
| MTT | Progressive KO | ❓ | ❓ |

### PokerStars.it

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Hold'em, Omaha | ❓ | ❓ |
| SNG | Classic | ✅ Windows | ✅ Windows |
| SNG | Spin & Go | ❓ | ❓ |
| MTT | Progressive KO | ❓ | ❓ |

### bet365

France, Spain — on iPoker since 2 July 2026. **Windows only**: bet365 ships no
macOS or Linux client for this room (Windows and mobile only).

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Pot-Limit Omaha | ✅ | ✅ |
| Cash | Hold'em | ❓ | ❓ |
| SNG | Twister | ❓ | ❓ |
| MTT | Multi-table | ❓ | ❓ |

PLO cash was verified against real hand histories on 6 November 2026. fpdb's
iPoker converter carries a bet365 skin, so the other formats are expected to
work.

### Betclic — archives up to December 2024

France, Spain, Portugal — files written while Betclic was on iPoker.

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Hold'em | ✅ | ✅ |
| Cash | Omaha | ✅ | ✅ |
| SNG | Twister | ✅ | ✅ |
| MTT | Classic | ✅ | ✅ |

### SWC Poker

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Hold'em | ✅ | ✅ |
| Cash | Omaha | ✅ | ✅ |
| SNG | Spin & Go | ❓ | ❓ |
| MTT | Free | ✅ | ✅ |

---

## Notes

¹ **Betclic** left iPoker in December 2024 for a client written in-house.
fpdb ships an iPoker skin for Betclic, which is what read the old client, but
nobody has reported yet what the new client writes. Betclic also removed
real-time statistics from its tables, so a live HUD is out of bounds there (see
[Room rules on HUDs](#room-rules-on-huds)).

² **Unibet.fr** runs on FDJ United's Relax Gaming platform, which writes no
hand history fpdb can read. This is a room limitation, not a missing converter.
Files from Unibet's former client still import with the Unibet converter.

³ **Fast-Fold pools** (new in 3.6.0) are driven by a dedicated engine that reads
the Winamax client log and the table window rather than the hand history,
because the hero has already moved on by the time a hand is imported. Setup and
requirements: [[HUD — Fast-Fold tables|HUD-Fast-Fold-tables]].

<details>
<summary><strong>The French market, 2024–2026: who moved where</strong></summary>

The network a room runs on decides which converter reads its files: a room that
changed network also changed hand-history format. Archives written before a
move are still read by the converter of the network they were written on.

- **December 2024** — Betclic left iPoker for a client of its own, giving up
  the shared FR/ES/PT liquidity.
- **February 2025** — PMU left the PartyPoker network for iPoker.
- **2 September 2025** — partypoker.fr and bwin.fr followed, which closed the
  PartyPoker Europe (FR/ES) network. partypoker.com is unaffected and still
  runs on its own network.
- **24 March 2026** — Parions Sport en Ligne (FDJ) was folded into Unibet.fr
  after FDJ's takeover of Kindred. Its players left iPoker for Relax Gaming.
- **31 March 2026** — PMU Poker was rebranded PMU PLAY.
- **2 July 2026** — bet365 opened its French room on iPoker Europe, sharing
  liquidity with bwin, partypoker, PMU PLAY and the Spanish pool.

The FR/ES/PT shared pool is no longer market-wide: Winamax, PokerStars and the
iPoker rooms cross borders, Betclic and Unibet do not.

</details>

---

## Room rules on HUDs

Whether fpdb *can* read a room is a different question from whether the room's
terms let you run a HUD at its tables — and that is decided by the operator, not
the network. PMU PLAY, partypoker, bwin and bet365 deal the same iPoker tables
under four separate sets of French terms.

| Room | Live HUD |
|---|---|
| PokerStars.fr, Winamax.fr | **Allowed** — for stats built only from hands you collected yourself; both name third-party trackers in their rules |
| Betclic | **Not allowed** — real-time statistics were removed from its tables |
| Unibet.fr | **Not allowed** — rules forbid software that compiles and analyses opponents' data |
| PMU PLAY, partypoker.fr, bwin.fr, bet365.fr | **No clause found** — check your own operator's terms |

This is a summary of published operator rules, not legal advice, and rules
change more often than this page does. Reviewing your own hands after a session
is the part nobody objects to; the live HUD is the part rooms have opinions
about.
