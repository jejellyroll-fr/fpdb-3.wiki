# Reports and graphs

Everything under *Cash* and *Tournament*. They share a filter panel and they all
read the same database, so they agree with each other — and with the HUD, once
its cache is current.

## The filters

Every report opens with a filter panel: date range, site, stakes, game type,
limit type, seat count, and a minimum number of hands.

**The minimum-hands filter is the one that matters.** A report with no floor is
mostly players you saw for four hands, and four hands produce numbers like 0% and
100%. Raise it until the table is people you actually have a read on.

## Cash

### Ring Player Stats (`Ctrl+P`)

The core table: one row per player, with VPIP, PFR, aggression figures, showdown
figures and winrate. Sort by any column.

Start here. Most questions about your own game are answered by finding your row
and comparing it to the regulars below it.

![Ring Player Stats dashboard with 2,000 fictional demo hands](Images/ring-player-stats.png)

### Graphs (`Ctrl+G`)

Your results over time. Three lines:

| Line | What it is |
|---|---|
| **Profit** | Everything |
| **Showdown** | Money won and lost in pots that reached showdown |
| **Non-showdown** | Money won and lost in pots that did not |

The split is the point. A profit line that is flat can be a showdown line rising
and a non-showdown line falling — which is a specific, fixable problem, and
invisible on the total.

**Refresh Graph** re-reads with the current filters; **Export to File** saves the
image.

![Profit graph generated from the same demo hands](Images/graphs.png)

### Session Stats (`Ctrl+S`)

Your play cut into sessions rather than hands, with a hand breakdown across the
levels shown. Useful for questions the hand-by-hand view cannot answer: how long
your sessions run, and whether the late ones look like the early ones.

![Session graph and session table](Images/session-stats.png)

### Opponents Report (`Ctrl+O`)

The same statistics aimed outward. Its own controls:

| Control | Does |
|---|---|
| **Min hands vs hero:** | Only opponents you have played at least this many hands against |
| **Top N opponents:** | How many rows |
| **Sort by:** | Which statistic decides "top" |
| **Refresh** | Re-read |

**Min hands vs hero** is not the same filter as the global minimum-hands: it
counts hands *against you*, which is the sample your read is actually based on.

![Populated opponents report](Images/opponents-report.png)

### Hand Viewer

The hands themselves, filterable, and the way into the
[[Hand Replayer|Hand-Replayer]].

![Hand Viewer with cards, boards and actions](Images/hand-viewer.png)

## Tournament

*Tournament → Tourney Graphs*, *Tourney Stats* (`Ctrl+T`) and *Tourney Hand
Viewer* are the tournament equivalents, reading tournament results and summaries
rather than cash hands.

They need the tournament summary files as well as the hand histories — set the
**Tournament** path per room in *Configure → Site Settings*.

## Leak detector

A rule-based pass over player statistics that turns them into an exploit.

Each rule describes one detectable leak: the statistics it needs, a **minimum
sample** below which it will not fire, a severity, and the advice that goes with
it. Leaks are ranked by severity as scored against the actual numbers, so the one
at the top is the one most worth acting on rather than merely the first that
matched.

The thresholds are static and configurable. That is a deliberate first version:
a leak is flagged when a player crosses a fixed threshold with a large enough
sample, rather than relative to a pool. Read the output accordingly — a threshold
that is right at 2NL is not necessarily right at 100NL.

The formulas mirror the HUD's exactly, so a leak the detector reports is
consistent with the number you saw at the table.

## Player profiler

Classifies players into types from their statistics:

| | Type | | Type |
|---|---|---|---|
| 🐟 | Fish | 💼 | Reg |
| 📞 | Calling station | 🎯 | TAG |
| 🌪️ | Maniac | 🐌 | Nit |
| ⚡ | LAG | ❓ | Unknown |

Turn it on in *Configure → HUD Preferences → ⚙️ General Settings*, with **Enable
Player Profiling (Categorization)**, and set **Minimum hands required for
profiling**.

**Keep that minimum high.** A category is a summary of a summary, and applied to
a small sample it manufactures confidence that is not there. Anyone below the
floor is reported as Unknown, which is the honest answer.

## When a report looks wrong

| Symptom | Check |
|---|---|
| Empty | *Database → Statistics* — are there hands at all? Then the filters, especially the date range. |
| Your own row looks like an opponent's | **Screen Name** in *Site Settings* does not match your login at the room. |
| History under an old nickname missing | Add it to **Other Aliases** in *Site Settings*. |
| Reports and HUD disagree | Stale HUD cache. *Database → Rebuild HUD Cache*. |
| Slow to open | The database has outgrown SQLite. See [[Databases]]. |
