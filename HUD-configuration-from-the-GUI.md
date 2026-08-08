# HUD — configuration from the GUI

Everything on this page used to require editing `HUD_config.xml` by hand. It
still can be — the XML reference is
[[here|How-to-Set-Up-and-Use-the-HUD-with-fpdb‐3-by-editing-HUD_config.xml]] and
is the right tool for a bulk change — but the dialogs are where the day-to-day
work happens.

![HUD profile configuration, design canvas and preview in the dark theme](Images/hud-preferences.png)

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

The design canvas. A HUD profile is a grid of stat cells, and this is where you
lay it out.

**Profiles** are selected at the top with **Active Profile:**, and managed with
**➕ New Profile**, **📋 Duplicate**, **🗑️ Delete**. A profile is a complete HUD
— its stats, its layout, its colours, its popups.

Two profile-wide switches sit beside them:

- **Positional panels** — extra blocks keyed to position rather than to seat.
- **Show hero HUD** — whether your own block is drawn. Per profile, so you can
  have it on while reviewing and off while playing.

**Panels** are the blocks that make up a multiblock HUD; **New** and **Delete**
manage them. **Items** are what sits inside the selected panel, and there are
four kinds:

| Item | What it is |
|---|---|
| **Stat** | A statistic |
| **Text** | A label — a column or row header, or a caption. Not a stat. |
| **Horz Line** | A horizontal separator (PokerTracker 4 calls it the same thing) |
| **Block** | A whole new panel |

Add them with **Add Stat**, **Add Label**, **Add Line**, **Add Block**; edit the
selected one with **Edit** or **Block Props**; remove with **Remove**.

**Item Properties** sets what the selected cell does: which stat, its prefix and
suffix, its tooltip, which popup it opens on click, and its background colour.

**Color Ranges** is the one that makes a HUD readable at a glance. Each stat gets
a low threshold, a high threshold, and three colours — below, between, above. A
VPIP under 20 in blue and over 30 in red means you stop reading the number and
start reading the colour.

**HUD Preview** shows the result as you build it, without a table.

### 💬 Popup Windows

The panels that open when you click a stat block.

**Select Popup:** picks one, **➕ New Popup** creates one. Inside it, **➕ Add**,
**📝 Edit**, **➖ Remove** and **↑ Up** / **↓ Down** manage the list of statistics
it shows and their order.

Each popup has a **Class:** (its behaviour), a **Theme:** and an **Icons:**
provider (its appearance). **Popup Preview** renders it live, and **🔍 Real Size**
opens it at 100% in a separate window, which is the only honest way to judge
whether it will fit next to a table.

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

HUD colours are set per profile in **Color Ranges** and **Item Properties**;
popup appearance in the **Theme:** and **Icons:** of each popup.
