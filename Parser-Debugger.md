# Parser Debugger — understand a hand-history parse

The Parser Debugger helps answer three questions: **which parser did fpdb pick, what did it read, and where did the result stop matching expectations?** Open a hand-history file from *Tools → Parser Debugger…*, or use **Debug failed import…** in Bulk Import. Choose **Auto-detect** unless you are deliberately checking a specific room, then press **Debug parse**.

The debugger runs the parser in memory. It does not write hands to the database or change the site configuration. A file can still be inspected when its site is disabled for normal importing.

## The seven functional phases

| Phase | What it does | Where to look |
|---|---|---|
| **1. Run a diagnostic parse** | The GUI and command-line tool use the same diagnostic engine. It reads the file, runs the room parser, and captures diagnostics without importing the hand. | Top bar and **Summary** |
| **2. Detect the room and parser** | fpdb identifies the site and format, then chooses the converter/parser. It records the matching header pattern, ambiguous matches, and close candidates when nothing matches. | **Detection** |
| **3. Trace the parser steps** | The debugger follows methods such as `determineGameType`, `readPlayerStacks`, `readBlinds` and `readAction`, and records regex matches and changes to the hand. | **Steps** and **Lines** |
| **4. Inspect the extracted hand** | It shows the data the parser put into fpdb: game type, players, cards, actions, pots and collected amounts. Optional derived database fields can be enabled before parsing. | **Hand** and **JSON** |
| **5. Check the generic parser contract** | Each parser is checked against the shared requirements for a valid fpdb hand, followed by whole-hand checks such as chip conservation, duplicate cards, betting order and winners. | **Contract** and **Summary** |
| **6. Compare with a known result** | When regression sidecars exist, the debugger compares the parsed hand with their expected hand, player and game-type values. | **Expected** |
| **7. Report or preserve the case** | You can copy an anonymized bug report, compare saved reports, or save the selected hand as an anonymized fixture. | Bottom buttons and **Changes** |

The phases are related but answer different questions. **Contract** asks whether the hand is structurally valid. **Expected** asks whether its values match a saved reference for that particular fixture. A hand can pass the contract and still have a wrong stack or pot value.

## Reading the Detection tab

The table's **Converter** and **Site** columns identify the room converter and configured site name. Above the table, **Parser used** shows the fully qualified Python class that was actually instantiated, for example `fpdb_3_legacy.SomeRoomToFpdb.SomeRoom`. That class is the clearest answer to “which parser ran?”

**Recognised = yes** means that converter's header pattern matched; it does not by itself mean the hand parsed successfully. Check **Steps** for that. A site marked **disabled** is excluded from normal configured imports, but a file opened manually can still be inspected. Summary files do not create a hand parser, so there may be no parser class to show.

## Read a report from the screenshots

These examples use a synthetic BetRivers hand history. Follow the same hand across tabs when comparing results.

### 1. Detection: recognised does not mean enabled

![Detection candidates for the synthetic BetRivers hand](Images/parser-debugger-detection.png)

BetRivers is recognised from the first line, while the site is disabled for normal imports. Opening the file manually still lets the debugger inspect it. In newer builds, the **Parser used** label above this table names the actual Python parser class.

### 2. Summary: an OK parse can still have diagnostics

![Summary with disabled-site and unread-line diagnostics](Images/parser-debugger-summary.png)

`OK — 2 ok` means both hands parsed without a fatal exception. The diagnostics still point out a disabled site and lines that the trace did not match. Check each item before treating the hands as complete.

### 3. Lines: orange means the trace did not match

![Lines table with green read rows and orange unread rows](Images/parser-debugger-lines.png)

Green **read** rows show lines associated with a traced regex. Orange **unread** rows show lines for which the trace recorded no regex match. This can reveal a trace-coverage gap: for example, the next screenshot shows a small-blind action in the extracted hand even though its source line is orange. Orange therefore does not by itself prove the parser dropped that action.

### 4. Hand: verify what was actually extracted

![Extracted hand tree showing a parsed small-blind action](Images/parser-debugger-hand.png)

