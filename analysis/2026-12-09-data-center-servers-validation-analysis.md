
# FX Hedging — Stage 5 Validation Analysis

**Scenario:** 17 — Data Center Servers  
**Date:** December 1, 2026  
**Status:** Draft; independent LLM run and observed Lab cross-check pending.

## 1. Independent LLM execution

The production test must take place in a fresh LLM conversation with no prior project history. Supply exactly the Stage 2 model specification and Stage 4 market-data memo. Do not supply the workbook or coach the model.


> Using only the two attached documents, independently compute all foreign exchange hedging outcomes for Scenario 17. Calculate the forward hedge, money-market hedge, currency put option, currency call option, and unhedged outcomes. Complete the sensitivity analysis, evaluate covered interest parity, and recommend the most appropriate hedging strategy to the CFO. Show your calculations and identify any assumptions or ambiguities in the provided documents.

**December 09, 2026 / LLM:** Chat GPT  
**Independence note:** This validation draft was prepared with access to the existing workbook and is not itself the fresh-session test.

## 2. Inputs and comparison

The following figures use the existing Stage 4 snapshot, not newly retrieved market data. The Stage 4 memo records spot on November 20 and interest rates on November 19, with retrieval at November 21, 2026, 00:57 UTC. The forward and premiums are scenario-assigned values, not confirmed executable quotes.

| Named range | Value | Convention |
|---|---:|---|
| FC_AMT | EUR 17,500,000 | Receivable |
| S0_in | 1.0990 | USD/EUR |
| F0_in | 1.1705 | Scenario bank forward, USD/EUR |
| R_USD | 3.910% | Annual simple ACT/360; overnight SOFR proxy |
| R_FC | 2.441% | Annual simple ACT/360; overnight €STR proxy |
| K_PUT | 1.0990 | Strike at refreshed spot, USD/EUR |
| K_CALL | 1.0990 | Strike at refreshed spot, USD/EUR |
| PREM_PUT | 0.0194 | USD per EUR |
| PREM_CALL | 0.0296 | USD per EUR |
| T_DAYS | 182 | Days |

Three settlement rates from the workbook Sensitivity sheet (rows 5, 10 and 15) are compared below. Dollar figures are rounded to cents. Difference = independent LLM output minus workbook output. A blank independent result is not a match. The call is a EUR-payable cost, not a receivable hedge; do not rank it against the receivable proceeds.

| Settlement spot (USD/EUR) | Strategy | Workbook (USD) | Independent LLM (USD) | Difference (USD) | Diagnosis |
|---:|---|---:|---:|---:|---|
| 1.04405 | Unhedged | 18,270,875.00 | Pending | Pending | Pending |
| 1.04405 | Forward | 20,483,750.00 | Pending | Pending | Pending |
| 1.04405 | Money market | 19,373,591.15 | Pending | Pending | Pending |
| 1.04405 | Put net proceeds | 18,893,000.00 | Pending | Pending | Pending |
| 1.04405 | Call net payable cost | 18,788,875.00 | Pending | Pending | Pending |
| 1.09900 | Unhedged | 19,232,500.00 | Pending | Pending | Pending |
| 1.09900 | Forward | 20,483,750.00 | Pending | Pending | Pending |
| 1.09900 | Money market | 19,373,591.15 | Pending | Pending | Pending |
| 1.09900 | Put net proceeds | 18,893,000.00 | Pending | Pending | Pending |
| 1.09900 | Call net payable cost | 19,750,500.00 | Pending | Pending | Pending |
| 1.15395 | Unhedged | 20,194,125.00 | Pending | Pending | Pending |
| 1.15395 | Forward | 20,483,750.00 | Pending | Pending | Pending |
| 1.15395 | Money market | 19,373,591.15 | Pending | Pending | Pending |
| 1.15395 | Put net proceeds | 19,854,625.00 | Pending | Pending | Pending |
| 1.15395 | Call net payable cost | 19,750,500.00 | Pending | Pending | Pending |

After the independent run, fill all 15 rows. Label discrepancies as LLM calculation error, workbook error, specification ambiguity, or rounding, and explain the evidence. Do not rerun the fresh test to make its results agree. If the professor's Stage 4 rate feedback leads to revised inputs, rerun the workbook and update this entire table to the same input set before final submission.

## 3. Hand verification

These calculations were independently recomputed from the Stage 4 inputs, retaining full precision until the final rounding. Review them with a calculator and record your own verification before submitting.

