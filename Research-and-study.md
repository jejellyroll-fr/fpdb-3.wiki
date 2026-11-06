# Research and study

New in 3.10.0. Two screens answer questions about the hands in your database:

- the **Study Explorer**, for a reader who starts from a poker spot;
- the **Research Browser**, for a power user who builds the question by hand.

Both rest on the same **situational analysis**: every decision in every hand is
stored with the situation it was taken in (facing an open, facing a 3-bet, a
continuation bet, a donk bet, a check-raise…), the position, the stack depth, the
pot type and the board. A question is then a filter over those situations, and
every number can be opened down to the hands behind it.

![Study Explorer: choose a spot, and every panel shares its population](Images/study-explorer-landing.png)

## Situational analysis

Every decision the players made, grouped by situation. This is the map the rest
is built on: a spot that does not appear here has no hands in your database.

![Every decision by situation in the Research Browser](Images/research-frequencies.png)

One situation, one number: how often a player folds when facing a 3-bet, with the
sample size and the hands behind it.

![Fold to 3-bet: one number over one population](Images/research-summary.png)

The same situation, broken down: by street, by position, by board, by bet size
faced.

![Folding to a continuation bet, street by street](Images/research-table.png)
![Three-betting by seat against a single raise](Images/research-position.png)
![Results by board texture](Images/research-board.png)
![Folding to a flop continuation bet, by its size](Images/research-sizing.png)

Any row opens its hands:

![The hands behind a row](Images/research-hands.png)

## Study Explorer

Pick a spot. The study opens on an overview, then on panels that share its
population: sizing, a position matrix, a board heatmap, the 13×13 range grid,
hand strength and profit. Three study packs ship: NLHE 6-max, PLO and MTT.

![First in, preflop: the study overview](Images/study-preflop-overview.png)
![Range grid of a preflop study](Images/study-range-grid.png)
![Board heatmap of a single-raised pot](Images/study-board-heatmap.png)
![Position matrix facing an open](Images/study-position-matrix.png)

**Biggest differences vs field** lists the spots where you play most unlike the
rest of the database, with enough hands to mean something.

![Biggest differences vs field](Images/study-differences.png)

## The HUD uses the same situations

Dynamic HUD panels are rules over the same situations: *when this is the spot*,
show these stats. They ask before turning on, and never show at PokerStars tables.

![Dynamic panel rules in HUD Preferences](Images/hud-preferences-dynamic-panels.png)

## Read more

- [Study Explorer quick start](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/study-explorer-quick-start.md)
- [Research Browser in five minutes](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/research-quick-start.md)
- [Reading differences responsibly](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/reading-differences.md)
- [Reading the visualizations](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/study-visualizations.md)
- [Research for Omaha](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/research-omaha.md) and [for tournaments](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/research-tournaments.md)
- [Analytics concepts](https://github.com/jejellyroll-fr/fpdb-3/blob/development/docs/analytics-concepts.md)

All the players in these pictures are invented: they come from the demo database
built by `tools/make_demo_workspace.py`.
