---
type: decision_memo
title: "CFO hedge decision memo"
engagement: fx-hedging
capability: fx-hedging
scenario: "26 - chip-design-ip"
date: 2026-12-02
status: revised
llm_used: "ChatGPT / Codex: assisted checking and revision of the existing decision memo"
---
# Decision Memo: €13 Million Royalty Receivable

**To:** Chief Financial Officer  
**From:** Hai Duong  
**Date:** December 2, 2026  
**Subject:** Hedge recommendation for Scenario 26

## A. Exposure summary

The company expects €13 million from a French electronics group in 182 days. The euro payment is fixed, but its dollar value changes until it is converted. At the December 2 ECB reference rate of 1.0856 USD/EUR, its reference value is $14,112,800.00. A 5% decline reduces unhedged receipts to $13,407,160.00, below the $14 million planning objective. The hedge decision concerns exchange-rate risk. It does not eliminate late-payment or customer-default risk.

## B. Hedge outcomes

| Settlement spot | Unhedged | Forward | Money market | Put, net | Receivable + long call, net |
|---:|---:|---:|---:|---:|---:|
| 1.031320 (-5%) | $13,407,160.00 | $15,216,500.00 | $14,212,486.26 | $13,860,600.00 | $13,022,360.00 |
| 1.085600 (+0%) | $14,112,800.00 | $15,216,500.00 | $14,212,486.26 | $13,860,600.00 | $13,728,000.00 |
| 1.139880 (+5%) | $14,818,440.00 | $15,216,500.00 | $14,212,486.26 | $14,566,240.00 | $15,139,280.00 |


The assigned forward locks $15,216,500.00, exceeding the budget objective by $1,216,500.00. There is no option premium. It creates a settlement obligation and may use a credit line or require collateral. The difference from today's spot valuation is not an immediate gain, and the unusually favorable quote needs confirmation.

The money-market hedge produces $14,212,486.26 using the public rate proxies. It borrows €12,802,591.16, converts that into $13,898,492.96 today and invests the dollars until settlement. The invoice repays the EUR loan. Its $212,486.26 budget surplus is much smaller than the quoted forward's. This alternative requires euro borrowing capacity, a USD investment and matched maturity. Corporate funding spreads and transaction costs could reduce that surplus.

The put costs $252,200.00 today and sets a nominal net floor of $13,860,600.00. The floor misses the budget objective by $139,400.00. At a 5% euro appreciation, receipts increase to $14,566,240.00. The premium buys that participation, but it does not make the floor sufficient for this company's stated objective. The premiums are scenario assumptions retained at strikes reset to current spot, not executable dealer prices.

The long euro call is included as a comparison, not recommended as protection for this receivable. It costs $384,800.00 and adds a payoff when the euro rises. Below its strike it expires worthless, leaving the receivable exposed and reducing receipts by the premium. At the -5% spot, combined receipts are $13,022,360.00. If the exposure were a EUR payable instead, a long call would cap the dollar purchase cost at the strike plus premium. That is a different business exposure and should not be ranked as receivable proceeds.

## C. Sensitivity interpretation

Forward and MM proceeds stay flat because their conversion terms are fixed. Unhedged proceeds rise or fall with settlement spot. The put is flat below its strike and participates above it after the premium. The long call adds upside exposure above the strike without removing downside.

Within the tested ±5% range, the assigned forward has the highest modeled receipts. That result depends on the quote. It does not establish that a forward is best under every possible spot. Unhedged receipts exceed the assigned forward above 1.1705 USD/EUR, about 7.82% above current spot. Put receipts exceed it only above 1.1899 USD/EUR after allowing for the premium. A call-enhanced receivable can outperform in a strong rally, but that is added risk rather than downside insurance.

## D. Recommendation and parity discrepancy

Use a full forward hedge, conditional on confirming executable 182-day terms. The company's main objective is budget certainty with limited upfront cash use. A confirmed forward at the assigned quote meets that objective and avoids the put premium. The model does not justify treating the quote as executable without a check.

The benchmark-implied forward is 1.0932681739 USD/EUR, compared with the assigned 1.1705. The quote exceeds CIP by 0.0772318261 USD/EUR, or $1,004,013.74 on this receivable. The workbook's market-parity check therefore remains FAIL. The Lab's equivalent gap has the opposite sign because it subtracts forward from MM.

The MM arithmetic reconciles across workbook, Lab and independent calculations. A stale scenario quote, mismatched tenor, different quotation conventions, funding spreads and unsynchronized observations are possible explanations. None has been demonstrated. Ask the bank to confirm or requote the 182-day EUR sale. Keep the assigned quote in the model until a replacement is supplied.

This gap changes the strength of the recommendation: the forward preference is conditional, rather than an unconditional instruction to execute. A requote below 1.07692308 USD/EUR fails the $14 million objective. Compare any confirmed requote with an executable MM package and the company's credit constraints. The MM benchmark result remains an alternative, but its $212,486.26 cushion could be consumed by borrowing spreads and fees. If neither executable strategy meets the objective, bring that budget shortfall to the CFO instead of changing inputs to manufacture a pass.

## E. Executive justification

The forward preference follows the stated need for predictable dollars, not a forecast that the euro will fall. Full hedging also avoids leaving part of the invoice exposed. Management gives up upside in exchange for a known conversion value.

Liquidity affects the choice. An option needs premium cash at inception. The MM hedge can be self-financing in the simplified model but still consumes EUR borrowing capacity. A forward has no premium, although the counterparty may impose limits or collateral terms. The company should confirm these terms before choosing solely on modeled proceeds.

The put is more suitable if management values participation enough to accept its lower floor or can fund a higher strike. Under the current assumptions, the $14 million objective is the constraint that weakens the put case. Carrying the put premium at the modeled USD rate would add $5,697.68 to its cost, reducing the economic floor further.

No hedge-accounting designation is assumed. Any accounting treatment requires separate documentation and assessment. The supporting evidence is the sourced input memo, workbook sensitivity chart, build audit and independent-validation record.

Sources: [market-data memo](../../data/2026-12-02-chip-design-ip-market-data-memo.md), [workbook](../../capabilities/fx-hedging/model.xlsx), and [validation](../../analysis/2026-12-02-chip-design-ip-validation-analysis.md).
