# Configure and use the HUD in fpdb-3

The HUD (Heads-Up Display) is included with fpdb-3. It starts with auto-import, reads the imported hands from the fpdb database, and overlays statistics on detected poker-table windows.

For normal configuration, use the visual editor in **Configure → HUD Preferences**. Direct editing of `HUD_config.xml` is still supported, but is intended for advanced configuration, troubleshooting, and settings that are easier to maintain as XML.

![The HUD profile editor in fpdb-3](Images/hud-preferences.png)

## Start the HUD

1. Open **Configure → Site Settings** and enable your poker room.
2. Check that the hand-history directory points to a directory, not to an individual hand-history file.
3. Open **Import → HUD and Auto Import**.
4. Check the directories shown by auto-import.
5. Leave **Time between imports** at its default value of **5 seconds**, or adjust it if required.
6. Select **Start Auto Import**.

fpdb imports new hands and launches the HUD process. Statistics appear after hands have been imported and fpdb has matched the poker table.

If the HUD does not appear, first check:

- that the poker room is enabled;
- that its hand-history directory is correct;
- that the poker client is saving hand histories;
- that the table name and game type are supported;
- the auto-import log for converter or table-detection errors.

## Configure the HUD from the GUI

Open **Configure → HUD Preferences**. This is the recommended configuration path because it validates the structure written to `HUD_config.xml`.

The editor provides four main areas:

- **Statistics** — create or duplicate a HUD profile, arrange panels and statistics on the design canvas, and configure colors, labels, click actions, and popups.
- **Popup Windows** — create and preview the popup shown for a statistic.
- **Profile Select** — select a profile by site, game, format, limit, seat count, number of active players, or table speed.
- **General Settings** — configure shared HUD behavior.

Use **Save Changes** when finished. If an already-running HUD does not refresh as expected, stop and restart auto-import.

## Edit HUD_config.xml manually

Before editing, close fpdb and make a backup of the active `HUD_config.xml`. A missing quote, invalid XML character, or reference to a nonexistent profile can prevent the configuration from loading.

The relevant sections are:

| Section | Purpose |
| --- | --- |
| `<supported_games>` | Default HUD profile and auxiliary windows for each game |
| `<aux_windows>` | HUD implementation, shared colors, font, and opacity |
| `<layout_sets>` | Window coordinates for each table size and poker-room layout |
| `<stat_sets>` | HUD profiles, panels, grid positions, and statistics |
| `<popup_windows>` | Popup contents and presentation |
| `<supported_sites>` | Site-specific layout assignments and hand-history paths |
| `<hud_profile_rules>` | Context-sensitive profile selection rules |

### Current default profiles

There is no longer one universal 2×3 default HUD. The selected profile depends on the game and format. For example, the current Hold'em defaults are:

| Game | Format | Profile | Grid |
| --- | --- | --- | --- |
| Hold'em | Cash | `holdem_cg_expert` | 5×4 |
| Hold'em | Tournament | `mtt_holdem_nl` | 5×4 |
| Draw | Cash | `draw_cg_default` | 4×4 |
| Draw | Tournament | `mtt_draw` | 4×4 |

The default bindings are declared under `<supported_games>`:

```xml
<game game_name="holdem" aux="ClassicHud, mucked">
    <game_stat_set game_type="tour" stat_set="mtt_holdem_nl"/>
    <game_stat_set game_type="ring" stat_set="holdem_cg_expert"/>
</game>
```

### Create a statistic profile

A simple 2×3 profile can still be defined as a `<ss>` element inside `<stat_sets>`:

```xml
<ss name="my_holdem_hud" rows="2" cols="3" xpad="1" ypad="0">
    <stat _rowcol="(1,1)" _stat_name="vpip" popup="default" tip="" click=""/>
    <stat _rowcol="(1,2)" _stat_name="pfr" popup="default" tip="" click=""/>
    <stat _rowcol="(1,3)" _stat_name="three_B" popup="default" tip="" click=""/>
    <stat _rowcol="(2,1)" _stat_name="n" popup="default" tip="" click=""/>
    <stat _rowcol="(2,2)" _stat_name="wtsd" popup="default" tip="" click=""/>
    <stat _rowcol="(2,3)" _stat_name="wmsd" popup="default" tip="" click=""/>
</ss>
```

