# Assessment Checklist — Second-Line Review of an LLM Use Case

*The plain-text version of the [interactive tool](assessment-tool.html). For each control: ask the question, obtain the evidence, then rate — **Effective / Needs improvement / Ineffective / Missing / N/A**. A rating of Effective requires evidence of operating effectiveness (test results, logs, records), not verbal assurance.*


## 1. Model Risk & Validation  ⚑ *key domain*

- [ ] **Hallucination mitigation strategy**
  - *Ask:* How does the system constrain ungrounded output, and how has that constraint been TESTED?
  - *Evidence expected:* Grounding design docs + test results showing citation/answer accuracy rates
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Evaluation benchmarks defined**
  - *Ask:* Is there a golden-question set with expected answers, run before release and on every change?
  - *Evidence expected:* Benchmark suite, baseline scores, regression results
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Response quality scoring**
  - *Ask:* Is output quality measured in production (sampling, scoring, thresholds)?
  - *Evidence expected:* Scoring methodology + recent results
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Drift and anomaly detection**
  - *Ask:* Would the team know if retrieval or answer quality degraded as data or usage changes?
  - *Evidence expected:* Drift metrics, alert thresholds, an example alert
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Model versioning and changelog**
  - *Ask:* Is every model/prompt/config change logged, and can any historical response be attributed to a version?
  - *Evidence expected:* Changelog + version shown in output metadata
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Change approval & rollback plan**
  - *Ask:* Who approves model changes, and has rollback actually been exercised?
  - *Evidence expected:* Approval records; rollback test evidence
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Model card / system documentation**
  - *Ask:* Do users have documentation of intended use, limitations, and known failure modes?
  - *Evidence expected:* Model card accessible to users, not just engineers
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **A/B testing for model changes**
  - *Ask:* When models change, is impact measured before full rollout?
  - *Evidence expected:* A/B or shadow-test results (may be N/A pre-first-change)
  - *Rating:* ____  ·  *Evidence ref:* ____

## 2. Data Risk & Privacy

- [ ] **Sensitive data handling**
  - *Ask:* What data classes can enter prompts, context, or training — and what prevents prohibited classes?
  - *Evidence expected:* Data-flow diagram + DLP/redaction config + test
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Data protection compliance (GDPR/GLBA as applicable)**
  - *Ask:* Has privacy/legal reviewed the data flows for applicable regimes?
  - *Evidence expected:* Privacy review sign-off
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Audit logging**
  - *Ask:* Is there a durable, reviewable log of inputs and outputs sufficient to reconstruct any interaction?
  - *Evidence expected:* Log samples + retention config
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Data retention and deletion**
  - *Ask:* Are retention periods defined for conversations, embeddings, and source data — and deletion demonstrated?
  - *Evidence expected:* Retention schedule + deletion test
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Knowledge-base integrity**
  - *Ask:* Is the corpus traceable to authoritative sources, with tamper/poisoning protection?
  - *Evidence expected:* Ingestion provenance records; integrity checks
  - *Rating:* ____  ·  *Evidence ref:* ____

## 3. Security & Resilience

- [ ] **Prompt injection defenses (direct & indirect)**
  - *Ask:* What stops instructions embedded in user input OR ingested documents from steering the system?
  - *Evidence expected:* Injection test cases and results, incl. adversarial documents
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Jailbreak resistance tested**
  - *Ask:* Has anyone tried to make the system violate its constraints?
  - *Evidence expected:* Jailbreak test log with outcomes
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Red-team exercise performed**
  - *Ask:* Has an adversarial exercise been run by someone other than the builders?
  - *Evidence expected:* Red-team report + remediation tracker
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Content moderation on outputs**
  - *Ask:* Are harmful/inappropriate outputs filtered or flagged before display?
  - *Evidence expected:* Filter config + false-positive/negative review
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Output encoding / XSS protection**
  - *Ask:* Is LLM output sanitized before rendering (it is untrusted content)?
  - *Evidence expected:* Sanitization code/test evidence
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Input validation on AI-facing routes**
  - *Ask:* Are size, type, and format limits enforced on everything reaching the model?
  - *Evidence expected:* Validation rules + negative tests
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Secrets and API keys secured**
  - *Ask:* Are model/API credentials vaulted, rotated, and out of code?
  - *Evidence expected:* Secrets management config; scan results
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Rate limiting & abuse protection**
  - *Ask:* Can a user or bug exhaust the service or budget?
  - *Evidence expected:* Rate-limit config + load test
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Availability & fallback strategy**
  - *Ask:* What happens when the model or a dependency is down — and is the failure mode safe?
  - *Evidence expected:* Documented fallback + outage test/tabletop
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Least-privilege access (IAM)**
  - *Ask:* Do services and users hold only the permissions they need?
  - *Evidence expected:* Permission matrix review
  - *Rating:* ____  ·  *Evidence ref:* ____

