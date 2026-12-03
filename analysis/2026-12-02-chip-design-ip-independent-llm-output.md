# Independent FX hedge analysis — Scenario 26

**Analysis basis:** December 2, 2026 market-data snapshot supplied in the two input documents. All calculations below are recomputed from their stated inputs. This analysis reads only `capabilities/fx-hedging/spec.md` and `data/2026-12-02-chip-design-ip-market-data-memo.md`; it does not inspect a workbook, other project material, or external sources. Market observations and provenance are accepted as supplied, without independent source verification. The calculations are AI/programmatic work, not student calculator work.

The assigned forward produces the highest receipts throughout the specified −5% to +5% range: **$15,216,500.00**, exceeding the $14 million budget by **$1,216,500.00**. My recommendation is conditional: use the forward if the bank confirms that 1.1705 USD/EUR is an executable 182-day quote to buy the company's €13 million receivable. Its **$1,004,013.74** advantage over the benchmark money-market hedge is a material quote-consistency concern. If that quote cannot be confirmed, the modeled money-market hedge provides a budget-covering alternative at **$14,212,486.26**, subject to actual borrowing and investment terms. The put preserves appreciation potential but its floor misses the budget; a long call adds appreciation exposure and does not protect this receivable against depreciation.

## Inputs and conventions

| Input | Value |
|---|---:|
| EUR receivable | €13,000,000 |
| Horizon | 182 days |
| Year fraction, ACT/360 | 182/360 = 0.5055555556 |
| Inception spot | 1.0856 USD/EUR |
| Assigned forward | 1.1705 USD/EUR |
| Annual simple USD investment rate | 0.0446872658336 |
| Annual simple EUR borrowing rate | 0.0305 |
| Put strike / call strike | 1.0856 USD/EUR / 1.0856 USD/EUR |
| Put premium / call premium | 0.0194 USD/EUR / 0.0296 USD/EUR |
| USD budget | $14,000,000 |

The supplied spot observation is dated December 2, 2026; both rate observations are dated December 1, 2026. The USD rate is derived from a 4.37% bank-discount quote using `d/(1 − d × 182/360)`, rather than treating a discount yield as an investment yield. The forward, premiums, amount and horizon are assigned scenario constants; the strikes are model assumptions. Settlement spot is a separate variable from inception spot.

Interest is simple and fixed over the horizon. The main option comparisons subtract inception premiums at nominal value, as required by the documents. Full precision is retained until display. No exact calendar settlement date is inferred from the 182-day horizon.

## Forward and three-step money-market hedge

Sell the €13 million receivable forward:

`Forward receipts = €13,000,000 × 1.1705 = $15,216,500.00`.

The money-market hedge constructs dollar receipts through three explicit transactions:

| Step | Calculation | Result |
|---|---|---:|
| 1. Borrow EUR today | €13,000,000 / (1 + 0.0305 × 182/360) | €12,802,591.16 |
| 2. Convert the loan to USD today | €12,802,591.156911074 × 1.0856 | $13,898,492.96 |
| 3. Invest USD until settlement | $13,898,492.959942662 × (1 + 0.0446872658336 × 182/360) | $14,212,486.26 |

The EUR loan grows to exactly €13 million and is repaid with the receivable. The USD investment becomes the company's settlement receipts. The modeled arrangement requires no external cash injection for the principal, but it requires a EUR borrowing facility and an available USD investment. It also relies on collection of the receivable as assumed.

## Options and unhedged receipts

The unhedged outcome is `€13,000,000 × settlement spot`. At unchanged spot it is **$14,112,800.00**; today's same numerical valuation does not guarantee that amount at settlement.

The put premium is `€13,000,000 × 0.0194 = $252,200.00`. Its net receipts are:

`€13,000,000 × max(settlement spot, 1.0856) − $252,200`.

This produces a **$13,860,600.00 floor**, including at unchanged spot. The put protects against further EUR depreciation below the strike and retains appreciation above it after the premium deduction.

The call premium is `€13,000,000 × 0.0296 = $384,800.00`. The combined receivable and long-call receipts are:

`€13,000,000 × settlement spot + €13,000,000 × max(settlement spot − 1.0856, 0) − $384,800`.

Below the strike, the call expires without payment and the receivable continues to lose value as EUR depreciates. Above the strike, both the receivable and call benefit from appreciation, giving the combined position twice the USD sensitivity to a change in settlement spot. It is therefore a comparison position, not a downside hedge for this EUR receivable.

| Settlement shock | Settlement spot, USD/EUR | Put payoff | Call payoff |
|---|---:|---:|---:|
| −5% | 1.031320 | $705,640.00 | $0.00 |
| 0% | 1.085600 | $0.00 | $0.00 |
| +5% | 1.139880 | $0.00 | $705,640.00 |

## Settlement sensitivity

Each settlement spot equals `1.0856 × (1 + shock)`. All receipt figures are USD; options include their nominal premiums.

