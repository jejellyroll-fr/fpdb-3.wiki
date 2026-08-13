# Auto Notes

Auto Notes reads your imported hands and writes player notes for you: *this
opponent limp-called a 3-bet from the small blind with a non-AAxx hand*, and so
on. It is a rule engine — you choose which rules run, and you can write your own
without writing code.

![Auto Notes Workbench showing 192 notes generated from 2,000 fictional demo hands](Images/auto-notes-workbench.png)

Three places in the interface, doing three different things:

| Where | For |
|---|---|
| *Configure → Auto Note Rules* | Turning built-in rules on and off, and running a generation pass |
| *Tools → Auto Notes Workbench* | Running the engine, inspecting what it produced, and writing custom rules |
| The HUD note popup | Reading the notes at the table |

## Turning rules on

*Configure → Auto Note Rules* lists the built-in rules with a switch each, and a
**Generate automatic notes** button that runs them over your database.

The rules are grouped into **rule sets**, each aimed at a different part of the
game:

| Rule set | Covers |
|---|---|
| `holdem_cash_preflop` | Hold'em cash preflop patterns |
| `hwang_plo_preflop` | PLO preflop, on Hwang's framework |
| `plo_spr_postflop` | PLO postflop by stack-to-pot ratio |
| `tournament_push_fold` | Tournament push/fold spots |
| `flop_texture` | Behaviour keyed to the texture of the flop |
| `showdown_quality` | What they showed up with |
| `hero_relative` | Their actions relative to yours |
| `range_capture` | Recording the holdings a line revealed |
| `stud_draw_first_street` | Stud and Draw opening street |
| `aof_omaha` | All-in-or-fold Omaha |

Enable the sets that match the games you play. A PLO rule set running over a
Hold'em database costs time and produces nothing.

## The Workbench

*Tools → Auto Notes Workbench*, in four tabs.

### Run

Where generation happens, from either of two sources:

**Hand-history source** — point it at a **Folder** or a **File**, pick a **Rule
set**, and run. Use this to try a rule set against a specific set of hands
without touching the database.

**Database hands** — run over what you have already imported.

Each source has two buttons, and the order matters:

| Button | Does |
|---|---|
| **Dry Run** / **Dry Run DB** | Evaluates the rules and shows what *would* be written. Nothing is saved. |
| **Write Notes** / **Write DB Notes** | Writes them. |

**Always dry-run first.** A rule that is slightly too broad will paint a note on
every player in your database, and undoing that is tedious.

Notes are **idempotent**: a note is keyed by player, hand, rule and rule version,
so running the same rules twice does not duplicate anything. Bumping a rule's
version is what makes it re-evaluate.

### Player Notes

Look up a player by name and read every note generated for them, with the
**evidence** behind each one — the hand, the cards, the actions that triggered
the rule. A note you cannot audit is a note you cannot trust.

### Pool

The aggregate view: **Top players by generated notes**, **Top rules**, and
**Recent generated notes**, filterable by **Site**, **Limit** and date **From**.

This is the tab that tells you whether a rule is behaving. A rule sitting at the
top of *Top rules* with ten times the count of everything else is a rule that is
firing on everyone, which means it is describing nothing.

### Custom Rules

The visual editor — *Configure* also opens it directly. See below.

## Writing your own rules

**Custom Rules** in the workbench builds rules through a form, with no code:

**Rule Metadata** — a **Rule Name**, a **Rule ID**, the **Rule Set** it belongs
to, and an **Enabled** switch.

**Logical Conditions (No-Code GUI)** — a **Root Operator** (all of / any of) and
a list of conditions added with **➕ Add Condition**. Conditions can test:

- **Hole Cards** (`{hole}`)
- **Board** (`{flop}`)
- **Stack & SPR**
- **Actions**

**Captured Evidence Schema** — which of those to record alongside the note, so
the note can be audited later from the Player Notes tab.

**Live Testing Sandbox** — paste raw hand-history text into **Test Source** and
press **🧪 Evaluate Rule**. It reports whether the rule fired and what note it
would have generated, against a hand you chose. Build the rule against a hand you
know should match, then against one you know should not.

Then **💾 Save Rules**. **📋 Duplicate** and **🗑️ Delete** manage the list;
duplicate rule IDs are rejected rather than silently merged.

## Reading notes at the table

The HUD's note popup shows a player's notes during play. Since 3.6.0 the note
text and the evidence columns are sized to their content, so a long note is
readable without resizing the popup.

Which stat block opens the note popup is set per profile — see
[[HUD — configuration from the GUI|HUD-configuration-from-the-GUI]]. The
Fast-Fold profiles bind it to the player-name cell.

## Practical advice

- **Start with one rule set**, dry-run it, read twenty of the notes it produced,
  and only then enable more. Auto Notes is easy to turn into noise.
- **A note is only worth what its sample is worth.** A rule that fires on one
  hand describes one hand.
- **Write rules for reads you would actually act on.** "Called a 3-bet out of
  position" is a read; "played a hand" is not.
