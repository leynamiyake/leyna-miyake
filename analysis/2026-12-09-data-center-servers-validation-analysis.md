
# FX Hedging — Stage 5 Validation Analysis

**Scenario:** 17 — Data Center Servers  
**Date:** December 9, 2026  
**Validation status:** Model arithmetic documented; fresh-session comparison, student calculator verification and observed Lab cross-check remain outstanding.

## 1. Independent LLM execution

The production test must take place in a fresh LLM conversation with no prior project history. Supply exactly the Stage 2 model specification and Stage 4 market-data memo. Do not supply the workbook or coach the model.

**Proposed prompt (record the actual prompt after use):**

> Using only the two attached documents, independently compute all foreign exchange hedging outcomes for Scenario 17. Calculate the forward hedge, money-market hedge, currency put option, currency call option, and unhedged outcomes. Complete the sensitivity analysis, evaluate covered interest parity, and recommend the most appropriate hedging strategy to the CFO. Show your calculations and identify any assumptions or ambiguities in the provided documents.

**Run date / LLM:** [Complete after the independent run.]  
**Exact two documents:** [Record the links or filenames actually supplied.]  
**Raw LLM response:** [Append the unedited response in Appendix A or link to a saved file.]  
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

These calculations were independently recomputed from the Stage 4 inputs, retaining full precision until the final rounding. The student calculator check has not yet been recorded. Recompute the forward, all three money-market steps and the put floor using a calculator (not Excel), then record the actual date, calculator used, independently obtained figures and any differences. The AI-assisted arithmetic below is a reference, not evidence that the student personally completed the check.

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

[Paste the entire original response without edits or link to the saved raw response.]
