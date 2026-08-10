# LLM Use-Case Intake Form

*Completed by the business unit (first line). Reviewed by independent risk management (second line). All answers must be accurate as of the submission date; material changes after submission require re-intake.*

## A. Use-case identification

| Field | Response |
|---|---|
| Use-case name | |
| Business unit / owner | |
| Executive sponsor | |
| Date submitted | |
| Target go-live date | |
| Status (concept / pilot / production) | |

## B. Description

**B1. What does the system do?** (plain language, 3–5 sentences)

**B2. Who are the users?** (internal staff / external customers / both; approximate volume)

**B3. What decisions or actions does the output influence?**

**B4. Architecture summary** — models used (name + version), hosting (local / cloud API), data flow, key components. Attach diagram.

## C. Inherent risk factors

*Answer before considering any controls.*

| # | Question | Response |
|---|---|---|
| C1 | What is the most sensitive data category the system touches? (public / internal / confidential / NPI-PII) | |
| C2 | What is the degree of autonomy? (human makes decision with AI input / human reviews every output / AI acts with spot-check / AI acts autonomously) | |
| C3 | Could an incorrect output directly affect a customer, counterparty, or financial position? How? | |
| C4 | Is the model third-party? Which provider, and what data leaves the institution's environment? | |
| C5 | What is the financial materiality of the process the system supports? | |
| C6 | What regulations plausibly apply? (privacy, fair lending, UDAP, recordkeeping, other) | |
| C7 | How explainable are the outputs? Can the business unit trace why an answer was produced? | |
| C8 | Is this a novel capability for the institution, or an extension of an assessed one? | |
| C9 | What happens if the system is unavailable for 24 hours? | |
| C10 | Are outputs stored, and do they enter any system of record? | |

## D. Existing controls (self-reported)

**D1. What testing has been performed?** (link to results — evaluation benchmarks, red-team reports, UAT)

**D2. What monitoring exists in production?** (dashboards, alerts, thresholds)

**D3. Who can approve model or prompt changes, and how are changes logged?**

**D4. What is the human escalation path when the system produces a wrong or harmful output?**

## E. Attestation

> I attest the information above is complete and accurate, and I understand the second-line assessment relies on it.

| Name | Role | Signature | Date |
|---|---|---|---|
| | | | |