| Shock | Spot, USD/EUR | Unhedged | Forward | Money market | Put net | Receivable + long call net |
|---|---:|---:|---:|---:|---:|---:|
| −5% | 1.031320 | $13,407,160.00 | $15,216,500.00 | $14,212,486.26 | $13,860,600.00 | $13,022,360.00 |
| −4% | 1.042176 | $13,548,288.00 | $15,216,500.00 | $14,212,486.26 | $13,860,600.00 | $13,163,488.00 |
| −3% | 1.053032 | $13,689,416.00 | $15,216,500.00 | $14,212,486.26 | $13,860,600.00 | $13,304,616.00 |
| −2% | 1.063888 | $13,830,544.00 | $15,216,500.00 | $14,212,486.26 | $13,860,600.00 | $13,445,744.00 |
| −1% | 1.074744 | $13,971,672.00 | $15,216,500.00 | $14,212,486.26 | $13,860,600.00 | $13,586,872.00 |
| 0% | 1.085600 | $14,112,800.00 | $15,216,500.00 | $14,212,486.26 | $13,860,600.00 | $13,728,000.00 |
| +1% | 1.096456 | $14,253,928.00 | $15,216,500.00 | $14,212,486.26 | $14,001,728.00 | $14,010,256.00 |
| +2% | 1.107312 | $14,395,056.00 | $15,216,500.00 | $14,212,486.26 | $14,142,856.00 | $14,292,512.00 |
| +3% | 1.118168 | $14,536,184.00 | $15,216,500.00 | $14,212,486.26 | $14,283,984.00 | $14,574,768.00 |
| +4% | 1.129024 | $14,677,312.00 | $15,216,500.00 | $14,212,486.26 | $14,425,112.00 | $14,857,024.00 |
| +5% | 1.139880 | $14,818,440.00 | $15,216,500.00 | $14,212,486.26 | $14,566,240.00 | $15,139,280.00 |

The forward and money-market outcomes are constant across the scenarios. The put remains at its floor through the strike and then rises with spot. The long-call comparison has the weakest result at −5%, while the forward still exceeds it by $77,220.00 at +5%. These are scenarios, not forecasts or probability-weighted expected values.

For the separate hypothetical case of a €13 million **payable**, the long call would cap purchase cost at the strike before its premium. That cost is `€13,000,000 × min(settlement spot, 1.0856) + $384,800`:

| Shock | EUR payable with long-call hedge: USD cost |
|---|---:|
| −5% | $13,791,960.00 |
| 0% | $14,497,600.00 |
| +5% | $14,497,600.00 |

These are payable costs and are not mixed with the receivable proceeds above.

## Budget and premium funding

| Strategy | Budget implication |
|---|---|
| Assigned forward | Locks in $1,216,500.00 above budget, subject to quote execution and the model assumptions. |
| Money market | Locks in a modeled $212,486.26 cushion at the supplied rates. |
| Put | Floor falls $139,400.00 below budget; it does not guarantee the original objective. |
| Unhedged | Meets budget only when settlement spot is at least 1.0769230769 USD/EUR. |
| Receivable + long call | Does not guarantee the budget; at unchanged spot it falls $272,000.00 short. |

With nominal premium treatment, the put reaches the budget when spot is at least **1.0963230769 USD/EUR**. The long-call receivable comparison reaches it at **1.0960615385 USD/EUR**, above the strike. On the specified grid, both first meet budget at +1%.

If inception premiums are financed or measured at their settlement opportunity cost using the stated USD rate, the additional carrying costs are **$5,697.68** for the put and **$8,693.36** for the call. The put's economic floor then becomes **$13,854,902.32**, or **$145,097.68** below budget. Each call-comparison receipt would similarly be $8,693.36 lower. These funding adjustments are disclosed separately from the required nominal-premium results.

## CIP diagnostic and data limitations

The benchmark-implied forward is:

`CIP = 1.0856 × (1 + 0.0446872658336 × 182/360) / (1 + 0.0305 × 182/360)`

`CIP = 1.093268173889799 USD/EUR`.

| Diagnostic | Result |
|---|---:|
| Assigned forward minus CIP | +0.077231826110201 USD/EUR |
| Forward receipts minus money-market receipts | +$1,004,013.74 |
| Assigned forward relative to CIP | Approximately 7.0643% higher over this horizon |
| Required dollar parity tolerance | $0.01 |
| Market-consistency result | FAIL |

The arithmetic reconciles: `€13,000,000 × CIP = $14,212,486.26`, and the EUR loan plus interest repays the receivable amount. A market-consistency failure does not itself demonstrate a calculation error.

The inputs do not establish a risk-free arbitrage. The assigned forward has no confirmed current execution date or firm dealing terms. Spot is a reference rate rather than a dealer bid; the rates have different observation dates and credit characteristics. The USD Treasury quote approximates a matched 182-day investment, while six-month Euribor is a bank funding benchmark rather than this company's actual loan rate. Actual bid/ask spreads, borrowing spreads, instrument terms and credit access could change the comparison. A stale quote, mismatched tenor or quote direction, or funding conventions are possible explanations; the documents do not establish which explanation applies.

The option premiums have been retained while strikes were reset to spot, so the calculations are internally defined scenario outcomes rather than evidence that those options are currently purchasable at those premiums. The original assignment sheet was not supplied, leaving the retained scenario constants unconfirmed against it. The model also omits default, late collection, taxes, transaction costs and collateral cash flows. These limitations reduce execution confidence; they do not justify altering inputs to force parity.

## Strategy decision

For a firm $14 million receipt objective, the confirmed forward is the preferred modeled strategy because it provides the largest fixed receipts and passes the budget test throughout the requested scenarios. Quote confirmation should establish EUR sale direction, €13 million notional, the 182-day value date and an executable all-in rate before commitment; this analysis does not assert that confirmation has occurred.

If the assigned quote is unavailable, the money-market hedge is the stronger modeled fallback for the budget objective, provided actual borrowing and investment terms preserve its $212,486.26 cushion. The put is appropriate only if the company accepts a below-budget floor in exchange for appreciation participation and can fund the premium. The long-call receivable comparison adds upside exposure while retaining downside and is unsuitable as the primary hedge for the stated objective. No strategy can be ranked by expected return from these documents because settlement probabilities and a risk preference beyond the budget objective are not supplied.
