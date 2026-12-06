# RiskBased_ProbOfSuccess handoff -- v3 (written Nov 25, 2026, 8:33 PM MST)

Start here in the conversation "Java class RiskBased_OptSocSec_v3". The full history of the v2 conversation
(every build, decision and measurement, Q18-Q59, Findings 1-16) is in
`claude/riskbased-probofsuccess-handoff-2026-10-30.md`. Bob's standing rules and ways of working are in project
memory. Package `com.hiflite.riskbased_optsocsec`.

## 1. Source of truth

| Build | Stamp | SHA-256 | Lines |
|---|---|---|---|
| **v3 current** `RiskBased_OptSocSec_v3.java` (v3 start + Q58 + Q59) | Wednesday, November 25, 2026 at 2:56 PM MST (UTC-7) | b4c91d9d38ab435100af1ac872daf68190a894fdfef42489d0f752093622aa5f | 19,783 |
| v3 start (rename only) | Wednesday, November 25, 2026 at 12:19 PM MST | bbab280320fb74705c6a9f65dbabbf189c6bdaf2fbbcbfc13b497afb7f1dbe2b | 19,689 |
| **v2 release (frozen)** `RiskBased_OptSocSec_v2.java` | Wednesday, November 25, 2026 at 12:16 PM MST | 1c3af71beb5f4a7dd46c270876f8c0e4adb620efee474ce76d05c613623d6e5d | 19,689 |

- **First check:** run `sha256sum` on the file Bob attaches. If it is not the v3 current SHA, ask what changed before
  building on it (Bob may have edited in IntelliJ).
- APP_NAME "Retirement Cash-Flow and PoS Simulator", APP_VERSION "v3", SCORER_VERSION 25 (last bumped Nov 14, Q30).
- Keep the header "Last modified" line and `BUILD_STAMP` identical; the stamp is the build time in Phoenix time.
  Never stamp a scratch file with a future time.
- Change markers: existing `// v2 2026-...` markers stay as they are; new ones read `// v3 2026-MM-DD (Qnn)`.
- Numbering continues: next queue item **Q60**, next finding **17**.
- The JAR is named after the main class: `RiskBased_OptSocSec_v3.jar`. In IntelliJ the v3 artifact needs its own
  MANIFEST.MF (e.g. `manifests/v3`), Main-Class `com.hiflite.riskbased_optsocsec.RiskBased_OptSocSec_v3`.

## 2. Working rules (the short list; memory has the rest)

- Timestamp header first in every reply (the `TZ='America/Phoenix' date ...` command in Bob's preferences, run in Bash).
- Gate: first request of a conversation, first prompt of a new day, and the first prompt after a reopen or a
  "resumed after a long pause" notice -- do not act; remind Bob to check Opus 5.5 and effort High (Extra is fine),
  say Claude cannot set either, ask whether to repeat; act after he confirms.
- No code until Bob says "regenerate"; after every reply, remind him of agreed-but-unbuilt items.
- Every build: compile-clean with `javac -Xlint:all` giving 21 warnings of the same kinds (serial 11,
  dangling-doc-comments 6, rawtypes 2, cast 1, this-escape 1); ASCII-clean; harness A-Q byte-identical to the
  baseline unless a logic change was agreed; bytecode diff limited to the agreed methods; then send the file
  and end with a bare numbered commit list.
- Show wording previews before UI text changes; name the card when referring to an input; tooltip and
  Assumptions examples use made-up numbers, never Bob's plan figures; never write "IncomeLab" / "Income Lab"
  in anything new.
- "Tell me what I need to hear": flag problems and limits plainly, separate measured facts from estimates.
- The Puerto Rico work (Q41) is for a FRIEND of Bob's, not Bob's plan.

## 3. Open items

| Item | Status |
|---|---|
| Finding 1 | GK engine draws the SS bridge; not checked for the Q19 unpaid-draw pattern. Bob: leave for now. |
| Finding 2 | Spouse counted as a Medicare enrollee for the whole year she turns 65, so IRMAA can be overstated that year. Bob: leave for now. |
| Finding 15 | Command-line `--batch` fails with HeadlessException in every build since at least Oct 30, 2026 (main sets java.awt.headless=true, then the JFrame constructor throws). Bob told Nov 25; no fix requested. A fix must also decide how the Q59 move notice reaches a headless run. Assumptions 11 still describes batch mode as working. |
| Q41 | Puerto Rico in the Tax Engine state list, for Bob's friend: sized Nov 17, not agreed (details in the old handoff). |
| Plan note | `claude/plan-notes-manual-actions.md`: stop conversions by hand with about $65,000-$80,000 (today's $) left in Traditional, then draw only the tax-free amount each year. The program deliberately keeps converting to $0 (Assumptions 7). |

Decided and documented, no action: Finding 12 (the withdrawal solve does not see future conversion tax; Q56
paragraph), 13 (later standard deductions go unused; Q57 paragraph + plan note), 14 (OBBBA senior deduction
measured; skipping 2027-2028 conversions is about a wash), 16 (splash title; Bob: ignore).

## 4. Things that bite

- **Assumptions size limit.** The Assumptions HTML concatenations are near the 65,535-byte class-file limit
  (html ~65,200, html2 ~64,500 bytes). New text goes in a static helper method appended with `+ helper()`
  (see assumptions1PosRange, assumptions1ConvTaxSolve, assumptions7KeepTrad, assumptions11PosNotes,
  assumptions11Locks, assumptions7b7c). The failure reads "UTF8 representation for string ... is too long for
  the constant pool".
- **Doc comments.** Inserting a new method between an existing `/** ... */` and its method orphans the old
  comment (dangling-doc-comments goes to 7). Insert above the old comment.
- **Swing HTML.** Wrap long label/dialog text in `<div style='width:NNNpx'>`; `card()` caps a row at 30 px, so
  call `setMaximumSize(null)` after `card()` for a multi-line note. Check every new text in a 2x picture.
- **Bytecode diffs.** A method that only changed `ldc` to `ldc_w` is constant-pool growth, not a code change.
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
  short years before the last 5" off, and holds locked or already-started SS dates.

## 5. Verifying a build

- Test kit `riskbased_probofsuccess_testkit_20261125.tar.gz` (Bob adds it to the Project). Default class v3;
  zero-diff baseline `out/v3base_A..Q.txt` from the v3 current build (identical to every build since Nov 17).
  README lists the 47 GUI tests and how to run them; `run_gui.sh <classes> <Test> [java opts] [-- args]`,
  `GUI_HOME=<dir>` to keep one home across runs.
- Workspace setup: `apt-get install -y openjdk-25-jdk` (Adoptium is blocked by the allowlist); xvfb-run and
  Playwright are already there. Screenshots for Bob: paintAll at 2x.
- Bob's plan file in the old workspace (`plan.ilscen`, "detailed_accts test") predates `tax.thresholdYear`
  and loads the 2026 tax set. Ask Bob for his current file before quoting plan numbers.
