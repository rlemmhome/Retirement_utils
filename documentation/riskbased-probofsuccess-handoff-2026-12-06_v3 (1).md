# RiskBased_ProbOfSuccess handoff -- v3 (written Nov 25, 2026, 8:33 PM MST; updated Dec 6, 2026, 3:50 PM MST)

Start here in the conversation "Java class RiskBased_OptSocSec_v3". The full history of the v2 conversation
(every build, decision and measurement, Q18-Q59, Findings 1-16) is in
`claude/riskbased-probofsuccess-handoff-2026-10-30.md`. Bob's standing rules and ways of working are in project
memory. Package `com.hiflite.riskbased_optsocsec`.

## 1. Source of truth

| Build | Stamp | SHA-256 | Lines |
|---|---|---|---|
| **v3 current** `RiskBased_OptSocSec_v3.java` (Q60-Q63) | Sunday, December 6, 2026 at 3:40 PM MST (UTC-7) | 28f4d49412ed0ece9313355556bec7b58c0027b520a176f1b9519177e228f5e8 | 19,930 |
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
- Numbering continues: next queue item **Q64**, next finding **20** (Finding 19 is in section 3).
- The JAR is named after the main class: `RiskBased_OptSocSec_v3.jar`. In IntelliJ the v3 artifact needs its own
  MANIFEST.MF (e.g. `manifests/v3`), Main-Class `com.hiflite.riskbased_optsocsec.RiskBased_OptSocSec_v3`.

## 2. Working rules (the short list; memory has the rest)

