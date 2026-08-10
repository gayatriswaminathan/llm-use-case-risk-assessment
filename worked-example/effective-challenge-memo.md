# Second-Line Risk Assessment — Effective Challenge Memo

| | |
|---|---|
| **Use case** | FilingsChat — RAG chat application over public regulatory filings |
| **Business unit** | Research & Analytics |
| **Assessor (second line)** | Operational Risk Management — AI/Model Risk |
| **Assessment period** | July 20 – August 8, 2026 |
| **Memo date** | August 10, 2026 |
| **Recommendation** | **Approve with conditions** |

*Fictional worked example — see [assessment detail](assessment-filings-rag-chat.md).*

## 1. Scope and objective

Independent second-line assessment of FilingsChat prior to production rollout to ~60 research analysts. Scope: the full pipeline (ingest, indexing, retrieval, generation, UI) and its governance. Out of scope: the institution's general infrastructure controls, assessed separately.

## 2. Methodology

Assessment per the LLM Use-Case Risk Assessment Framework v1.0: intake review, architecture walkthrough with the engineering lead, repository and configuration inspection, network egress review, and evidence testing of self-reported controls. 39 controls assessed; 3 rated N/A with rationale documented.

## 3. Inherent risk rating

**MEDIUM-HIGH.** Public-data corpus and human-in-the-loop design reduce risk; client-facing downstream use of outputs, black-box generation, and institutional novelty of generative AI raise it.

## 4. Control assessment summary

| Domain | Assessed | Effective | Needs improvement | Ineffective/Missing |
|---|---|---|---|---|
| Model Risk & Validation | 8 | 0 | 4 | 3 (1 N/A) |
| Data Risk & Privacy | 5 | 2 | 2 | 0 (1 N/A) |
| Security & Resilience | 8 | 1 | 5 | 2 |
| Third-Party & Vendor | 2 | 1 | 1 | 0 |
| Compliance & Conduct | 3 | 1 | 1 | 1 |
| Financial / Cost | 4 | 1 | 1 | 0 (2 N/A — local hosting caps marginal cost) |
| Monitoring & Reporting | 4 | 2 | 1 | 1 |
| Governance & Responsible AI | 4 | 0 | 1 | 3 |

The engineering foundation is credibly strong. The gaps concentrate in validation, use-case governance, and change control — the domains that determine whether a well-built system is *safely used*.

## 5. Key findings

| # | Severity | Finding | Required action | Due |
|---|---|---|---|---|
| F1 | **High** | No evaluation harness; citation accuracy never tested | Build golden-question set with expected citations; establish accuracy baseline; run on every model/chunking change | Before client-facing use |
| F2 | **High** | No use-case boundary or acceptable-use policy | One-page policy: permitted uses, prohibited uses, mandatory human review before any output informs client materials | Before go-live |
| F3 | Medium | No model-change governance | Approval gate + changelog for generation/embedding model changes; regression run (per F1) required | 60 days |
| F4 | Medium | No durable query/answer audit log | Server-side logging with retention schedule | 60 days |
| F5 | Medium | Indirect prompt-injection surface untested | Add adversarial ingestion tests; document results | 90 days |
| F6 | Medium | No escalation/feedback path for wrong answers | In-UI flag button routed to engineering; monthly review of flags by first line | 60 days |
| F7–F8 | Low | External-model due diligence; retention, IAM, sanitization, accessibility | Track to closure | Normal course |

## 6. Residual risk rating

**MEDIUM**, conditional. For internal research use with mandatory human review, residual risk is within appetite. For any client-facing use before F1 and F2 close, residual risk is **HIGH** and outside appetite.

## 7. Recommendation and conditions

**Approve with conditions:**

1. Go-live restricted to internal research use; outputs may not be included in client-facing materials until F1 and F2 are closed and verified by second line.
2. F2 policy signed by the business unit head before go-live.
3. F3–F6 remediated within stated timelines; monthly status to ORM.

## 8. Re-assessment triggers

This assessment is void upon: change of generation or embedding model; expansion of the corpus beyond public filings; any external-user access; automation of any downstream decision; two or more analyst-flagged material errors in a month; or 12 months elapsed.

## 9. Effective challenge statement

This assessment was performed independently of the developing team, with full access to repositories, configuration, and personnel. Challenge was raised on the sufficiency of citation grounding as a hallucination control; the first line initially considered the grounding design sufficient without a test harness. Following discussion of operating-effectiveness requirements under model-risk effective-challenge principles (SR 26-2, formerly SR 11-7), the first line accepted F1 and committed to the evaluation harness on its existing roadmap, accelerated. No unresolved disagreements remain; escalation was not required.

---
*Assessor: ______________________  Date: ________*

*Business unit acknowledgment: ______________________  Date: ________*
