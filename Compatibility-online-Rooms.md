# Compatibility — online rooms

Can fpdb read your room, and may you run a HUD there? Find it in the tables
below: one line per room, one icon per kind of game. The sections after them
give the detail for the rooms someone has actually tested.

Old hand histories from a room that has since changed network or closed:
which network wrote them, and so which converter reads them, is on
[[Poker networks and room history|Poker-networks-and-room-history]].

For the test tier of each converter in the code (golden-covered, legacy,
disabled), see
[PARSER_SUPPORT.md](https://github.com/jejellyroll-fr/fpdb-3/blob/development/PARSER_SUPPORT.md).

![PokerStars.COM demo hands imported and displayed by fpdb](Images/hand-viewer.png)

**Last reviewed on 7 November 2026, against release 3.10.0.** Room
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
| 🚫 | **HUD forbidden** — the room's own rules ban third-party HUDs |
| 🎭 | **Anonymous tables** — a HUD can run, but opponents get a new identity every session, so stats never build up |
| ❌ | **Not supported** — fpdb has no converter, or the room writes no hand history |
| ⛔ | **Disabled** — the code exists but is switched off in fpdb |
| ⬜ | **Unknown** — we have not identified the software the room runs, so nobody can say yet |
| — | Not offered by the room |

**Windows, macOS, Linux.** fpdb reads hand-history *files*, so import behaves
the same on every system. What changes from one OS to another is whether the
room ships a client for it, and whether the HUD can attach to its tables. When a
room is limited to one OS, the notes say so.

**🚫 is about the room's rules, not about fpdb.** fpdb may well be able to
draw a HUD there; the room will close your account for it. Some rooms go further
and forbid any tracker running next to their client, even one you only use for
post-session review — the notes say which.

**Three questions, not one.** Whether a HUD *works* (technically), whether the
room *allows* it (its terms), and whether opponents *keep their identity*
between sessions are separate questions. A ✅ in the HUD column means fpdb's
HUD works and the room's terms allow a classic HUD; it does not mean every kind
of HUD is allowed — see [Room rules on HUDs](#room-rules-on-huds) for the
restrictions (no dynamic or positional HUD on PokerStars, Winamax or iPoker,
for instance).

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
| **Betclic** — current client | Betclic (in-house) | ⚠️ | ❓ | ❓ | ❓ | PLO cash verified; read by the iPoker converter. HUD rules not confirmed ¹. [Details](#betclic) |
| **Betclic** — archives up to Dec 2024 | iPoker | ✅ | ✅ | ✅ | — | Old files still import; the old client's tables are gone |
| **Unibet.fr** | Relax Gaming | ⚠️ | ❓ | ❓ | ⚠️ | PLO cash import verified. PT4 and Hand2Note run a live HUD here; fpdb's HUD is in progress ([#729](https://github.com/jejellyroll-fr/fpdb-3/issues/729)) ². [Details](#unibetfr) |
| ~~Parions Sport Poker~~ | — | — | — | — | — | Closed March 2026; old files import as iPoker |

### International (.com)

| Room | Network | Cash | SNG | MTT | HUD | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| **PokerStars** .com | PokerStars | ✅ | ✅ | ❓ | ✅ | [Details](#pokerstars) |
| **PokerStars on Betfair** (UK) | PokerStars | ❓ | ❓ | ❓ | ❓ | Betfair's former iPoker room moved to PokerStars software in August 2026; PokerStars UK followed in October, Paddy Power Poker on 28 October ⁹ |
| **GGPoker** / GGNetwork / GGPoker ON | GGPoker | 🧪 | 🧪 | 🧪 | 🚫 | Flip & Go, All-In or Fold, Rush & Cash, bomb pots ¹⁴. All third-party tools banned since 15 October 2026 ³ |
| **partypoker** .com | PartyPoker | ❓ | ❓ | ❓ | 🚫 | HUDs banned since June 2019; downloaded hands have anonymous opponents ⁴ |
| **888poker** | 888 (Pacific) | 🧪 | 🧪 | 🧪 | ❓ | Room allows classic HUDs, with limits on third-party software ¹⁹. PT4's SNAP HUD is Windows only |
| **888poker US** / **WSOP.com** (NJ, NV, PA, MI) | 888 (Pacific) | ❓ | ❓ | ❓ | ❓ | Same 888 software; HUD rules vary by state |
| **iPoker** skins (William Hill, Betsson, Sky Poker, …) | iPoker | 🧪 | 🧪 | 🧪 | ❓ | Room allows classic HUDs, not dynamic or positional ones. Sky Poker moved here in 2025 (a move to PokerStars is announced); Betfair left iPoker in August 2026 and Paddy Power in October ⁹ |
| **Svenska Spel** | iPoker | ❓ | ❓ | ❓ | ❓ | On iPoker since 2023 (Sweden only) |
| **ACR**, Black Chip, Ya Poker, PokerKing | Winning Poker Network | 🧪 | 🧪 | 🧪 | ❓ | CAP, bomb-pot cash tables and Sun Run re-entry tournaments ¹⁵. HUDs explicitly allowed by the terms; a broader ban is under review ⁵. True Poker: current activity unverified |
| **BetOnline**, SportsBetting | Chico | ❓ | ❓ | ❓ | ❓ | Boost fast-fold cash, Windfall lottery SNGs, short deck and bomb-pot events ¹⁶. Converter is for the old client ⁶. TigerGaming closed on 28 October 2026 ¹⁸ |
| **Ignition / Bovada / Ozoon** (ex-Bodog) | PaiWangLuo | 🧪 | — | — | 🎭 | Anonymous tables; cash only in the converter. PT4 runs a HUD through its hand grabber ²⁰. Bodog became Ozoon in February 2026 |
| **Kings Club Pkr** | Kings Club | 🧪 | 🧪 | 🧪 | ❓ | Unlicensed US site, browser client |

### Crypto

| Room | Network | Cash | SNG | MTT | HUD | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| **SWC Poker** | SWC | ✅ | ❓ | ✅ | ✅ | [Details](#swc-poker) |
| **CoinPoker** | CoinPoker | ⛔ | ⛔ | ⛔ | 🚫 | Still disabled in fpdb. Cash formats include Splash / Mega Splash (0.1 BB Splash Fee), Run It Twice / RIT+1 and Fast & Furious 7-2 bounty ¹³; HUDs and in-game opponent analysis banned (terms updated 17 June 2026) |

### Italy

| Room | Network | Cash | SNG | MTT | HUD | Notes |
|---|---|:---:|:---:|:---:|:---:|---|
| **PokerStars.it** | PokerStars | ❓ | ⚠️ | ❓ | ⚠️ | Classic SNG verified on Windows; some tournament prizes are tickets ¹⁷. [Details](#pokerstarsit) |
| **Sisal Poker** | PokerStars.it | ❓ | ❓ | ❓ | ❓ | On the PokerStars network since December 2024 |
| **SNAI Poker** | PokerStars.it | ❓ | ❓ | ❓ | ❓ | On the PokerStars network since 2 May 2026 |
| **iPoker Italy** skins | iPoker | ❓ | ❓ | ❓ | ❓ | Lottomatica, Goldbet, Planetwin365, Eurobet, Gioco Digitale, bwin.it, AdmiralBet, bet365.it |
| **People's Poker** | Microgame | ❌ | ❌ | ❌ | — | No converter yet; the room stores hands locally and PT4 imports them, so a converter is possible ²¹ |

Every other room — the ones fpdb cannot read yet, and the ones nobody has
looked at — is in the [room directory](#room-directory-by-market) below.

### Closed rooms (archives only)

These rooms or networks are gone. Where fpdb has a converter, it is kept so
that old hand histories still import; it makes no claim about any current
format. The full list, with every network a room went through and archive
links, is on [[Poker networks and room history|Poker-networks-and-room-history]].

| Room | Converter | What happened |
|---|:---:|---|
| **Cake** | 🧪 | Network sold to Lock Poker in 2012, rebranded Revolution, closed by 2019 |
| **Horizon** (Everygame, Juicy Stakes) | ✘ | Network closed on 30 November 2025 |
| **Microgaming** (MPN) | ✔ legacy | Network closed in May 2020 |
| **OnGame** | ✔ legacy | Network closed in 2016 |
| **Merge** (Carbon, PlayersOnly, Lock, …) | ✔ legacy | Network nearly empty for years; poker reported closed in June 2025. No Merge room is known to deal real-money poker today |
| **TigerGaming** | ❓ (BetOnline) | Closed on 28 October 2026; accounts moved to SportsBetting.ag ¹⁸ |
| Absolute · Boss · Enet · Entraction · Everest · Everleaf · Full Tilt · PKR | ✔ legacy | Networks closed or absorbed |
| Betfair — own client (2000s) | ✔ legacy | Betfair then dealt on iPoker until August 2026, and on PokerStars software since (see the PokerStars on Betfair row) |
| **PokerBaazi**, **Adda52**, **Spartan Poker**, **9stacks** and other Indian rooms | ✘ | Real-money poker shut down when India banned online money games in August 2025 |
| **Betcoin Poker** | ✘ | Poker room closed on 25 December 2017 |
| **Parions Sport Poker** | iPoker | Folded into Unibet.fr in March 2026 |

fpdb also imports **PokerTracker 4 exports** (Everest, iPoker, Merge and
Microgaming hands) — see [[Packs and moving from another tracker|Packs-and-moving-from-another-tracker]].

---

## Room directory by market

Every room we could find that deals real-money poker today, grouped by the
market it is licensed for, with the network it runs on. The *fpdb* column says
whether fpdb can read its hand histories, with the same icons as above; most
rooms here are ❓ or ⬜ because nobody has tried yet. Rooms already in the
tables above are listed again so each market is complete.

The network is what matters: a room deals the same software, and writes the
same hand-history format, as the other rooms on its network. So a ❓ on a
network that already has a ✅ elsewhere is a good bet.

If you want a ❌ room supported, the way in is
[[Adding a room parser|Adding-a-room-parser]].

### International (.com)

| Room | Network | fpdb | HUD | Notes |
|---|---|:---:|:---:|---|
| PokerStars .com (including UK players on PokerStars on Betfair since 7 October 2026) | PokerStars | ✅ | ✅ | |
| GGPoker .com / .eu, Natural8 (Asia), PokerOK (CIS), 7XL Poker (Israel), OlyBet (Baltics), GGPuke (China), PokerArabia (Lebanon), GGPoker.ph | GGNetwork | 🧪 | 🚫 | One shared pool, one format ³ |
| RedStar, Betsson, Betsafe, Guts, Champion Poker, William Hill, bet365, Sky Poker | iPoker | 🧪 | ❓ | Sky Poker's move to PokerStars is announced |
| Americas Cardroom (ACR), PokerKing, Black Chip Poker, Ya Poker | Winning Poker Network | 🧪 | ❓ | ⁵ |
| True Poker | Winning Poker Network | 🧪 | ❓ | Current activity unverified: no longer listed among WPN's active rooms |
| partypoker .com, bwin .com, Coral | partypoker | ❓ | 🚫 | ⁴ |
| 888poker .com | 888 | 🧪 | ❓ | ¹⁹ |
| BetOnline, SportsBetting (including former TigerGaming accounts) | Chico | ❓ | ❓ | ⁶ ¹⁸ |
| Ignition, Bovada, Ozoon (ex-Bodog, Canada), Bodog88 | PaiWangLuo | 🧪 | 🎭 | Anonymous tables ²⁰ |
| Unibet .com | Relax Gaming | ❓ | ❓ | Not the same client as Unibet.fr: Hand2Note's live HUD support stops at the French client, and PT4 says local hand-history storage exists only in some Unibet markets ² |
| WPT Global | WPT Global (own) | ❌ | 🚫 | Third-party software banned at the tables |
| CoinPoker | CoinPoker (own) | ⛔ | 🚫 | |
| SWC Poker | SWC (own) | ✅ | ✅ | |
| Kings Club Pkr | Kings Club | 🧪 | ❓ | Unlicensed US site, browser client |
| VBet, PNXBet | BetConstruct | ❌ | — | |
| Pokerdom, RuPoker | Dom network | ❌ | — | Russia / CIS |
| IDNPoker skins (Shenpoker, Pokerdee, Siampoker, …) | IDNPoker | ❌ | — | Asia |
| UP Poker, VangPoker | UP Poker | ❌ | — | |
| JackPoker | JackPoker (own) | ❌ | — | |
| Stake Poker, 1Win Poker, RPTBET, HighStakes, PokerPlanets | ⬜ | ⬜ | — | Network not identified |
| Kraken Poker, Blockchain Poker, NoLimitCoin, PokerMIRA, Pokio, Wwin, GamblerGames, Grand Poker, First Fidelity | ⬜ | ❌ | — | No converter; current status not checked |

### Poker apps and clubs

These run private clubs, mostly inside a mobile app; where hands can be
exported at all, it goes through the app rather than files on disk. fpdb has no
converter for any of them.

| App | fpdb | Notes |
|---|:---:|---|
| ClubGG, HHPoker | ❌ | ClubGG is GGPoker's social app; HHPoker is a poker-club app. Neither is presented as supported by fpdb. |
| PPPoker, PokerBros, Upoker, KKPoker, X-Poker | ❌ | |
| TON Poker | ❌ | Runs inside Telegram |

### United States — sweepstakes

Legal in most states as sweepstakes rather than gambling; no converter.

| Room | fpdb |
|---|:---:|
| Global Poker · ClubWPT Gold · Clubs Poker · Stake.us | ❌ |

### United States — regulated states

Each state is ring-fenced unless its rooms share players through the
Multi-State Internet Gaming Agreement (MSIGA).

| Room | States | Network | fpdb | Notes |
|---|---|---|:---:|---|
| PokerStars US | NJ, MI, PA | PokerStars | ❓ | Shared pool |
| PokerStars on FanDuel | NJ, MI, PA; Ontario | iPoker | ❓ | Separate iPoker XML hand histories, not classic PokerStars text; Spin & Go / lottery tournaments ⁸ |
| BetRivers Poker | MI, PA, DE, WV | Run It Once → BetRivers | ❌ | US network; cash-game Splash the Pot ¹⁰ |
| WSOP.com | NV, NJ, MI, PA | 888 software | ❓ | |
| 888poker NJ | NJ | 888 software | ❓ | Shares players with WSOP.com |
| BetMGM Poker, Borgata Poker, partypoker NJ | NJ, MI, PA | partypoker US | ❓ | |
| DraftKings Poker | NJ, MI, PA | DraftKings (in-house) | ❌ | Shared pool since July 2026 |

### Canada — Ontario

Ontario rooms are ring-fenced: players there only meet other Ontario players.

| Room | Network | fpdb |
|---|---|:---:|
| PokerStars Ontario | PokerStars | ❓ |
| GGPoker.ca | GGNetwork | 🧪 (HUD 🚫) |
| 888poker Ontario | 888 | ❓ |
| BetMGM Poker Ontario | partypoker | ❓ |

### France (ANJ)

Shares its pool with Spain and Portugal on most rooms. Details in the
[first table](#france-spain-portugal).

| Room | Network | fpdb |
|---|---|:---:|
| Winamax, PokerStars.fr | own | ✅ |
| Betclic | Betclic (in-house) | ⚠️ |
| PMU PLAY, partypoker.fr, bwin.fr, bet365.fr | iPoker | ⚠️ / ❓ |
| Unibet.fr | Relax Gaming | ⚠️ |

### Spain (DGOJ)

| Room | Network | fpdb | Notes |
|---|---|:---:|---|
| PokerStars.es | PokerStars | ✅ | Shared FR/ES/PT pool |
| Winamax.es | Winamax | ✅ | Shares the French pool |
| partypoker.es, bwin.es, bet365.es | iPoker | ❓ | |
| 888poker.es | 888 | ❓ | |
| Sportium, Betfair.es, Casino Barcelona, Aconcagua | ⬜ | ⬜ | Network not identified |

### Portugal (SRIJ)

| Room | Network | fpdb |
|---|---|:---:|
| PokerStars.pt | PokerStars | ✅ |
| 888poker.pt | 888 | ❓ |
| Betclic.pt | Betclic (in-house) | ❓ |

### Italy (ADM)

| Room | Network | fpdb | Notes |
|---|---|:---:|---|
| PokerStars.it | PokerStars | ⚠️ | Some MTT prizes are awarded as tournament tickets ¹⁷ |
| Sisal | PokerStars | ❓ | Since December 2024 |
| SNAI | PokerStars | ❓ | Since 2 May 2026 |
| Lottomatica, Goldbet, Planetwin365 | iPoker | ❓ | Lottomatica group |
| Eurobet, Gioco Digitale, bwin.it | iPoker | ❓ | Entain; left the old bwin/party network |
| AdmiralBet, bet365.it, E-Play24 rooms | iPoker | ❓ | |
| 888poker.it | 888 | ❓ | Ring-fenced 888 pool |
| People's Poker and its skins | Microgame | ❌ | All-Italian network; a converter is possible ²¹ |

### Germany (GGL)

At most four tables at a time, by law.

| Room | Network | fpdb |
|---|---|:---:|
| PokerStars.de | PokerStars | ❓ |
| GGPoker.de | GGNetwork | 🧪 (HUD 🚫) |
| partypoker.de, bwin.de | partypoker | ❓ |
| 888poker.de | 888 | ❓ |

### Netherlands (KSA)

Four licensed poker operators.

| Room | Network | fpdb |
|---|---|:---:|
| GGPoker.nl | GGNetwork | 🧪 (HUD 🚫) |
| Holland Casino Online | iPoker | ❓ |
| bet365.nl | iPoker | ❓ |
| Unibet.nl | Relax Gaming | ❓ |

### Belgium, Nordics, Baltics, Czech Republic

| Room | Market | Network | fpdb |
|---|---|---|:---:|
| GGPoker.be | Belgium | GGNetwork | 🧪 (HUD 🚫) |
| Svenska Spel | Sweden | iPoker | ❓ |
| GGPoker.se | Sweden | GGNetwork | 🧪 (HUD 🚫) |
| Danske Spil | Denmark | GGNetwork | 🧪 (HUD 🚫) |
| OlyBet | Estonia, Latvia | GGNetwork | 🧪 (HUD 🚫) |
| PokerStars.cz | Czech Republic | PokerStars | ❓ |
| partypoker.cz (King's Casino) | Czech Republic | partypoker | ❓ |

### United Kingdom

Great Britain is not ring-fenced: UK-licensed rooms seat British players in
their international pool. Read the *International* table above —
GGPoker.co.uk, PokerStars, 888poker, partypoker and the iPoker skins (Sky Poker,
William Hill, bet365) all hold UK licences.

The UK market moved in autumn 2026: Betfair Poker left iPoker for PokerStars
software on 13 August, PokerStars UK players moved to PokerStars on Betfair on
7 October (the old PokerStars.uk client no longer deals), and Paddy Power Poker
joined on 28 October. Sky Poker has announced the same move ⁹.

---

## Details by room

Only rooms with at least one player report are detailed here. A ✅ means
someone confirmed it on at least one system; when a line has been checked on a
specific system only, or the system was not recorded, the room's notes say so.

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
| MTT | Deepstack / other formats not confirmed in fpdb | ❓ | ❓ |

PMU PLAY writes iPoker XML hand histories. The Twister and multi-table tournament formats have not been confirmed in fpdb; the table entries remain unverified. ¹²

PLO cash was verified on 6 November 2026 (operating system not recorded).

### Betclic

France — current client, in-house since December 2024.

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Pot-Limit Omaha | ✅ | ❓ |
| Cash | Hold'em | ❓ | ❓ |
| SNG | Sit & Go / Spin & Rush | ❓ | ❓ |
| MTT | Classic, KO, re-entry ¹¹ | ❓ | ❓ |

PLO cash import was verified on 6 November 2026 (operating system not
recorded). The HUD has not been tried: Betclic removed its own real-time
statistics from the tables, but no clause in its terms has been found that
bans third-party HUDs either ¹.

### Unibet.fr

France — on Relax Gaming since March 2026.

| Game | Format | Import | HUD |
|---|---|:---:|:---:|
| Cash | Pot-Limit Omaha | ✅ | ⚠️ |
| Cash | Hold'em | ❓ | ⚠️ |
| SNG | HexaPro | ❓ | ⚠️ |
| SNG | Power Spin | ❓ | ⚠️ |
| MTT | Bounty | ❓ | ⚠️ |

PLO cash import was verified on 6 November 2026 (operating system not
recorded). Other formats are partly covered by the converter's tests but not
confirmed on real hands.

**HUD.** PokerTracker 4's live HUD has been seen running on the French client,
and Hand2Note documents live HUD support there (dynamic and positional HUDs
included). fpdb's own HUD for Unibet.fr is in progress in
[#729](https://github.com/jejellyroll-fr/fpdb-3/issues/729). Whether the
operator's terms allow it is not settled ² — the ⚠️ means "works with other
trackers, operator policy to be confirmed".

### Betclic — archives up to December 2024

France, Spain, Portugal — files written while Betclic was on iPoker. The HUD
worked on that client; its tables no longer exist, so only import matters now.

| Game | Format | Import |
|---|---|:---:|
| Cash | Hold'em | ✅ |
| Cash | Omaha | ✅ |
| SNG | Twister | ✅ |
| MTT | Classic | ✅ |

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
6 November 2026. Betclic removed real-time statistics from its tables; that
removal alone does not prove a contractual ban on third-party HUDs, so the HUD
status stays ❓ until the operator's terms say so explicitly.

² **Unibet.fr** runs on FDJ United's Relax Gaming platform. fpdb's Unibet
converter reads its hand histories — PLO cash was verified on 6 November 2026
— and still reads files from Unibet's former client. PokerTracker 4's live HUD
runs on the French client, and Hand2Note's documentation says the Unibet.fr
client allows HUDs, dynamic and positional ones included — but that this does
not extend to the international client. The French rules mention software
that compiles and analyses opponents' data without saying clearly whether a
tracker built from your own hands falls under it, so the operator's position is
still to be confirmed. Unibet markets differ: PT4 notes that the *Store hand
history locally* option exists only in some of them, so Unibet.fr results do
not carry over to Unibet.com or Unibet.nl.

⁸ **PokerStars on FanDuel** is branded PokerStars but uses Playtech's iPoker network and XML histories. PT4 tells users to configure it as an iPoker skin; it is distinct from classic PokerStars text hand histories. Its Spin & Go tournaments are lottery-format SNGs. [Playtech](https://www.playtech.com/playtech-expands-north-american-footprint-integrating-ipoker-into-new-fanduel-poker-product/) · [PokerTracker](https://www.pokertracker.com/forums/viewtopic.php?f=58&p=381860&t=105738) · [Pokerfuse](https://pokerfuse.com/latest-news/2026/4/pokerstars-on-fanduel-rake-and-fees-breakdown/)

⁹ **PokerStars on Betfair** followed two UK transitions: Betfair Poker left iPoker and launched on PokerStars software on 13 August 2026; PokerStars UK players moved to the co-branded platform on 7 October, and the old PokerStars.uk client stopped dealing. Paddy Power Poker joined the same platform on 28 October 2026; Sky Poker's move is announced but not done. The current rooms belong under PokerStars, not among today's iPoker skins; their hand histories written before the move are iPoker files. [PokerStars Blog](https://www.pokerstars.com/poker/learn/news/pokerstars-uk-joins-betfair/) · [PokerStars Help](https://www.pokerstars.uk/help/articles/upgr-ps-betfair-uk/)

¹⁰ **BetRivers Poker** is the US continuation of Run It Once Poker after its acquisition by Rush Street Interactive. Its shared network covers Michigan, Pennsylvania, Delaware and West Virginia; Splash the Pot is a cash-game feature. [Poker Industry PRO](https://pokerindustrypro.com/news/article/222899-betrivers-poker-launches-splash-pot-across-us) · [Card Player](https://www.cardplayer.com/wp-content/uploads/2025/08/38_15_web.pdf)

¹¹ **Betclic** current-client formats include Spin & Rush, KO events and re-entry. Those format names describe the room; fpdb compatibility remains as shown in the table. [Betclic terms](https://dam.begmedia.com/account/terms-and-conditions/BetclicFr/Fr/PDF/8.4.pdf) · [Betclic Spin & Rush](https://www.betclic.fr/poker/scp-spin-and-rush)

¹² **PMU PLAY** hand histories use the iPoker XML format; tournament formats beyond the existing cash verification have not been confirmed in fpdb. [PMU](https://presse.pmu.fr/pmu-lance-pmu-play-et-reinvente-son-experience-de-jeu-digitale/?lang=fr) · [PokerTracker](https://www.pokertracker.com/forums/viewtopic.php?f=58&p=381860&t=105738)

¹³ **CoinPoker** documents Splash and Mega Splash, the per-hand Splash Fee, Run It Twice / Run It Twice+1 in cash games, and its Fast & Furious 7-2 bounty format. The fpdb converter remains disabled. [Splash Pots](https://coinpoker.com/help/splash/) · [Run It Twice](https://coinpoker.com/help/what-is-run-it-twice/) · [7-2 format](https://www.pokerstrategy.com/news/pokerstrategy/Fast-Furious-7-2-Action-Poker%C3%A2s-Worst-Hand-Just-Got-Big-Rewards_138406/)

¹⁴ **GGPoker** formats include Flip & Go, All-In or Fold, Rush & Cash and bomb pots. [GGPoker tournaments](https://ggpoker.com/tournaments/) · [GGPoker formats](https://ggpoker.com/blog/games-features-guide/)

¹⁵ **WPN** format notes: CAP cash, bomb-pot games, and Sun Run multi-entry/re-entry tournaments. [DriveHUD forum](https://drivehud.com/forums/topic/drivehud-cant-read-allin-in-cap-tables-wpn/) · [PokerTracker forum](https://www.pokertracker.com/forums/viewtopic.php?f=58&p=381860&t=105738)

¹⁶ **Chico** operators such as BetOnline list Boost fast-fold, Windfall multiplier SNGs, Short Deck and bomb-pot tournaments. These describe room formats only; the import cells above remain unchanged. [BetOnline](https://www.betonline.net/poker/poker-lobby/) · [PokerTracker](https://www.pokertracker.com/forums/viewtopic.php?f=58&p=381860&t=105738)

¹⁷ **PokerStars.it** tournament awards can include tickets or entries to other tournaments, as shown in the event lobby and the operator's ticket guidance. [PokerStars.it](https://www.pokerstars.it/poker/gratis)

¹⁸ **TigerGaming** closed on 28 October 2026 after 27 years. Its accounts and balances moved to SportsBetting.ag, on the same Chico network, and the TigerGaming app now points there. Old TigerGaming hand histories are Chico files. [SportsBetting.ag transition FAQ](https://promotions.sportsbetting.ag/tigergaming-transition) · [Global Poker Sites](https://globalpokersites.com/articles/tigergaming-closes-after-27-years-where-your-balance-went)

¹⁹ **888poker** support gave contradictory answers in April 2026, then confirmed on 4 May 2026 that PokerTracker and HUDs are allowed. Its terms allow trackers that show statistics the player could see at their own table, and forbid data mining, real-time strategy advice and seat-selection scripts. Separately from the room's rules, PokerTracker 4's HUD on 888's SNAP fast-fold tables works on Windows but not on macOS.

²⁰ **Ignition / Bovada** tables are anonymous, but that is not the same as a HUD ban: PokerTracker 4's Ignition Hand Grabber writes hand histories during play and drives a live HUD on these tables. The stats only cover the current session, since opponents get a new identity each time. fpdb has no hand grabber for these rooms; its converter reads cash hand histories only.

²¹ **People's Poker** (Microgame, Italy) stores hand histories locally; PokerTracker 4 has a setup guide covering auto-import and a HUD. fpdb has no Microgame converter yet. Writing one needs a corpus of current hands first, to check that the format still matches what PT4's guide describes — if you play there, sample hands are welcome in an [issue](https://github.com/jejellyroll-fr/fpdb-3/issues).

³ **GGPoker** tightened its policy on 15 October 2026, after a security incident,
with a list that names PokerTracker 4, Hand2Note, Holdem Manager 3 and
DriveHUD 2 among others: any third-party poker software is banned, and closing
the HUD is not enough if the tracker keeps running next to the client. Only GGPoker's own PokerCraft and Smart HUD remain.
fpdb's GGPoker converter still reads the files, for archives or for review with
the GG client closed — check GGPoker's terms before doing even that.

⁴ **partypoker.com** banned HUDs and removed hand-history downloads in June
2019, then brought downloads back with every opponent shown as anonymous.
fpdb's PartyPoker converter is tested on files from 2010; nobody has reported on
what the current client writes, so the import cells are ❓.

⁵ **Winning Poker Network** terms are unusually precise: §4.1.3 allows
digital trackers and HUDs built from hands the player took part in — never the
hand in progress — and §4.1.8 even allows automatic notes from the player's own
hands. WPN also turned ScreenShield on by default on 4 November 2026 and says it
is evaluating a broader ban on third-party software used alongside its client.
No decision has been announced; this row may move to 🚫. As of September 2026,
WPN's active rooms are listed as ACR, Black Chip Poker, Ya Poker and PokerKing;
True Poker no longer appears, so its current activity is unverified until
someone sees real tables there.

⁶ **Chico** is a network of its own — BetOnline and SportsBetting, plus
TigerGaming until 28 October 2026 — not part of WPN. fpdb's BetOnline converter was written for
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

The French rooms of 2010 – 2016 (Everest, Titan, PKR, Partouche, MyPok,
EuroPoker…) are on [Poker networks and room history](Poker-networks-and-room-history#france-2010--2026).

</details>

---

## Room rules on HUDs

Whether fpdb *can* read a room is a different question from whether the room's
terms let you run a HUD at its tables — and that is decided by the operator, not
the network. PMU PLAY, partypoker.fr, bwin.fr and bet365 deal the same iPoker
tables under four separate sets of French terms.

The table keeps the three questions apart: what the terms say, what they
restrict even where a HUD is allowed, and what works technically.

| Room | Live third-party HUD (terms) | Restrictions | Technical notes |
|---|---|---|---|
| PokerStars (classic client: .com, .fr, …) | **Allowed, with conditions** | Stats only from hands you collected yourself; no dynamic HUD that changes with the game situation, no positional HUD | |
| Winamax | **Allowed, with conditions** | Classic HUD only; dynamic and positional features are not allowed | |
| iPoker skins | **Allowed, with conditions** | No dynamic or positional HUD | Several skins also ship a built-in HUD |
| 888poker | **Allowed, with conditions** | No data mining, real-time strategy advice or seat-selection scripts ¹⁹ | PT4's HUD on SNAP tables: Windows only |
| Winning Poker Network (ACR, …) | **Explicitly allowed** (§4.1.3) | Only hands you took part in, never the hand in progress; a broader ban is under review ⁵ | |
| Unibet.fr | **To be confirmed** | Rules mention opponent-analysis software without settling the case of a personal tracker ² | PT4 and Hand2Note run a live HUD; fpdb's is in progress ([#729](https://github.com/jejellyroll-fr/fpdb-3/issues/729)) |
| Betclic | **To be confirmed** | Built-in real-time stats removed; no explicit ban found ¹ | Not tried |
| GGPoker | **Forbidden** since 15 October 2026 | Even a tracker merely running next to the client ³ | |
| partypoker.com | **Forbidden** since June 2019 ⁴ | | Downloaded hands have anonymous opponents |
| WPT Global | **Forbidden** at the tables | Hand import for review is allowed | |
| CoinPoker | **Forbidden** (terms updated 17 June 2026) | Personal analysis away from the tables is allowed | |
| Ignition / Bovada / Ozoon | **Technically possible** | | Anonymous tables: stats only last a session; PT4 needs its hand grabber ²⁰ |
| PMU PLAY, partypoker.fr, bwin.fr, bet365.fr | **No clause found** | Check your own operator's terms | |

This is a summary of published operator rules and of the poker press, not legal
advice, and rules change more often than this page does. Reviewing your own
hands after a session is the part few rooms object to; the live HUD is the part
rooms have opinions about.