- Timestamp header first in every reply (the `TZ='America/Phoenix' date ...` command in Bob's preferences, run in Bash).
- Gate: first request of a conversation, first prompt of a new day, and the first prompt after a reopen or a
  "resumed after a long pause" notice -- do not act; remind Bob to check Opus 5.5 and effort High (Extra is fine),
  say Claude cannot set either, ask whether to repeat; act after he confirms.
- No code until Bob says "regenerate"; after every reply, remind him of agreed-but-unbuilt items.
- Every build: compile-clean with `javac -Xlint:all` giving 21 warnings of the same kinds (serial 11,
  dangling-doc-comments 6, rawtypes 2, cast 1, this-escape 1); ASCII-clean (test files too -- write `—`
  escapes with a script, the Write tool turns them into the character); harness A-Q byte-identical to the
  baseline unless a logic change was agreed; bytecode diff limited to the agreed methods; then send the file
  and end with a bare numbered commit list.
- Show wording previews before UI text changes; name the card when referring to an input; tooltip and
  Assumptions examples use made-up numbers, never Bob's plan figures; never write "IncomeLab" / "Income Lab"
  in anything new.
- "Tell me what I need to hear": flag problems and limits plainly, separate measured facts from estimates.
- The Puerto Rico work (Q41) is for a FRIEND of Bob's, not Bob's plan.

## 3. Open items

### Nothing agreed and unbuilt (as of the Dec 6, 3:40 PM build)

### Not agreed (offer to Bob)

- **Finding 19 (Dec 6, 2x pictures):** two existing tooltip lines run into the right edge and clip: the Pro PoS Tax
  (est) header line "and Custom are on the Tax Engine card.) When OFF, reverts to the legacy flat escalator. Hover"
  (case COL_TAX in the header tooltip switch) and the GK Tax (est) header line "Federal brackets, the OBBBA senior
  deduction (2025-2028), the selected" (case 14 -> gkHeader). Pre-existing, untouched by Q63. A fix is a reflow
  (line breaks only, no new words) -- offer as Q64 with a 2x before/after picture.

### Built Dec 6, 2026

| Item | Build | What was built |
|---|---|---|
| **Q63** | 3:40 PM | Pro PoS Tax (est) header tooltip: title "+ NIIT"; income list corrected (Finding 18: streams + cash reserve interest, conversion taxed in Conv Tax, standard deduction for the year's filing status); NIIT clause. Assumptions section 3 title and Contents line "+ NIIT". GK Tax (est) header: "no reserve interest and therefore no NIIT" (title unchanged -- GK has no reserve interest, sale or conversions). File header comment. Text only: harness byte-identical to the 2:15 PM baseline; method diff only the two header-tooltip methods (+ stamp sites); the Assumptions constant change confirmed with grep -a on the .class (javap does not print very long strings). GuiQ63 9/9, GuiQ60 28/28 on this build. |
| **Q60** | 2:15 PM | PIA defaults 2,500 / 2,500 at start-up (were 3,788 / 3,897); PIA as-of year tooltip example "$2,500 x 1.024 = $2,560". |
| **Q61** | 2:15 PM | Conv Tax header tooltip: "the one real cost of converting" removed; "Conv Tax understates the full tax effect when a conversion pushes MAGI over an IRMAA cliff ..." paragraph. Cell tooltip: "the conversion's federal and state tax"; a red-framed bold dark-red WARNING box only when `convPastCliffAllowed` (Fill with IRMAA tier above Standard, or Flat mode). Clicking such a Conv Tax cell opens Assumptions & Methods at anchor `sec7d-irmaa` (`openAssumptionsAt`, field `assumptionsPane`, constants `CONV_TAX_IRMAA_WARNING`, `ASSUMPTIONS_7D_IRMAA_ANCHOR`). New 7d paragraph via `assumptions7dConvTaxIrmaa()`. |
| **Q62** | 2:15 PM | NIIT charged every year: new `TaxEngine.compute(..., Sale, double interest)` overload (the Sale overload passes `sale.interest()`), `TaxResult.nii`, `fedConvDelta` adds the conversion's NIIT every year, the Custom-state `conversionTax` path no longer returns the plain figure when the conversion adds NIIT. Interest passed at the 7 call sites that see it (median `tr`, `trNoSale`, `trNF`, `fanYearGap` x2, `tableYearGap`, `fanConversionNet`); `bridgeTax`, GK and `trNoInt` unchanged (no interest). `EnhRow.convNiit` for the tooltip; Tax (est) NIIT line now every year. Text: Tax (est) cell title "+ NIIT", Conv Tax header sentence, Conv Tax cell "Includes Net Investment Income Tax" line (not in a sale year with a gain), sale bullet "Charged every year since December 6, 2026 ...", section 3 paragraph via `assumptions3Niit()`. SCORER_VERSION 26. |

**Q60-Q62 verification (2:15 PM build):** 21 warnings same kinds; ASCII-clean; method-level bytecode diff
(harness/mdiff.py) only the agreed methods (plus `batchFingerprint`, which inlines SCORER_VERSION). Harness: all 17
scenarios move (NIIT); a scratch copy with NIIT_RATE = 0 reproduced the Nov 25 baseline byte for byte, so every
difference is the NIIT's. One-calculation audit on Bob's plan: Tax (est) + Conv Tax = one combined calculation to the
dollar in all 31 years, now including NIIT 2035-2041 ($91-$129 a year). 25 older GUI tests: identical PASS/FAIL on the
Nov 25 and Dec 6 builds; new GuiQ60 28/28. Bob's plan ("near 1.9M mult 18 13 great candidate", seed 0): Actual PoS
82.0% -> 81.8% (109 vs 108 of 600 paths run out); lifetime tax with conversions $487,269 -> $487,878 today's $ (Conv Tax
$215,277 -> $215,938); conversion NIIT 2035-2041, $775 nominal; Tax (est) NIIT $0 (spending income alone stays under
$250,000).

**Findings closed Dec 6:** 17 (NIIT outside the sale year, by Q62); 18 (Tax (est) header described the income wrongly
-- "+ annuity + conversion", "MFJ" deduction -- text only, by Q63).

### Left open

| Item | Status |
|---|---|
| Finding 1 | GK engine draws the SS bridge; not checked for the Q19 unpaid-draw pattern. Bob: leave for now. |
| Finding 2 | Spouse counted as a Medicare enrollee for the whole year she turns 65, so IRMAA can be overstated that year. Bob: leave for now. |
| Finding 15 | Command-line `--batch` fails with HeadlessException in every build since at least Oct 30, 2026 (main sets java.awt.headless=true, then the JFrame constructor throws). Bob told Nov 25; no fix requested. A fix must also decide how the Q59 move notice reaches a headless run. Assumptions 11 still describes batch mode as working. |
| Q41 | Puerto Rico in the Tax Engine state list, for Bob's friend: sized Nov 17, not agreed (details in the old handoff). |
| Plan notes | `claude/plan-notes-manual-actions.md`: (1) stop conversions by hand with about $65,000-$80,000 left in Traditional (manual, last year only; not to be automated); (2) Nov 28 fill-setting sweep -- keep top of 22% + IRMAA Standard, no RMD or bracket/tier optimizer; (3) $10,000 conversion buffer. |

Decided and documented, no action: Finding 12 (the withdrawal solve does not see future conversion tax; Q56
paragraph), 13 (later standard deductions go unused; Q57 paragraph + plan note), 14 (OBBBA senior deduction
measured; skipping 2027-2028 conversions is about a wash), 16 (splash title; Bob: ignore). Nov 27: the
Guyton-Klinger column comparison was set aside at Bob's request -- do not raise it.

## 4. Things that bite

- **Assumptions size limit.** The Assumptions HTML concatenations are near the 65,535-byte class-file limit
  (html ~65,200, html2 ~64,500 bytes). New text goes in a static helper method appended with `+ helper()`
  (see assumptions1PosRange, assumptions1ConvTaxSolve, assumptions7KeepTrad, assumptions11PosNotes,
  assumptions11Locks, assumptions7b7c, assumptions7dConvTaxIrmaa, assumptions3Niit). The failure reads "UTF8
  representation for string ... is too long for the constant pool". (Q63 added 14 bytes to the html chain.)
- **Doc comments.** Inserting a new method between an existing `/** ... */` and its method orphans the old
  comment (dangling-doc-comments goes to 7). Insert above the old comment.
- **Swing HTML.** Wrap long label/dialog text in `<div style='width:NNNpx'>`; `card()` caps a row at 30 px, so
  call `setMaximumSize(null)` after `card()` for a multi-line note. Check every new text in a 2x picture. A framed
  box in a tooltip: a one-cell table on a coloured ground (cellspacing = frame width) draws reliably; CSS borders
  do not. Swing squeezes the space after a bold or italic run ("Tax:this", "WithComputed") at 2x -- existing
  lines do the same. Tooltip lines over about 70 characters clip at the right edge (Finding 19).
- **Bytecode diffs.** A method that only changed `ldc` to `ldc_w` is constant-pool growth, not a code change. A new
  anonymous class renumbers every later `$N` class; use harness/mdiff.py, not bcdiff2.py, then. javap does not
  print very long string constants, so a change inside the Assumptions HTML shows in neither tool -- confirm with
  `grep -a '<new text>' <class file>`.
- **Harness dump.** The harness prints every EnhRow field, so a new field adds lines to every scenario; compare
  with that field filtered out to see real changes.
- **Data folder (Q59).** `~/.retirement_utils/.retirement_cash_flow`; DIR_DATA / DIR_SCENARIOS / DIR_CALIB /
  DIR_EXPORTS / CALIB_FILE / RECENT_FILE / APPPREFS_FILE are static non-final, set by `setDataDir()`;
  `migrateDataDir()` runs first in the constructor (moves `.incomelab` once, renames
  `incomelab_ssbatch.csv` to `ss_optimizer_results.csv`, rewrites the Recent list). GUI tests must run with
  `-Duser.home=<temp dir>` or they touch the real folder.
- **Cards start collapsed** (Q43); GUI tests must expand a card before reading it.
- **Tax-year sets (Q38/Q44).** 2026 and 2027 tables; a scenario without `tax.thresholdYear` loads the 2026 set.
  "Reset to 2026" greys out Jan 1, 2027 and is hidden from Feb 1, 2027 (`reset2026State`). The 2028 figures
  (brackets Oct-Nov 2027, IRMAA mid-Nov 2027) will need constants, a Reset button and Assumptions text.
- **Engine behaviour worth remembering.** The PoS solver does no tax math and does not see future conversion
  tax; spending draws Traditional first; conversion tax is paid out of the conversion (or the holding account
  when that box is on); the SS Optimizer never gates below 60% PoS, always scores with "These savings can cover
  short years before the last 5" off, and holds locked or already-started SS dates. Ordinary tax comes out of
  Surplus/gap while conversion tax comes out of the portfolio, so Actual PoS and final balance lean against
  conversions -- compare fill settings by lifetime tax and lifetime spendable. IRMAA a conversion triggers is
  charged two years later in Tax (est), never in Conv Tax (Q61 says so on screen). GK has no cash reserve,
  sale or conversions, so the NIIT never applies on the GK tab (Q63 says so on screen).

## 5. Verifying a build

- Test kit `riskbased_probofsuccess_testkit_20261206b.tar.gz` (sent to Bob Dec 6, 3:50 PM to add to the Project; it
  replaces the 20261125 and 20261206 kits). Default class v3; zero-diff baseline `out/v3base_A..Q.txt` from the Dec 6
  2:15 PM build, byte-identical for the 3:40 PM build. README lists the GUI tests (GuiQ60, GuiQ63 added), which
  older tests fail on both builds, and harness/mdiff.py with its long-string limit.
  `run_gui.sh <classes> <Test> [java opts] [-- args]`, `GUI_HOME=<dir>` to keep one home across runs. GuiF3, GuiQ59,
  GuiQ60 and GuiQ63 take a scenario file; GuiQ59's `fail` case needs a user who cannot write `~/.retirement_utils`
  (as root: build the old tree, then `runuser -u nobody -- xvfb-run -a java -Duser.home=<home> -cp <copies in
  /tmp> GuiQ59 fail ...`).
- Workspace setup: `apt-get update`, then `apt-get install -y openjdk-25-jdk` (the FULL package -- the
  `-headless` package has no libawt_xawt and every GUI test then fails with HeadlessException, which looks like
  Finding 15 but is not). Adoptium is blocked by the allowlist; xvfb-run and Playwright are already there.
  Screenshots for Bob: paintAll at 2x. The workspace has 2 CPUs: 25 GUI tests x 2 builds took about 50 minutes.
- Bob's current plan file: "near 1.9M mult 18 13 great candidate" (saved Nov 19, 2026; 2027 tax set; $10,000
  buffer); he attaches it when needed. The old `plan.ilscen` ("detailed_accts test") predates
  `tax.thresholdYear` and loads the 2026 set.
