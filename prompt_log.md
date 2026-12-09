# Prompt Log

A record of prompts used to create, analyze, document, or improve projects in
this portfolio.

Keeping a prompt log helps document the development process and makes it easier
to reproduce useful AI-assisted workflows.

---

## Prompt Entry Template

### Stage 0

**Project name:**  
FX Hedging Prompt Stage 0 
**Date:**  
<!-- 2026-10-2 -->

**Purpose:**  
< Stage 0 focused on initializing the repository and setting up the foundational architecture for the project. The main goal was to establish the basic folder structure (analysis, data, docs), configure essential documentation files like README.md, CLAUDE.md, and prompt_log.md, and set up the Git repository on GitHub to prepare for future development and AI-assisted workflows.  -->

## Prompt Entry Template

### Stage 1

**Project name:**  
FX Hedging Prompt Stage 1
**Date:**  
<!-- 2026-10-15 -->
**Date:** October 29, 2026

**Prompt Used:** I asked AI to help me write a 400–600-word executive brief for my FX Hedging project using Scenario 17. I requested an explanation of the foreign exchange risk, a comparison of forward contracts, money-market hedges, and currency options, and a discussion of assumptions, hypotheses, and next steps.

**AI Output:** AI helped create an executive brief explaining how a U.S. server manufacturer faces exchange rate risk from a EUR 17,500,000 receivable due in 182 days. It described the advantages and disadvantages of three hedging strategies and provided a hypothesis about their expected results.

**Verification:** I reviewed the calculations showing how changes in the EUR/USD exchange rate affect the company's U.S. dollar proceeds. I also checked that the brief included the required hedging alternatives, assumptions, hypothesis, and project roadmap.

**Reflection:** Using AI helped me better understand foreign exchange exposure and how different hedging strategies can protect a company's cash flow. I learned that forward contracts provide certainty, money-market hedges use borrowing and investing, and options provide protection while allowing potential gains. AI was useful for organizing my ideas and explaining financial concepts clearly.


### Stage 3
**Project name:**  
FX Hedging Prompt Stage 3
**Date:**  
<!-- 2026-11-13 -->
**Purpose:**  
Prompt 1 — Understanding the Model Requirements
Purpose: I used AI to help me understand the Stage 3 requirements and how to apply my Stage 2 specification to an Excel workbook.

AI Assistance: AI helped explain the workbook structure, required calculations, named ranges, and validation checks. I used this guidance along with my Stage 2 specification to understand how the different hedging strategies should be organized.

Prompt 2 — Excel Model Development
Purpose: I used AI to assist with building the Excel workbook based on my Stage 2 specification.

AI Assistance: AI generated an initial Excel workbook using the formulas and assumptions outlined in my specification. I reviewed the workbook to better understand how the forward contract, money-market hedge, and currency put option calculations worked.

Prompt 3 — Reviewing Calculations and Troubleshooting
Purpose: I wanted to check whether the workbook calculations were consistent with my original specification.

AI Assistance: AI helped explain the results of the three hedging strategies and identify potential issues. I evaluated what I needed to change on the excel workbook.


Prompt 4 — Build Audit Analysis
Purpose: I used AI as a reference to help organize my audit findings and understand how to document the results.

AI Assistance: AI helped explain the importance of checking formulas, assumptions, sensitivity analysis, and formatting. I reviewed the identified issues and documented the observations in my Stage 3 audit report. I also used AI to help me craft the audit report so that it flows and sounds professional.

### Stage 4
**Market Data + Population:**  
FX Hedging Prompt Stage 4
**Date:** November 20, 2026

**Prompt Used:** I asked AI to update my Stage 3 Excel workbook, recalculating the sensitivity analysis, checking covered interest parity, and comparing the results with the FX Hedging Lab.

**AI Output:** AI updated the workbook using an EUR/USD spot rate of 1.0990, a USD interest rate of 3.91%, and a EUR interest rate of 2.441%. It recalculated the hedging strategies, updated the sensitivity analysis, and created a market-data memo documenting the sources and calculations.

