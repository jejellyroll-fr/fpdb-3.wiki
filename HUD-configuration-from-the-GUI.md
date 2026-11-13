# HUD — configuration from the GUI

Everything on this page used to require editing `HUD_config.xml` by hand. It
still can be — the XML reference is
[[here|How-to-Set-Up-and-Use-the-HUD-with-fpdb‐3-by-editing-HUD_config.xml]] and
is the right tool for a bulk change — but the dialogs are where the day-to-day
work happens.

![HUD Preferences: panels and Available Stats, the Design canvas over the HUD preview, and the inspector](Images/hud-preferences.png)

Four entries under *Configure* do four different jobs, and the names are close
enough to be confusing:

| Menu entry | Scope |
|---|---|
| **Site Settings** | Who you are at each room, and where its files are |
| **Seat Settings** | Which seat you prefer, per table size |
| **HUD Preferences** | What the HUD displays and how it looks |
| **Manage HUD Sites** | Which rooms the HUD is allowed to draw on |

## HUD Preferences

The main dialog, in three tabs.

### 📊 Statistics

Where a HUD profile is laid out. The tab has three panes, as in a design tool:
what can go on the HUD on the left, the panel being edited in the middle, and
the properties of what is selected on the right.

**Profiles** are selected at the top with **Active Profile:**, and managed with
**➕ New Profile**, **📋 Duplicate**, **✏️ Rename**, **🗑️ Delete**. A profile is a
complete HUD — its stats, its layout, its colours, its popups.

Two profile-wide switches sit beside them:

- **Positional panels** — extra blocks keyed to position rather than to seat.
- **Show hero HUD** — whether your own block is drawn. Per profile, so you can
  have it on while reviewing and off while playing.

#### Left: panels and Available Stats

**Panels** are the blocks that make up a multi-panel HUD; **New** and **Delete**
manage them, and picking one shows it on the canvas. A simple profile has a
single entry, *(single grid)*.

**Available Stats** is every statistic fpdb can draw, grouped by street and
searchable. Drag one onto an empty cell of the canvas to put it there, or
double-click it to drop it in the first free cell.

#### Centre: the Design canvas and the HUD Preview

The canvas shows the selected panel cell by cell. Everything is edited on it:

| To… | Do this |
|---|---|
| Move an item | Drag it to an empty cell, or **Alt+arrow** |
| Swap two items | Drop one on the other |
| Add a row below the panel | Drop an item on the dashed row under the last one |
| Insert or delete a row or column | Right-click a cell (only an empty row or column can be deleted) |
| Select | Click, or the arrow keys |
| Edit | Double-click, or **Enter** |
| Remove | **Delete**, or **Remove** |

**Add** opens a menu of the four kinds of item:

