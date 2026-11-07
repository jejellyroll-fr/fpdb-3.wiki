# Poker networks and room history

Which network was your room on when it wrote those old hand histories? This
page answers that, for rooms that still exist and for rooms that closed years
ago. For whether fpdb reads a room **today**, see
[[Compatibility online Rooms|Compatibility-online-Rooms]].

**Last reviewed on 7 November 2026.**

---

## Brand, network, market: three different things

A poker room is three things at once, and they change independently:

- **The brand** — the name the player sees: *bwin*, *Betclic*, *PMU*.
- **The network** (or engine) — the software that deals the cards and **writes
  the hand histories**. This is what decides which fpdb converter reads your
  files.
- **The market** — the licence the room plays under: .com, .fr, .it, a US
  state…

A brand can change network without changing its name, and its hand-history
format changes with it. bwin has been on three networks in a row:

```
bwin  ──►  Ongame  ──►  partypoker (2012)  ──►  iPoker (FR/ES, September 2025)
```

So this page records a room as a **room × period**: *Betclic on iPoker, up to
December 2024* and *Betclic on its own client, since then* are two different
lines, because they need two different converters. **Files written before a
move are still read by the converter of the network they were written on.**

### Vocabulary

**Status** — one of:

| Status | Meaning |
|---|---|
| active | still dealing real-money poker |
| network-migrated | the brand lives on, on another network |
| rebranded | same room, new name |
| merged | folded into another brand of the same group |
| acquired | bought, and its players moved to the buyer |
| defunct | stopped, with no successor |
| bankrupt | stopped through insolvency |
| license-withdrawn | the regulator suspended or withdrew its licence |
| legal-shutdown | stopped by law enforcement or a ban |

**Closure reason** — regulation, bankruptcy, merger, acquisition, legal-action,
economics, network-closure, fraud/insolvency, or *unspecified* when no reliable
source says.

**Clients** — D desktop, M mobile, W web/browser.

**Evidence** — rooms marked *evidence: low* are attested only by old
listings or marketing pages. Their dates and reasons are left unspecified
rather than guessed.

---

## Networks and their fpdb converter

| Network | Also known as | Years (poker) | Main market | fpdb converter | Status |
|---|---|---|---|---|---|
| **PokerStars** | Stars | 2001 – | worldwide, regulated | PokerStars | active |
| **partypoker** | PartyGaming, Party | 2001 – | worldwide, regulated | PartyPoker | active |
| **888** | Pacific Poker | 2002 – | worldwide, regulated | PacificPoker | active |
| **iPoker** | Playtech Poker | c. 2004 – | Europe, regulated | iPoker | active |
| **Winamax** | — | 2006 – | France, Spain, Portugal | Winamax | active |
| **Winning Poker Network** | WPN, ex-Yatahay | 2011 – | US-facing, international | Winning | active |
| **Chico** | Chico Poker Network | 2010s – | US-facing | BetOnline (old client only) | active (BetOnline, SportsBetting; TigerGaming closed October 2026) |
| **PaiWangLuo** | PWL, Bodog network | 2000s – | Americas, Asia | Bovada | active |
| **GGNetwork** | GG | 2014 – | worldwide, regulated | GGPoker | active |
| **Relax Gaming** | — | 2020s – | regulated Europe (Unibet) | Unibet | active |
| **WPT Global** | — | 2020s – | international | — | active |
| **CoinPoker** | — | 2017 – | crypto | CoinPoker (disabled) | active |
| **SWC Poker** | Seals With Clubs | 2010s – | crypto | SealsWithClubs | active |
| **Ongame** | PokerRoom, bwin/Ongame | 1999 – 2016 | Europe | OnGame | defunct (network-closure) |
| **Boss Media / IPN** | International Poker Network | 2000s – 2014 | Europe | Boss | defunct (network-closure) |
| **Microgaming / Prima / MPN** | Microgaming Poker Network | c. 2003 – 2020 | Europe | Microgaming | defunct (economics) |
| **Entraction** | IGT Poker | c. 2004 – 2012 | Europe, Nordics | Entraction | defunct (network-closure) |
| **CryptoLogic** | — | 2000s – 2010 | Europe | — | defunct |
| **UltimateBet** | UB | 2001 – 2008 | US, international | Absolute | merged into Cereus |
| **Cereus** | Absolute Poker + UltimateBet | 2008 – 2011 | US, international | Absolute | legal-shutdown (Black Friday) |
| **Full Tilt** | — | 2004 – 2011; brand to 2021 | worldwide | Fulltilt | acquired by PokerStars |
| **Cake** | Cake Poker Network | 2004 – 2012 | US-facing | Cake | rebranded Revolution |
| **Revolution Gaming** | ex-Cake | 2012 – late 2010s | US-facing | Cake | defunct |
| **Horizon** | successor to Cake | 2016 – 2025 | US-facing | — | defunct, 30 November 2025 |
| **Merge Gaming** | Merge | c. 2005/2006 – June 2025 | US-facing | Merge | defunct (poker closure reported June 2025, after years of near-empty tables) |
| **Everleaf** | — | 2000s – 2013 | Europe, US-facing | Everleaf | license-withdrawn (Malta, July 2013) |
| **Yatahay** | — | c. 2007 – 2011 | US-facing | — | rebranded Winning Poker Network |
| **Everest** | Everest Poker | 2000s – 2012 standalone | Europe, France | Everest | network-migrated to iPoker |
| **PKR** | PKR 3D | 2006 – 2016 own; 2016 – 2017 MPN | Europe | PKR | bankrupt |
| **Unibet standalone** | Unibet Poker | 2014 – 2020s | Europe | Unibet | network-migrated to Relax |
| **Partouche** | — | 2010 – 2013 | France | — | defunct |
| **Planet Poker** | — | 1998 – c. 2017 | US, international | — | defunct |
| **Enet**, **Betfair** (own client) | — | 2000s | Europe | Enet, Betfair | legacy converters |

