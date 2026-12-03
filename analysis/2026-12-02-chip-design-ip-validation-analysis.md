---
type: analysis
title: "Independent validation and specification retrospective"
engagement: fx-hedging
capability: fx-hedging
scenario: "26 - chip-design-ip"
date: 2026-12-02
status: status: "Technical reconciliation and AI-assisted arithmetic verification complete"
llm_used: "ChatGPT / Codex; separate cold-context agent for independent execution"
---

# Independent Validation: Scenario 26

## 1. Independent execution record

With the student's authorization, a separate AI agent was launched without this conversation's history. It received exactly two analysis documents: [spec.md](../capabilities/fx-hedging/spec.md) and [market-data memo](../data/2026-12-02-chip-design-ip-market-data-memo.md). It was instructed not to inspect the workbook, other project files or external sources. No corrections or coaching were sent during its run. Its [raw response](2026-12-02-chip-design-ip-independent-llm-output.md) is preserved unchanged. The exact prompt is reproduced below and recorded in [prompt-log.md](../prompt-log.md).

This is a fresh-context agent execution within the same service, rather than a separate vendor's model. The spec contains required check figures and the memo contains Lab figures, so the independent run is a reproducibility test of those documents, not a blind benchmark without expected answers. It reported recomputing the outcomes. All supplied data provenance was accepted by that agent as given.

### Exact prompt sent to the independent agent

```text
Perform a cold independent FX hedge analysis. Read ONLY these two input documents: /workspace/scratch/6cdc36210807/hai-duong/capabilities/fx-hedging/spec.md and /workspace/scratch/6cdc36210807/hai-duong/data/2026-12-02-chip-design-ip-market-data-memo.md. Do not read the workbook, other project files, conversation history or external sources. Compute all hedge outcomes and recommend a strategy using the documents. Include forward, three-step money market, put, long-call receivable comparison, unhedged at -5%, 0%, +5% settlement spots, premiums, CIP gap and implications. Diagnose ambiguity or data limitations without asking for corrections. Save your complete unedited response to /workspace/scratch/6cdc36210807/hai-duong/analysis/2026-12-02-chip-design-ip-independent-llm-output.md and return that same response. You may use arithmetic tools. Do not edit either input document. This prompt and two documents are the entirety of the analysis inputs.
```

## 2. Comparison with the saved workbook

| Scenario / strategy | Independent AI | Saved workbook | Difference | Diagnosis |
|---|---:|---:|---:|---|
| −5% / Unhedged | $13,407,160.00 | $13,407,160.00 | $0.00 | Agrees within $0.01 |
| −5% / Forward | $15,216,500.00 | $15,216,500.00 | $0.00 | Agrees within $0.01 |
| −5% / Money market | $14,212,486.26 | $14,212,486.26 | $0.00 | Agrees within $0.01 |
| −5% / Put net | $13,860,600.00 | $13,860,600.00 | $0.00 | Agrees within $0.01 |
| −5% / Receivable + long call net | $13,022,360.00 | $13,022,360.00 | $0.00 | Agrees within $0.01 |
| 0% / Unhedged | $14,112,800.00 | $14,112,800.00 | $0.00 | Agrees within $0.01 |
| 0% / Forward | $15,216,500.00 | $15,216,500.00 | $0.00 | Agrees within $0.01 |
| 0% / Money market | $14,212,486.26 | $14,212,486.26 | $0.00 | Agrees within $0.01 |
| 0% / Put net | $13,860,600.00 | $13,860,600.00 | $0.00 | Agrees within $0.01 |
| 0% / Receivable + long call net | $13,728,000.00 | $13,728,000.00 | $0.00 | Agrees within $0.01 |
| +5% / Unhedged | $14,818,440.00 | $14,818,440.00 | $0.00 | Agrees within $0.01 |
| +5% / Forward | $15,216,500.00 | $15,216,500.00 | $0.00 | Agrees within $0.01 |
| +5% / Money market | $14,212,486.26 | $14,212,486.26 | $0.00 | Agrees within $0.01 |
| +5% / Put net | $14,566,240.00 | $14,566,240.00 | $0.00 | Agrees within $0.01 |
| +5% / Receivable + long call net | $15,139,280.00 | $15,139,280.00 | $0.00 | Agrees within $0.01 |


The table gives all five strategies at three settlement spots. The saved-file check also compared all eleven sensitivity rows: 55 monetary results and eleven settlement rates. Monetary differences were below one cent. The table displays rounded dollar differences.

