# RiskBased_ProbOfSuccess handoff -- v3 (written Nov 25, 2026, 8:33 PM MST; closed Dec 24, 2026, 4:51 PM MST)

**Closed Dec 24, 2026: v3 is frozen and work continues in v4 -- start from `claude/riskbased-probofsuccess-handoff-v4.md`.
This document stays as the v3 history.**

It was the starting point in the conversation "Java class RiskBased_OptSocSec_v3". The full history of the v2 conversation
(every build, decision and measurement, Q18-Q59, Findings 1-16) is in
`claude/riskbased-probofsuccess-handoff-2026-10-30.md`. Bob's standing rules and ways of working are in project
memory. Package `com.hiflite.riskbased_optsocsec`.

**One living document for v3 (Bob, Dec 9, 2026).** This file (renamed Dec 9 from `riskbased-probofsuccess-handoff-2026-11-25.md`,
same content) carries every change since v3 began. Sections are edited in place as work moves on; it is not a new
changelist per update, and its name carries no date. It continues until the class becomes `_v4`, when a new
`riskbased-probofsuccess-handoff-v4.md` starts. Bob commits it to git under the same name each time.

## 1. Source of truth

| Build | Stamp | SHA-256 | Lines |
|---|---|---|---|
| **v3 release (frozen Dec 24, 2026)** `RiskBased_OptSocSec_v3.java` (Q60-Q66) | Wednesday, December 9, 2026 at 1:59 PM MST (UTC-7) | fee7fb7c86fcd4847d2ba1b63a79ffedc1c87f1000993d4af00337e305d27464 | 20,095 |
| v3 (Q60-Q65) | Wednesday, December 9, 2026 at 11:28 AM MST | 152ea41d583ab373bd318a164e1c0c20dcab0951b099436434acaac0cb7ccc8b | 20,092 |
| v3 (Q60-Q63) | Sunday, December 6, 2026 at 3:40 PM MST | 28f4d49412ed0ece9313355556bec7b58c0027b520a176f1b9519177e228f5e8 | 19,930 |
| v3 (Q60 + Q61 + Q62) | Sunday, December 6, 2026 at 2:15 PM MST | f75033e636c6750b8e384da907eb7d55eba0f62e5c014edd9c321ab10c6428aa | 19,922 |
| v3 (v3 start + Q58 + Q59) | Wednesday, November 25, 2026 at 2:56 PM MST | b4c91d9d38ab435100af1ac872daf68190a894fdfef42489d0f752093622aa5f | 19,783 |
| v3 start (rename only) | Wednesday, November 25, 2026 at 12:19 PM MST | bbab280320fb74705c6a9f65dbabbf189c6bdaf2fbbcbfc13b497afb7f1dbe2b | 19,689 |
| **v2 release (frozen)** `RiskBased_OptSocSec_v2.java` | Wednesday, November 25, 2026 at 12:16 PM MST | 1c3af71beb5f4a7dd46c270876f8c0e4adb620efee474ce76d05c613623d6e5d | 19,689 |

- **First check:** run `sha256sum` on the file Bob attaches. If it is not the v3 current SHA, ask what changed before
  building on it (Bob may have edited in IntelliJ).
- APP_NAME "Retirement Cash-Flow and PoS Simulator", APP_VERSION "v3", SCORER_VERSION **26** (bumped Dec 6, Q62;
  saved SS Optimizer results need a re-run).
- Keep the header "Last modified" line and `BUILD_STAMP` identical; the stamp is the build time in Phoenix time.
  Never stamp a scratch or kit file with a future time (check `date` right before writing a stamp).
- Change markers: existing `// v2 2026-...` markers stay as they are; new ones read `// v3 2026-MM-DD (Qnn)`.
- Numbering continues: next queue item **Q67**, next finding **23**.
- The JAR is named after the main class: `RiskBased_OptSocSec_v3.jar`. In IntelliJ the v3 artifact needs its own
  MANIFEST.MF (e.g. `manifests/v3`), Main-Class `com.hiflite.riskbased_optsocsec.RiskBased_OptSocSec_v3`.

## 2. Working rules (the short list; memory has the rest)

