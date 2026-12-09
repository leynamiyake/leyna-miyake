

# Foreign Exchange Hedging — Decision Memo

**To:** Chief Financial Officer  
**From:** Finance Team  
**Date:** December 9, 2026  
**Subject:** Recommended hedge for the EUR 17.5 million receivable  
**Basis:** November 20 Stage 4 market-data snapshot. Execution is conditional on confirmed rates and completion of the independent validation.

## A. Exposure Summary

Our company, a U.S. server and networking manufacturer, has a receivable of EUR 17,500,000 from an Irish data-center operator that is due in 182 days. Since our financial reporting and operating cash needs are denominated in U.S. dollars, the company is exposed to changes in the EUR/USD exchange rate before the receivable is collected. Based on the Stage 4 spot rate of 1.0990 USD/EUR, the receivable is worth $19,232,500 at the reference rate.

A 5% depreciation of the euro would reduce the expected conversion proceeds to $18,270,875, a loss of $961,625 relative to the Stage 4 spot valuation. This decline could create uncertainty in budgeting, operating margins and the cash available to fund business expenses. The primary purpose of the hedge is therefore to reduce the uncertainty of the company's future dollar cash flow rather than speculate on currency movements.

## B. Hedge Outcomes

The forward contract would allow the company to sell EUR 17,500,000 at the scenario bank rate of 1.1705 USD/EUR, fixing proceeds at $20,483,750 at settlement. The forward provides the highest dollar proceeds of the receivable strategies at all eleven settlement rates examined. It also eliminates the risk of receiving fewer dollars if the euro weakens, although the company would give up gains beyond the contracted rate if the euro appreciates substantially. The quoted rate is indicative and must be confirmed before execution.

The money-market hedge would provide $19,373,591.15 in fixed settlement proceeds by borrowing euros today, converting them into dollars and investing the dollars until the receivable is collected. This is another effective method of eliminating exchange-rate uncertainty, but requires borrowing capacity and investment arrangements. Under the current assumptions, the forward produces $1,110,158.85 more than the money-market hedge. The money-market result also depends on interest-rate proxies rather than executable six-month customer rates.

The currency put option establishes minimum net proceeds of $18,893,000 while preserving potential gains if the euro appreciates above the 1.0990 strike. The premium is $339,500, which reduces the net dollar proceeds regardless of whether the option is exercised. At the 5% depreciation scenario, the put generates $622,125 more than the unhedged receivable. At the 5% appreciation scenario, the put generates $19,854,625. The option's flexibility is valuable, but the company would pay a substantial premium for it and the assumed premium is not a current dealer offer.

The call option was also evaluated as a comparison for a hypothetical euro-denominated payable. Its premium is $518,000 and its maximum modeled payable cost is $19,750,500. A purchased euro call protects a company that needs to buy euros against euro appreciation. Because our company will receive euros, the call is not an appropriate standalone downside hedge for the actual exposure.

Remaining unhedged requires no option premium or hedge contract, but leaves the company fully exposed to currency fluctuations. The modeled proceeds range from $18,270,875 to $20,194,125. Although the unhedged strategy allows full participation in appreciation, it provides no minimum cash-flow protection and is not consistent with the assumed objective of budget certainty.

## C. Sensitivity Interpretation

The sensitivity analysis demonstrates the trade-off between protection and flexibility. When the euro depreciates by 5%, the forward produces $2,212,875 more than the unhedged strategy. The money-market hedge also protects the company against depreciation, while the put provides a floor that partially offsets the loss in the value of the receivable.

When the euro appreciates by 5%, the unhedged and put proceeds increase, while the forward and money-market proceeds remain fixed. Even at the highest modeled settlement rate of 1.15395, however, the forward exceeds the unhedged strategy by $289,625 and the put by $629,125. This is a consequence of the unusually favorable assigned forward rate, not a general rule that forwards outperform options or unhedged positions in every market. If EUR/USD exceeded 1.1705, unhedged proceeds would exceed the scenario forward; the net put proceeds would exceed the forward above 1.1899, using the stated premium convention.

