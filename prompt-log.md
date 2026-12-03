# Prompt Log

## Revision session — December 2, 2026 (Hawaii)

Tool: ChatGPT / Codex, with a separate fresh-context AI agent for the independent execution.

Request summary: Review the existing Scenario 26 submission and instructor feedback, correct the missing or inaccurate work, verify the calculations, and use clear wording. The work began as local revisions and was then published file by file through the GitHub website because the student's laptop was running slowly.

The sections below organize this actual revision session by stage. They do not represent separate sessions before the original deadlines. The former prompt log held only a starting line, so earlier AI use cannot be reconstructed reliably and is not backdated here.

## Stage 0 — Repository setup

- Reviewed the instructor's setup feedback and current repository.
- Found that `gitignore` lacked its leading dot, the figures folder was absent, and the log contained literal backslash-n characters.
- Renamed the file to `.gitignore` without changing the exclusion patterns and created `analysis/figures/README.md`.
- Replaced the starting log with this record. Website commits preserve the actual publication history.

## Stage 1 — Executive brief

- AI assistance: reviewed and revised the existing brief against the instructor's comments.
- Gaps found: missing roadmap, assumptions, hypothesis and falsification; no concrete money-market trade-offs; reused spot assumption and an overstated forward-gain claim.
- Changes: restored the required sections for the EUR 13 million, 182-day exposure. Added borrowing-capacity requirements and the put's below-budget floor. Used a dated ECB reference observation and recalculated dependent figures.
- Judgment retained: a forward suits budget certainty, conditional on confirming the assigned quote. The brief no longer calls its advantage over today's spot valuation an immediate cash gain.
- Personal review of the revised hypothesis and recommendation remains part of completing the submission.

## Stage 2 — Specification

- AI assistance: checked the original specification for omissions, then revised the input contract, tab architecture, formulas, validation rules and outputs.
- Specific draft-to-fix iteration: the original unhedged formula used `FC_AMT*S0_in`. The revision uses `FC_AMT*S_T`, because actual receipts depend on settlement spot. An independent settlement-spot control now allows the main calculation to be checked against a sensitivity row.
- Added the missing call position and payoff. Defined a long-call receivable comparison separately from a call used to hedge a EUR payable.
- Added all ten input names, source/status fields, the ACT/360 convention, premium treatment, a numerical parity tolerance, option boundary checks and a sensitivity chart design.
- No assigned forward quote was replaced to manufacture parity.

## Stage 3 — Build and audit

- AI assistance: edited the existing workbook and checked it against the revised specification.
- Defects found: call inputs unused, missing chart, stale Cover, missing Notes, incomplete color application, and a build-audit document that duplicated validation while ignoring a failed check.
- Corrections: separate hedge calculation tabs; call payoff and premium; native linked line chart; formula-driven shocks; Scenario 26 metadata; Notes; and separate market-consistency and arithmetic checks.
- Additional errors caught during checking: the old note's MM figure was $1.13 above the old full-precision workbook result; an initial revised chart displayed long decimal labels; EUR borrowing initially carried a dollar format. Corrected the arithmetic explanation, chart labels and currency units.
- Verification: inspected rendered sheets, checked defined names and formula/error structure, and changed settlement spot to an off-center sensitivity point before restoring it.
- The completed workbook was published together through the website in [commit 1bce43d](https://github.com/haiduong-coder/hai-duong/commit/1bce43dfde2ac12628271cc3d4411e799b1ad216). The audit identifies individual findings without claiming separate public commits for each workbook repair.

## Stage 4 — Market data and Lab comparison

- AI assistance: retrieved and checked public source observations. The data memo distinguishes observation dates from retrieval time.
- Sources: ECB USD reference-rate history for spot, Federal Reserve H.15 via FRED DTB6 for a six-month Treasury discount quote, and EMMI six-month Euribor via the Bank of Finland table.
- Convention corrected: converted the USD bank-discount yield into a simple investment yield rather than using the discount quote directly as an investment return. Disclosed the maturity and credit-basis approximations.
- Preserved the assigned 1.1705 forward, EUR 13 million, 182 days and option premiums. Set both strikes at the refreshed spot under the scenario instructions.
- Entered the active inputs into the actual instructor FX Hedging Lab. Recorded its displayed forward, MM pipeline and put results beside the workbook's results. Explained whole-dollar rounding and the opposite sign convention for the parity gap.
- The market-parity discrepancy remains reported, rather than being forced to pass. No bank/instructor requote has been received or substituted.

## Stage 5 — Independent execution, reconciliation and decision

The student explicitly authorized a separate agent without this conversation's history. Its only analysis inputs were the revised specification and market-data memo. It was instructed not to read the workbook, other project files or external sources. No corrections or follow-up coaching were sent during its run.

### Exact independent-run prompt

```text
Perform a cold independent FX hedge analysis. Read ONLY these two input documents: /workspace/scratch/6cdc36210807/hai-duong/capabilities/fx-hedging/spec.md and /workspace/scratch/6cdc36210807/hai-duong/data/2026-12-02-chip-design-ip-market-data-memo.md. Do not read the workbook, other project files, conversation history or external sources. Compute all hedge outcomes and recommend a strategy using the documents. Include forward, three-step money market, put, long-call receivable comparison, unhedged at -5%, 0%, +5% settlement spots, premiums, CIP gap and implications. Diagnose ambiguity or data limitations without asking for corrections. Save your complete unedited response to /workspace/scratch/6cdc36210807/hai-duong/analysis/2026-12-02-chip-design-ip-independent-llm-output.md and return that same response. You may use arithmetic tools. Do not edit either input document. This prompt and two documents are the entirety of the analysis inputs.
```

### Results and corrections

- Preserved the [full raw response](analysis/2026-12-02-chip-design-ip-independent-llm-output.md) unchanged.
- Compared the independent results with the saved workbook for all five strategies at three settlement spots. The technical check also compared all eleven sensitivity rows: 55 monetary results and eleven settlement rates. Monetary results agreed within one cent.
- Added the exact prompt, comparison table, old-MM rounding correction, below-strike put check and specification retrospective to the [validation analysis](analysis/2026-12-02-chip-design-ip-validation-analysis.md).
- Expanded the existing CFO memo into sections A–E, explaining certainty, liquidity, premium costs, upside participation and the conditional forward recommendation. Removed the unsupported assertion that the hedge automatically qualifies for cash-flow hedge accounting.
- The supplied spec contains required check figures and the data memo contains Lab results. The fresh-context run therefore tests document reproducibility, rather than being a blind benchmark without expected answers.
- Personal calculator verification remains pending. AI/programmatic checks are recorded separately and are not claimed as the student's completed hand calculations.

## Scenario confirmation supplied after the independent run

The student subsequently supplied the original Scenario 26 description. It confirms EUR 13,000,000, 182 days, the indicative 1.1705 forward, market spot, rate placeholders, strikes at spot, premiums of USD 0.0194 and 0.0296 per EUR, and no contract multiplier. These match the model. No numerical changes were needed. The raw independent response remains unchanged as the record of what was available during that run.

## Feedback and submission process

Read instructor PRs #1–#4 and the instructor email supplied by the student. The December 2 email confirms that the case is submitted through GitHub, with no Lamaku file upload, and that each stage is reread after new pushes while retaining the higher score.

Publication is being completed through the website, with each saved file checked on main. Personal review/calculator confirmation and final repository-link checks remain open. No email, feedback-thread reply or quote-confirmation request has been sent by the assistant on the student's behalf.
