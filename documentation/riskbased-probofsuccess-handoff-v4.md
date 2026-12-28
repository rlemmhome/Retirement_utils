# RiskBased_ProbOfSuccess handoff -- v4 (started Dec 24, 2026, 4:51 PM MST; updated Dec 27, 2026, 6:38 PM MST)

Start here for `RiskBased_OptSocSec_v4`. The v3 history (Q60-Q66, Findings 17-22, every v3 build) is in
`claude/riskbased-probofsuccess-handoff-v3.md`; the v2 history (Q18-Q59, Findings 1-16) is in
`claude/riskbased-probofsuccess-handoff-2026-10-30.md`. Bob's standing rules and ways of working are in project memory.
Package `com.hiflite.riskbased_optsocsec`.

**One living document for v4 (Bob, Dec 9, 2026).** It carries every change since v4 began. Sections are edited in place; it
is not a new changelist per update, and its name carries no date. It continues until the class becomes `_v5`. Bob commits
it to git under the same name each time.

## 1. Source of truth

| Build | Stamp | SHA-256 | Lines |
|---|---|---|---|
| **v4 current** `RiskBased_OptSocSec_v4.java` (Q79) | Sunday, December 27, 2026 at 5:31 PM MST (UTC-7) | 75b2dd5a6131213625540ef21b9fc6e01c34ddbcd9490902e66fd0eeb892ed66 | 21,124 |
| Q77, Q78 | Sunday, December 27, 2026 at 2:35 PM MST | 6bdea8afcfe405d064df05940b4e688973e494e26ae9aa54eb75a6ec9f9ef242 | 20,911 |
| Q75, Q76 | Sunday, December 27, 2026 at 1:43 PM MST | da91d20e8b2439fc6a6b9f9192f7ed508c2e9578de446ec2f05b437b3de28f84 | 20,900 |
| Q71, Q72, Q74 | Saturday, December 26, 2026 at 10:04 AM MST | fb24684ef750259fa7039a04e1323746d35fa2946e8d8515575ef874bc96c000 | 20,857 |
| Q67, Q69, Q70 | Thursday, December 24, 2026 at 8:51 PM MST | 7b9ca5076ca948d82c810196bfe57b531af1bfd57de669ce2f47ab74d6c43319 | 20,836 |
| v4 start + Q68 | Thursday, December 24, 2026 at 5:44 PM MST | 2ba7059c546ba0f58a86c1e2046718461ccfcf778c56ecc021a96d18280315ba | 20,096 |
| v4 start (rename only) | Thursday, December 24, 2026 at 4:34 PM MST | 7efdb8e5a4fc3622d9cc4af8e6ed78efe661e8e86853bdfda473baf1499a2445 | 20,095 |
| **v3 release (frozen)** `RiskBased_OptSocSec_v3.java` (Q60-Q66) | Wednesday, December 9, 2026 at 1:59 PM MST | fee7fb7c86fcd4847d2ba1b63a79ffedc1c87f1000993d4af00337e305d27464 | 20,095 |
| **v2 release (frozen)** `RiskBased_OptSocSec_v2.java` | Wednesday, November 25, 2026 at 12:16 PM MST | 1c3af71beb5f4a7dd46c270876f8c0e4adb620efee474ce76d05c613623d6e5d | 19,689 |

- **First check:** run `sha256sum` on the file Bob attaches. If it is not the v4 current SHA, ask what changed before
  building on it (Bob may have edited in IntelliJ).
- APP_NAME "Retirement Cash-Flow and PoS Simulator", APP_VERSION "v4", SCORER_VERSION **26** (last bumped Dec 6, Q62). SS
  Optimizer results saved by v3 builds from Dec 6, 2:15 PM on stay valid in v4.
- Keep the header "Last modified" line (line 3) and `BUILD_STAMP` (line 118) identical; the stamp is the build time in
  Phoenix time. Never stamp a scratch or kit file with a future time (check `date` right before writing a stamp).
- Change markers: existing `// v2 2026-...` and `// v3 2026-...` markers stay; new ones read `// v4 2026-MM-DD (Qnn)`.
- Numbering continues: next queue item **Q82** (Q71 = Finding 25, Q72 = Finding 24, Q73 = file split,
  Q74 = selected-row text, Q75 = 2027 brackets and IRMAA in Assumptions, Q76 = Pro PoS column titles,
  Q77 = columns fit their content, Q78 = "(2026)" in section 6, Q79 = pinned widths and the
  remembered screen, Q80 = Finding 28, Q81 = Finding 29), next finding **30**.
- The JAR is named after the main class: `RiskBased_OptSocSec_v4.jar`. In IntelliJ the v4 artifact needs its own
  MANIFEST.MF (e.g. `manifests/v4`), Main-Class `com.hiflite.riskbased_optsocsec.RiskBased_OptSocSec_v4`.

## 2. Working rules (the short list; memory has the rest)