The company should not rely on a favorable exchange-rate forecast to meet operating obligations. A fixed hedge is preferable if the CFO prioritizes predictable cash flow. An option would be more attractive if management placed greater value on preserving upside and was willing to pay the premium.

## D. Recommendation

I recommend hedging the full EUR 17,500,000 receivable using a 182-day forward contract, conditional on confirming that the bank's indicated terms are executable. At the assigned rate of 1.1705 USD/EUR, the company would lock in $20,483,750, the highest settlement proceeds across the modeled sensitivity range. A 100% hedge is appropriate under the assumption that the receivable amount and payment date are sufficiently certain and that budget stability is the company's main objective.

The covered interest parity check is an important qualification. The model's CIP-implied forward is 1.107062351 USD/EUR, whereas the assigned bank forward is 1.1705. The bank quote is higher by 0.063437649 USD/EUR, equivalent to $1,110,158.85 on the receivable. The difference is material and the parity check fails. The scenario quote is not a newly obtained executable dealer quote, and the overnight SOFR and €STR benchmarks do not directly represent the company's 182-day USD deposit and EUR borrowing rates. Different observation dates, tenor conventions, credit and liquidity spreads, and the indicative nature of the scenario quote may contribute to the mismatch. The gap should not be interpreted as a verified arbitrage opportunity.

I request approval to hedge 100% of the EUR 17,500,000 receivable using the following execution rule. If the firm 182-day forward rate is at least 1.107062351 USD/EUR (approximately the $19,373,591.15 money-market proceeds divided by EUR 17,500,000), execute the forward, assuming comparable transaction costs and credit terms. At equality, prefer the forward because it requires no separate loan or deposit. If the firm quote is below that threshold, execute the full money-market hedge instead: borrow approximately EUR 17,286,671.90, convert to USD 18,998,052.42 and invest for 182 days, targeting USD 19,373,591.15 at maturity, provided Treasury confirms the assumed borrowing and deposit rates, credit capacity and settlement timing. Before execution, replace the modeled rates and costs with firm, maturity-matched terms and recompute the break-even forward as net money-market proceeds divided by EUR 17,500,000 (adjusted for forward costs). If either hedge cannot be executed on those terms, return to the CFO for approval of revised terms rather than leaving the exposure unhedged by default. This is a conditional authorization for the hedge type, not approval to trade at an unverified quote.

## E. Executive Justification

The proposed forward contract aligns with the company's objective of protecting its expected cash flow and reducing budgeting uncertainty. Unlike the money-market hedge, it does not require establishing a euro loan and a separate dollar investment. Unlike the currency put, it has no separately modeled upfront premium, although bank spreads, credit arrangements and collateral requirements may still affect its actual cost. These characteristics make the forward relatively straightforward to manage, provided the company can deliver the contracted euros on the settlement date.

The principal disadvantage is the loss of upside participation and the obligation to deliver euros even if the customer pays late or the receivable is reduced. Treasury should confirm the customer's payment schedule, credit quality and contract terms before hedging the full amount. If collection timing becomes uncertain, a partial hedge or a more flexible instrument may be warranted.

Overall, the forward is the preferred strategy under the existing scenario assumptions because it combines cash-flow certainty with the strongest modeled settlement proceeds. The appropriate next step is to verify the quote and tenor-matched interest rates, complete the independent LLM and Lab reconciliation, and update the analysis if market inputs change. This approach balances protection of operating liquidity with appropriate oversight of model and execution risk.

**Supporting analysis:** [Stage 5 validation analysis](../../analysis/2026-12-09-data-center-servers-validation-analysis.md); [Stage 4 model](../../capabilities/fx-hedging/model.xlsx); [Stage 4 market-data memo dated November 20, 2026](../../data/2026-11-20-%7Bscenario%7D-market-data-memo.md). Figures are based on the saved Stage 4 inputs and should be updated if the professor's rate-horizon feedback results in revised rates.