**Verification and Corrections:** The workbook's formulas and named ranges were checked. The parity check showed a $1,110,158.85 difference between the forward and money-market hedges. Rather than changing the inputs to force the check to pass, the discrepancy was documented. The FX Hedging Lab's published formulas were compared with the workbook.

**Reflection:** AI helped me update the financial model and identify discrepancies in the hedging calculations. I learned the importance of documenting market-data sources, checking formulas, and explaining differences instead of adjusting numbers to get the expected results.

### Stage 5
**Validate + Decision Memo:**  
FX Hedging Prompt Stage 5
**Date:** December 9, 2026

### Prompt 1 — Understanding Stage 5 Requirements

**Purpose:** I wanted to understand the Stage 5 requirements and determine what I needed to complete using my previous Excel workbook, model specification, and market-data memo.

**AI Assistance:** I asked ChatGPT to help me understand the assignment requirements and organize my validation analysis and decision memo. AI helped explain the importance of independently verifying the financial model and comparing the results of each hedging strategy.

### Prompt 2 — Independent LLM Execution

**Prompt Used:** Using only the two attached documents, independently compute all foreign exchange hedging outcomes for Scenario 17. Calculate the forward hedge, money-market hedge, currency put option, currency call option, and unhedged outcomes. Complete the sensitivity analysis, evaluate covered interest parity, and recommend the most appropriate hedging strategy to the CFO. Show your calculations and identify any assumptions or ambiguities in the provided documents.

**LLM Used:** To be recorded after execution.

**Execution Date:** To be recorded after execution.

**AI Output and Verification:** The independent AI response and comparison with the Excel workbook will be documented in the validation analysis.

### Prompt 3 — Hand Verification

**Purpose:** I wanted to verify that the financial calculations in my Excel workbook were accurate.

**AI Assistance:** ChatGPT helped break down the calculations for the forward contract, money-market hedge, currency options, and unhedged position. It also explained the covered interest parity discrepancy.

**Reference Results:**

- Forward hedge: $20,483,750.00
- Money-market hedge: $19,373,591.15
- Put option minimum net proceeds: $18,893,000.00
- CIP-implied forward rate: 1.107062351 USD/EUR
- Covered interest parity discrepancy: $1,110,158.85

**Personal Verification:** The calculator verification will be recorded separately after completing the calculations independently.

### Prompt 4 — Decision Memo and Professor Feedback

**Purpose:** I asked ChatGPT to review my professor's feedback and help me improve my Stage 5 submission.

**AI Assistance:** AI helped identify the missing requirements and improve my recommendation to the CFO. My original recommendation did not provide a specific alternative if the bank's confirmed forward rate was less favorable. AI helped calculate a break-even forward rate of 1.107062351 USD/EUR.

**Corrections:** The recommendation was revised to use the forward hedge if the confirmed rate is at or above the break-even rate and the money-market hedge if the rate falls below it, assuming comparable costs and confirmed borrowing and investment rates. This gives the CFO a clearer decision-making process.

### Prompt 5 — Repository Organization

**Purpose:** I wanted to improve the organization and professional appearance of my GitHub repository based on my professor's feedback.

**AI Assistance:** ChatGPT helped add a project section to my README, organize links to the previous stages, correct file names, fix broken links, and create a descriptive commit message on a revision branch.

### Reflection

Stage 5 demonstrated the importance of verifying financial calculations rather than relying entirely on AI-generated results. Even when the calculations are correct, it is important to document how the results were obtained and explain any differences between the financial models.

The covered interest parity discrepancy also demonstrated how market-data assumptions can influence a financial recommendation. Providing a specific break-even rate makes the decision memo more useful to the CFO because it establishes a clear alternative if market conditions change.

Another important takeaway from this project is that a detailed model specification is necessary for another analyst or AI to reproduce the results consistently. AI was useful for explaining calculations, organizing information, and improving the recommendation, but independent verification remains an important part of the process.