- Timestamp header first in every reply (the `TZ='America/Phoenix' date ...` command in Bob's preferences, run in Bash).
- Gate: first request of a conversation, first prompt of a new day, and the first prompt after a reopen or a
  "resumed after a long pause" / session-restart notice -- do not act; remind Bob to check Opus 5.5 and effort High
  (Extra is fine), say Claude cannot set either, ask whether to repeat; act after he confirms.
- No code until Bob says "regenerate"; after every reply, remind him of agreed-but-unbuilt items.
- Every build: compile-clean with `javac -Xlint:all` giving 21 warnings of the same kinds (serial 11,
  dangling-doc-comments 6, rawtypes 2, cast 1, this-escape 1); ASCII-clean (test files too -- write `\u2014`
  escapes with a script, the Write tool turns them into the character); harness A-Q byte-identical to the
  baseline unless a logic change was agreed; bytecode diff limited to the agreed methods; then send the file
  and end with a bare numbered commit list.
- Show wording previews before UI text changes; name the card when referring to an input; tooltip and
  Assumptions examples use made-up numbers, never Bob's plan figures; never write "IncomeLab" / "Income Lab"
  in anything new.
- "Tell me what I need to hear": flag problems and limits plainly, separate measured facts from estimates.
  An either/or question answered "I agree" is ambiguous -- confirm which option before recording it.
- The Puerto Rico work (Q41) is for a FRIEND of Bob's, not Bob's plan.

## 3. Open items

### Agreed, not built

None in v3. The v4 start was built Dec 24, 4:34 PM; Q67 (lumpy spending) and the old version tags moved to the v4 document.

### Withdrawn

- **Finding 19 (Dec 6) -- withdrawn Dec 9, my error; Bob: drop it.** The "clipped" tooltip lines were an artifact of
  the picture method (laid out at 1x, painted with g.scale(2,2)). A real-window capture with Java at 2x
  (`-Dsun.java2d.uiScale=2`, JWindow + `Robot.createMultiResolutionScreenCapture`) shows no clipping and normal
  spacing after bold/italic runs. No code change.

### Findings

- **Finding 20 (Dec 8, measured):** loading a scenario leaves the Pro PoS header and table on the previous run with no
  notice (a row click on a non-run SS Optimizer column, or no run, shows it). Code read: `applyAndRun` starts a run even
  while one runs, and a load during a run lets the older results land afterwards. A row click as the first run after a
  load was measured correct (4 sequences identical). **Closed Dec 9 by Q64.**
- **Finding 21 (Dec 9) -- test display only, does not happen on Bob's desktop.** Changing Font size adjustment
  (Appearance card) runs `applyFonts`, which calls `pack()`. The Assumptions JEditorPane and the Summary JTextArea
  report preferred widths of about 19,400 px, so under Xvfb (no window manager) the window grows to about 19,800 px
  wide, and at uiScale 2 Java's off-screen image for that window cannot be allocated (NegativeArraySizeException,
  OutOfMemoryError). Bob's screenshot at +6 pt (Dec 9, 1:13 PM): the window stayed 2,556 x 1,392 and drew normally.
  My first report's "drawing the screen then failed" was worded badly (Bob corrected it). Kept as a testing note only:
  take GUI-test pictures before any font change.