## 4. Third-Party & Vendor Risk

- [ ] **Externally sourced model/data due diligence**
  - *Ask:* Was provenance, license, support, and known-weakness review done for external models and datasets (incl. open-source)?
  - *Evidence expected:* Due-diligence record per FHFA AB 2022-03 / FIL-47-2021 expectations
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Vendor dependency & lock-in mitigated**
  - *Ask:* Could the institution exit or switch providers without unacceptable disruption?
  - *Evidence expected:* Portability analysis; tested alternative path
  - *Rating:* ____  ·  *Evidence ref:* ____

## 5. Compliance & Conduct

- [ ] **AI disclosure to users**
  - *Ask:* Do users know they are interacting with AI, where that matters?
  - *Evidence expected:* UI evidence; policy basis
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Copyright & liability safeguards**
  - *Ask:* Is there a position on IP in training data/outputs, and rules for reuse of generated content?
  - *Evidence expected:* Legal review; usage policy
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Transparency obligations (EU AI Act / local equivalents)**
  - *Ask:* If in scope, are classification and transparency duties assessed?
  - *Evidence expected:* Applicability analysis (may be N/A with rationale)
  - *Rating:* ____  ·  *Evidence ref:* ____

## 6. Financial / Cost Controls

- [ ] **Budget caps and spending alerts**
  - *Ask:* Is there a hard ceiling and an alert before it?
  - *Evidence expected:* Billing config; alert test
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Per-request token/usage budgets**
  - *Ask:* Can one request or loop consume unbounded resources?
  - *Evidence expected:* Limit config
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Cost attribution**
  - *Ask:* Can spend be attributed to features/teams for accountability?
  - *Evidence expected:* Cost reporting sample
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Cost-efficiency review**
  - *Ask:* Is model/infra sizing periodically reviewed against need?
  - *Evidence expected:* Review record
  - *Rating:* ____  ·  *Evidence ref:* ____

## 7. Monitoring & Reporting

- [ ] **Latency & error tracking**
  - *Ask:* Are performance and failure modes tracked with thresholds?
  - *Evidence expected:* Dashboards; incident samples
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Usage monitoring**
  - *Ask:* Is usage volume tracked and anomalies investigated?
  - *Evidence expected:* Usage reports; anomaly example
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Escalation of monitoring breaches**
  - *Ask:* When a threshold trips, who is told and what must happen?
  - *Evidence expected:* Runbook + a handled example
  - *Rating:* ____  ·  *Evidence ref:* ____

## 8. Governance & Responsible AI  ⚑ *key domain*

- [ ] **Use-case boundary defined**
  - *Ask:* Is there a written statement of permitted and prohibited uses, and does anything enforce it?
  - *Evidence expected:* Acceptable-use policy signed by BU head
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Human escalation path**
  - *Ask:* Can a user flag a wrong/harmful output, and does the flag reach someone accountable?
  - *Evidence expected:* Escalation route + evidence of flags reviewed
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **User feedback mechanism**
  - *Ask:* Is structured feedback collected and fed into improvement?
  - *Evidence expected:* Feedback data + actions taken
  - *Rating:* ____  ·  *Evidence ref:* ____
- [ ] **Accessibility standards**
  - *Ask:* Does the interface meet applicable accessibility requirements?
  - *Evidence expected:* Accessibility review
  - *Rating:* ____  ·  *Evidence ref:* ____

---
⚑ *Key domains (Model Risk & Validation, Governance & Responsible AI): residual risk cannot be rated Low while any control here is Ineffective or Missing.*

Adapted from [AI-Check](https://github.com/mhmdgazzar/AI-Check) (MIT). Part of the LLM Use-Case Risk Assessment Framework — see [README](README.md) for methodology.