| Outcome / step | Named-range formula | Arithmetic | Result |
|---|---|---|---:|
| Forward proceeds | FC_AMT × F0_in | 17,500,000 × 1.1705 | $20,483,750.00 |
| MM 1 — EUR borrowing | FC_AMT / (1 + R_FC × T_DAYS/360) | 17,500,000 / (1 + 0.02441 × 182/360) | €17,286,671.90 |
| MM 2 — USD conversion | EUR borrowing × S0_in | 17,286,671.90461972 × 1.0990 | $18,998,052.42 |
| MM 3 — USD investment | USD conversion × (1 + R_USD × T_DAYS/360) | 18,998,052.42317707 × (1 + 0.03910 × 182/360) | $19,373,591.15 |
| Put premium | FC_AMT × PREM_PUT | 17,500,000 × 0.0194 | $339,500.00 |
| Put net proceeds, S_T = 1.04405 | FC_AMT × MAX(S_T, K_PUT) − FC_AMT × PREM_PUT | 17,500,000 × 1.0990 − 339,500 | $18,893,000.00 |
| Call premium | FC_AMT × PREM_CALL | 17,500,000 × 0.0296 | $518,000.00 |
| Call net payable cost, S_T = 1.15395 | FC_AMT × (MIN(S_T, K_CALL) + PREM_CALL) | 17,500,000 × (1.0990 + 0.0296) | $19,750,500.00 |
| Unhedged, S_T = 1.04405 | FC_AMT × S_T | 17,500,000 × 1.04405 | $18,270,875.00 |

The money-market loan accrues to €17,500,000 and is repaid using the receivable at settlement. The forward, money-market and put computations agree with the saved workbook to cents. The call and unhedged checks also agree with the relevant sensitivity values. The option premiums are treated as nominal USD costs without separate interest accrual, as in the workbook.

## 4. Covered interest parity reconciliation

- USD factor = 1 + 0.03910 × 182/360 = 1.019767222222
- EUR factor = 1 + 0.02441 × 182/360 = 1.012340611111
- CIP-implied forward = 1.0990 × 1.019767222222 / 1.012340611111 = 1.107062351 USD/EUR
- Bank forward = 1.170500000 USD/EUR
- Bank minus CIP = +0.063437649 USD/EUR (approximately 634.38 pips).
- USD gap = 17,500,000 × (1.1705 − 1.107062351269) = $1,110,158.85.
- Forward minus money market = $20,483,750.00 − $19,373,591.15 = $1,110,158.85.

**Result: FAIL.** The gap is not rounding. The scenario-assigned forward is not a newly confirmed bank quote. Overnight SOFR and €STR are proxies for the 182-day investment and borrowing rates; they have different secured/unsecured conventions and omit customer spreads. The model retains both rates and the forward without forcing parity. This is not evidence of an executable arbitrage. Obtain comparable six-month borrowing/deposit rates and a maturity-matched bank quote; recompute the model if those inputs change.

## 5. Stage 4 Lab follow-up