| Item | What it is |
|---|---|
| **Statistic…** | A statistic, placed in the first free cell |
| **Text label…** | A column or row header, or a caption. Not a stat. |
| **Separator line** | A horizontal line across the panel (PokerTracker 4's *Horz Line*) |
| **Panel…** | A whole new panel |

**+ Row** and **+ Column** grow the panel. **Undo** and **Redo** (Ctrl+Z,
Ctrl+Shift+Z) walk back and forth through every change to the profile.

**HUD Preview** sits under the canvas and shows the whole HUD as the table will
draw it, with sample values. The splitter between them gives one or the other
more room.

#### Right: the inspector

- **Item Properties** — what the selected cell shows: which stat, the popup it
  opens on click, its span and alignment, its text and background colours.
  The stat and the popup are picked from lists, so a typo cannot slip in.
- **Color Ranges** — the one that makes a HUD readable at a glance. Each stat
  gets a low threshold, a high threshold, and three colours — below, between,
  above. A VPIP under 20 in blue and over 30 in red means you stop reading the
  number and start reading the colour.
- **Group Properties** — for a profile made of panels: the selected panel's
  name, the position it is shown for, its title, border and background
  colours, its opacity, its text colour and the minimum width of its cells.
- **Presentation** — folded by default, its header says how the profile is
  drawn: standard or rich text, the font size, and the gaps between columns
  and between rows.

### 💬 Popup Windows

![A popup's stats on the canvas, its preview under them, and the item and popup properties](Images/hud-preferences-popups.png)

The panels that open when you click a stat block. The tab has the same three
panes as Statistics.

**Select Popup:** picks one; **➕ New Popup**, **📋 Duplicate** and **🗑️ Delete**
manage them.

A popup's stats are a list on the canvas, and their order is the order the popup
shows them in:

- drag a stat onto another and it takes that place, the ones below moving down;
- **Alt+Up** / **Alt+Down** moves the selected stat;
- drag a stat from **Available Stats** to where it should go, or double-click it
  to add it at the end;
- **Delete** or **➖ Remove** takes one out; double-click, **Enter** or
  **📝 Edit** edits it.

**Item Properties** sets the selected stat's submenu and section. **Popup
Information** gives the popup's **Class:** (its behaviour), **Theme:** and
**Icons:** (its appearance).

A popup imported from PokerTracker 4 is a grid rather than a list — see
[[HUD — importing a PokerTracker 4 layout|HUD-importing-a-PokerTracker-4-layout]]
— and is edited the same way: drag its cells around, drop a stat from Available
Stats in a free cell, delete a cell. A stat added this way shows the player's
value in the HUD; the cells that came from PokerTracker 4 keep their own text.

**Popup Preview**, under the canvas, renders the popup live, and **🔍 Real Size**
opens it at 100% in a separate window, which is the only honest way to judge
whether it will fit next to a table.

Nothing is written until **Save Changes**, imported popups included; **Cancel**
leaves your configuration as it was.

### ⚙️ General Settings

Settings that are not tied to one profile:

- **Enable Player Profiling (Categorization)** — classify opponents into player
  types. See [[Reports and graphs|Reports-and-graphs]].
- **Minimum hands required for profiling** — the sample below which fpdb refuses
  to categorise someone. Worth keeping high.

## Profiles, and which table gets which

A profile does not have to be chosen by hand for each table. **Profile rules**
bind a profile to a *kind* of table, the way PokerTracker's "Profile Select" tab
does, and the HUD resolves them when a table opens.

A rule narrows the table context on any of:

| Field | Values |
|---|---|
| `site` | The room name as it appears in your site list, or `all` |
| `game` | `holdem`, `omahahi`, `aof_omaha`, … or `all` |
| `game_type` | `ring`, `tour`, or `all` |
| `limit_type` | `nl`, `pl`, `fl`, `cn`, or `all` |
| `seats` | Table size, or unset for any |
| `players` | Players actually seated, or unset for any |
| `speed` | `normal`, `fast`, or `all` |
| `priority` | Higher wins when several rules match |

`all` matches anything. The `speed="fast"` field is what lets a Fast-Fold profile
apply to Go Fast and Escape tables *only*, leaving your ordinary cash tables on
the profile they already had — see [[HUD — Fast-Fold tables|HUD-Fast-Fold-tables]].

## Sharing a HUD: `.fpdbhud` packages

**📤 Export HUD** writes the active profile — its stat set, its popups, and its
profile rules — into a single `.fpdbhud` file. **📥 Import HUD** reads one back.

This is how the Fast-Fold profiles ship, and it is how to move a HUD between two
machines or hand one to somebody else. Import merges: a package's profile rules
are added to the ones you already have rather than replacing them.

If a name in the package collides with one of yours, the dialog says so —
*Profile Conflict*, *Popup Conflict*, *Layout Conflict* — and lets you decide,
rather than overwriting quietly.

## Seat Settings

*Configure → Seat Settings* sets your **favourite seat per table size**, which is
what makes the HUD rotate the table so you are always at the bottom of the
screen. Configure one per table size; **set it to 0 to disable** the preference
for that size.

**Auto-save changes** applies edits as you make them. **Import Settings** and
**Export Settings** move the whole set between machines.

## Manage HUD Sites

*Configure → Manage HUD Sites* is a single list of rooms with a switch each:
enable or disable the HUD per room. Use it to stop the HUD trying to draw on a
room you have configured for import only.

## Themes

*View → Themes* changes the look of the application, not of the HUD. Six themes
ship with it — Dracula, Emerald Green, Gruvbox Dark, Nordic Frost, One Dark,
Tokyo Night — and there is a theme creator for making your own.

HUD colours are set per profile in **Color Ranges**, **Item Properties** and
**Group Properties**;
popup appearance in the **Theme:** and **Icons:** of each popup.