- Timestamp header first in every reply (the `TZ='America/Phoenix' date ...` command in Bob's preferences, run in Bash).
- Gate: first request of a conversation, first prompt of a new day, and the first prompt after a reopen or a
  "resumed after a long pause" / session-restart notice -- do not act; remind Bob to check the model named in his
  preferences (Opus 5.6 as of Dec 24, 2026; it was Opus 5.5) and effort High (Extra is fine), say Claude cannot set either, ask whether to repeat; act after he confirms.
- No code until Bob says "regenerate"; after every reply, remind him of agreed-but-unbuilt items.
- Every build: compile-clean with `javac -Xlint:all` giving 21 warnings of the same kinds (serial 11,
  dangling-doc-comments 6, rawtypes 2, cast 1, this-escape 1); ASCII-clean (test files too -- write `\u2014`
  escapes with a script, the Write tool turns them into the character); harness A-S byte-identical to the
  baseline unless a logic change was agreed; bytecode diff
  limited to the agreed methods; then send the file
  and end with a bare numbered commit list.
- Show wording previews before UI text changes; name the card when referring to an input; tooltip and
  Assumptions examples use made-up numbers, never Bob's plan figures; never write "IncomeLab" / "Income Lab"
  in anything new.
- "Tell me what I need to hear": flag problems and limits plainly, separate measured facts from estimates.
  An either/or question answered "I agree" is ambiguous -- confirm which option before recording it.
- The Puerto Rico work (Q41) is for a FRIEND of Bob's, not Bob's plan.

## 3. Open items

### Agreed, not built

Agreed by Bob Dec 27, 2026, 6:37 PM, for the next build. He has not said "regenerate" yet.

- **Q80 (Finding 28): text returns to its own size.** `applyFontRecursive` adds the step to the current size, which the floor of 8 may have cut, so the size does not come
  back. Keep each component's own size at +2 as a client property and always work out the new size from that. Pinned widths (Q79) follow the text size, so check them too.
- **Q81 (Finding 29): tooltip of Font size adjustment (pt), Appearance card.** "Range: -4 to +4." becomes "Range: -6 to +6." Wording approved.

**PARKED by Bob, Dec 27, 2026, 1:42 PM: Q73, file split** (asked Dec 24, 11:41 PM; he is concerned about complications he could not back out of). Do not raise
it unasked. If he ever wants it: a new conversation, its own build, nothing else in it; first a git tag on the good build and a branch for Q73, so that
going back is one command. It can go one file at a time, the Assumptions text first (no calculations in it). Plan: engine and its data about 3,000 lines,
TaxEngine 1,600, Assumptions text 2,400, main file 13,800. New top-level classes need the `_v4` ending, because v5 would share the package. The screens share
about 240 fields, so they stay together. No outside libraries (about 300 of 20,836 lines are generic).

### Built Dec 27, 2026 (5:31 PM) -- Q79 pinned column widths, and the screen comes back as it was left

Asked by Bob Dec 27, 4:03 PM: "I'd like the screen to come up exactly as I had left it during the last session." Agreed 4:16-4:38 PM. Screen only; no plan number changes.
It replaces the Q77 rule that a run undoes widths set by hand.

- **Pinned widths, all four result tables.** A column whose title edge is dragged keeps that width through runs, scenario loads, the dollar switch and restarts. The
  other columns keep fitting themselves (Q77). A double-click on the edge releases and fits that column; the new button **Fit all columns** in the "Columns..."
  window does it for all four tables at once, without waiting for OK. A new text size scales a pinned width. Known and accepted: a pinned column does not grow,
  so a larger amount later can be cut off ("$1,95...").
- **Remembered between sessions** in `app.prefs` (keys `screen.*`), never in a scenario: Pro PoS columns on/off and Protect, column widths and column order of
  the four tables, text size, the divider beside the inputs, the open tab. Saved at each change (the divider 0.4 s after it stops) and when the window closes.
- **Bob's decisions.** (1) One column setup for every scenario: a scenario's own `view.*` choices are read ONCE, by a program that has none yet (or until he
  presses OK in "Columns..."); they are still written, for v3. (2) The program does NOT reopen the last scenario: there is no "New Scenario" button, so starting
  it is the only way to get the default inputs. (3) Input cards still all start closed (Q43 stands). The dollar switch is not remembered (not asked).
- **Column order.** Titles could already be dragged, but the order was lost at the next hide or load. "Reset (show all)" plus OK also puts the Pro PoS order back.
  Because an order now lasts, the SS Optimizer's and Stress Test's cell colors, tooltips and clicks were moved from screen positions to the columns themselves.
- **GK.** "Rules (raw)" (model column 6) is out of the view instead of at width 0, where it caught the right half of the edge after Wd %, which then did not drag.
- **Wording** (approved 4:16 PM), in the button's tooltip and in the window: "**Column widths:** drag the right edge of a column title to set a width. It stays that way
  until you change it. Double-click the edge to go back to fitting the title and amounts. This works on all four result tables." and "Remembered the next time you
  start the program." in place of "Saved into the scenario file."
- **Code.** One block above `applyProColumnVisibility`: `keepColumns(table, name)` (the mouse listener), `pinnedWidth`, `fitAllColumns`, `fullColOrder`, `applyColOrder`,
  `restoreScreen`, `saveScreen`, `loadScreen`, `storeScreen`; fields `pinnedCols`, `colOrder`, `proColsKept`. `--batch` never saves the screen (`batchWindow`).
  Table titles join the window only when it is shown, so `restoreScreen` sizes their text itself.

**Verification:** 21 warnings, same kinds; ASCII-clean; SCORER_VERSION stays 26; harness A-S byte-identical; mdiff: only screen methods (the four table builders, the column block,
`applyFonts`, `applyProColumnVisibility`, `showProColumnPicker`, `showGkLumpColumn`, the constructor, `loadAppPrefs` / `saveAppPrefs`, `loadScenarioFromFile`, `saveScenario`,
`runHeadlessBatch`, the callers of `fitColumns`, the SS Optimizer and Stress Test renderers) and the stamp users. GuiQ79 51/51: real mouse, a real restart (all on-screen
text sizes, widths, orders, divider and tab the same as before it), a killed program, `--batch`, a damaged `app.prefs`. It caught one bug before delivery: table titles came
back at the default text size. The full set (34 tests) compared with the saved 2:35 PM results: only the new texts, GK's missing hidden column, build stamps, run times and
GuiQ48's known noise differ. Real 2x pictures checked.

### Built Dec 27, 2026 (2:35 PM) -- Q77 columns fit their content, Q78 "(2026)" in section 6

Asked by Bob Dec 27, 2:23 PM as his fix for Finding 27; "yes to all four, regenerate" 2:32 PM. Screen only; no plan number changes.

- **Q77, the rule (all four result tables).** When a run's results appear, every column fits the wider of its title and its widest amount in ALL rows, at the
  current text size; widths set by hand are undone. In between: drag a title's edge (Swing's own), or double-click the edge to fit the column on its left. A
  text-size change or the Today's $ / Future $ switch without a run only WIDENS the columns that no longer fit. Before the first run the columns fit their
  titles. The SS Optimizer and Stress Test tables fit when their own runs finish; a new ranking measure or floor only widens. Widths are not saved.
  **Changed the same day by Q79: widths set by hand stay and are saved.**
