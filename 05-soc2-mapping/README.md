# Project 5: SOC 2 Control Mapping

## Overview
A readiness mapping of Northbeam Analytics, a fictional 50-person remote B2B SaaS startup on AWS, against the SOC 2 Trust Services Criteria. Scope: Security, Availability and Confidentiality.

## What I did
- Mapped 14 key criteria (CC3.2, CC5.3, CC6.1, CC6.2, CC6.3, CC6.8, CC7.2, CC7.4, CC8.1, CC9.2, A1.2, A1.3, C1.1, C1.2)
- For each, recorded the current Northbeam control, the evidence an auditor would request, a readiness rating and the gap
- Linked each criterion back to my earlier projects (risk assessment, policy, gap analysis, vendor assessment)

## Results
- 0 Ready, 6 Partially ready, 8 Not ready
- Largest barriers: access control (CC6.1-6.3), malware protection (CC6.8), monitoring (CC7.2) and recovery testing (A1.3)
- Recommended order of work: enforce MFA and role-based access, deploy EDR and logging, write core policies, test a database restore, classify data and set disposal rules

## Files
- Northbeam_SOC2_Control_Mapping.xlsx: full mapping table, summary chart and method notes
- Northbeam_SOC2_Mapping_Report.pdf: one-page report

## Notes
Northbeam is a fictional company and the data is simulated. This is a readiness mapping, not an audit; real SOC 2 audits are performed by licensed CPA firms. The CC8.1 rating is an assumption.

## Skills demonstrated
SOC 2 Trust Services Criteria, control mapping, audit evidence, readiness assessment, remediation prioritization