The value of `_stat_name` must be a real fpdb statistic identifier. Display names such as “Fold to 3-bet” or “Total Profit” cannot be pasted into this attribute unless they are also valid identifiers. Use **Help → Stats Guide** in fpdb for the current searchable list, and see the [statistics reference](Statistics-reference) for definitions.

To make the profile the default for Hold'em cash games, update the existing ring binding:

```xml
<game_stat_set game_type="ring" stat_set="my_holdem_hud"/>
```

Do not add a second conflicting binding for the same game and format.

### Select profiles by table context

The `<hud_profile_rules>` section can override the game default. This is the XML equivalent of the **Profile Select** tab.

```xml
<hud_profile_rules>
    <hud_profile_rule
        site="Winamax"
        game="holdem"
        game_type="ring"
        limit="nl"
        seats="6"
        speed="fast"
        profile="my_holdem_hud"
        priority="10"/>
</hud_profile_rules>
```

Supported selectors are `site`, `game`, `game_type`, `limit`, `seats`, `players`, and `speed`. Use `all` to match any value. The most specific matching rule wins; `priority` resolves equally specific rules. If no rule matches, fpdb uses the profile from `<supported_games>`.

### Change HUD colors, font, or opacity

The current classic HUD auxiliary window is named `ClassicHud`:

```xml
<aw name="ClassicHud"
    module="Aux_Classic_Hud"
    class="ClassicHud"
    bgcolor="#000000"
    fgcolor="#FFFFFF"
    font="Sans"
    font_size="8"
    opacity="0.8"/>
```

`opacity` ranges from transparent to opaque. Statistic-level text, background, and threshold colors can be set on individual `<stat>` elements or more safely from **HUD Preferences**.

### Configure table positions

Layouts are grouped in a named `<ls>` inside `<layout_sets>`. Each `<layout>` defines coordinates for one table size:

```xml
<ls name="my_room_layout">
    <layout max="6" width="792" height="546">
        <location seat="1" x="663" y="48"/>
        <location seat="2" x="664" y="293"/>
        <location seat="3" x="563" y="402"/>
        <location seat="4" x="120" y="401"/>
        <location seat="5" x="32" y="291"/>
        <location seat="6" x="12" y="46"/>
        <location common="1" x="323" y="232"/>
    </layout>
</ls>
```

Assign the layout inside the existing site entry:

```xml
<layout_set game_type="ring" ls="my_room_layout"/>
<layout_set game_type="tour" ls="my_room_layout"/>
```

Keep the site's other attributes, paths, preferred-seat entries, and network setting intact.

### Configure a popup

Popups are defined inside `<popup_windows>` and referenced by the `popup` attribute of a statistic:

```xml
<pu pu_name="my_preflop_popup" pu_class="default">
    <pu_stat pu_stat_name="n"/>
    <pu_stat pu_stat_name="vpip"/>
    <pu_stat pu_stat_name="pfr"/>
    <pu_stat pu_stat_name="three_B"/>
    <pu_stat pu_stat_name="four_B"/>
    <pu_stat pu_stat_name="f_3bet"/>
</pu>
```

Then assign it to a HUD statistic:

```xml
<stat _rowcol="(1,1)" _stat_name="vpip"
      popup="my_preflop_popup" tip="" click=""/>
```

The GUI also supports richer popup types and provides a preview, so **HUD Preferences → Popup Windows** is preferable for new popup designs.

## Player notes and database access

The HUD is not strictly read-only. It reads statistics from the database, but current profiles can also expose `playershort` or `player_note` with `click="open_comment_dialog"`. Double-clicking such a statistic opens the player-notes dialog and can save a manual note to the database.

## Validate manual changes

After saving, validate that the file is well-formed XML:

```bash
python -c "import xml.etree.ElementTree as ET; ET.parse('HUD_config.xml')"
```

No output means the XML is well formed. This only checks XML syntax; fpdb must still be able to resolve every referenced profile, popup, layout, game, and site.