- **Finding 22 (Dec 9, from Bob's +6 pt screenshot) -- Bob: not wanted (Dec 9, 1:29 PM); do not raise it.** The left
  panel keeps its width, so at +6 pt the Scenario card's Min chg % box is hidden, the Market Assumptions card title is
  cut after "1961-2024", and the Save/Load/Export button faces are only as big as their text.
- **Finding 19 re-raised Dec 9, 1:13 PM** with Bob's screenshot of the Pro PoS Tax (est) header tooltip. Measured on
  it: nothing cut off (last letter of "Hover" 5-6 px from the right border; text 3-4 px from the left border); the box
  is as wide as one line, about 100-150 px longer than most lines. Bob wants the line-break reflow: **Q66** (agreed
  Dec 9, 1:29 PM; built 1:59 PM).

### Built Dec 9, 2026 (1:59 PM)

| Item | What was built |
|---|---|
| **Q66** (from Finding 19) | Line breaks only, no word changes. Pro PoS Table tab, Tax (est) column header tooltip: the last paragraph now breaks "...reverts to the legacy / flat escalator. Hover a cell for that year's breakdown. See the / Assumptions &amp; Methods tab." Guyton-Klinger (Option C) tab, Tax (est) column header tooltip: "Federal brackets, the OBBBA senior deduction (2025-2028), the / selected state, the Single-filer switch after a death, and IRMAA on / this tab's own MAGI from two years earlier." Change markers `// v3 2026-12-09 (Q66)`. |

**Verification:** 21 warnings same kinds; ASCII-clean; harness A-Q byte-identical to v3base; mdiff: only the Pro header
getToolTipText ($9), the GK header mouseMoved ($22) and the stamp users (BUILD_STAMP, windowTitle, exportResults); new
text confirmed with grep -a in $9 and $22, old breaks gone. GuiQ66 8/8 (plain text of both tooltips identical word for
word to the 11:28 AM build; test display widths Pro 541 -> 443 px, GK 419 -> 385 px; the 11:28 AM build fails exactly the
six new-break and width checks). GuiQ63 9/9, GuiQ60 28/28, GuiQ64 34/34, GuiQ65 16/16, same lines on both builds (GuiQ65
copies files into /tmp/q65: run one at a time). Real 2x before/after pictures of both tooltips sent to Bob.

### Built Dec 9, 2026 (11:28 AM)

| Item | What was built |
|---|---|
| **Q64** A + B (Finding 20) | `proSignature()` (sorted non-static SimInputs fields minus `inflDrawMean`, + solve/fan/binary/grace + state-profile and threshold signatures); `lastProSig`; `checkProStale()` (skipped while an SS Optimizer batch runs; the batch's done() re-checks); `checkInputsStale()` = optimizer + Pro checks, from the input watchers and the thresholds dialog OK; also after a load and after each applied run. Red label `lblProStale` with the approved text and tooltip, **placed under the method badge, just above the tabs** (Bob chose "Move the line" so the tooltip's "the figures above and the table below" holds). It is in the common header, so it shows above every tab, and the export header includes it while shown. B: `proRunGen`, `proRunsInFlight`, `proLoadGen`, `proComparesInFlight`; inputs and signature read on the EDT when Run starts; progress updates only for the current run; a superseded run is set aside (set-aside message when a load caused it); `enableRunIfIdle()` -- Run comes back only when no run and no Q29 comparison is in flight. Assumptions 6a paragraph via `assumptions6aResults()`. |
| **Q65** | `RecentFileRenderer`: file name without `.ilscen` (any case), folder in parentheses when two names match, entry tooltip = full path (popup list registered with ToolTipManager); drop-down tooltip text. Items, load, save and the recent-list file unchanged. |

**Verification:** 21 warnings same kinds; ASCII-clean; harness A-Q byte-identical to v3base (SCORER_VERSION stays 26).
mdiff: only the agreed methods (new fields; buildOutputPanel; buildInputPanel; constructor, via the `proLoadGen = -1`
initializer; runSimulation, its worker $19 and progress lambdas; startConvEffect and its worker $26; batch worker $18
done(); installOptStaleWatch lambdas; showThresholdDialog; loadScenarioFromFile; buildAssumptionsPanel; the new
methods; RecentFileRenderer). New text confirmed with grep -a (6a paragraph in the main class; set-aside message in
$19). GuiQ64 34/34 (overlap case: the bigger, older run finished last and was set aside); GuiQ65 16/16; GuiQ60 28/28,
GuiQ63 9/9; GuiF3, AsmQ56, GuiQ29 give the same lines on both builds; OptRun with the seed fixed gives identical output
on both builds. Real 2x pictures (line, tooltip, set-aside message, open list, hovered entry) sent to Bob.

### Built Dec 6, 2026

| Item | Build | What was built |
|---|---|---|
| **Q63** | 3:40 PM | Pro PoS Tax (est) header tooltip: title "+ NIIT"; income list corrected (Finding 18); NIIT clause. Assumptions section 3 title and Contents line "+ NIIT". GK Tax (est) header: "no reserve interest and therefore no NIIT" (GK has no reserve interest, sale or conversions). File header comment. Text only. GuiQ63 9/9, GuiQ60 28/28. |
| **Q60** | 2:15 PM | PIA defaults 2,500 / 2,500 at start-up; PIA as-of year tooltip example "$2,500 x 1.024 = $2,560". |
| **Q61** | 2:15 PM | Conv Tax understates the IRMAA effect: header paragraph; red-framed cell WARNING only when `convPastCliffAllowed`; click a warned cell -> Assumptions 7d anchor `sec7d-irmaa` (`openAssumptionsAt`, `assumptionsPane`); 7d paragraph via `assumptions7dConvTaxIrmaa()`. |
| **Q62** | 2:15 PM | NIIT every year (compute overload with `interest`, `TaxResult.nii`, `fedConvDelta`, Custom-state path, 7 call sites, `EnhRow.convNiit`); text in Tax (est) cell title, Conv Tax header and cell, sale bullet, section 3 paragraph via `assumptions3Niit()`; SCORER_VERSION 26. |

**Q60-Q62 verification (2:15 PM build):** 21 warnings same kinds; ASCII-clean; method-level diff only the agreed
methods (+ `batchFingerprint`, which inlines SCORER_VERSION). Harness: all 17 scenarios move (NIIT); NIIT_RATE = 0 copy
reproduced the Nov 25 baseline byte for byte. One-calculation audit: Tax (est) + Conv Tax = combined calculation to the
dollar in all 31 years, incl. NIIT 2035-2041. 25 older GUI tests identical PASS/FAIL on both builds; GuiQ60 28/28.
Bob's Nov 19 plan: Actual PoS 82.0% -> 81.8%; lifetime tax with conversions $487,269 -> $487,878 today's $.

**Findings closed Dec 6:** 17 (by Q62), 18 (by Q63).

### Left open

| Item | Status |
|---|---|
| Finding 1 | GK engine draws the SS bridge; not checked for the Q19 unpaid-draw pattern. Bob: leave for now. |
| Finding 2 | Spouse counted as a Medicare enrollee for the whole year she turns 65, so IRMAA can be overstated that year. Bob: leave for now. |
| Finding 15 | Command-line `--batch` fails with HeadlessException in every build since at least Oct 30, 2026. Bob told Nov 25; no fix requested. Assumptions 11 still describes batch mode as working. |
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
- **Bytecode diffs.** A method that only changed `ldc` to `ldc_w` is constant-pool growth, not a code change. A new
  anonymous class renumbers every later `$N` class; use harness/mdiff.py, not bcdiff2.py, then. javap does not
  print very long string constants, so a change inside the Assumptions HTML shows in neither tool -- confirm with
  `grep -a '<new text>' <class file>` (text inside an anonymous class's method lives in that `$N.class`).
- **Harness dump.** The harness prints every EnhRow field, so a new field adds lines to every scenario; compare
  with that field filtered out to see real changes.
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
- **Engine behaviour worth remembering.** The PoS solver does no tax math and does not see future conversion
  tax; spending draws Traditional first; conversion tax is paid out of the conversion (or the holding account
  when that box is on); the SS Optimizer never gates below 60% PoS, always scores with "These savings can cover
  short years before the last 5" off, and holds locked or already-started SS dates. Ordinary tax comes out of
  Surplus/gap while conversion tax comes out of the portfolio, so Actual PoS and final balance lean against
  conversions -- compare fill settings by lifetime tax and lifetime spendable. IRMAA a conversion triggers is
  charged two years later in Tax (est), never in Conv Tax. GK has no cash reserve, sale or conversions, so the NIIT
  never applies on the GK tab. A scenario load clears the SS Optimizer results; the Pro PoS tab keeps the last run and
  shows the red stale line until the inputs match that run again or a new run lands (Q64).

## 5. Verifying a build

- Test kit `riskbased_probofsuccess_testkit_20261209b.tar.gz` (sent to Bob Dec 9, after the 1:59 PM build; workspace copy
  /home/claude/kit2). As of Dec 9, 1:57 PM the Project's files held the 20261030, 20261125 (uploaded twice), 20261206,
  20261206b and 20261209 kits; 20261209b (adds GuiQ66) is the current one once Bob uploads it. Default class v3; zero-diff baseline
  `out/v3base_A..Q.txt` from the Dec 6 2:15 PM build, byte-identical for the Dec 6 3:40 PM, Dec 9 11:28 AM and Dec 9 1:59 PM builds.
  README lists the GUI tests (GuiQ64, GuiQ65 and GuiQ66 added, each with a -Dreal=true picture mode), which older tests fail
  on both builds, harness/mdiff.py and Finding 21. `run_gui.sh <classes> <Test> [java opts] [-- args]`,
  `GUI_HOME=<dir>` to keep one home across runs.
- Workspace setup: `apt-get update`, then `apt-get install -y openjdk-25-jdk` (the FULL package -- the
  `-headless` package has no libawt_xawt and every GUI test then fails with HeadlessException). The workspace has
  2 CPUs: 25 GUI tests x 2 builds took about 50 minutes.
- Bob's current plan file: "near 1.95M mult 19 13 great candidate" (saved Dec 8, 2026; go-go 1.9, SS user 2030-04,
  spouse 2028-10; 2027 tax set; $10,000 buffer). Earlier: "near 1.9M mult 18 13 great candidate" (Nov 19). He attaches
  the file when needed.
