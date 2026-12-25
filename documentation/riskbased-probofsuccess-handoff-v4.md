# RiskBased_ProbOfSuccess handoff -- v4 (started Dec 24, 2026, 4:51 PM MST; updated Dec 24, 2026, 5:58 PM MST)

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
| **v4 current** `RiskBased_OptSocSec_v4.java` (v4 start + Q68) | Thursday, December 24, 2026 at 5:44 PM MST (UTC-7) | 2ba7059c546ba0f58a86c1e2046718461ccfcf778c56ecc021a96d18280315ba | 20,096 |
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
- Numbering continues: next queue item **Q69** (Q67 = lumpy spending, Q68 = old version tags), next finding **24**.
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
  escapes with a script, the Write tool turns them into the character); harness A-Q byte-identical to the
  baseline unless a logic change was agreed (with an empty lump list Q67 must be byte-identical); bytecode diff
  limited to the agreed methods; then send the file
  and end with a bare numbered commit list.
- Show wording previews before UI text changes; name the card when referring to an input; tooltip and
  Assumptions examples use made-up numbers, never Bob's plan figures; never write "IncomeLab" / "Income Lab"
  in anything new.
- "Tell me what I need to hear": flag problems and limits plainly, separate measured facts from estimates.
  An either/or question answered "I agree" is ambiguous -- confirm which option before recording it.
- The Puerto Rico work (Q41) is for a FRIEND of Bob's, not Bob's plan.

## 3. Open items

Bob's order (Dec 24, 4:32 PM): 1 = v4 start (built 4:34 PM); 2 = old version tags (Q68, built 5:44 PM); 3 = Q67, next: write the
full spec with wording previews, get approval, then "regenerate".

### Agreed, not built

None that is ready to build. Q67's design and its Assumptions 7e text are agreed; its spec and other wording are not yet approved.

### In preparation

| Item | Status | Content |
|---|---|---|
| **Q67** lumpy spending | Asked Dec 24, 1:48 PM; Bob's decisions 2:39 PM and 3:03 PM; Assumptions 7e text APPROVED 5:10 PM; full spec with the other wording previews to come | An extensible list of one-year planned expenses: year, amount in today's (plan-start-year) dollars, description. NO save-up option (money saved for an emergency goes into the savings account by hand). The savings account is never used for a lump automatically: at the annual run for the year the lump falls in, Bob lowers the savings balance and the lump by the same amount. The lump is an extra portfolio withdrawal grossed up for its own tax, so Surplus/gap is unchanged (Bob knows the IRMAA cliff can make it costlier); Traditional first, Roth once Traditional is empty. The PoS solver sees future lumps (like the SS bridge schedule). Guyton-Klinger: same as Pro PoS. SS Optimizer: included. To confirm in the spec: the lump does not count in that year's GK guardrail rate; the fingerprint carries the list only when it is non-empty (no SCORER bump). UI idea: card "Planned Lump Expenses" (working name) with an "Edit..." dialog holding the list and a one-line summary; "Lump spend" column; Total spend includes the lump; Summary, export. |

**Q67, Assumptions 7e text (shown Dec 24, 3:05 PM; approved by Bob Dec 24, 5:10 PM).** After 7d, with a Contents entry; built in a helper.

> **7e. Planned lump expenses -- paid from the portfolio; the savings account by hand (since v4)**
>
> Planned lump expenses (Planned Lump Expenses card) are one-time costs in a given year, such as a roof or a car. They are
> entered in the plan's first-year (today's) dollars, and each simulated lifetime grows them with its own inflation. The
> program pays a lump from the portfolio. It withdraws enough to cover the lump and the tax on that extra withdrawal, so the
> year's Surplus/gap does not change. The extra comes from Traditional first and from Roth once Traditional is empty, the
> same order as other spending. The PoS solver knows every future lump, so the withdrawals in earlier years are sized with
> them in view. Guyton-Klinger and the SS Optimizer include the lumps too.
>
> **The savings account is never used for a lump automatically.** It is set aside for sequence-of-returns risk (section 7).
> Whether to spend some of it on a lump is a decision to make when the lump is due, with the real balances in hand. Section
> 7b applies the same rule to Roth conversion tax. To use it, at the annual run for the year the lump falls in, lower the
> Savings account balance (Account Balances card) by the part you will take from it, and lower the lump by the same amount.
> Example (made-up numbers): a $25,000 lump next year, $10,000 of it from savings. Enter the Savings account as $40,000
> instead of $50,000, and the lump as $15,000. Do not lower the savings balance early for a lump several years away. The
> balance is today's, so the money would leave the plan now rather than in the lump's year. With *These savings can cover
> short years before the last 5* checked, it would also stop covering short years in between.
>
> **Why this is not automatic.** A rule such as "use savings down to $X, then the portfolio" would have to decide how much
> savings is left on each simulated lifetime after that lifetime's earlier short years. It would also spend the reserve
> without your decision.
>
> **Taxes and IRMAA.** A lump drawn from Traditional is ordinary income. In a Roth conversion year it uses up the conversion
> room first, so the conversion shrinks by about the same amount at about the same tax rate. A lump larger than that year's
> conversion raises MAGI above the fill target and can cross an IRMAA threshold; the surcharge then appears two years later
> (section 6). Spreading a large lump over two years, or paying part of it from savings, avoids that.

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

- **v3 and v4 share one data folder** (`~/.retirement_utils/.retirement_cash_flow`): scenarios, Recent Files, app.prefs and
  `ss_optimizer_results.csv`. Measured Dec 24: same SS Optimizer fingerprint on both, and a scenario saved by each differs
  only in the version on line 1 and the save time. Once Q67 is in, v3 will silently ignore the lump entries of a v4 file.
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

- Test kit `riskbased_probofsuccess_testkit_20261224b.tar.gz` (sent to Bob Dec 24, after the 5:44 PM build, to add to the Project; workspace copy
  /home/claude/kit4). Default class v4 (`APPCLASS=..._v3` for v3); zero-diff baseline `out/v4base_A..Q.txt`, the same bytes as
  the v3 kits' `v3base_*`. New in it: GuiQ68 (every on-screen text, old build vs new), OptRunSeed (OptRun with Re-randomize off), GuiQ59 follows the version of the class
  under test, mdiff.py compares builds of different versions. It holds everything the 20261209b and 20261224 kits do. README lists the
  GUI tests and which older ones fail on every build. `run_gui.sh <classes> <Test> [java opts] [-- args]`, `GUI_HOME=<dir>` to
  keep one home across runs. GuiQ65 copies files into /tmp/q65: run one at a time.
- Workspace setup: `apt-get update`, then `apt-get install -y openjdk-25-jdk` (the FULL package -- the
  `-headless` package has no libawt_xawt and every GUI test then fails with HeadlessException). The workspace has
  2 CPUs: 25 GUI tests x 2 builds took about 50 minutes.
- Bob's plan files: "near 1.95M mult 17 13 great candidate" (seen in his Dec 10 screenshot only; file not attached), "near 1.95M
  mult 19 13 great candidate" (saved Dec 8, 2026; go-go 1.9, SS user 2030-04, spouse 2028-10; 2027 tax set; $10,000 buffer),
  "near 1.9M mult 18 13 great candidate" (Nov 19). He tries many scenarios and attaches a file when needed.