The professor requested an observed interactive Lab comparison, rather than another replication of its published formulas. Open [FX Hedging Lab](https://adamwstauffer.github.io/ai-lms/fxlab.html), select the receivable case and enter the same inputs listed above, including bank forward 1.1705 and the 182-day tenor. Record the actual displayed figures, units, rounding, date and a screenshot if possible. If the Lab lacks a particular input, record the convention difference rather than adjusting values to force a match.

| Output | Workbook | Observed Lab | Difference / explanation |
|---|---:|---:|---|
| Forward proceeds | $20,483,750.00 | Pending | Pending |
| MM EUR borrowing | €17,286,671.90 | Pending | Pending |
| MM USD conversion | $18,998,052.42 | Pending | Pending |
| MM USD investment | $19,373,591.15 | Pending | Pending |
| Put net at S_T = 1.04405 | $18,893,000.00 | Pending | Pending |

No interactive Lab output was observed during preparation of this draft. Update the Stage 4 memo with the actual results. The professor also asked for a six-month rate comparison: the appropriate rates are approximately 182-day EUR borrowing and USD investment rates, not simply overnight fixings. A six-month compounded historical benchmark is not necessarily a forward-looking six-month executable rate. Identify tenor-matched quotes or a documented proxy, with source, observation date and conventions, then calculate the change in MM proceeds relative to $19,373,591.15. This remains open.

## 6. Specification retrospective — complete after the independent run

The validation process already reveals areas where the model documents should be particularly explicit. First, the specification should clearly separate a bank's indicative forward quote from the calculated CIP-implied forward. A model must not replace F0_in with its calculated rate, even when the figures differ substantially. Second, the annual rate basis, 182-day horizon and simple ACT/360 convention should appear alongside both interest-rate inputs. The overnight rate proxies need a stronger explanation of their limitations. Third, the put is a hedge of the actual receivable, whereas the call represents a hypothetical payable. The specification should label the call as a cost so the CFO does not mistake it for proceeds. The premium timing convention and whether interest is accrued on the premium also need to be explicit. Finally, the sensitivity grid and acceptable rounding tolerance should be defined precisely enough that two independent implementations can be compared.

**Observed independent-run finding(s):** [Describe what the fresh LLM actually got wrong or had to infer, if anything. Identify a specific line or omission in Stage 2 that caused each issue; distinguish spec ambiguity from LLM error. Include the dollar difference and explain exactly how v2 would resolve it. If the model matched, identify what it still had to infer and avoid claiming an error that did not occur.]

A further limitation is that the Stage 4 market-data memo already reports several workbook outcomes; a fresh LLM receiving that memo can see them. The assignment still requires the two original documents; the fresh run should explicitly show its computations, and the calculator verification remains important.

## Sources and workbook references

- [Stage 5 instructions](https://adamwstauffer.github.io/ai-lms/fx-hedging-stage5.html)
- [Stage 4 workbook](https://github.com/leynamiyake/leyna-miyake/blob/main/capabilities/fx-hedging/model.xlsx) (saved Stage 4 copy; Sensitivity rows 5–15, Inputs, Validation and Stage4 Provenance).
- Stage 4 market-data memo, November 20, 2026 (saved original DOCX, source register and parity table).
- [Professor feedback, PR #5](https://github.com/leynamiyake/leyna-miyake/pull/5)
- [ECB FX reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html), [FRED SOFR](https://fred.stlouisfed.org/series/SOFR), [ECB €STR](https://www.ecb.europa.eu/stats/financial_markets_and_interest_rates/euro_short-term_rate/html/index.en.html) (as recorded in Stage 4 memo, not newly fetched).

## Appendix A — Raw independent LLM output

# Scenario 17 – Independent FX Hedging Validation Analysis

**LLM:** ChatGPT (GPT-6.2)  
**Execution Date:** December 9, 2026  
**Scenario:** 17 – Data Center Servers

## 1. Objective and Sources

The objective of this analysis is to independently calculate all foreign exchange hedging outcomes for a EUR 17,500,000 receivable due in 182 days, evaluate covered interest parity, complete a sensitivity analysis, and recommend a hedging strategy to the CFO.

Only the following two documents were used:

- Stage 2 – Model Specification
- Stage 4 – Market Data Memo

The calculations were performed independently without accessing the Excel workbook, Stage 5 validation analysis, or existing decision memo.

## 2. Model Inputs

The updated Stage 4 values take precedence over the Stage 2 placeholder values.

| Named Range | Stage 2 Value | Stage 4 Value Used |
|---|---:|---:|
| FC_AMT | 17,500,000 | 17,500,000 |
| S0_in | 1.1170 | 1.0990 |
| F0_in | 1.12645 | 1.1705 |
| R_USD | 4.285% | 3.910% |
| R_FC | 2.590% | 2.441% |
| K_PUT | 1.1170 | 1.0990 |
| K_CALL | 1.1170 | 1.0990 |
| PREM_PUT | 0.0194 | 0.0194 |
| PREM_CALL | 0.0150 | 0.0296 |
| T_DAYS | 182 | 182 |

All exchange rates are expressed in USD per EUR. Interest rates are calculated using the simple ACT/360 convention.

Time factor = 182 / 360 = 0.505555556

## 3. Forward Contract

The forward contract allows the company to sell its euro receivable at a predetermined exchange rate.

Formula:

Forward Proceeds = FC_AMT × F0_in

Calculation:

17,500,000 × 1.1705 = $20,483,750.00

**Forward Proceeds: $20,483,750.00**

Effective Exchange Rate: 1.1705 USD/EUR

The forward contract eliminates exchange rate uncertainty by locking in the dollar value of the receivable.

## 4. Money-Market Hedge

The money-market hedge involves borrowing euros today, converting them into U.S. dollars, and investing the dollars until settlement.

Step 1: Calculate the foreign interest factor.

1 + (0.02441 × 182 / 360) = 1.012340611

Step 2: Calculate the amount of euros to borrow.

17,500,000 / 1.012340611 = EUR 17,286,671.90

Step 3: Convert the borrowed euros into U.S. dollars.

17,286,671.9046 × 1.0990 = $18,998,052.42

Step 4: Calculate the domestic interest factor.

1 + (0.03910 × 182 / 360) = 1.019767222

Step 5: Calculate the investment value at maturity.

18,998,052.4232 × 1.019767222 = $19,373,591.15

**Money-Market Hedge Proceeds: $19,373,591.15**

Effective Exchange Rate:

19,373,591.15 / 17,500,000 = 1.107062351 USD/EUR

The euro receivable received at maturity is used to repay the euro loan, including interest.

## 5. Currency Put Option

A euro put option gives the company the right, but not the obligation, to sell euros at the strike price. This protects the company against euro depreciation while allowing it to benefit from appreciation.

Step 1: Calculate the total premium.

17,500,000 × 0.0194 = $339,500.00

Step 2: Calculate the gross proceeds assuming the settlement rate equals the updated spot rate.

Put Proceeds = FC_AMT × MAX(S_T, K_PUT) − Total Premium

17,500,000 × MAX(1.0990, 1.0990) = $19,232,500.00

Step 3: Subtract the premium.

19,232,500 − 339,500 = $18,893,000.00

**Put Option Net Proceeds: $18,893,000.00**

Minimum Effective Exchange Rate:

1.0990 − 0.0194 = 1.0796 USD/EUR

The put option establishes minimum net proceeds of $18,893,000 under the model's premium convention while allowing the company to benefit from favorable exchange rate movements.

## 6. Currency Call Option

The Stage 4 memo specifies that the currency call option is evaluated from the perspective of a euro payable rather than a euro receivable.

Step 1: Calculate the total premium.

17,500,000 × 0.0296 = $518,000.00

Step 2: Calculate the gross purchase cost.

Call Cost = FC_AMT × MIN(S_T, K_CALL) + Total Premium

17,500,000 × MIN(1.0990, 1.0990) = $19,232,500.00

Step 3: Add the premium.

19,232,500 + 518,000 = $19,750,500.00

**Call Option Net Cost: $19,750,500.00**

Maximum Effective Purchase Rate:

1.0990 + 0.0296 = 1.1286 USD/EUR

The call option protects against euro appreciation. However, it is not an appropriate direct hedge for Scenario 17 because the company holds a foreign currency receivable rather than a payable.

## 7. Unhedged Position

If the company chooses not to hedge, its dollar proceeds depend entirely on the exchange rate at settlement.

Formula:

Unhedged Proceeds = FC_AMT × S_T

Calculation:

17,500,000 × 1.0990 = $19,232,500.00

**Unhedged Proceeds: $19,232,500.00**

Effective Exchange Rate: 1.0990 USD/EUR

The company remains fully exposed to both euro depreciation and appreciation.

## 8. Summary of Hedging Outcomes

| Hedging Strategy | Net Proceeds or Cost | Effective Rate |
|---|---:|---:|
| Forward Contract | $20,483,750.00 | 1.1705 |
| Money-Market Hedge | $19,373,591.15 | 1.107062351 |
| Currency Put Option | $18,893,000.00 | 1.0796 |
| Currency Call Option (Payable Cost) | $19,750,500.00 | 1.1286 |
| Unhedged Position | $19,232,500.00 | 1.0990 |

The forward contract generates the highest net receivable proceeds at the baseline settlement exchange rate.

## 9. Sensitivity Analysis

The sensitivity analysis evaluates 11 possible settlement exchange rates ranging from 95% to 105% of the updated spot exchange rate, increasing in increments of 1%.

Formula:

Settlement Exchange Rate = S0_in × (1 + Percentage Change)

Lower Endpoint:

1.0990 × 0.95 = 1.04405

Upper Endpoint:

1.0990 × 1.05 = 1.15395

### Sensitivity Table

All monetary amounts are expressed in USD.

| Change | Settlement Rate | Unhedged | Forward | Money Market | Put Option | Call Cost |
|---:|---:|---:|---:|---:|---:|---:|
| -5% | 1.04405 | 18,270,875 | 20,483,750 | 19,373,591.15 | 18,893,000 | 18,788,875 |
| -4% | 1.05504 | 18,463,200 | 20,483,750 | 19,373,591.15 | 18,893,000 | 18,981,200 |
| -3% | 1.06603 | 18,655,525 | 20,483,750 | 19,373,591.15 | 18,893,000 | 19,173,525 |
| -2% | 1.07702 | 18,847,850 | 20,483,750 | 19,373,591.15 | 18,893,000 | 19,365,850 |
| -1% | 1.08801 | 19,040,175 | 20,483,750 | 19,373,591.15 | 18,893,000 | 19,558,175 |
| 0% | 1.09900 | 19,232,500 | 20,483,750 | 19,373,591.15 | 18,893,000 | 19,750,500 |
| +1% | 1.10999 | 19,424,825 | 20,483,750 | 19,373,591.15 | 19,085,325 | 19,750,500 |
| +2% | 1.12098 | 19,617,150 | 20,483,750 | 19,373,591.15 | 19,277,650 | 19,750,500 |
| +3% | 1.13197 | 19,809,475 | 20,483,750 | 19,373,591.15 | 19,469,975 | 19,750,500 |
| +4% | 1.14296 | 20,001,800 | 20,483,750 | 19,373,591.15 | 19,662,300 | 19,750,500 |
| +5% | 1.15395 | 20,194,125 | 20,483,750 | 19,373,591.15 | 19,854,625 | 19,750,500 |

Note: The call option column represents payable costs rather than receivable proceeds.

### Sensitivity Analysis Interpretation

- The forward contract produces the highest proceeds across all 11 settlement scenarios.
- The money-market hedge remains constant regardless of exchange rate movements.
- The put option establishes minimum proceeds of $18,893,000 while retaining upside potential.
- The unhedged position increases or decreases proportionally with the settlement exchange rate.
- The call option establishes a maximum payable cost of $19,750,500 but is not appropriate for the company's receivable exposure.

## 10. Covered Interest Parity

Covered interest parity establishes the theoretical relationship between the spot exchange rate, forward exchange rate, domestic interest rate, and foreign interest rate.

Formula:

CIP-Implied Forward = S0_in × [(1 + R_USD × T) / (1 + R_FC × T)]

Calculation:

CIP-Implied Forward = 1.0990 × [(1 + 0.03910 × 182/360) / (1 + 0.02441 × 182/360)]

= 1.0990 × (1.019767222 / 1.012340611)

= 1.107062351 USD/EUR

### Parity Comparison

| Measurement | Result |
|---|---:|
| Scenario Forward Rate | 1.170500000 |
| CIP-Implied Forward Rate | 1.107062351 |
| Forward Rate Difference | 0.063437649 |
| Forward Proceeds | $20,483,750.00 |
| Money-Market Proceeds | $19,373,591.15 |
| Difference in Proceeds | $1,110,158.85 |
| Parity Status | FAIL |

The forward rate difference is calculated as follows:

1.1705 − 1.107062351 = 0.063437649 USD/EUR

The corresponding difference in dollar proceeds is:

20,483,750 − 19,373,591.15 = $1,110,158.85

Covered interest parity does not hold under the supplied inputs. The scenario forward rate is approximately 5.73% higher than the theoretical forward rate. This difference is material and cannot reasonably be attributed to rounding.

However, this discrepancy should not automatically be interpreted as an executable arbitrage opportunity. The forward rate is retained from the assignment, while the domestic and foreign interest rates are overnight benchmark proxies rather than actual executable 182-day borrowing and investment rates.

The original forward rate should remain unchanged, and the failed parity check should be documented.

## 11. Break-Even Analysis

### Put Option Versus Forward Contract

The settlement exchange rate at which the put option generates the same proceeds as the forward contract is calculated as follows:

17,500,000 × (S_T − 0.0194) = 20,483,750

S_T − 0.0194 = 1.1705

S_T = 1.1705 + 0.0194

**Break-Even Exchange Rate: 1.1899 USD/EUR**

The euro must appreciate to 1.1899 USD/EUR before the put option matches the forward contract's net proceeds.

### Unhedged Position Versus Forward Contract

17,500,000 × S_T = 20,483,750

S_T = 20,483,750 / 17,500,000

**Break-Even Exchange Rate: 1.1705 USD/EUR**

Both break-even rates exceed the upper sensitivity endpoint of 1.15395 USD/EUR. This explains why the forward contract performs best throughout the modeled sensitivity range.

## 12. Assumptions and Ambiguities

1. **Conflicting Inputs:** The updated Stage 4 market data values override the placeholder values provided in the Stage 2 model specification.

2. **Currency Quotation:** All exchange rates are interpreted as USD per EUR, based on the named-range input units.

3. **Settlement Date:** The Stage 2 specification labels a dollar valuation as the settlement date. The analysis instead uses the documented 182-day settlement period.

4. **Settlement Exchange Rate:** The updated spot rate of 1.0990 is used as the baseline settlement scenario. This is an assumption rather than a forecast of the actual future exchange rate.

5. **Interest Rate Convention:** Interest rates are calculated using simple interest and the ACT/360 day-count convention.

6. **Interest Rate Proxies:** SOFR and €STR are overnight benchmark rates rather than actual 182-day borrowing and investment rates. This may contribute to the covered interest parity discrepancy.

7. **Forward Rate:** The forward rate of 1.1705 is a scenario-assigned value rather than a verified executable market quote.

8. **Option Premiums:** The option premiums are retained from the scenario despite the updated strike prices. Therefore, these premiums may not accurately reflect current market pricing.

9. **Premium Timing:** Option premiums are directly subtracted from receivable proceeds or added to payable costs without adjusting for the time value of money.

10. **Call Option:** The call option is evaluated as a euro payable hedge. It is not treated as a direct hedge of the company's euro receivable.

11. **Transaction Costs:** The model excludes bid-ask spreads, bank fees, taxes, and additional financing costs.

12. **Sensitivity Range:** The analysis only evaluates exchange rate movements between -5% and +5%. More extreme exchange rate movements remain possible.

13. **Parity Tolerance:** The exact numerical tolerance required to pass the covered interest parity check is not specified in the two documents. However, the observed discrepancy is clearly material.

## 13. Recommendation to the CFO

Based on the supplied model inputs, the forward contract is the preferred hedging strategy for Scenario 17. This is an academic evaluation of the corporate hedging model, not professional financial advice.

The forward contract locks in modeled proceeds of $20,483,750, exceeding the money-market hedge by $1,110,158.85. It also generates the highest proceeds across all 11 sensitivity scenarios. By locking in the exchange rate, the company can eliminate foreign exchange uncertainty and improve cash flow predictability.

Although the currency put option provides downside protection and allows the company to benefit from euro appreciation, the premium of $339,500 reduces its net proceeds. The unhedged position exposes the company to exchange rate risk, while the currency call option is inappropriate for the company's receivable exposure.

However, the covered interest parity discrepancy raises concerns about whether the modeled forward rate is realistically available in the market. Before executing the forward contract, the CFO should obtain an executable 182-day forward quote and comparable borrowing and investment rates.

Therefore, the forward contract is recommended conditionally, subject to verification of the quoted forward rate and applicable transaction costs.

## 14. Independent Validation Results

| Validation Test | Result |
|---|---|
| Forward Calculation | MATCH |
| Money-Market Calculation | MATCH |
| Put Option Calculation | MATCH |
| Call Option Calculation | MATCH |
| Baseline Unhedged Calculation | CALCULATED |
| Sensitivity Lower Endpoint | MATCH |
| Sensitivity Upper Endpoint | MATCH |
| Sensitivity Row Count | PASS – 11 Rows |
| Put Option Floor | PASS |
| CIP-Implied Forward Calculation | MATCH |
| Covered Interest Parity Condition | FAIL |

## 15. Conclusion

All five hedging outcomes were independently calculated using the Stage 2 model specification and Stage 4 market data memo. The calculations reproduced the reference figures documented in the Stage 4 memo, including the forward proceeds, money-market proceeds, option premiums, option outcomes, and CIP-implied forward rate.

The primary issue identified was the material discrepancy between the scenario-assigned forward rate and the theoretical CIP-implied forward rate. This discrepancy should be retained and disclosed rather than eliminated by changing the model inputs.

The forward contract is the preferred strategy under the supplied assumptions because it generates the highest modeled proceeds and eliminates exchange rate uncertainty.

### Validation Limitations

The independent calculations were compared against the reference figures in the Stage 4 market data memo, not directly against the Excel workbook or the interactive FX Hedging Lab. No live Lab execution or workbook inspection is claimed.

No external market data was retrieved during this analysis. Only the two specified GitHub documents were used as sources.

### Source Documents

- Stage 2 – Model Specification: https://github.com/leynamiyake/leyna-miyake/blob/main/docs/capabilities/fx-hedging/spec.md
- Stage 4 – Market Data Memo: https://github.com/leynamiyake/leyna-miyake/blob/main/data/2026-11-20-%7Bscenario%7D-market-data-memo.md