No numerical discrepancy was found between the independent run and revised workbook. That does not erase the original defects or validate the assigned forward as executable. The independent agent also recognized that the put floor misses the budget, the call does not hedge receivable downside, and the forward recommendation must be conditional on quote confirmation.

The original audit's claimed $14,210,235.00 MM result did not match the old workbook's $14,210,233.87. That $1.13 error was a prior document/reconciliation defect, not a discrepancy in this fresh run. Lab differences are limited to displayed rounding and the opposite subtraction direction for the parity gap.

The instructor also asked to multiply the old displayed figures directly: `13,876,993.29 × 1.02401389 = 14,210,233.88039680`, or **$14,210,233.88**. That differs from the old claimed $14,210,235.00 by **$1.12**. The full-precision old workbook result was $14,210,233.87. The roughly one-cent difference between the rounded-input multiplication and the full-precision result comes from rounded intermediates; neither supports the old zero-variance claim. These old-input figures should not be substituted for the refreshed-data results below.

## 3. Reproducible arithmetic and student hand verification

## 3. Arithmetic verification

The calculations below were independently recomputed outside Excel with AI assistance and compared with the published workbook. Intermediate values were kept at full precision, with final USD results rounded to cents.

| Outcome | Calculation | Verified result | Comparison |
|---|---|---:|---|
| Forward | `13,000,000*1.1705` | $15,216,500.00 | Matches workbook |
| MM, step 1: borrow EUR | `13,000,000/(1+0.0305*182/360)` | €12,802,591.15691107 | Matches workbook |
| MM, step 2: convert to USD | `12,802,591.15691107*1.0856` | $13,898,492.95994266 | Matches workbook |
| MM, step 3: invest USD | `13,898,492.95994266*(1+0.04468726583355726*182/360)` | $14,212,486.26 | Matches workbook |
| Put at settlement spot 1.03132 | `13,000,000*MAX(1.03132,1.0856)-13,000,000*0.0194` | $13,860,600.00 | Matches workbook |

At the -5% settlement spot of 1.03132, the unhedged receivable is worth $13,407,160. The put pays $705,640, bringing gross proceeds to $14,112,800. After subtracting the $252,200 premium, net proceeds are $13,860,600. This demonstrates the put's protection when settlement spot is below the strike.

All three hedge outcomes reconcile with the workbook within $0.01. The full sensitivity check compared 55 monetary outcomes across eleven settlement spots, with all differences below $0.01.

## 4. Market parity and decision implication

The independent run obtained CIP of about 1.0932681739 USD/EUR. The assigned forward exceeds it by 0.0772318261 USD/EUR, or $1,004,013.74. Market parity remains FAIL against the $0.01 tolerance. All model arithmetic can agree while an input quote remains inconsistent with the benchmark comparison. Possible causes are discussed in the data memo and decision memo, without claiming that any one has been established.

The recommendation remains a confirmed forward for budget certainty, with the MM strategy as a potential alternative subject to executable funding terms. Neither the raw output nor this reconciliation confirms an actual dealer quote, facility availability or instructor requote.

## 5. Specification retrospective

The revised specification is much more reproducible than the submitted version: it defines `S_T`, option position, premium basis, rate conversion and failure handling. The independent run did not need to guess a call payoff or silently use today's spot as settlement spot. These were meaningful corrections to earlier omissions.

It still had to work within limitations that belong in a future specification. First, the 182-day horizon has no supplied calendar invoice date. A production version should specify trade date, value date, business-day adjustment and invoice settlement date. Those dates determine whether the chosen instruments actually mature with the exposure. The agent correctly avoided inventing a date.

Second, public Treasury and Euribor benchmarks do not establish company borrowing and deposit terms. A version-two specification should distinguish EUR borrowing spread, USD investable return, collateral requirements and bid/ask direction. The current conversion from discount yield is explicit, but the matched 182-day bill is an approximation. The agent accepted that stated approximation rather than verifying an actual instrument.

Third, the original scenario description was not among the two documents supplied during the independent run. The model therefore used the constants retained in the submitted specification. The scenario was supplied afterward and confirms €13 million, 182 days, the indicative 1.1705 forward, strikes at spot, premiums of 0.0194 and 0.0296 USD per EUR, and no contract multiplier. No numerical change was needed. The raw output remains unchanged as the record of the earlier run. A stronger input contract would cite the scenario directly from the start. Keeping the assigned premiums while resetting strikes follows the classroom scenario, while a production model would require fresh option quotes.

Finally, the current spec lists check figures and the data memo contains Lab results. That supports the assignment's document-reproducibility test, but it limits how strongly agreement proves independent model construction. A later blind audit could separate expected results from the model instructions. No documents were changed to hide issues after the independent run.
