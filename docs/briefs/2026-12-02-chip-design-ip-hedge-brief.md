---
type: brief
title: "Executive brief: chip-design IP royalty receivable"
engagement: fx-hedging
capability: fx-hedging
scenario: "26 - chip-design-ip"
date: 2026-12-02
hypothesis: "A confirmed forward meets the $14 million budget objective with no option premium; a requote can overturn this."
status: revised
llm_used: "ChatGPT / Codex: assisted research, calculations, checking, and revision of the existing brief"
---
# Executive Brief: €13 Million Royalty Receivable

**To:** Chief Financial Officer  
**From:** Hai Duong  
**Date:** December 2, 2026  
**Subject:** Scenario 26, chip-design IP royalty exposure

## Exposure and objective

A U.S. chip-design IP licensor expects €13,000,000 from a French electronics group in 182 days. The invoice is in euros, but the company needs dollars. This is transaction exposure: a weaker euro reduces the dollars collected even when the customer pays the full invoice. Hedging the exchange rate does not protect against customer default or late payment.

The ECB's December 2 reference rate is 1.0856 USD/EUR. At that rate, the receivable is worth $14,112,800.00. A 5% euro decline reduces its value by $705,640.00, to $13,407,160.00. The planning objective is at least $14 million at settlement, with limited upfront cash use. The reference rate is a benchmark rather than an executable dealing quote.

## Hedge alternatives and trade-offs

**Forward.** Selling €13 million at the assigned 182-day quote of 1.1705 locks in $15,216,500.00 at maturity. The advantage is budget certainty without an option premium. The cost is surrendering appreciation beyond the contracted rate. Credit limits or collateral can still apply. Its $1,103,700.00 advantage over today's spot valuation is a settlement comparison, not an immediate cash gain. The quote must be confirmed because it differs materially from the rate implied by current benchmarks.

**Money market.** Borrow euros today so the invoice repays the loan at maturity, convert the borrowing into dollars, then invest those dollars for 182 days. Using the sourced rate proxies produces about $14,212,486.26. This provides certainty and an alternative if a forward is unavailable. It also requires a euro borrowing facility and sufficient credit capacity, unlike simply entering a forward. Actual company borrowing spreads and investment terms must be obtained before execution.

**Put option.** A euro put at 1.0856 costs $252,200 using the assigned premium. Its net floor is $13,860,600.00, and euro appreciation remains available after the premium. The advantage is downside protection with upside participation. The disadvantage is the immediate premium and a floor below the $14 million objective. The strike is reset near current spot as the course permits. The premium remains a scenario assumption, not a newly priced option.

Remaining unhedged avoids hedge costs but leaves the budget exposed. A long euro call will also be modeled as a comparison. It benefits from euro strength and does not create a downside floor for a euro receivable.

## Assumptions

The customer pays the full invoice on time. Calculations use simple interest, ACT/360, no transaction costs, and premiums deducted without financing them to maturity. Public rate benchmarks approximate borrowing and investment terms. The $14 million threshold is retained from the original brief as a planning assumption.

## Hypothesis and falsification

I expect a confirmed forward to suit the company's budget objective better than the put because it locks in proceeds above $14 million without the premium. I would reject that expectation if the executable requote falls below the objective, credit terms make it impractical, or management values participation enough to accept the put's lower floor. A failed parity check triggers investigation, not automatic acceptance of the quoted advantage.

## Next steps: Stages 2–5

Stage 2 specifies inputs, formulas and checks. Stage 3 corrects and audits the workbook. Stage 4 documents market observations and compares results with the FX Lab. Stage 5 tests the spec and data in an independent AI run, reconciles discrepancies, verifies three outcomes by calculator, and supports a final CFO decision.

Source: [ECB USD reference-rate history](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/eurofxref-graph-usd.en.html), observation December 2, 2026. Rate choices and all other sources are in the market-data memo.