**Less documented networks.** Action Poker Network, Melita Gaming Network,
Flash Poker Network, BugsysClub / PokerPages, PokerNexus / Chartwell, Gold Chip
/ DobroSoft, 3Piggs and SilverSands are attested in period listings but little
else survives — *evidence: low*. fpdb has no converter for any of them.

---

## Timeline

Start years for the networks of the early 2000s are approximate, to a year
or two.

```mermaid
gantt
    title Online poker networks, 1998–2026
    dateFormat YYYY
    axisFormat %Y
    section Pioneers
    Planet Poker              :1998, 2017
    PokerRoom / Ongame        :1999, 2016
    UltimateBet               :2001, 2008
    Cereus (Absolute + UB)    :2008, 2011
    section Still dealing
    partypoker                :2001, 2026
    PokerStars                :2001, 2026
    888                       :2002, 2026
    iPoker                    :2004, 2026
    Bodog / PaiWangLuo        :2004, 2026
    Winamax                   :2006, 2026
    WPN (ex-Yatahay)          :2011, 2026
    Chico                     :2012, 2026
    GGNetwork                 :2014, 2026
    Unibet / Relax            :2014, 2026
    WPT Global                :2022, 2026
    section European networks
    CryptoLogic               :2002, 2010
    Microgaming / MPN         :2003, 2020
    Boss Media / IPN          :2004, 2014
    Entraction                :2004, 2012
    Everest (standalone)      :2005, 2012
    PKR                       :2006, 2017
    section US-facing networks
    Full Tilt                 :2004, 2011
    Cake                      :2004, 2012
    Revolution                :2012, 2018
    Merge                     :2006, 2025
    Yatahay                   :2007, 2011
    Horizon                   :2016, 2025
```

