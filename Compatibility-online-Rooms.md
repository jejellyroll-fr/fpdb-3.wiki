# Compatibility — online rooms

Which rooms fpdb reads, per country, per format, and per platform. This page is
about *rooms and formats*; for the test tier of each converter — golden-covered,
legacy, or switched off — see
[PARSER_SUPPORT.md](https://github.com/jejellyroll-fr/fpdb-3/blob/development/PARSER_SUPPORT.md).

**Legend**

| | |
|---|---|
| **OK** | Works |
| **KO** | Does not work |
| **?** | Unknown — nobody has reported either way |
| **✔ / ✘** in *Tested* | Whether anyone has actually verified the row |

A **?** is an invitation. If you play one of those, tell us what you see in an
[issue](https://github.com/jejellyroll-fr/fpdb-3/issues) — a row moving from `?`
to `OK` or `KO` is a real contribution. If you attach a screenshot, please read
[[Screenshots and privacy|Screenshots-and-privacy]] first.

**Last reviewed against release 3.6.0.**

---

## French (Portugal and Spain shared pool) online Rooms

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
|                  |         |               |           | Standard               | ?       | ?     | OK     | ?      | ?   | ✘      |
|                  |         |               |           | KO                     | ?       | ?     | ?     | ?      | ?   | ✘      |
| PokerStars       | France  | PokerStars    | CG        | Hold'em                | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  | Portugal|               |           | Omaha                  | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  | Spain   |               |           | Fusion                 | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  |         |               | SNG       | Spin & Go              | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  |         |               | MTT       | Progressive KO         | ?       | ?     | ?     | ?      | ?   | ✘      |
| Betclic          | France  | iPoker        | CG        | Hold'em                | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  | Portugal|               |           | Omaha                  | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  | Spain   |               | SNG       | Twister                | OK      | OK    | OK    | OK     | OK  | ✔      |
|                  |         |               | MTT       | Classic                | OK      | OK    | OK    | OK     | OK  | ✔      |
| Parions(FDJ)     | France  | iPoker        | CG        | Hold'em                | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               |           | Omaha                  | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | SNG       | Twister                | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | MTT       | Classic                | ?       | ?     | ?     | ?      | ?   | ✘      |
| PMU              | France  | iPoker(new    | CG        | Hold'em                | ?       | ?     | ?     | ?      | ?   | ✔      |
|                  |         |               |           | Omaha                  | ?       | ?     | ?     | ?      | ?   | ✔      |
|                  |         |               |           | Spot                   | ?       | ?     | ?     | ?      | ?   | ✔      |
|                  |         |               | SNG       | Jackpot Sit & Go       | ?       | ?     | ?     | ?      | ?   | ✔      |
|                  |         |               | MTT       | Deepstack              | ?       | ?     | ?     | ?      | ?   | ✔      |
| Party/bwin       | France  | PartyPoker    | CG        | Hold'em                | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  | Portugal|               |           | Omaha                  | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  | Spain   |               | SNG       | Jackpot Sit & Go       | ?       | ?     | ?     | ?      | ?   | ✘      |
|                  |         |               | MTT       | Deepstack              | ?       | ?     | ?     | ?      | ?   | ✘      |
| Unibet           | France  | Relax Gaming  | CG        | Hold'em                | KO      | KO    | KO    | KO     | KO  | ✔      |
|                  |         |               |           | Omaha                  | KO      | KO    | KO    | KO     | KO  | ✔      |
|                  |         |               | SNG       | HexaPro                | KO      | KO    | KO    | KO     | KO  | ✔      |
|                  |         |               | MTT       | Bounty                 | KO      | KO    | KO    | KO     | KO  | ✔      |

¹ **New in 3.6.0.** Fast-Fold pools are driven by a dedicated engine that reads
the Winamax client log and the table window rather than the hand history, because
on these tables the hero has already moved on by the time a hand is imported.
Setup and requirements: [[HUD — Fast-Fold tables|HUD-Fast-Fold-tables]].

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
| CoinPoker         | Com     | CoinPoker     | —         | *(all)*             | —       | —     | —    | **off**| **off** | —  |
| Blockchain Poker  | Crypto  | Blockchain    | CG        | Hold'em             | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               |           | Omaha               | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               | SNG       | Crypto Sit & Go     | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               | MTT       | Crypto Tournaments  | ?       | ?     | ?    | ?      | ?   | ✘      |
| Kraken Poker      | Crypto  | Kraken Poker  | CG        | No-Limit Hold'em    | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               |           | Pot-Limit Omaha     | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               | SNG       | Crypto Sit & Go     | ?       | ?     | ?    | ?      | ?   | ✘      |
|                   |         |               | MTT       | Crypto Tournaments  | ?       | ?     | ?    | ?      | ?   | ✘      |

**CoinPoker is switched off in this build.** Its converter, packet-capture
pipeline and Unity table detection are all still in the tree and its tests still
run — but the room is forced off in the configuration, keeps no converter
binding, and its live-capture tab is hidden. It therefore does not appear in site
preferences, report filters, auto-import or the HUD. The switch is `DISABLED_SITES`
in `fpdb_3_legacy/disabled_sites.py`; re-enabling it is a one-line change, not a
restoration of deleted files.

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

