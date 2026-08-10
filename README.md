# LLM Use-Case Risk Assessment Framework

**A second-line-of-defense framework for assessing business-unit LLM and generative AI use cases at financial institutions.**

Business units are shipping LLM-powered features — RAG chatbots over internal documents, summarization tools, coding assistants. Developer-facing security checklists tell the *first line* what to build. This framework equips the *second line* (independent risk management) to answer a different question:

> **Should this use case go to production, and under what conditions?**

It converts a first-line implementation checklist into an independent risk assessment workflow: intake → inherent risk rating → control adequacy review → residual risk → documented effective challenge.

---

## Who this is for

| Line | Role | Question they ask |
|---|---|---|
| **1st line** | Business unit / developers | "Did we implement the controls?" |
| **2nd line (this framework)** | Independent risk management | "Is the use case within risk appetite? Are controls adequate, evidenced, and tested? What residual risk remains?" |
| **3rd line** | Internal audit | "Is the whole system of governance working?" |

Per the [IIA Three Lines Model (2020)](https://www.theiia.org/globalassets/documents/resources/the-iias-three-lines-model-an-update-of-the-three-lines-of-defense-july-2020/three-lines-model-updated-english.pdf), the second line provides expertise, monitoring, and **challenge** on risk matters — it does not own or operate the controls it assesses.

---

## The methodology

### Step 1 — Intake & inherent risk rating
The business unit describes the use case through a structured intake (data sensitivity, decision autonomy, customer impact, model complexity, third-party dependency, regulatory exposure). Weighted scoring produces an **inherent risk tier (High / Medium / Low)** — the risk *before* considering controls. The tier drives assessment depth: a High-tier use case gets all controls assessed with evidence; a Low-tier one gets a proportionate subset. This mirrors the risk-based, principles-based approach in [FHFA AB 2022-02, Artificial Intelligence/Machine Learning Risk Management](https://www.fhfa.gov/advisory-bulletin/ab-2022-02).

### Step 2 — Control adequacy assessment
39 controls across 8 risk domains (adapted from the open-source [AI-Check](https://github.com/mhmdgazzar/AI-Check) developer checklist — see Attribution). For each control the assessor records:

- **Design effectiveness** — is the control the right one, properly designed?
- **Operating effectiveness** — does evidence show it actually works? (test results, logs, sign-offs — not verbal assurance)
- **Rating** — Effective / Needs Improvement / Ineffective / Missing / N/A, with evidence notes

A checked box is not a control. *Evidence* of a tested control is a control.

### Step 3 — Residual risk & findings
Control ratings are aggregated against the inherent tier to produce a **residual risk rating** and a findings register: each gap gets a severity, a required action, and an owner.

### Step 4 — Effective challenge memo
The assessment concludes in a written memo — the core second-line work product: scope, methodology, inherent rating, key findings, residual rating, and a clear recommendation (*approve / approve with conditions / do not approve*). "Effective challenge" — critical analysis by objective, qualified parties with authority to influence outcomes — is the standard set by [SR 11-7](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) (2011) and carried forward in [SR 26-2](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm), the revised interagency model risk guidance that superseded it in April 2026.

### Step 5 — Ongoing monitoring triggers
Approval is a point-in-time judgment. The memo defines re-assessment triggers: model/version changes, scope expansion, new data sources, drift alerts, incident thresholds.

---

## Risk taxonomy

| # | Domain | Example controls | Primary anchors |
|---|---|---|---|
| 1 | **Model Risk & Validation** | Hallucination mitigation, evaluation benchmarks, drift detection, versioning & rollback, model cards | SR 26-2 (successor to SR 11-7); FHFA AB 2013-07 & AB 2022-03 (model risk); FHFA AB 2022-02 |
| 2 | **Data Risk & Privacy** | Sensitive data handling, retention/deletion, knowledge-base integrity, audit logging | GLBA; GDPR (where applicable); FHFA AB 2022-02 (data risk) |
| 3 | **Security & Resilience** | Prompt injection & jailbreak testing, red-teaming, output encoding, secrets management, rate limiting, fallback | OWASP Top 10 for LLM Applications; NIST AI RMF |
| 4 | **Third-Party & Vendor Risk** | Model-provider dependency, vendor lock-in, external data/technology due diligence | Interagency Guidance on Third-Party Relationships (2023); FDIC FIL-47-2021 |
| 5 | **Compliance & Conduct** | AI disclosure, copyright/liability safeguards, transparency obligations | EU AI Act (where applicable); UDAP considerations |
| 6 | **Financial / Cost Controls** | Budget caps, token budgets, cost attribution | Internal financial controls |
| 7 | **Monitoring & Reporting** | Latency/error tracking, quality scoring, usage monitoring | NIST AI RMF (Measure/Manage); FHFA AB 2022-02 |
| 8 | **Governance & Responsible AI** | Human escalation paths, use-case boundaries, user feedback, accessibility | NIST AI RMF (Govern); NIST AI 600-1 (GenAI Profile); IIA Three Lines Model |

---

## What's in this repo

| File | Purpose |
|---|---|
| [`assessment-tool.html`](assessment-tool.html) | Interactive single-page assessment tool: intake scoring → control review with evidence capture → auto-generated residual risk summary and findings register. No server, no dependencies; state saved in browser local storage. |
| [`worked-example/assessment-filings-rag-chat.md`](worked-example/assessment-filings-rag-chat.md) | Full worked assessment of a realistic use case: a multi-repo RAG chat application over public regulatory filings, built by a first-line analytics team. |
| [`worked-example/effective-challenge-memo.md`](worked-example/effective-challenge-memo.md) | The resulting second-line memo: findings, residual rating, conditions for approval. |
| [`templates/intake-form.md`](templates/intake-form.md) | Blank intake questionnaire. |
| [`templates/effective-challenge-memo-template.md`](templates/effective-challenge-memo-template.md) | Blank memo template. |

**Start with the worked example** — it shows the full arc from an engineer's architecture description to a risk decision.

---

## Design principles

1. **Independence** — the framework assumes the assessor did not build and does not own the system under review.
2. **Evidence over attestation** — every control rating requires an evidence reference; "the team says it's handled" is rated Missing.
3. **Proportionality** — assessment depth scales with inherent risk, consistent with principles-based supervisory guidance.
4. **Challenge in writing** — the output is a memo someone can disagree with, not a dashboard.
5. **Reusability** — generic to any financial institution adopting LLMs; no proprietary content.

---

## Attribution & references

The control library is adapted, with gratitude, from [AI-Check](https://github.com/mhmdgazzar/AI-Check) by Mohamed Gazzar (MIT License) — a developer-facing checklist for AI/LLM integration. This project reframes those implementation items as second-line assessment questions with evidence requirements and effectiveness ratings.

The worked example is a fictionalized composite inspired by open-source SEC-filings RAG architectures; it does not assess any real organization's production system.

**Regulatory & framework references**

- Federal Reserve / OCC / FDIC, [SR 26-2: Revised Guidance on Model Risk Management](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) (2026), superseding [SR 11-7](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) (2011)
- FHFA, [AB 2022-02: Artificial Intelligence/Machine Learning Risk Management](https://www.fhfa.gov/advisory-bulletin/ab-2022-02) (2022, rev. 2025)
- FHFA, AB 2013-07: Model Risk Management Guidance, and AB 2022-03: Supplemental Guidance
- NIST, [AI Risk Management Framework 1.0](https://www.nist.gov/itl/ai-risk-management-framework) and [AI 600-1: Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
- IIA, [The Three Lines Model](https://www.theiia.org/globalassets/documents/resources/the-iias-three-lines-model-an-update-of-the-three-lines-of-defense-july-2020/three-lines-model-updated-english.pdf) (2020)
- OWASP, [Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- FDIC, [FIL-47-2021: Conducting Due Diligence on Financial Technology Companies](https://www.fdic.gov/news/financial-institution-letters/2021/fil21047.html)
- Interagency Guidance on Third-Party Relationships: Risk Management (2023)

---

## Disclaimer

Independent educational project demonstrating second-line assessment methodology. Not affiliated with, endorsed by, or representative of any regulator or financial institution. Not legal or compliance advice.

## License

MIT — see [LICENSE](LICENSE).
