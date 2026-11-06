# Compatibility — online rooms

Which rooms fpdb reads, per country, per format, and per platform. This page is
about *rooms and formats*; for the test tier of each converter — golden-covered,
legacy, or switched off — see
[PARSER_SUPPORT.md](https://github.com/jejellyroll-fr/fpdb-3/blob/development/PARSER_SUPPORT.md).

![PokerStars.COM demo hands imported and displayed by fpdb](Images/hand-viewer.png)

**Legend**

| | |
|---|---|
| **OK** | Works |
| **KO** | Does not work |
| **?** | Unknown — nobody has reported either way |
| **—** | Not applicable — the room ships no client for that platform |
| **✔ / ✘** in *Tested* | Whether anyone has actually verified the row |

A **?** is an invitation. If you play one of those, tell us what you see in an
[issue](https://github.com/jejellyroll-fr/fpdb-3/issues) — a row moving from `?`
to `OK` or `KO` is a real contribution. If you attach a screenshot, please read
[[Screenshots and privacy|Screenshots-and-privacy]] first.

**Last reviewed on 28 August 2026, against release 3.8.0.** The French
section reflects the December 2024 – July 2026 reshuffle of that market; the
other sections have not been re-checked since 3.6.0.

---

## French online rooms

The French market was reshuffled between the end of 2024 and the middle of 2026.
Four rooms changed network, one brand disappeared into another, and one new room
opened:

- **December 2024** — Betclic left iPoker and switched to a client of its own,
  giving up the shared FR/ES/PT liquidity.
- **February 2025** — PMU left the PartyPoker network for iPoker.
- **2 September 2025** — partypoker and bwin followed it, which closed the
  PartyPoker Europe (FR/ES) network for good. This was a ring-fenced-market move:
  partypoker.com is unaffected and still runs on its own network — see the *Com*
  section below.
- **24 March 2026** — Parions Sport en Ligne (FDJ) was folded into **Unibet.fr**
  after FDJ's takeover of Kindred. The brand no longer exists; its poker players
  left iPoker for FDJ United's Relax Gaming platform.
- **31 March 2026** — PMU Poker was rebranded **PMU PLAY**.
- **2 July 2026** — **bet365** opened its French poker room on iPoker Europe,
  sharing liquidity with bwin, partypoker, PMU PLAY and the Spanish pool.

The *Network* column is what each room runs on **today**, and it is what decides
which converter reads your files: a room that changed network also changed
hand-history format. Archives written before a migration are still read by the
converter of the network they were written on.

The FR/ES/PT shared pool is no longer market-wide either — Winamax, PokerStars
and the iPoker rooms cross borders, Betclic and Unibet do not.

| Room             | Country | Network       | Game Type | Format Game            | Windows | macOS | Linux | Import | HUD | Tested |
|------------------|---------|---------------|-----------|------------------------|---------|-------|-------|--------|-----|--------|
| Winamax          | France  | Winamax       | CG        | Hold'em                | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  | Portugal|               |           | Omaha                  | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  | Spain   |               |           | Omaha 5 cards          | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  |         |               |           | Stud 7 cards           | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  |         |               |           | Draw 5 cards           | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  |         |               |           | Floop                  | KO      | KO    | KO    | KO     | KO  | ✔      |
|                  |         |               |           | Escape Hold'em/Omaha   | OK      | OK    | OK    | OK     | OK¹ | ✔      |
|                  |         |               |           | Go Fast                | OK      | OK    | OK    | OK     | OK¹ | ✔      |
|                  |         |               |           | Splash Pot / Drop Pot  | OK      | OK    | OK    | OK     | OK¹ | ✔      |
|                  |         |               | SNG       | Expresso/Nitro         | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  |         |               |           | Don                    | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | MTT       | Mystery                | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               |           | Standard               | ?       | ?     | OK    | ?      | ?   | ✘      |
|                  |         |               |           | KO                     | ?       | ?     | ?     | ?      | ?   | ✘      |
| PokerStars       | France  | PokerStars    | CG        | Hold'em                | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  | Portugal|               |           | Omaha                  | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  | Spain   |               |           | Fusion                 | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  |         |               | SNG       | Spin & Go              | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  |         |               | MTT       | Progressive KO         | ?       | ?     | ?     | ?      | ?   | ✘      |
| Betclic          | France  | Betclic       | CG        | Hold'em                | ?       | ?     | ?     | ?      | ?   | ✘      |
| *(current)*      |         | (in-house)²   |           | Omaha                  | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | SNG       | Sit & Go               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | MTT       | Classic                | ?       | ?     | ?     | ?      | ?   | ✘      |
| Betclic          | France  | iPoker        | CG        | Hold'em                | OK      | OK    | OK    | OK     | OK  | ✔      |
| *(archives up*   | Portugal| *(until Dec*  |           | Omaha                  | OK      | OK    | OK    | OK     | OK  | ✔      |
| *to Dec 2024)*   | Spain   | *2024)*       | SNG       | Twister                | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  |         |               | MTT       | Classic                | OK      | OK    | OK    | OK     | OK  | ✔      |
| PMU PLAY         | France  | iPoker        | CG        | Hold'em                | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  | Spain   | *(since 2025)*|           | Omaha                  | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | SNG       | Twister                | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | MTT       | Deepstack              | ?       | ?     | ?     | ?      | ?   | ✘      |
| partypoker/bwin  | France  | iPoker        | CG        | Hold'em                | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  | Spain   | *(since Sept* |           | Omaha                  | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         | *2025)*       | SNG       | Twister                | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | MTT       | Deepstack              | ?       | ?     | ?     | ?      | ?   | ✘      |
| bet365           | France  | iPoker        | CG        | Hold'em                | ?       | —³    | —³    | ?      | ?   | ✘      |
|                  | Spain   | *(since July* |           | Omaha                  | OK      | —³    | —³    | OK     | OK  | ✔      |
|                  |         | *2026)*       | SNG       | Twister                | ?       | —³    | —³    | ?      | ?   | ✘      |
|                  |         |               | MTT       | Multi-table Tournament | ?       | —³    | —³    | ?      | ?   | ✘      |
| Unibet           | France  | Relax Gaming⁴ | CG        | Hold'em                | KO      | KO    | KO    | KO     | KO  | ✔      |
|                  |         |               |           | Omaha                  | KO      | KO    | KO    | KO     | KO  | ✔      |
|                  |         |               | SNG       | HexaPro                | KO      | KO    | KO    | KO     | KO  | ✔      |
|                  |         |               | MTT       | Bounty                 | KO      | KO    | KO    | KO     | KO  | ✔      |

**Gone.** *Parions Sport Poker (FDJ)* had its own row here until this revision.
The brand was retired on 24 March 2026 and its players were moved to Unibet.fr,
so there is nothing left to test — read the Unibet row instead. Hand histories
written by the Parions Sport client before that date are iPoker files and still
import as such.

¹ **New in 3.6.0.** Fast-Fold pools are driven by a dedicated engine that reads
the Winamax client log and the table window rather than the hand history, because
on these tables the hero has already moved on by the time a hand is imported.
Setup and requirements: [[HUD — Fast-Fold tables|HUD-Fast-Fold-tables]].

² Betclic left iPoker in December 2024 for a client written in-house. fpdb ships
an iPoker skin for Betclic and it is the one that read the old client, but nobody
has reported yet what the new one writes, so the current rows are back to `?`.
The `OK` marks below them describe the iPoker-era files, which still import.

³ bet365 ships no macOS or Linux client for its French room at the moment —
Windows and mobile only — so there is no macOS or Linux cell to verify.
Pot-Limit Omaha cash on Windows was verified against real hand histories on
6 November 2026 (see the Omaha row); the other formats are still unconfirmed.
The room opened on 2 July 2026 and fpdb's iPoker converter already carries a
bet365 skin.

⁴ FDJ United runs Unibet.fr on the Relax Gaming platform, and moved the former
Parions Sport en Ligne players onto it in March 2026. Relax writes no hand
history fpdb can read, which is why every Unibet cell is `KO` — this is a room
limitation, not a missing converter.

### Room rules on HUDs

Whether fpdb *can* read a room is a different question from whether that room's
terms let you run a HUD at its tables, and the second question is decided by the
operator, not by the network. PMU PLAY, partypoker, bwin and bet365 deal the same
iPoker tables under four separate sets of French terms.

Two rooms publish an explicit permission: **PokerStars.fr** and **Winamax.fr**
both allow tracking software that displays statistics built *only* from the hands
the player collected themselves, and both name third-party trackers in their
rules. **Betclic** removed real-time statistics from its tables, and the current
**Unibet.fr** rules forbid software that compiles and analyses opponents' game
data — on those two, treat a live HUD as out of bounds even though the import
side may work. For **PMU PLAY**, **partypoker.fr**, **bwin.fr** and **bet365.fr**
no equivalent French clause has been found either way; check your own operator's
terms before running the HUD.

This is a summary of published operator rules, not legal advice, and rules change
more often than this page does. Post-session analysis of your own hands is the
part nobody objects to; the live HUD is the part rooms have opinions about.

---

## Com online Rooms

| Room              | Country | Network     | Game Type | Format Game         | Windows | macOS | Linux | Import | HUD | Tested |
|-------------------|---------|-------------|-----------|---------------------|---------|-------|-------|--------|-----|--------|
| PokerStars        | Com     | PokerStars  | CG        | Hold'em             | OK      | OK    | OK    | OK     | OK  | ✔      |
|                   |         |             |           | Omaha               | OK      | OK    | OK    | OK     | OK  | ✔      |
|                   |         |             | SNG       | Spin & Go           | OK      | OK    | OK    | OK     | OK  | ✔      |
|                   |         |             | MTT       | Progressive KO      | ?       | ?     | ?     | ?      | ?   | ✘      |
| 888poker          | Com     | 888poker    | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | Blast               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Rakeback            | ?       | ?     | ?     | ?      | ?   | ✘      |
| partypoker        | Com     | PartyPoker  | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | FastForward         | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Bounty Hunter       | ?       | ?     | ?     | ?      | ?   | ✘      |
| GGNetwork         | Com     | GGNetwork   | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | Sit & Go             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Multi-table Tournament | ?     | ?     | ?     | ?      | ?   | ✘      |
| WPT Global        | Com     | WPT Global  | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | Sit & Go             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Multi-table Tournament | ?     | ?     | ?     | ?      | ?   | ✘      |
| IDNPoker          | Com     | IDNPoker     | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | Sit & Go             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Multi-table Tournament | ?     | ?     | ?     | ?      | ?   | ✘      |
| iPoker            | Com     | iPoker       | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | Sit & Go             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Multi-table Tournament | ?     | ?     | ?     | ?      | ?   | ✘      |
| Svenska Spel      | Com     | Svenska Spel | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | Sit & Go             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Multi-table Tournament | ?     | ?     | ?     | ?      | ?   | ✘      |
| PaiWangLuo (Bodog)| Com     | Bodog        | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | Sit & Go             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Multi-table Tournament | ?     | ?     | ?     | ?      | ?   | ✘      |
| PokerBaazi        | Com     | PokerBaazi   | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | Sit & Go             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Multi-table Tournament | ?     | ?     | ?     | ?      | ?   | ✘      |
| Pokerdom          | Com     | Pokerdom     | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | Sit & Go             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Multi-table Tournament | ?     | ?     | ?     | ?      | ?   | ✘      |
| GGPoker ON        | Com     | GGPoker      | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | SNG       | Sit & Go             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             | MTT       | Multi-table Tournament | ?     | ?     | ?     | ?      | ?   | ✘      |
| 888 US            | Com     | 888poker     | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
| WSOP US           | Com     | WSOP         | MTT       | WSOP Tournament     | ?       | ?     | ?     | ?      | ?   | ✘      |
| SkyPoker          | Com     | SkyPoker     | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
| Adda52            | Com     | Adda52        | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| 9stacks           | Com     | 9stacks      | SNG       | Sit & Go             | ?       | ?     | ?    | ?      | ?   | ✘      |
| Aconcagua Poker   | Com     | Aconcagua    | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             | SNG       | Sit & Go             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             | MTT       | Multi-table Tournament | ?     | ?     | ?    | ?      | ?   | ✘      |
| Betcoin Poker     | Com     | Betcoin      | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| Blockchain Poker  | Com     | Blockchain   | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| Cubeia            | Com     | Cubeia       | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| First Fidelity    | Com     | First Fidelity | CG      | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| GamblerGames      | Com     | GamblerGames | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| Grand Poker       | Com     | Grand Poker  | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| NoLimitCoin Poker | Com     | NoLimitCoin  | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| PokerMIRA         | Com     | PokerMIRA    | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| Pokio             | Com     | Pokio        | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| Spartan Poker     | Com     | Spartan      | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| Wwin              | Com     | Wwin         | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |             |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
| **Chico Poker**  | Com      | Chico Poker   | CG        | Hold'em                | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | SNG       | Sit & Go               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | MTT       | Multi-table Tournament | ?       | ?     | ?     | ?      | ?   | ✘      |
---

## Crypto online Rooms

| Room              | Country | Network       | Game Type | Format Game         | Windows | macOS | Linux | Import | HUD | Tested |
|-------------------|---------|---------------|-----------|---------------------|---------|-------|-------|--------|-----|--------|
| SWC               | Com     | SWC Poker     | CG        | Hold'em             | OK      | OK    | OK    | OK     | OK  | ✔      |
|                   |         |               |           | Omaha               | OK      | OK    | OK    | OK     | OK  | ✔      |
|                   |         |               | SNG       | Spin & Go           | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               | MTT       | Free                | OK      | OK    | OK    | OK     | OK  | ✔      |
| CoinPoker         | Com     | CoinPoker     | —         | *(support disabled)*| —       | —     | —    | —      | —   | —      |
| Blockchain Poker  | Crypto  | Blockchain    | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               | SNG       | Crypto Sit & Go     | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               | MTT       | Crypto Tournaments  | ?       | ?     | ?    | ?      | ?   | ✘      |
| Kraken Poker      | Crypto  | Kraken Poker  | CG        | No-Limit Hold'em    | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               |           | Pot-Limit Omaha     | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               | SNG       | Crypto Sit & Go     | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               | MTT       | Crypto Tournaments  | ?       | ?     | ?    | ?      | ?   | ✘      |

---

## Italian online Rooms

| Room               | Country | Network          | Game Type | Format Game         | Windows | macOS | Linux | Import | HUD | Tested |
|--------------------|---------|------------------|-----------|---------------------|---------|-------|-------|--------|-----|--------|
| PokerStars         | Italy   | PokerStars       | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  | SNG       | Spin & Go           | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  |           | Classic             | OK      | ?     | ?     | ?      | OK  | ✔      |
|                    |         |                  | MTT       | Progressive KO      | ?       | ?     | ?     | ?      | ?   | ✘      |
| People's Poker     | Italy   | People's Poker   | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  | SNG       | Jackpot             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  | MTT       | Multiway            | ?       | ?     | ?     | ?      | ?   | ✘      |
| iPoker.it          | Italy   | iPoker.it        | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
| Betcoin Poker      | Italy   | Betcoin Poker    | CG        | Hold'em             | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  |           | Omaha               | ?       | ?     | ?     | ?      | ?   | ✘      |
| SNAI Poker         | Italy   | SNAI Poker       | CG        | No-Limit Hold'em    | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  |           | Pot-Limit Omaha     | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  | SNG       | Sit & Go            | ?       | ?     | ?     | ?      | ?   | ✘      |
|                    |         |                  | MTT       | Rapid Tournaments   | ?       | ?     | ?     | ?      | ?   | ✘      |
