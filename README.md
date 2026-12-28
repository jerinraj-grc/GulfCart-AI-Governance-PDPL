# GulfCart: AI Governance and GRC Case Study

A self-directed portfolio project. GulfCart Technologies LLC is **fictional**. This is not legal advice, an audit or a certification.

## Business problem
GulfCart, a Dubai e-commerce company (150 employees, 300,000 customers, AED 48M revenue), uses five AI systems that process customer or job applicant data. The assumed starting point is no AI inventory, AI policy, impact assessment or model monitoring. Management needs to know the main risks and what to fix first.

## My role
Junior GRC & AI Governance Analyst (simulated). The work covers the AI inventory, risk register, PDPL and framework gap assessment, vendor due diligence and executive summary.

## Frameworks used

| Source | Type | Used for |
|---|---|---|
| UAE PDPL (Federal Decree-Law No. 45 of 2021) | Mandatory law | Legal triggers: consent, notice, purpose, automated processing, impact assessment, security, transfer |
| ISO/IEC 42001:2023 | Voluntary standard | AI control Framework Alignment |
| ISO/IEC 27001:2022 | Voluntary standard | Supporting security controls |
| NIST AI RMF 1.0 | Voluntary framework | Govern, Map, Measure, Manage activities |

## Method
Risk score = Likelihood (1-5) x Impact (1-5). Low 1-4, Medium 5-9, High 10-15, Critical 16-25. **Inherent** is before controls. **Target residual** assumes the Proposed Control is in place and works. The bands are proposed, not approved.

## Key findings
10 risks: 4 Critical, 5 High, 1 Medium (inherent). Target: 9 Medium, 1 Low.

| Critical risk | System | Inherent | Target | Proposed Control |
|---|---|---|---|---|
| R09 Biased CV ranking | Recruitment screening | 20 | 8 | Bias testing, no automatic rejection |
| R01 Customer data sent to LLM vendor | Support chatbot | 16 | 6 | Processor agreement, masking, transfer ground |
| R07 Genuine payments blocked | Fraud detection | 16 | 6 | Human review and appeal route |
| R10 Applicants not informed | Recruitment screening | 16 | 6 | Applicant notice and review request route |

**Vendor check (hypothetical LLM API):** 19 out of 30, with one must-have not met (PDPL transfer ground). Decision: not approved yet. A missing UAE hosting region is recorded, but the PDPL does not by itself require UAE hosting; it requires a valid basis for the transfer.

## Files

| Deliverable | Contents | View in Browser | Editable Source |
|---|---|---|---|
| **01. AI Inventory & Risk Register** | Method, assumptions, inventory, 10 risks | [View PDF](./01_GulfCart_AI_Inventory_and_Risk_Register.pdf) | [Download .xlsx](./01_GulfCart_AI_Inventory_and_Risk_Register%20(1).xlsx) |
| **02. UAE PDPL & ISO 42001 Gap Assessment** | Gap tables and 30-60-90 day roadmap | [View PDF](./02_UAE_PDPL_and_ISO42001_Gap_Assessment.pdf) | — |
| **03. Third-Party AI Vendor Due Diligence** | 15 questions and a sample assessment | [View PDF](./03_Third_Party_AI_Vendor_Due_Diligence.pdf) | [Download .xlsx](./03_Third_Party_AI_Vendor_Due_Diligence.xlsx) |
| **04. Executive Summary Deck** | 6-slide management summary | [View PDF](./04_Executive_Summary_Deck.pdf) | [Download .pptx](./04_Executive_Summary_Deck.pptx) |

## Limitations
- No interviews, system testing or evidence review. Current-state entries are Unverified Assumptions.
- Scores are judgement; no accuracy or bias results were available.
- PDPL Executive Regulations were not found as of December 2026 (public secondary sources). Re-check before relying on this.
- DIFC, ADGM, sector rules, employment law and non-UAE laws are not assessed.
- ISO control titles are summarised and have not been checked against licensed copies.

**Author:** Jerin Raj T · [LinkedIn](https://www.linkedin.com/in/jerin-raj-grc/)