- **Code.** `fitWidth`, `fitColumns(table, widenOnly)`, `fitOnDoubleClick`, `columnAtEdge` (Swing's 3-pixel zone; skips GK's hidden column 6). They replace every fixed width:
  `PRO_COL_WIDTHS` (Q72), `proOpeningWidth` / `widenProColumns` (Q76) and the GK, SS Optimizer and Stress Test width lists are gone. A new column needs no width.
- **Wording added** (approved): the "Columns..." button's tooltip on the Pro PoS tab: "**Column widths:** drag the right edge of a column title to resize the column, or
  double-click the edge to fit its title and amounts. Each run fits all columns again. This works on all four result tables."
- **Q78.** Assumptions 6, Single returns: "... $205,000 and $500,000 (2026) -- and the same per-person amounts."
- **Widths, Dec 8 plan, default text size:** Pro PoS 2,083 px (was 2,354), GK 1,810 (1,902), SS Optimizer 1,762 (1,970), Stress Test 1,028 (1,110).

**Verification:** 21 warnings, same kinds; ASCII-clean; SCORER_VERSION stays 26; harness A-S byte-identical; mdiff: only the four table builders, the width methods, the places
that call them (end of a run, dollar switch, `applyFonts`, `applyProColumnVisibility`, `reRankOptTable`, `rescoreOptFloors`, `runStressTest`, the SS Optimizer's finish) and the stamp
users. GuiQ77 80/80 with the real mouse, also at 2x scaling; the 1:43 PM build fails it. The full set (33 tests) compared with the saved 1:43 PM results: only
column widths, the two new texts, build stamps, run times and GuiQ48's known noise differ. A full 4,636-row SS Optimizer grid is fitted in 0.07 s here. Real 2x
pictures checked.

### Built Dec 27, 2026 (1:43 PM) -- Q75 2027 brackets and IRMAA in Assumptions, Q76 Pro PoS column titles

Text and column widths only; no plan number changes.

**Q75, 2027 MFJ brackets and IRMAA in the Assumptions tab** (Bob asked Dec 27, 2026: brackets 1:08 PM, IRMAA 1:11 PM, in a separate "what-if" conversation; wording of
both tables approved 1:20 PM; the five edits around them approved 1:42 PM). The engine has had the 2027 set since Q38. Helpers `assumptions3aBrackets()` and
`assumptions6IrmaaTiers()`; the figures are typed text, and GuiQ75 compares them with the TaxEngine constants. The 2028 figures will need new columns.

Table 1, at the end of section 3a (it replaced the 2026-only list there):

> **2026 and 2027 MFJ ordinary brackets (taxable income = MAGI - deductions):**
>
> | Rate | 2026 | 2027 |
> |---|---|---|
> | 10% | $0 - $24,800 | $0 - $25,600 |
> | 12% | $24,800 - $100,800 | $25,600 - $104,050 |
> | 22% | $100,800 - $211,400 | $104,050 - $218,250 |
> | 24% | $211,400 - $403,550 | $218,250 - $416,650 |
> | 32% | $403,550 - $512,450 | $416,650 - $529,100 |
> | 35% | $512,450 - $768,700 | $529,100 - $793,650 |
> | 37% | over $768,700 | over $793,650 |
>
> The plan uses the tax year set in *Edit thresholds...* on the Roth Conversion & IRMAA Surcharge card. That year's brackets apply unchanged in the
> plan's first year and are projected forward from there.

Table 2, in section 6 (it replaced the 2026-only tier list there, with its "for two" amounts):

> **2026 and 2027 MFJ IRMAA surcharges (per Medicare enrollee, per year):**
>
> | Tier | 2026 MAGI | 2026 surcharge | 2027 MAGI | 2027 surcharge |
> |---|---|---|---|---|
> | Standard | up to $218,000 | $0 | up to $224,000 | $0 |
> | Tier 1 | over $218,000 to $274,000 | $1,148.40 | over $224,000 to $282,000 | $1,189.20 |
> | Tier 2 | over $274,000 to $342,000 | $2,884.80 | over $282,000 to $354,000 | $2,989.20 |
> | Tier 3 | over $342,000 to $410,000 | $4,620.00 | over $354,000 to $424,000 | $4,788.00 |
> | Tier 4 | over $410,000, under $750,000 | $6,355.20 | over $424,000, under $750,000 | $6,586.80 |
> | Tier 5 | $750,000 or more | $6,936.00 | $750,000 or more | $7,185.60 |
>
> Each amount is the Part B and Part D surcharges combined, for 12 months. A couple with both on Medicare pays twice the amount shown. The surcharge
> for a year is based on MAGI from two years earlier.

Around them: the source line under table 1 names both years (Rev. Proc. 2025-32 and 2026-35); the section 6 paragraph "2027 figures" lost the joint cliffs and
surcharges that table 2 shows and keeps the Single cliffs; "2026 or 2027 base tiers"; "At MAGI up to $218,000 (2027: $224,000)"; "Joint-return tiers:" removed.
Known and left alone: at exactly $750,000 the program charges Tier 4 while the law and the table say Tier 5.

**Q76, Pro PoS column titles** (offered Dec 26 as "Q75", renumbered; Bob asked for it Dec 27, 1:42 PM). `proOpeningWidth(mi)` = the larger of `PRO_COL_WIDTHS` and
the title's own width at the current text size; `widenProColumns()` applies it at start-up and after a text-size change and never narrows a column. No title is
cut off at any text size tried (-6, +2, +6). The table is 2,354 px wide with Bob's columns (was 2,275). Replaced the same day by Q77.

**Verification:** 21 warnings, same kinds; ASCII-clean; SCORER_VERSION stays 26; harness A-S byte-identical; mdiff: `buildAssumptionsPanel`, the two new Assumptions
helpers, `buildTablePanel`, `applyProColumnVisibility`, `applyFonts`, the two new width methods and the stamp users. GuiQ75 12/12 (the Dec 26 build fails 11). The
full set (31 tests) compared with the saved Dec 26 results: only the Q75 texts, the column widths, build stamps, run times and GuiQ48's known noise differ. Real
2x pictures checked.

### Built Dec 26, 2026 (10:04 AM) -- Q71 `--batch` ages, Q72 Pro PoS column widths, Q74 selected-row text, Finding 26

Agreed Dec 24 (Q71, Q72) and Dec 26, 9:46 AM (Q74: choice B, all four tables; "regenerate"). No plan number and no on-screen wording changes.

- **Q71 (closes Finding 25).** `runHeadlessBatch` loads the scenario with `SwingUtilities.invokeAndWait`, so it runs after the start-up steps the window
  queued; the default life expectancies can no longer overwrite the plan's.
- **Q72 (closes Finding 24).** The widths are a constant, `PRO_COL_WIDTHS`; `applyProColumnVisibility` keeps each column's PREFERRED width (getWidth is
  Swing's 75 until the first layout) and gives a column that comes back into view its own width. User Age is 70 instead of the intended 55, because its title
  did not fit. The table is 2,275 px wide with Bob's columns (was 1,950). Five titles were still cut, as before (Q76, Dec 27, fixed them).
- **Q74.** `setSelectionForeground(Color.BLACK)` on tblPro, tblGk, tblOpt and tblStress; both light blues unchanged. On Pro PoS and GK a negative Surplus/gap or
  Portfolio Chg stays red (`NEGATIVE_FG`) in the selected row. The SS Optimizer and Stress Test tables have no red figures, so their row is all black.
- **Finding 26, from the 8:51 PM build (Q67), fixed here.** With Lump spend showing, the GK cell colors sat one column to the right of their figures (Surplus/gap
  not colored, Infl factor green or red, and so on). Its renderer now turns the view column into the model column, as the Pro PoS one does. Only plans
  with a lump were affected; no figure was wrong.

**Verification:** 21 warnings, same kinds; ASCII-clean; SCORER_VERSION stays 26; harness A-S byte-identical. mdiff: only the four table builders, the Pro and GK
cell renderers, `applyProColumnVisibility`, `runHeadlessBatch`, the two constants and the stamp users. GuiQ74 21/21 (every selected cell black or red, at least
5.2 to 1); BatchSlow PASS; the 8:51 PM build fails both. GuiQ67 49/49, LumpTie 107/107; 26 older tests give exactly their known counts. All 1,409
on-screen text lines, the SS Optimizer fingerprints of both plans, OptRunSeed, GuiQ26, GuiQ29, GuiQ34, GuiQ66 and PartQ25 are the same as on the 8:51 PM build.
Real 2x pictures checked.

### Built Dec 24, 2026 (8:51 PM) -- Q67 planned lump expenses, Q69 Conv Tax split, Q70 terminal batch text

Spec and wording approved Dec 24, 7:35 PM; RMD rule accepted, "document it on the assumptions tab, and in a tooltip", and "regenerate" 7:40 PM.
**The full spec, the measurements and what the build added: `claude/riskbased-probofsuccess-lump-expenses-spec.md` (section 8 = as built).** In short:

- **Q67.** Card "Planned Lump Expenses" (below Annual Spending) with an "Edit list..." window: Use, Year, Amount (start-year dollars), Description. In a
  lump's year the portfolio pays the lump plus the tax on that withdrawal, Traditional first, then Roth, so the year's Surplus/gap does not change. An RMD
  larger than the planned withdrawal pays first. The PoS solver sees every future lump with an estimated tax (`buildLumpSchedule`). GK and Stress Test the
  same way, outside that year's guardrail test. Savings pay only what an empty portfolio cannot, through the two existing short-year rules. Column "Lump
  spend" (model 32 on Pro PoS, 24 on GK, shown after Medical, only when the run has a lump). Saved as `lump.*` keys.
  The approved Assumptions 7e text, with the RMD paragraph, is in `assumptions7eLumps()`.
- **Q69.** Conv Tax cell tooltip: federal and state parts, Form W-4R and Arizona A-4P rates (EnhRow `convTaxState`; federal = convTax less it).
- **Q70.** Assumptions 11 "From a terminal" replaces "Headless". Closes Finding 15.

**Code map.** `LumpSpend` record and `SimInputs.lumps` with `lumpCounts` / `lumpAt` / `lumpKey` / `hasLumps`; `buildLumpSchedule`, `lumpsFrom`; new last
arguments `lumpTrad, lumpNet` on `fanYearGap` and `tableYearGap`; `gkTax`; screen code in one block above `updateSpendingCardTitle` (`buildLumpCard`,
`refreshLumpSummary`, `showLumpDialog`, `lumpCellTip`, `convTaxSplitHtml`, `proColumnOrder`, `showGkLumpColumn`); Assumptions helpers `assumptions7eLumps`,
`assumptionsToc7d7e`, `assumptions11Terminal`, `assumptions13LumpNote`.

**Verification:** 21 warnings, same kinds; ASCII-clean; SCORER_VERSION stays 26. Without a lump: harness A-Q byte-identical once the new fields are left
out, the same SS Optimizer fingerprints on the Nov 19 and Dec 8 plans, and only the added or replaced texts differ (GuiQ68 reference mode, both builds).
LumpTie 107/107: a lump leaves its own year's Surplus/gap unchanged within $1 on the table and GK and within 1 cent on every fan path, in 24 cases. GuiQ67
49/49 on screen. 25 older GUI tests: same lines as the 5:44 PM build apart from the longer Conv Tax tooltip. `--batch` runs with a lump file. v3 opens a v4 file
with lumps without complaint and ignores them. Harness R and S (new) hold the lump engine; 1 and 2 threads agree.

**Worth knowing.** With Bob's example lumps (2029 $20,000, 2032 $60,000) the Dec 8 plan's own claim dates go from PASS to fail in the SS Optimizer: the 2027
surplus falls from $30,859 to $26,358, below his $30,000 Go-go floor, and the worst slow-go year from $18,006 to $15,427, below his $18,000 floor. The
floors had only $859 and $6 to spare before the lumps.

### Built Dec 24, 2026 (5:44 PM) -- Q68, old version tags (closes Finding 23)

Wording approved and "regenerate" Dec 24, 5:43 PM. Text only, 91 source lines; provenance markers in code COMMENTS stay. **Labels (9), tag dropped:** SS bridge mode, its choice "From first claim", "SS haircut % (stress)", Slow-go multiplier, card title "Tax Engine", Death event, Year of death, User Traditional share %, Survivor spending reduction %. **Assumptions titles (3, heading + Contents):** "3. Tax engine -- federal + state + IRMAA + NIIT", "3a. Single mode -- spouse fields disabled", "9. RMDs, additional stress inputs, and deliberately omitted features". **42 more, tag dropped, nothing else changes.** **20 dated:** "(v12 2026-10-11)" became "(since 2026-10-11)"; "Since v1 (2026-10-12)" became "Since 2026-10-12". **14 reworded** (table below). One comment after BUILD_STAMP states the rule: no new generation
tags in labels, tooltips or Assumptions.

**The reworded sentences:**

| Where | Now | New |
|---|---|---|
| Slow-go multiplier tooltip | Default 1.000 / 0 years = disabled, which reproduces every pre-v6 scenario exactly. | Default 1.000 / 0 years = disabled: spending goes straight from go-go to no-go. |
| Filing status tooltip | v6: for a mid-projection survivor transition, prefer the Death event control below | For a mid-projection survivor transition, prefer the Death event control below |
| -> Savings (year) cell and header tooltips (2) | v8: this overage is RETAINED | This overage is RETAINED |
| Trad Bal header tooltip | Unlike v5, this balance is drawn down | This balance is drawn down |
| Cash reserve (total) header tooltip | no wobble, no lag. (v8 replaced the old median-composite version, which wobbled/lagged.) | no wobble, no lag. |
| Assumptions 7, buffer | as before v12 | as before 2026-10-03 |
| Assumptions 9, SS benefit haircut | (v6 stress input) | (stress input) |
| Assumptions 9, SS bridge modes | legacy v6 behavior | the earlier behavior |
| Assumptions 11, Real / Nominal | today's dollars (since v11): every floor | today's dollars: every floor |
| Assumptions 11, Clicks on the results table | ends with "Before v11 a click anywhere launched a simulation, so a row could not be inspected without running it." | sentence removed |
| Assumptions 12, COLA | non-COLA annuities, and what the pre-v11 annuity did unconditionally. | non-COLA annuities. |
| Assumptions 12, Survivor continuation | This corrects a pre-v11 defect | This corrects an earlier defect |
| Assumptions 12, Taxation | Leaving the defaults at 100% and 0 reproduces the pre-v11 treatment exactly. | Leaving the defaults at 100% and 0 taxes every payment in full. |

**Verification:** 21 warnings, same kinds; ASCII-clean; harness A-Q byte-identical (SCORER_VERSION stays 26); mdiff: buildInputPanel,
buildOutputPanel, buildSsOptimizerPanel, the Pro cell and header tooltips, the bridge choice list and the stamp users (the
Assumptions text does not show in mdiff). GuiQ68 (new) 22/22: 1,394 on-screen texts read on both builds; every one equals the old
text with the approved rules applied, and no v1-v12 tag is left; the v4 start fails it as it should. Same lines on both v4
builds: GuiQ29, GuiQ47, GuiQ59 save, GuiQ60, GuiQ63, GuiQ64, GuiQ65, GuiQ66, GuiF3, AsmQ56, OptRunSeed; same SS Optimizer
fingerprint. Real 2x picture of the three cards sent to Bob. The bridge choice is saved by index, so old files load unchanged.

### Built Dec 24, 2026 (4:34 PM) -- v4 start

Rename only: class, constructor, self-references, header and compile/run lines, APP_VERSION "v4", stamp (15 lines).

**Verification:** mapping v4 names, version and stamp back gives the v3 release byte for byte (fee7fb7c...); 21 warnings, same
kinds; ASCII-clean; harness A-Q byte-identical; mdiff: only APP_VERSION, BUILD_STAMP and the methods that print them
(windowTitle, exportResults, runHeadlessBatch). On v3 and v4 alike: GuiQ59 save (title, saved file's first line, JAR names in
Assumptions), GuiQ60 28/28, GuiQ63 9/9, GuiQ64 34/34, GuiQ65 16/16, GuiF3, AsmQ56, GuiQ29 (its 3 known old failures), OptRunSeed
identical; GuiQ66 8/8 on v4; the SS Optimizer fingerprints of the Nov 19 and Dec 8 plans are the same on both.

### Left open

| Item | Status |
|---|---|
| Finding 1 | GK engine draws the SS bridge; not checked for the Q19 unpaid-draw pattern. Bob: leave for now. |
| Finding 2 | Spouse counted as a Medicare enrollee for the whole year she turns 65, so IRMAA can be overstated that year. Bob: leave for now. |
| Finding 15 | CORRECTED Dec 24, 2026: `--batch` works when there is a screen (tested on v4 and the v3 release: runs to the end, exit code 0, the program window is open meanwhile) and stops with HeadlessException only without one. The Nov 25 finding ("fails in every build") came from tests with no display. Not tested on Bob's desktop. CLOSED by Q70 (text). |
| Finding 24 | Cosmetic, on every build checked (v4 5:44 PM and 8:51 PM): the Pro PoS table opens with every column 75 px wide, so Portfolio bal reads "$1,950,...". The intended widths (120 for Portfolio bal) are set, then lost when `applyProColumnVisibility()` runs before the table is laid out (it reads getWidth, not the preferred width). CLOSED by Q72 (Dec 26). |
| Finding 25 | Old bug, found Dec 24, 2026 after the 8:51 PM build was frozen; on the 5:44 PM build too (1 of 25 loads) and in 3 of 9 `--batch` runs of the lump plan on the 8:51 PM build. `--batch` sometimes scores the plan with the wrong life expectancies (seen: spouse 87 instead of 95, so 29 plan years instead of 31 and another PASS/fail). Cause: `runHeadlessBatch` loads the scenario on the main thread while the window's own start-up step (`updatePlanAgeDefaults`, queued in `buildInputPanel`) is still waiting on the event thread and then overwrites the loaded ages. The program itself is safe: a person loads long after that step. A wrong run is saved under another fingerprint, so the program never shows it as this plan's result. CLOSED by Q71 (Dec 26). Kit test: BatchSlow. |
| Finding 27 | Old, cosmetic, found Dec 27, 2026: at the largest text sizes some Pro PoS FIGURES are cut off, because the widths are set for the default size (+2). Dec 8 plan, every column on: none at +4 or below, 26 at +5, 63 at +6 (the Dec 26 build: 19 at +3, 128 at +6). CLOSED by Q77 (Dec 27). |
| Finding 28 | Old, cosmetic, found Dec 27, 2026: after a trip to a small text size (-3 or below) and back to +2, table text is too large (13/12 before; 14 after -4, 16 after -6), because `applyFontRecursive` never goes below 8 and then adds the full step back. A restart cures it. AGREED as Q80, not built. |
| Finding 29 | Text, found Dec 27, 2026: the Font size adjustment tooltip says "Range: -4 to +4"; the control goes from -6 to +6. AGREED as Q81, not built. |
| Finding 21 | Test display only (window growth under Xvfb after a font change); Bob's desktop unaffected. Testing note. |
| Q41 | Puerto Rico in the Tax Engine state list, for Bob's friend: sized Nov 17, not agreed (details in the old handoff). |
| Plan notes | `claude/plan-notes-manual-actions.md`: (1) stop conversions by hand with about $65,000-$80,000 left in Traditional (manual, last year only; not to be automated); (2) Nov 28 fill-setting sweep -- keep top of 22% + IRMAA Standard; (3) $10,000 conversion buffer. |

Decided and documented, no action: Findings 12, 13, 14, 16, 22 (Bob declined Dec 9). Nov 27: the Guyton-Klinger column comparison was set
aside at Bob's request -- do not raise it.

**Answered Dec 9 (no action):** taxable Social Security is marginal between the first threshold and the 85% cap; the
cap is reached when other income >= half the year's SS + $36,941 joint (+ $28,706 single), nominal. On the Dec 8 plan
(median, seed 0): capped by spending income alone 2028-2036; 2037-2042 capped only with the conversion (first $9k-$14k
nominal of each conversion in the torpedo zone); 2043-2057 below the cap (20-32% of benefits taxable).

## 4. Things that bite

- **v3 and v4 share one data folder** (`~/.retirement_utils/.retirement_cash_flow`): scenarios, Recent Files, app.prefs and
  `ss_optimizer_results.csv`. Measured Dec 24: same SS Optimizer fingerprint on both, and a scenario saved by each differs
  only in the version on line 1 and the save time. Since Q67, v3 opens a v4 file and silently ignores its lump entries.
- **Assumptions size limit.** The Assumptions HTML concatenations are near the 65,535-byte class-file limit
  (html ~65,200, html2 ~64,500 bytes). New text goes in a static helper method appended with `+ helper()`
  (see assumptions1PosRange, assumptions1ConvTaxSolve, assumptions7KeepTrad, assumptions11PosNotes,
  assumptions11Locks, assumptions7b7c, assumptions7dConvTaxIrmaa, assumptions3Niit, assumptions6aResults). The
  failure reads "UTF8 representation for string ... is too long for the constant pool". (Q63 added 14 bytes to the
  html chain.)
- **Doc comments.** Inserting a new method between an existing `/** ... */` and its method orphans the old
  comment (dangling-doc-comments goes to 7). Insert above the old comment.
- **Swing HTML.** Wrap long label/dialog text in `<div style='width:NNNpx'>`; `card()` caps a row at 30 px, so
  call `setMaximumSize(null)` after `card()` for a multi-line note. A framed box in a tooltip: a one-cell table on a
  coloured ground (cellspacing = frame width) draws reliably; CSS borders do not.
- **Pictures for Bob.** Use a real window at 2x: run with `-Dsun.java2d.uiScale=2`, show the component (or a JToolTip in
  a JWindow), capture with `Robot.createMultiResolutionScreenCapture` and take the largest variant. Painting a 1x
  layout with g.scale(2,2) clips the widest line and squeezes spaces after bold/italic runs (that was Finding 19).
  A 1700 x 1050 app window at 2x needs an Xvfb screen of about 3600 x 2300.
- **Which texts did a build change?** Run GuiQ68 in reference mode on both builds and diff the two q68_ref.txt files.
- **Bytecode diffs.** A method that only changed `ldc` to `ldc_w` is constant-pool growth, not a code change. A new
  anonymous class renumbers every later `$N` class; use harness/mdiff.py, not bcdiff2.py, then. javap does not
  print very long string constants, so a change inside the Assumptions HTML shows in neither tool -- confirm with
  `grep -a '<new text>' <class file>` (text inside an anonymous class's method lives in that `$N.class`).
- **Harness dump.** The harness prints every EnhRow field, so a new field adds lines to every scenario; compare
  with that field filtered out to see real changes.
  For Q67/Q69 filter `lump|convTaxState`.
- **Lump spend column (Q67).** Model column 32 on Pro PoS (`COL_LUMP`), shown right after Medical through `proColumnOrder`; model column 24
  on GK (`GK_COL_LUMP`). It is the last model column, so code and tests that use the old column numbers still work.
- **Renderers get VIEW columns.** `getTableCellRendererComponent` passes the view index; convert it before testing column numbers (Finding 26).
- **Remembered screen in tests (Q79).** Tests that share one `-Duser.home` now also share widths, order, text size, divider and tab. Use a fresh home, or expect them.
  `fitColumns` is no longer static. v3 keeps the `screen.*` keys when it saves its own settings to the shared `app.prefs`.
- **`fanYearGap` has 20 parameters** and `tableYearGap` two more than before Q67; a test that calls them by reflection must pass
  `lumpTrad, lumpNet` (0, 0 = no lump).
- **Loading a plan in code (Finding 25).** The window queues start-up steps that reset both life expectancies. Load in a second event-thread
  step, never in the same one that builds the window and never straight from the main thread.
- **readInputs side effects.** `readInputs()` calls `syncActiveThresholds()` (pushes edited tax figures to the
  TaxEngine statics; can stop a running batch). Anything called from `syncActiveThresholds` must not call
  `readInputs()`. `checkProStale()` calls `readInputs()`, so it returns early while an SS Optimizer batch runs.
- **Data folder (Q59).** `~/.retirement_utils/.retirement_cash_flow`; DIR_* / CALIB_FILE / RECENT_FILE / APPPREFS_FILE
  are static non-final, set by `setDataDir()`; `migrateDataDir()` runs first in the constructor. GUI tests must run
  with `-Duser.home=<temp dir>` or they touch the real folder.
- **Cards start collapsed** (Q43); GUI tests must expand a card before reading it.
- **Font size in GUI tests (Finding 21).** A font-size change packs the window to ~19,800 px under Xvfb; take any
  pictures before it (GuiQ64 skips that step in picture mode).
- **Re-randomize.** Bob's plan files load with Re-randomize on, so two runs differ by Monte Carlo noise. Set
  `chkRandomize` off after a load when comparing builds (OptRun does not; a seed-fixed copy, OptRunSeed, was used Dec 9).
- **Recent Files drop-down** (`cmbRecent`) is a local variable in buildInputPanel, not a field; tests find it by its
  `RecentFileRenderer`.
- **Tax-year sets (Q38/Q44).** 2026 and 2027 tables; a scenario without `tax.thresholdYear` loads the 2026 set.
  "Reset to 2026" greys out Jan 1, 2027 and is hidden from Feb 1, 2027 (`reset2026State`). The 2028 figures
  (brackets Oct-Nov 2027, IRMAA mid-Nov 2027) will need constants, a Reset button and Assumptions text.
- **Engine behaviour worth remembering.** The PoS solver does no tax math (one exception: the estimated tax on
  planned lumps, Q67) and does not see future conversion tax; spending draws Traditional first; conversion tax is paid out of the conversion (or the holding account
  when that box is on); the SS Optimizer never gates below 60% PoS, always scores with "These savings can cover
  short years before the last 5" off, and holds locked or already-started SS dates. Ordinary tax comes out of
  Surplus/gap while conversion tax comes out of the portfolio, so Actual PoS and final balance lean against
  conversions -- compare fill settings by lifetime tax and lifetime spendable. IRMAA a conversion triggers is
  charged two years later in Tax (est), never in Conv Tax. GK has no cash reserve, sale or conversions, so the NIIT
  never applies on the GK tab. A scenario load clears the SS Optimizer results; the Pro PoS tab keeps the last run and
  shows the red stale line until the inputs match that run again or a new run lands (Q64).

## 5. Verifying a build

- Test kit `riskbased_probofsuccess_testkit_20261227c.tar.gz` (sent to Bob Dec 27, after the 5:31 PM build, to add to the Project; workspace copy
  /home/claude/kit5). Default class v4 (`APPCLASS=..._v3` for v3); zero-diff baseline `out/v4base_A..S.txt` from the Dec 24, 8:51 PM build, still valid (A-Q without the
  `lump*` and `convTaxState` fields equal the v3 kits' `v3base_*`). **`results/` holds what every GUI test printed on the Dec 27, 5:31 PM build, and
  `run_suite.sh` runs the whole set on a new build and saves it the same way. Compare the two folders; do not run the old build again.** `ONLY='GuiQ7|Batch'`
  picks tests. New: GuiQ79 (real mouse, real restarts). GuiQ77 (moves the real mouse; if it fails under load, run it alone). GuiQ75. From Dec 26: GuiQ74, BatchSlow. From the Dec 24 kits: LumpTie, LumpRun, GuiQ67, ShotQ67, harness scenarios R and S, BatchLoad, GuiQ68 (every on-screen text, old build vs new), OptRunSeed (OptRun with Re-randomize off), GuiQ59 follows the version of the class
  under test, mdiff.py compares builds of different versions. It holds everything the earlier kits do. README lists the
  GUI tests and which older ones fail on every build. `run_gui.sh <classes> <Test> [java opts] [-- args]`, `GUI_HOME=<dir>` to
  keep one home across runs. GuiQ65 copies files into /tmp/q65: run one at a time.
- Workspace setup: `apt-get update`, then `apt-get install -y openjdk-25-jdk` (the FULL package -- the
  `-headless` package has no libawt_xawt and every GUI test then fails with HeadlessException). The workspace has
  2 CPUs: the whole set took 17 minutes on one build (Dec 26), two tests at a time.
- Bob's plan files: "near 1.95M mult 17 13 great candidate" (seen in his Dec 10 screenshot only; file not attached), "near 1.95M
  mult 19 13 great candidate" (saved Dec 8, 2026; go-go 1.9, SS user 2030-04, spouse 2028-10; 2027 tax set; $10,000 buffer),
  "near 1.9M mult 18 13 great candidate" (Nov 19). He tries many scenarios and attaches a file when needed.
