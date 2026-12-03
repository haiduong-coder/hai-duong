---
type: memo
title: "Market data and population memo"
engagement: fx-hedging
capability: fx-hedging
scenario: "26 - chip-design-ip"
date: 2026-12-02
status: revised
llm_used: "ChatGPT / Codex: critique, research, calculations, and revision of existing submission; student review required"
---
# Market Data and Population Memo

**As of:** December 2, 2026, Hawaii date. Retrieval recorded at 2026-12-03T03:42:30.208902+00:00 UTC (December 2 in Hawaii). Observation dates below are separate from retrieval time. These are public benchmark observations, not synchronized executable quotes.

## Inputs and provenance

| Name | Active value | Unit | Source / status |
|---|---:|---|---|
| `FC_AMT` | 13000000 | EUR | Assigned Scenario 26, retained from original spec; not a market observation |
| `S0_in` | 1.0856 | USD/EUR | ECB USD reference rate, 2026-12-02 |
| `F0_in` | 1.1705 | USD/EUR | Assigned scenario forward, retained at 1.1705 pending instructor requote |
| `R_USD` | 0.0446872658336 | annual decimal, ACT/360 | FRED DTB6, 2026-12-01, discount yield converted to simple investment yield |
| `R_FC` | 0.0305 | annual decimal, ACT/360 | 6-month Euribor / EMMI, Bank of Finland table, 2026-12-01 |
| `K_PUT` | 1.0856 | USD/EUR | Model assumption: set equal to refreshed spot, 2026-12-02 |
| `K_CALL` | 1.0856 | USD/EUR | Model assumption: set equal to refreshed spot, 2026-12-02 |
| `PREM_PUT` | 0.0194 | USD/EUR | Assigned scenario premium retained from original spec; not repriced |
| `PREM_CALL` | 0.0296 | USD/EUR | Assigned scenario premium retained from original spec; not repriced |
| `T_DAYS` | 182 | days | Assigned Scenario 26, retained from original spec |


### Retrievable market sources