Expand the relevant sections in **Hand** to see whether a player, action, card, or pot value made it into the parsed result. Compare this data with the raw hand and the **Contract** tab. If the field is present here but its input line is orange, the parser extracted it and the line trace did not account for it.

## What each tab means

| Tab | Meaning |
|---|---|
| **Summary** | Overall verdict, detection details and diagnostics. `OK` means no fatal parse exception; completeness warnings may still be present. |
| **Detection** | Candidate converters and the parser class selected for the file. |
| **Steps** | What each parser method did. `ok` means it returned; `raised` means it threw an error; `not reached` means an earlier failure stopped the parse; `not called` means that method did not run for this hand. |
| **Contract** | Expected versus found values for each parser step, then checks across the whole hand. `pass` is green, `warning` is orange, and `fail` is red. |
| **Hand** | The extracted fields, including the pot. Rake is under `pot → rake`; uncalled bet refunds are under `pot → uncalled_returns`. Rake may be read from the history or derived during pot calculation. Tournament hands have per-hand rake set to zero; the tournament fee is a separate value. |
| **Lines** | How each input line was classified. `read` means a traced regex matched it; `marker` is a section heading; `blank` is empty; `unread` means the trace recorded no regex match; `not reached` means parsing stopped before it. This is trace coverage, not definitive proof that a line's data was omitted. |
| **Expected** | Comparison with `.hands`, `.hp` and `.gt` regression sidecars. “No sidecar” means there is no saved reference for this file, not that parsing failed. |
| **Log** | Python log records for the selected hand. Use the **Hand** selector to inspect another hand in the file. Parser-contract findings are also shown in **Summary** and **Contract**; unread-line diagnostics appear in **Summary**, even when there are no Python log records. |
| **JSON** | The complete structured report, including detection, parser class and extracted hand data. |
| **Changes** | Differences between two saved debugger reports for the same input. It is not a comparison with the expected sidecar. |

The legend applies across the result tables: **green** is successful or read, **orange** is a warning, missing value, not reached step, or line without a recorded trace match, and **red** is an error. Color communicates status; it does not certify that a successfully parsed numeric value is correct.

## The contract in practical terms

The generic contract follows the same order as the converter pipeline:

1. **`determineGameType`** identifies cash game or tournament, game family, limit, category, currency and stakes. An unsupported format can be detected as a room file and still fail here.
2. **`readHandInfo`** supplies the hand ID, time and table, plus tournament ID when applicable.
3. **`readPlayerStacks`** adds players with their seat, name and starting stack.
4. **`markStreets`** divides the history into the game’s streets, such as preflop, flop, turn and river.
5. **Blind, ante, bring-in, button and hole-card steps** record forced bets, dealer position and private cards.
6. **`readAction`** records player actions in order and on the correct street.
7. **Collection and show/muck steps** record who won money and what cards were shown.

The **Contract** tab shows the requirement next to what the converter produced. For example, “seat 5 is above the table size (expected ≤ 3, found 5)” points to a mismatch between the parsed seats and a 3-max table. A warning signals something suspicious that may still occur in a legitimate hand; an error means a required value or supported value is missing or invalid.

## A practical investigation

1. Open the failing file, or select it from **Debug failed import…** after Bulk Import.
2. In **Detection**, confirm the site, the recognised header and **Parser used**. If no parser was selected, inspect the closest candidates and the detection message.
3. In **Steps**, find the first `raised` or `not reached` row. That is usually where to start.
4. In **Contract**, compare **Expected** and **Found**. Use **Lines** to jump back to the corresponding source text.
5. Check **Hand** for the actual fields. For pot questions, expand `pot`; rake and uncalled refunds are separate values.
6. If the file has reference sidecars, use **Expected** to see exact differences. Otherwise, a successful contract check only confirms the general structure.
7. Use **Copy bug report** to prepare an anonymized report, or **Save anonymized fixture…** to preserve one selected hand. Review the proposed name list and add names the parser missed before saving.

**Save report…** writes the raw JSON report, which may contain real player names. Review it before sharing. Hand histories, logs and screenshots can also contain player or account identifiers; see [[Screenshots and privacy|Screenshots-and-privacy]].
