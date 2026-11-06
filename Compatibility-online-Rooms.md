# Compatibility — online rooms

Can fpdb read your room, and may you run a HUD there? Find it in the tables
below: one line per room, one icon per kind of game. The sections after them
give the detail for the rooms someone has actually tested.

For the test tier of each converter in the code (golden-covered, legacy,
disabled), see
[PARSER_SUPPORT.md](https://github.com/jejellyroll-fr/fpdb-3/blob/development/PARSER_SUPPORT.md).

![PokerStars.COM demo hands imported and displayed by fpdb](Images/hand-viewer.png)

**Last reviewed on 6 November 2026, against release 3.10.0.** Room
closures, network moves and HUD bans were checked room by room against the
poker press on that date.

---

## Legend

| Icon | Meaning |
|:---:|---|
| ✅ | **Works** — a player confirmed it on real hands |
| 🧪 | **Converter tested** — fpdb's test suite reads sample hands from this room, but no player has reported on the current client |
| ❓ | **Should work, unconfirmed** — the room is on a network fpdb reads, nobody has tried |
| ⚠️ | **Partly** — works for some formats or platforms only (see the notes) |
| 🚫 | **HUD forbidden** — the room's own rules ban third-party HUDs, or its tables are anonymous |
| ❌ | **Not supported** — fpdb has no converter, or the room writes no hand history |
| ⛔ | **Disabled** — the code exists but is switched off in fpdb |
| — | Not offered by the room |

**Windows, macOS, Linux.** fpdb reads hand-history *files*, so import behaves
the same on every system. What changes from one OS to another is whether the
room ships a client for it, and whether the HUD can attach to its tables. When a
room is limited to one OS, the notes say so.

**🚫 is about the room's rules, not about fpdb.** fpdb may well be able to
draw a HUD there; the room will close your account for it. Some rooms go further
and forbid any tracker running next to their client, even one you only use for
post-session review — the notes say which.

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
| **PMU PLAY** (since 2025) | iPoker | ⚠️ | ❓ | ❓ | ⚠️ | PLO cash verified. [Details](#pmu-play) |
| **partypoker.fr / bwin.fr** (since Sept 2025) | iPoker | ❓ | ❓ | ❓ | ❓ | |
| **Betclic** — current client | Betclic (in-house) | ⚠️ | ❓ | ❓ | 🚫 | PLO cash verified; read by the iPoker converter ¹. [Details](#betclic) |
| **Betclic** — archives up to Dec 2024 | iPoker | ✅ | ✅ | ✅ | — | Old files still import |
| **Unibet.fr** | Relax Gaming | ⚠️ | ❓ | ❓ | 🚫 | PLO cash import verified ². [Details](#unibetfr) |
| ~~Parions Sport Poker~~ | — | — | — | — | — | Closed March 2026; old files import as iPoker |

### International (.com)

| Room | Network | Cash | SNG | MTT | HUD | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| **PokerStars** .com | PokerStars | ✅ | ✅ | ❓ | ✅ | [Details](#pokerstars) |
| **GGPoker** / GGNetwork / GGPoker ON | GGPoker | 🧪 | 🧪 | 🧪 | 🚫 | All third-party tools banned since October 2026, trackers included ³ |
| **partypoker** .com | PartyPoker | ❓ | ❓ | ❓ | 🚫 | HUDs banned since June 2019; downloaded hands have anonymous opponents ⁴ |
| **888poker** | 888 (Pacific) | 🧪 | 🧪 | 🧪 | ❓ | Room allows external HUDs |
| **888poker US** / **WSOP.com** (NJ, NV, PA, MI) | 888 (Pacific) | ❓ | ❓ | ❓ | ❓ | Same 888 software; HUD rules vary by state |
| **iPoker** skins (Betfair, William Hill, Betsson, Sky Poker, …) | iPoker | 🧪 | 🧪 | 🧪 | ❓ | Room allows external HUDs. Sky Poker moved here in 2025 |
| **Svenska Spel** | iPoker | ❓ | ❓ | ❓ | ❓ | On iPoker since 2023 (Sweden only) |
| **ACR**, Black Chip, Ya Poker, True Poker | Winning Poker Network | 🧪 | 🧪 | 🧪 | ❓ | HUDs allowed for now; a ban is under review ⁵ |
| **BetOnline**, TigerGaming, SportsBetting | Chico | ❓ | ❓ | ❓ | ❓ | Converter written for the old BetOnline client ⁶ |
| **Ignition / Bovada / Bodog** | Bovada / PaiWangLuo | 🧪 | — | — | 🚫 | Anonymous tables; cash only in the converter |
| **Kings Club Pkr** | Kings Club | 🧪 | 🧪 | 🧪 | ❓ | Unlicensed US site, browser client |

### Crypto

| Room | Network | Cash | SNG | MTT | HUD | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| **SWC Poker** | SWC | ✅ | ❓ | ✅ | ✅ | [Details](#swc-poker) |
| **CoinPoker** | CoinPoker | ⛔ | ⛔ | ⛔ | 🚫 | Switched off in fpdb; room banned HUDs on 9 June 2026 |

### Italy

| Room | Network | Cash | SNG | MTT | HUD | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| **PokerStars.it** | PokerStars | ❓ | ⚠️ | ❓ | ⚠️ | Classic SNG verified on Windows. [Details](#pokerstarsit) |
| **SNAI Poker** | PokerStars.it | ❓ | ❓ | ❓ | ❓ | Moved to the PokerStars network on 2 May 2026 |
| **iPoker.it** skins | iPoker.it | ❓ | ❓ | ❓ | ❓ | |

### Open rooms fpdb cannot read

fpdb has **no converter** for these rooms. If you want one of them, the way in
is [[Adding a room parser|Adding-a-room-parser]].

| Room | Notes |
|---|---|
| **WPT Global** | Third-party software banned at the tables anyway 🚫 |
| People's Poker (Microgame, Italy) · Pokerdom · IDNPoker · Kraken Poker · Blockchain Poker · NoLimitCoin Poker · PokerMIRA · Pokio · Wwin · GamblerGames · Grand Poker · First Fidelity · Aconcagua Poker | No converter |

### Closed rooms (archives only)

These rooms or networks are gone. Where fpdb has a converter, it is kept so
that old hand histories still import; it makes no claim about any current
format.

| Room | Converter | What happened |
|---|:---:|---|
| **Cake** | 🧪 | Network sold to Lock Poker in 2012, rebranded Revolution, closed by 2019 |
| Absolute · Boss · Enet · Entraction · Everest · Everleaf · Full Tilt · Merge · Microgaming · OnGame · PKR | ✔ legacy | Networks closed or absorbed |
| Betfair — old client | ✔ legacy | Betfair now deals on iPoker (see the iPoker row) |
| **PokerBaazi**, **Adda52**, **Spartan Poker**, **9stacks** and other Indian rooms | ✘ | Real-money poker shut down when India banned online money games in August 2025 |
| **Betcoin Poker** | ✘ | Poker room closed on 25 December 2017 |
| **Parions Sport Poker** | iPoker | Folded into Unibet.fr in March 2026 |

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
| Cash | Escape Hold'em / Omaha | ✅ | ✅ ⁷ |
| Cash | Go Fast | ✅ | ✅ ⁷ |
| Cash | Splash Pot / Drop Pot | ✅ | ✅ ⁷ |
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

### PMU PLAY

France, Spain — on iPoker since 2025.

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Pot-Limit Omaha | ✅ | ✅ |
| Cash | Hold'em | ❓ | ❓ |
| SNG | Twister | ❓ | ❓ |
| MTT | Deepstack | ❓ | ❓ |

PLO cash was verified on 6 November 2026 (operating system not recorded).

### Betclic

France — current client, in-house since December 2024.

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Pot-Limit Omaha | ✅ | 🚫 |
| Cash | Hold'em | ❓ | 🚫 |
| SNG | Sit & Go | ❓ | 🚫 |
| MTT | Classic | ❓ | 🚫 |

PLO cash import was verified on 6 November 2026 (operating system not
recorded). The room forbids live statistics, so the HUD was not tried.

### Unibet.fr

France — on Relax Gaming since March 2026.

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Pot-Limit Omaha | ✅ | 🚫 |
| Cash | Hold'em | ❓ | 🚫 |
| SNG | HexaPro | ❓ | 🚫 |
| MTT | Bounty | ❓ | 🚫 |

PLO cash import was verified on 6 November 2026 (operating system not
recorded). The room forbids software that analyses opponents, so the HUD was
not tried; import for your own review is what works here.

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
Its hand histories are still read by fpdb's iPoker converter, through the
Betclic skin it ships: PLO cash from the current client was verified on
6 November 2026. Betclic removed real-time statistics from its tables, so the
HUD stays forbidden.

² **Unibet.fr** runs on FDJ United's Relax Gaming platform. fpdb's Unibet
converter reads its hand histories — PLO cash was verified on 6 November 2026
— and still reads files from Unibet's former client. The room's rules forbid
software that compiles and analyses opponents' data, so the HUD is 🚫.

³ **GGPoker** tightened its policy in October 2026, after a security incident:
PokerTracker 4, Holdem Manager 3, Jurojin and any other third-party poker
software are banned, and closing the HUD is not enough if the tracker keeps
running next to the client. Only GGPoker's own PokerCraft and Smart HUD remain.
fpdb's GGPoker converter still reads the files, for archives or for review with
the GG client closed — check GGPoker's terms before doing even that.

⁴ **partypoker.com** banned HUDs and removed hand-history downloads in June
2019, then brought downloads back with every opponent shown as anonymous.
fpdb's PartyPoker converter is tested on files from 2010; nobody has reported on
what the current client writes, so the import cells are ❓.

⁵ **Winning Poker Network** turned ScreenShield on by default on 4 November
2026 and says it is evaluating a broader ban on third-party software used
alongside its client. No decision has been announced; this row may move to 🚫.

⁶ **Chico** is a network of its own — BetOnline, TigerGaming and
SportsBetting — not part of WPN. fpdb's BetOnline converter was written for
the BetOnline client of the early 2010s; whether it reads what today's Chico
client writes has not been checked.

⁷ **Fast-Fold pools** (new in 3.6.0) are driven by a dedicated engine that reads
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
the network. PMU PLAY, partypoker.fr, bwin.fr and bet365 deal the same iPoker
tables under four separate sets of French terms.

| Room | Live HUD |
|---|---|
| PokerStars (.com, .fr), Winamax.fr | **Allowed** — for stats built only from hands you collected yourself; both name third-party trackers in their rules |
| 888poker, iPoker skins | **Allowed** — both also ship a built-in HUD |
| Winning Poker Network (ACR, …) | **Allowed for now** — a ban is under review ⁵ |
| GGPoker | **Forbidden** — all third-party software, trackers included, since October 2026 ³ |
| partypoker.com | **Forbidden** since June 2019 ⁴ |
| WPT Global | **Forbidden** — third-party software banned at the tables; hand import for review is allowed |
| CoinPoker | **Forbidden** since 9 June 2026 |
| Ignition / Bovada / Bodog | **Pointless** — tables are anonymous |
| Betclic | **Forbidden** — real-time statistics were removed from its tables |
| Unibet.fr | **Forbidden** — rules forbid software that compiles and analyses opponents' data |
| PMU PLAY, partypoker.fr, bwin.fr, bet365.fr | **No clause found** — check your own operator's terms |

This is a summary of published operator rules and of the poker press, not legal
advice, and rules change more often than this page does. Reviewing your own
hands after a session is the part few rooms object to; the live HUD is the part
rooms have opinions about.
