# Project 6: AI Governance Assessment

## Overview
An AI governance assessment for Northbeam Analytics, a fictional 50-person remote B2B SaaS startup on AWS. Northbeam is adopting AI in two ways: staff use AI tools in their work, and the product includes an AI feature that handles customer data. This project inventories that AI use, scores the risks, defines policy rules, and maps the gaps to ISO/IEC 42001 and the NIST AI Risk Management Framework.

## What I did
- Built an inventory of four AI uses: public AI chatbots, an AI coding assistant, a product AI feature that uses an outside model, and an AI meeting notetaker
- Scored four AI risks using the same likelihood x impact method as my Project 1 risk assessment
- Drafted the key rules of an AI Acceptable Use Policy (approved tools only, customer data only in tools with a signed data agreement, announced consent for the notetaker)
- Mapped nine gaps to ISO/IEC 42001 Annex A controls and NIST AI RMF functions (Govern, Map, Measure, Manage)

## Results
- 2 Critical risks (staff pasting customer data into public chatbots; customer data going to an outside model in the product feature), 1 High, 1 Medium
- 9 ISO/IEC 42001 controls reviewed: 0 implemented, 3 partially implemented, 6 not implemented
- Recommended order of work: publish the AI policy, sign a data agreement with the model provider, name an AI owner, run an impact assessment and accuracy tests on the AI feature, then add customer notice of AI use

## Files
- Northbeam_AI_Governance.xlsx: AI inventory, risk register, framework mapping, summary and method notes
- Northbeam_AI_Governance_Report.pdf: two-page report

## Notes
Northbeam is a fictional company and all data is simulated. Scores and policy decisions are my own. NIST AI RMF is mapped at the function level, not by individual subcategory. EU AI Act duties apply only if a company serves EU customers; confirm current dates before relying on them.

## Skills demonstrated
AI risk assessment, AI policy writing, ISO/IEC 42001, NIST AI RMF, gap analysis, third-party and data risk, prioritized remediation planning
