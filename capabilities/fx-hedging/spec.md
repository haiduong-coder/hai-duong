---
type: specification
title: "FX hedging model specification"
engagement: fx-hedging
capability: fx-hedging
scenario: "26 - chip-design-ip"
date: 2026-12-02
status: revised
llm_used: "ChatGPT / Codex: critique, research, calculations, and revision of existing submission; student review required"
---
# FX Hedging Model Specification

## 1. Problem statement

Scenario 26 concerns a U.S. chip-design IP licensor collecting €13,000,000 from a French electronics group in 182 days. Dollar receipts fall when EURUSD falls. Compare a forward, money-market hedge and put against an unhedged receivable and a long-call comparison. Test the original $14 million budget objective. The 182-day horizon is relative to inception. No calendar invoice settlement date was supplied, so none is asserted.

This is a December 2 revision of an existing model specification. It does not recreate a pre-build chronology. The October placeholders remain visible in Git history. The active values below replace those placeholders at Stage 4.

## 2. Named-range input contract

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


Preserve these ten names at `Inputs!C4:C13` in the existing row order. Each row must show an observation date or state that it is a scenario assumption. Additional controls: `S_T` is editable settlement spot, initially equal in value to spot but independent of it; `DAY_BASIS`=360; `BUDGET_USD`=14000000; `PARITY_TOL_USD`=0.01. Raw `USD_DISCOUNT`=0.0437 is separate from derived `R_USD`. All rates are decimals. No rate is chosen to force parity.

## 3. Tab architecture and colors

| Tab | Purpose |
|---|---|
| Cover | Scenario 26, author, revision date, Stage 4 provenance and quote limitation |
| Legend_Key | Yellow editable inputs, Blue assumptions, Green formulas, Gray outputs |
| Inputs | Ten named inputs, settlement-spot control, raw discount quote, sources and dates |
| Forward_Hedge | Forward proceeds and unhedged proceeds at `S_T` |
| Money_Market | Three explicit borrow / convert / invest steps and implied forward |
| Put_Option | Put payoff, premium, gross proceeds, net proceeds and floor |
| Call_Option | Long-call payoff, premium and combined receivable proceeds; comparison only |
| Hedge_Calculations | Summary links to the calculation tabs, with currency units |
| Sensitivity_Analysis | Eleven formula-driven settlement scenarios and comparison chart |
| Notes_Assumptions | Rate basis, premium treatment, proxy limitations and execution conditions |
| Validation_Checks | Independent reconciliation, parity differences, budget and boundary checks |

## 4. Assumptions and constraints

Simple interest, ACT/360. Interest is fixed for the 182-day horizon. Treasury discount yield `d` converts to simple investment yield as `d/(1-d*T_DAYS/DAY_BASIS)`, approximating a bill with the same horizon. Euribor approximates a six-month EUR borrowing rate, not an executable company loan. The two benchmarks differ in credit quality and observation time, so their CIP rate is diagnostic, not an arbitrage quote.

No default, delay, transaction costs, taxes, collateral cash flows or funding spread is modeled. Premiums are paid at inception and deducted at nominal value, matching the course Lab; the optional cost of carrying the premium is disclosed separately. Set strikes at live spot and retain scenario premiums, explicitly without claiming they are current dealer quotes. Keep `F0_in` at the assigned bank quote until the instructor supplies a requote.

## 5. Calculation flow

- Unhedged: `FC_AMT*S_T`. Today's `FC_AMT*S0_in` is a reference valuation, not guaranteed settlement proceeds.
- Forward: `FC_AMT*F0_in`.
- MM borrow: `FC_AMT/(1+R_FC*T_DAYS/DAY_BASIS)` EUR.
- MM convert: `Borrow_EUR*S0_in` USD today.
- MM invest: `Converted_USD*(1+R_USD*T_DAYS/DAY_BASIS)` USD at settlement.
- CIP: `S0_in*(1+R_USD*T_DAYS/DAY_BASIS)/(1+R_FC*T_DAYS/DAY_BASIS)`.
- Put payoff: `FC_AMT*MAX(K_PUT-S_T,0)`; premium: `FC_AMT*PREM_PUT`; net receivable: `FC_AMT*S_T+Put_payoff-Put_premium`, equivalent to `FC_AMT*MAX(S_T,K_PUT)-FC_AMT*PREM_PUT`.
- Long call payoff: `FC_AMT*MAX(S_T-K_CALL,0)`; premium: `FC_AMT*PREM_CALL`; combined receivable: `FC_AMT*S_T+Call_payoff-Call_premium`. This adds appreciation exposure and does not hedge downside. For a reversed EUR payable, the appropriate comparison is cost `FC_AMT*MIN(S_T,K_CALL)+Call_premium`; report it separately, never mix costs with receivable proceeds.
- Rate gap: `F0_in-CIP`; dollar gap: `FC_AMT*(F0_in-CIP)`.

## 6. Sensitivity design

Use eleven spot shocks from -5% through +5% in 1% steps. Build the first shock from controls and derive each following shock by adding the step. Each `S_T=S0_in*(1+shock)`. Compare unhedged, forward, MM, put and the long-call receivable comparison. Forward and MM remain flat; unhedged slopes upward; put has a floor; call adds upside and retains downside. A native linked line chart plots net USD receipts against settlement spot. Test one off-center row by entering its spot into the main `S_T` control, then restore.

## 7. Validation rules and check figures

At the active sourced inputs, expected forward is $15,216,500.00, MM borrowing €12,802,591.15691107, conversion $13,898,492.96, MM settlement $14,212,486.26, put floor $13,860,600.00, and premiums $252,200 / $384,800. CIP is 1.0932681739; quote-minus-CIP is 0.0772318261 USD/EUR, or $1,004,013.74. Preserve full precision until display.

Arithmetic checks must reconcile within $0.01: forward identity; EUR borrowing grown at `R_FC` repays `FC_AMT`; `MM_proceeds=FC_AMT*CIP`; put floor holds below strike; put equals unhedged minus premium above strike; call payoff is zero below strike and positive above it. Main results must equal the 0% sensitivity row when `S_T=S0_in`. Scan all formulas for errors and all ten names for correct references. Require positive amount, spot, forward, strikes and horizon, and nonnegative premiums. Check rate denominators above zero. Blank required inputs are flagged at source, not treated as a validation pass.

Parity is a separate market-consistency check: flag `ABS(Forward-MM)>PARITY_TOL_USD`. A FAIL here is expected with this assigned quote and the sourced proxies. Report its size, investigate quote date, tenor, conventions and credit basis, and request a bank/instructor requote before execution. Never increase tolerance or change inputs to create PASS. A failed market comparison alone does not prove a broken formula.

## 8. Outputs and reproducibility

Gray outputs: unhedged USD at `S_T`, forward USD, MM USD, put net USD and floor, call-comparison net USD, option premiums, implied forward, and 11-row sensitivity table. Quote parity gaps and source dates remain visible. The workbook uses formulas for all calculations and keeps raw source quotes separate.

The prompt log records the revision from missing call / validation / source fields to this contract. The data memo supplies source URLs and timestamps. Stage 5 provides exactly this spec and that memo to a fresh AI run; its unedited output is reconciled independently. Student calculator work must be identified separately from AI or programmatic calculations.
