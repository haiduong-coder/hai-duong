---
type: analysis
title: "Build audit: Scenario 26"
engagement: fx-hedging
capability: fx-hedging
scenario: "26 - chip-design-ip"
date: 2026-12-02
status: revised
llm_used: "ChatGPT / Codex: AI-assisted revision; student review and calculator confirmation required"
---
# Build Audit: Scenario 26

This audit replaces the previous document, which duplicated the final validation and claimed full accuracy despite a failed parity check. It records actual defects in the submitted build and the corrections made on December 2, 2026. It is an AI-assisted technical audit. Student review remains separate from programmatic verification.

| Check | Finding in submitted version | Correction and evidence |
|---|---|---|
| Compare required hedge families with workbook formulas | `K_CALL` and `PREM_CALL` existed but no calculation used them. All hedges shared one calculation tab. | Added Forward_Hedge, Money_Market, Put_Option and Call_Option. The call shows its payoff, premium, combined receivable proceeds and a separately labeled payable-cost comparison. Published in workbook commit `1bce43d`. |
| Inspect sensitivity evidence | Eleven spot scenarios existed, but no chart. Shocks were typed constants. | Added a native line chart linked to formula-driven scenarios; shocks derive from minimum and step assumptions. The main settlement control can test an off-center scenario. Published in workbook commit `1bce43d`. |
| Read the existing parity check and reconcile the audit claim | Workbook FAIL was about $1,006,266 under the old inputs, yet the note claimed full accuracy. | Kept a market-parity failure visible and separated it from arithmetic identities. Added repayment, option-boundary, input-presence and budget checks. Published in workbook commit `1bce43d`. The refreshed gap is reported below. |
| Check scenario metadata and colors | Cover said €4.5 million, one year, October 15. Blue assumptions were unused and Notes were absent. | Corrected to Scenario 26, €13 million, 182 days, December 2 revision. Added Notes_Assumptions and applied Yellow / Blue / Green / Gray consistently. Published in workbook commit `1bce43d`. |
| Recompute the old note's MM claim | Old note said $14,210,235.00 and zero variance. The workbook cache and direct full-precision calculation were $14,210,233.87, a $1.13 difference. | Removed the inaccurate zero-variance claim. Preserve unrounded intermediate amounts and round only displayed results. This audit distinguishes observed workbook values from student calculator evidence. |
| Verify rate provenance and conventions | Spot had no retrievable provider; old rates were reused; an overnight EUR benchmark was used over 182 days. | Replaced the feed with dated ECB spot, six-month Euribor and six-month Treasury data. Converted the USD discount yield to an investment yield and disclosed credit/tenor approximation. See Stage 4 memo. |
| Review chart labels and currency units after rendering | Initial revised chart exposed floating-point tails in spot labels. EUR borrowing displayed with a dollar format. | Added formula-based four-decimal chart labels and corrected EUR borrowing formats before final export. |

## Published workbook revision

The browser upload in [commit 1bce43d](https://github.com/haiduong-coder/hai-duong/commit/1bce43dfde2ac12628271cc3d4411e799b1ad216) contains the completed workbook repairs and sourced input population. The findings above identify each correction; the website upload publishes the workbook changes together.

## Numerical checks after population

- Forward: $15,216,500.00.
- MM borrowing: €12,802,591.15691107; USD conversion: $13,898,492.96; maturity: $14,212,486.26.
- Put premium: $252,200.00; net floor: $13,860,600.00.
- Call premium: $384,800.00; receivable plus long call at unchanged spot: $13,728,000.00.
- CIP: 1.0932681739 USD/EUR. Assigned forward minus CIP: 0.0772318261 USD/EUR, or $1,004,013.74. Market parity remains FAIL against $0.01. Arithmetic checks pass, but quote validity is unresolved.

## Verification performed

Compared the final formulas and all ten original defined names with the input contract. Changed the main settlement spot to the -5% scenario and checked the put net result against the sensitivity row, then restored it. The instructor's live FX Lab independently matched the forward, MM pipeline and put within its display rounding. Reviewed rendered views of every sheet and checked saved formula/worksheet structure. Verification in desktop Excel has not been performed here.

## What remains open

The assigned forward still needs confirmation or an instructor requote. The original scenario handout was unavailable, so amount, tenor, forward and premiums are retained from the submitted specification and must be confirmed against it. Public benchmarks are not company funding quotes. The student must review this audit and perform the capstone's calculator checks. The updated workbook should not be described as having an executable $1 million arbitrage profit.