1. [ECB USD reference-rate history](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/eurofxref-graph-usd.en.html): December 2, 2026, 1.0856 USD per EUR. A central-bank reference observation provides a named, dated replacement for the earlier unidentified feed. It is not a dealer bid or an end-of-day tradable close.
2. [Federal Reserve H.15 via FRED, DTB6](https://fred.stlouisfed.org/series/DTB6): December 1, 2026, 4.37% annual bank-discount basis, updated December 2 at 3:16 p.m. CST. Six-month maturity approximates the 182-day USD investment. A Treasury discount yield is not directly an ACT/360 investment yield. With `t=182/360`, use `R_USD=0.0437/(1-0.0437*t)=0.044687265834` (4.46872658% annual simple). The conversion assumes a matched 182-day bill and must be replaced by exact instrument terms before execution.
3. [Bank of Finland, Euribor daily table](https://www.suomenpankki.fi/en/statistics/interest-rates-and-exchange-rates/euribor-rates): December 1, 2026, six-month Euribor 3.050%, ACT/360. EMMI is the benchmark administrator. The public table is delayed by 24 hours. Six-month unsecured bank funding is a closer EUR borrowing proxy than overnight €STR. A corporate borrower would require its own spread and credit facility.

The differing dates and credit bases limit strict parity inference. We use the latest observations verified in those sources as available during the session, not invented same-time quotes. The named rows for the original scenario amount, tenor, forward and premiums refer to the existing submitted spec. The original assignment sheet was not supplied, so those scenario constants still need student confirmation against that sheet. Strikes are modeling choices reset to spot under Stage 4 guidance.

## What changed

Replaced `S0_in` 1.0850 with 1.0856, raw USD discount quote with 4.37% and derived investment yield 4.46872658%, and `R_FC` 3.25% with six-month Euribor 3.050%. Both strikes move from 1.0850 to 1.0856. Kept `F0_in` 1.1705, amount €13 million, horizon 182 days, and premiums 0.0194 / 0.0296. These are present-day revisions, not retrievals claimed to have happened in October.

Structural repairs were made before population: per-hedge calculation areas, missing call, sensitivity chart, Cover, Notes and validation checks. Stage 4 then updates input cells and source fields; calculations and chart respond through formulas. The raw discount quote is stored separately and transformed rather than mislabeling it as an investment yield.

## CIP comparison and execution implication

`CIP=1.0856*(1+0.044687265834*182/360)/(1+0.0305*182/360)=1.0932681739` USD/EUR.

| Measure | Result |
|---|---:|
| Assigned forward | 1.1705000000 USD/EUR |
| Benchmark-implied forward | 1.0932681739 USD/EUR |
| Quote minus CIP | 0.0772318261 USD/EUR |
| Forward settlement proceeds | $15,216,500.00 |
| MM settlement proceeds | $14,212,486.26 |
| Forward minus MM | $1,004,013.74 |

The $0.01 parity tolerance is exceeded, so the market-consistency check remains FAIL. The quote was retained rather than overwritten. Possible causes include a stale case quote, mismatched tenor or quote direction, borrowing/deposit spreads, and non-simultaneous benchmark observations. These are hypotheses, not demonstrated explanations. The gap is too material to describe as a free cash gain. Request the instructor/bank to confirm or requote the 182-day EUR sale. No request has been sent during this session.

## Option and funding conventions

Premiums remain scenario assumptions and are not live-priced at the new strikes. Put premium is $252,200 and call premium $384,800. The course convention subtracts the nominal premium. If funded through the horizon, additional put carrying cost is $5,697.68, reducing its economic floor accordingly. The MM hedge requires borrowing approximately €12,802,591.16 and investing approximately $13,898,492.96 today. No external upfront cash injection is assumed, but borrowing capacity and investment/counterparty risk remain.

## FX Lab comparison

Entered all ten active values into the [instructor's FX Hedging Lab](https://adamwstauffer.github.io/ai-lms/fxlab.html) on December 2, 2026 (Hawaii). Rates were entered as percentages: USD 4.468726583355726 and EUR 3.05. The Lab displays whole-dollar money amounts and four-decimal spot rates. Workbook results below retain cents.

| Outcome | Lab display observed | Workbook target | Explanation |
|---|---:|---:|---|
| Forward proceeds | $15,216,500 | $15,216,500.00 | Exact match |
| MM EUR borrowing | €12,802,591 | €12,802,591.16 | Whole-EUR display rounding |
| MM spot conversion | $13,898,493 | $13,898,492.96 | Whole-dollar display rounding |
| MM settlement proceeds | $14,212,486 | $14,212,486.26 | Whole-dollar display rounding |
| CIP-implied forward | 1.0933 | 1.0932681739 | Four-decimal display rounding |
| Put net at -5% and 0% | $13,860,600 | $13,860,600.00 | Exact match |
| Put net at +5% | $14,566,240 | $14,566,240.00 | Exact match |
| Unhedged at -5% | $13,407,160 | $13,407,160.00 | Exact match |
| Unhedged at +5% | $14,818,440 | $14,818,440.00 | Exact match |
| Parity gap | -$1,004,014 | +$1,004,013.74 | Lab uses MM minus forward; memo/workbook use forward minus MM |

The Lab's generic warning describes a formula-error possibility. In this case the independent pipeline agrees with the workbook arithmetic; the assigned forward and public rate proxies remain inconsistent. That market discrepancy requires quote confirmation and cannot be removed by relabeling the arithmetic PASS. The Lab has no displayed call outcome, so the call receives independent formula and Stage 5 checks instead.

## Sources and interpretation

[Stage 4 instructions](https://adamwstauffer.github.io/ai-lms/fx-hedging-stage4.html) allow near-tenor government or reference-rate proxies, require retaining the scenario forward and premiums, and require reporting parity gaps. All model prices here are dated observations or explicitly identified assumptions.