The Merge bar runs to its reported closure in June 2025, but most of its traffic
was gone well before: by 2021 Carbon Poker was one of the last rooms left on a
nearly deserted network. See [Merge Gaming](#merge-gaming-2005--2025) below.

**The three breaks**

- **1 January 1998** — Planet Poker deals the first documented real-money
  online hand.
- **October 2006 — UIGEA.** The US Unlawful Internet Gambling Enforcement Act
  pushes partypoker, 888, Ongame, CryptoLogic and most European networks out of
  the United States.
- **15 April 2011 — Black Friday.** US federal authorities seize the domains of
  PokerStars, Full Tilt and Absolute Poker / UltimateBet (Cereus). Agreements on
  20 April 2011 give PokerStars and Full Tilt their domains back so US players
  can be repaid. Cereus never recovers; Full Tilt is bought by PokerStars in
  2012.
- **2012 – 2020 — consolidation.** Entraction closes at the end of 2012, bwin
  leaves Ongame for partypoker the same year, Boss / IPN closes in 2014, Ongame
  in 2016 and the Microgaming Poker Network in May 2020. iPoker takes in a large
  share of their operators, a move still visible in RedStar (2019), BestPoker
  (2020), Svenska Spel (2023), Sky Poker (2025), PMU (2025) and bwin.fr /
  partypoker.fr (2025).
- **2026 — brands and engines part ways.** PokerStars launches on FanDuel in
  the US on Playtech's iPoker engine (1 April), while in the UK Betfair (August),
  PokerStars UK (October) and Paddy Power (October) move the other way, from
  iPoker or the old PokerStars.uk client onto PokerStars on Betfair. A brand
  name alone no longer tells you which converter reads a file.

---

## Rooms through time

One line per room, with the networks it has been on in order. Defunct rooms
link to their domain on the Wayback Machine, the best surviving primary source
once a site is gone.

### Rooms still dealing

| Room | Networks over time | Market | Clients | Status |
|---|---|---|---|---|
| PokerStars | PokerStars | worldwide | D/M | active |
| PokerStars on Betfair | iPoker (Betfair Poker, until 13 August 2026) → PokerStars (from 13 August); PokerStars UK migration completed 7 October 2026 | UK | D/M | active |
| PokerStars UK (old client) | PokerStars | UK | D/M | merged into PokerStars on Betfair, 7 October 2026; the old PokerStars.uk software no longer deals |
| Paddy Power Poker | iPoker → PokerStars on Betfair (28 October 2026) | UK, Ireland | D/M | network-migrated |
| PokerStars on FanDuel | iPoker (launched 1 April 2026) | United States (MI, NJ, PA); Ontario | D/M | active; PokerStars brand on the iPoker engine — import as iPoker, fpdb untested |
| BetRivers Poker | Run It Once Poker → BetRivers US network | United States (MI, PA, DE, WV) | D/M | active |
| partypoker | partypoker | worldwide | D/M | active; .fr and .es moved to iPoker in September 2025 |
| 888poker / Pacific Poker | 888 | worldwide | D/M | active |
| Winamax | Winamax | FR/ES/PT | D/M | active |
| GGPoker | GGNetwork | worldwide | D/M | active |
| bwin | Ongame → partypoker (2012) → iPoker (FR/ES, September 2025) | Europe | D/M | network-migrated |
| Betclic | Everest/Betclic group → iPoker → own client (December 2024) | France, Europe | D/M | network-migrated |
| PMU / PMU PLAY | partypoker → iPoker (February 2025) | France, Spain | D/M | network-migrated, rebranded PMU PLAY (March 2026) |
| bet365 | iPoker | Europe; France since July 2026 | Windows/M | active |
| Unibet | Microgaming → own (2014) → Relax Gaming | Europe | D/M | network-migrated |
| William Hill | CryptoLogic → iPoker | UK, Europe | D/M | network-migrated |
| Titan Poker | iPoker | international; France 2010 – 2012 | D | active internationally; .fr closed (economics) |
| Betsson, Betsafe | Ongame / MPN → iPoker | Europe | D/M | network-migrated |
| Paf | Ongame / MPN → later engines | Åland, Nordics | D/M | network-migrated |
| Grosvenor | MPN → other platform | UK | D/M | network-migrated after MPN closed |
| RedStar | Cake / MPN → iPoker (2019) | Europe | D | network-migrated |
| BestPoker | Entraction / MPN → iPoker (2020) | Baltics | D | network-migrated |
| Swiss Casinos | iPoker (2020) | Switzerland | D/M | active |
| Svenska Spel | own → iPoker (2023) | Sweden | D/M | network-migrated |
| Sky Poker | own → iPoker (2025) | UK | D/M | network-migrated; move to PokerStars on Betfair announced |
| Americas Cardroom (ACR) | DobroSoft / MyPokerNetwork → Ongame → Yatahay → WPN | US-facing | D/M | active; rebranded ACR Poker in 2023 |
| Black Chip Poker | Merge → WPN (2012) | US-facing | D/M | network-migrated |
| True Poker | Yatahay → WPN | US-facing | D | unverified — no longer listed among WPN's active rooms (September 2026) |
| BetOnline, SportsBetting | Chico | US-facing | D/M | active; SportsBetting took over TigerGaming's accounts in October 2026 |
| Bodog → Ozoon, Bovada, Ignition | Bodog / PaiWangLuo | Americas, Asia | D/M | Bodog rebranded Ozoon in Canada (February 2026) |
| WPT Global | own | international | D/M | active |
| CoinPoker | own | crypto | D/M | active |
| SWC Poker | own | crypto | D | active |
| IDNPoker skins | IDNPoker | Asia | D/M | active |

**2026 US and UK changes.** PokerStars on FanDuel, launched on 1 April 2026 in Michigan, New Jersey and Pennsylvania (and present in Ontario), uses Playtech's iPoker technology and iPoker XML hand histories despite its PokerStars branding; PokerTracker tells users to set it up as iPoker, Zoom tables included. In the UK, the old Betfair Poker product left iPoker on 13 August 2026 for PokerStars software; PokerStars UK player accounts moved to PokerStars on Betfair on 7 October, and Paddy Power Poker followed on 28 October. Sky Poker's move is announced. So four lines must be kept apart: Betfair on iPoker (until August 2026), Betfair UK on PokerStars (since), the old PokerStars.uk client (until October 2026), and PokerStars on FanDuel on iPoker. BetRivers Poker continues the Run It Once product in four regulated states (Michigan, Pennsylvania, Delaware and West Virginia). [Playtech](https://www.playtech.com/playtech-expands-north-american-footprint-integrating-ipoker-into-new-fanduel-poker-product/) · [PokerStars Blog](https://www.pokerstars.com/poker/learn/news/pokerstars-uk-joins-betfair/) · [PokerStars Help](https://www.pokerstars.uk/help/articles/upgr-ps-betfair-uk/) · [BetRivers / Splash the Pot](https://pokerindustrypro.com/news/article/222899-betrivers-poker-launches-splash-pot-across-us)

### Rooms that closed

| Room | Networks over time | Market | Years | Status (reason) | Archive |
|---|---|---|---|---|---|
| Planet Poker | own | US, international | 1998 – c. 2017 | defunct (economics) | [planetpoker.com](https://web.archive.org/web/*/http://planetpoker.com) |
| Paradise Poker | own → Boss / Ongame | international | 1999 – 2010s | merged | [paradisepoker.com](https://web.archive.org/web/*/http://paradisepoker.com) |
| PokerRoom.com | Ongame | Europe, international | 1999 – 2009; relaunched 2012 | defunct (network-closure) | [pokerroom.com](https://web.archive.org/web/*/http://pokerroom.com) |
| UltimateBet / UB | UltimateBet → Cereus | US, international | 2001 – 2011 | legal-shutdown (fraud/insolvency) | [ultimatebet.com](https://web.archive.org/web/*/http://ultimatebet.com) |
| Absolute Poker | own → Cereus | US, international | 2003 – 2011 | legal-shutdown (fraud/insolvency) | [absolutepoker.com](https://web.archive.org/web/*/http://absolutepoker.com) |
| Full Tilt Poker | Full Tilt → PokerStars back end | worldwide | 2004 – 2011; relaunched 2012; brand dropped 2021 | acquired (legal-action) | [fulltiltpoker.com](https://web.archive.org/web/*/http://fulltiltpoker.com) |
| Empire Poker | partypoker | international | early 2000s | merged | [empirepoker.com](https://web.archive.org/web/*/http://empirepoker.com) |
| Everest Poker | Everest → iPoker | Europe, France | 2000s – 2016 (FR) | merged into Betclic | [everestpoker.fr](https://web.archive.org/web/*/http://everestpoker.fr) |
| PKR | PKR 3D → MPN (2016) | Europe; France to 2015 | 2006 – 2017 | bankrupt | [pkr.com](https://web.archive.org/web/*/http://pkr.com) |
| PokerHeaven | Boss / IPN → Ongame + MPN | Europe | 2005 – 2015 | defunct (economics) | [pokerheaven.com](https://web.archive.org/web/*/http://pokerheaven.com) |
| InterPoker | CryptoLogic → Boss / IPN → Ongame | Europe | 2002 – ? | defunct (network-closure) | [interpoker.com](https://web.archive.org/web/*/http://interpoker.com) |
| 24hPoker | Entraction → MPN | Nordics, Europe | ? | merged | [24hpoker.com](https://web.archive.org/web/*/http://24hpoker.com) |
| NoiQ Poker | Entraction / iPoker / MPN | Europe | ? | defunct (unspecified) | [noiqpoker.com](https://web.archive.org/web/*/http://noiqpoker.com) |
| Pokerihuone | Entraction → MPN | Finland | ? | unspecified | [pokerihuone.com](https://web.archive.org/web/*/http://pokerihuone.com) |
| iGame Poker | Entraction → MPN | Europe | ? | network-migrated | [igame.com](https://web.archive.org/web/*/http://igame.com) |
| RedKings | Ongame / MPN | Europe | c. 2006 – 2019 | defunct (economics) | [redkings.com](https://web.archive.org/web/*/http://redkings.com) |
| 32Red Poker | MPN | UK, Europe | ? – 2020 | defunct (network-closure) | [32red.com/poker](https://web.archive.org/web/*/https://www.32red.com/poker/) |
| Tower Gaming | Ongame → Cake / Revolution | Europe | c. 2006 – 2013 | defunct (economics) | [towergaming.com](https://web.archive.org/web/*/http://towergaming.com) |
| Cake Poker / WinCake | Cake → Revolution | US-facing | 2006 – 2010s | defunct | [cakepoker.com](https://web.archive.org/web/*/http://cakepoker.com) |
| Doyle's Room | Tribeca → Cake → Yatahay / WPN | US-facing | 2000s – 2010s | defunct | [doylesroom.com](https://web.archive.org/web/*/http://doylesroom.com) |
| Lock Poker | Merge → Revolution | US-facing | 2000s – 2015 | defunct (fraud/insolvency — unpaid withdrawals) | [lockpoker.eu](https://web.archive.org/web/*/http://lockpoker.eu) |
| RPM Poker | Merge | US-facing | ? – 2012 | acquired; balances moved to other Merge skins | [rpmpoker.com](https://web.archive.org/web/*/http://rpmpoker.com) |
| FeltStars | Merge | US-facing | ? – 2012 | defunct | [feltstars.com](https://web.archive.org/web/*/http://feltstars.com) |
| Hero Poker | Merge | US-facing | ? – 2010s | defunct | [heropoker.com](https://web.archive.org/web/*/http://heropoker.com) |
| Aced Poker | Merge | US-facing | ? – 2010s | defunct (unspecified) | [acedpoker.com](https://web.archive.org/web/*/http://acedpoker.com) |
| OverBet Poker | Merge | US-facing | ? – 2013 | merged into Merge partners | [overbet.com](https://web.archive.org/web/*/http://overbet.com) |
| IronDuke Poker | Merge | US-facing | ? – 2013 | merged | [irondukepoker.com](https://web.archive.org/web/*/http://irondukepoker.com) |
| PokerHost | Merge → other networks | US-facing | ? – 2018 | defunct | [pokerhost.com](https://web.archive.org/web/*/http://pokerhost.com) |
| Carbon Poker | Merge | US-facing | ? – June 2025 | defunct (network-closure) — poker closed; Carbon's casino and sportsbook carry on | [carbonpoker.ag](https://web.archive.org/web/*/http://carbonpoker.ag) |
| PlayersOnly | Merge | US-facing | ? – June 2025 | defunct (network-closure) — poker closed; other products carry on | [playersonly.ag](https://web.archive.org/web/*/http://playersonly.ag) |
| Sportsbook.ag (poker) | Merge | US-facing | ? | unspecified — former Merge partner; poker history still to document | [sportsbook.ag](https://web.archive.org/web/*/http://sportsbook.ag) |
| TigerGaming | Chico | US-facing | 1999 – 28 October 2026 | acquired — accounts moved to SportsBetting.ag | [tigergaming.com](https://web.archive.org/web/*/http://tigergaming.com) |
| Everygame, Juicy Stakes | Cake / Revolution → Horizon | US-facing | ? – 2025 | defunct, 30 November 2025 | — |
| Minted Poker and other Everleaf skins | Everleaf | Europe, US-facing | ? – 2013 | license-withdrawn | — |
| PokerBaazi, Adda52, Spartan Poker, 9stacks | own | India | 2010s – 2025 | legal-shutdown (India's ban on online money games, August 2025) | — |
| Betcoin Poker | own | crypto | ? – 2017 | defunct, 25 December 2017 | — |
| Parions Sport Poker (FDJ) | iPoker | France | 2023 – 2026 | merged into Unibet.fr after FDJ bought Kindred | [parionssport.fdj.fr](https://web.archive.org/web/*/https://enligne.parionssport.fdj.fr) |

### Merge Gaming, 2005 – 2025

Merge is a good example of why a tracker's setup guide is not proof that a
network still deals: PokerTracker 4 still documents Merge auto-import and HUD
setup, long after the tables emptied.

- **2012** — Black Chip Poker leaves Merge for WPN; RPM Poker and FeltStars
  close.
- **2010s** — PokerHost leaves for other networks (it closes in 2018); Hero
  Poker, Aced Poker, OverBet and IronDuke disappear.
- **2021** — Carbon Poker is one of the last rooms left on a nearly deserted
  network.
- **June 2025** — the Merge poker network is reported closed; Carbon and
  PlayersOnly keep their casino and sportsbook but no longer deal poker. Later
  listings (August 2026) still attach Carbon to Merge, without showing any
  real poker activity.

No Merge room is known to deal real-money poker in November 2026. fpdb keeps
its Merge converter so that archives still import.

---

## France, 2010 – 2026

France opened online poker in 2010 under the ARJEL, now the ANJ. The number of
poker licences fell fast: **25** in 2010, 23 in 2011, 16 in 2012, 13 in 2013,
12 in 2014. Across all games, licensed operators went from 35 at the end of
2010 to 17 at the end of 2014.

**French rooms that closed**

| Room | Network | Years | Status (reason) | Archive |
|---|---|---|---|---|
| Titan.fr | iPoker | 2010 – 2012 | defunct (economics) | [titanpoker.fr](https://web.archive.org/web/*/http://titanpoker.fr) |
| Sajoo | Ongame | 2010 – 2011 | merged into bwin | [sajoo.fr](https://web.archive.org/web/*/http://sajoo.fr) |
| Winga Poker | Ongame | 2010 – 2012 | defunct (economics) | [winga.fr](https://web.archive.org/web/*/http://winga.fr) |
| Chili Poker | iPoker / own | ? – 2012 | defunct (economics) | [chilipoker.fr](https://web.archive.org/web/*/http://chilipoker.fr) |
| Barrière Poker | own | 2010 – 2013 | defunct | [barrierepoker.fr](https://web.archive.org/web/*/http://barrierepoker.fr) |
| Partouche.fr | Partouche | 2010 – 2013 | merged; players sent to MyPok | [partouche.fr](https://web.archive.org/web/*/http://partouche.fr) |
| PokerXtrem | Microgaming → Partouche | 2010 – 2013 | merged into MyPok | [pokerxtrem.fr](https://web.archive.org/web/*/http://pokerxtrem.fr) |
| MyPok | Microgaming → Partouche | 2010 – c. 2015 | defunct (economics) | [mypok.fr](https://web.archive.org/web/*/http://mypok.fr) |
| EuroPoker.fr | Ongame | 2011 – 2014 | bankrupt (court liquidation) | [europoker.fr](https://web.archive.org/web/*/http://europoker.fr) |
| ACF Poker | partypoker | 2010 – c. 2015 | defunct | [acfpoker.fr](https://web.archive.org/web/*/http://acfpoker.fr) |
| JOA / MyJoaPok | unspecified | 2010 – 2015 | defunct (economics) | [joaclub.fr](https://web.archive.org/web/*/http://joaclub.fr) |
| TurboPoker | iPoker | 2010 – 2015 | defunct | [turbopoker.fr](https://web.archive.org/web/*/http://turbopoker.fr) |
| PKR.fr | PKR | ? – 2015 | defunct | [pkr.com](https://web.archive.org/web/*/http://pkr.com) |
| Everest.fr | Everest → iPoker | ? – 2016 | merged into Betclic | [everestpoker.fr](https://web.archive.org/web/*/http://everestpoker.fr) |
| Parions Sport Poker | iPoker | 2023 – 2026 | merged into Unibet.fr | see above |

The 2024 – 2026 reshuffle (Betclic, PMU, bwin, partypoker, Parions Sport,
bet365) is told on [[Compatibility online Rooms|Compatibility-online-Rooms]].

---

## Gaps, and how to help

No complete register of every skin ever sold exists. At their peak, some
networks carried 50 to 100 brands at once — one period listing counts 80 iPoker
skins, 77 on Boss / IPN, 100 on Entraction, 47 on Microgaming and 47 on
Everleaf — and many lasted only months. This page aims at every documented
network and every room that mattered or that a converter has to know about;
short-lived white labels are left out unless a source pins down their network
and dates.

To add a closed room, bring **two references**: a Wayback capture of its
official domain, and a secondary or regulatory source that explains the
closure. Without them, the room goes in as *evidence: low* with its dates and
reason left unspecified.

Useful starting points: Pokerfuse and PokerNews for network closures and
migrations, Playtech for iPoker, the US Department of Justice for Black Friday
and Full Tilt, and the ANJ (formerly ARJEL) for French licences.

If you still have hand histories from a closed room, they are valuable: a
sample lets us check which converter reads it. Open an
[issue](https://github.com/jejellyroll-fr/fpdb-3/issues) — and read
[[Screenshots and privacy|Screenshots-and-privacy]] before attaching anything.
