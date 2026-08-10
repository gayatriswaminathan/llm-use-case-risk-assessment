# Worked Example — Second-Line Assessment of "FilingsChat"

*This is a fictionalized composite use case, representative of open-source RAG architectures for querying public regulatory filings. It does not describe any real organization's system.*

## The use case as presented by the first line

The Research & Analytics team at a mid-size financial institution has built **FilingsChat**, a retrieval-augmented generation (RAG) application that lets analysts ask natural-language questions over public company filings (10-K, 10-Q) and receive answers with citations linking to source documents.

Architecture, as described in the team's own documentation:

- **Ingest** — a crawler downloads filings from the public regulator's API, stores metadata in MongoDB, writes documents to disk, and publishes events to Kafka
- **Index** — Kafka consumers parse, chunk, and embed filings (open-source embedding model) into two vector stores (pgvector with hybrid BM25 search, and Qdrant)
- **Chat** — a FastAPI app runs the RAG loop: embed query → retrieve top-K chunks → generate an answer with a locally-hosted open-source LLM (~30B parameters) → return answer with inline citations
- **Deployment** — Docker Compose; the LLM runs locally, so no document content or queries leave the institution's environment
- The team's roadmap lists "evaluation harness" and "citation-accuracy observability" as future work

Intended users: ~60 internal research analysts. Outputs inform (but do not automate) investment research and client-facing commentary.

---

## Step 1 — Inherent risk rating

| Factor | Observation | Direction |
|---|---|---|
| Data sensitivity | Public filings only; no NPI/PII in the corpus. Analyst *queries* may reveal research intent (confidential) | ↓ / ↔ |
| Autonomy | Human analyst always in the loop; no automated decisions | ↓ |
| Customer/financial impact | Outputs feed investment research and client commentary — an uncaught hallucination could propagate into client-facing material | ↑ |
| Model complexity & explainability | 30B-parameter open-source LLM; generation step is a black box even though retrieval is traceable | ↑ |
| Third-party dependency | Low at runtime (local hosting) but the model itself is an externally sourced technology with no vendor support contract | ↔ / ↑ |
| Regulatory exposure | Research communications standards; recordkeeping if outputs enter client materials | ↑ |
| Novelty | First generative AI system assessed at this institution | ↑ |

**Inherent risk: MEDIUM-HIGH.** The corpus being public data lowers data risk substantially, but the combination of client-facing downstream use, black-box generation, and institutional novelty keeps the rating above Medium. Assessment depth: full control library.

---

## Step 2 — Control assessment (selected highlights)

Ratings: **E** Effective · **NI** Needs Improvement · **IN** Ineffective · **M** Missing · **N/A** Not applicable

### Domain 1 — Model Risk & Validation

| Control | Rating | Evidence & assessment notes |
|---|---|---|
| Hallucination mitigation strategy | **NI** | Grounding design is sound: answers must cite retrieved chunks; "no retrieval, no answer" rule in the system prompt. However, *no testing exists* of whether citations actually support the generated statements. A design-effective control with unproven operating effectiveness. |
| Evaluation benchmarks defined | **M** | The team's own roadmap lists an evaluation harness as future work. No golden-question set, no accuracy baseline, no regression testing when models or chunk sizes change. **This is the anchor finding (F1).** |
| Response quality scoring | **M** | No production scoring of answer quality; no sampling program. |
| Model versioning and changelog | **NI** | Model name/version is configurable and displayed per response (good), but nothing prevents or logs an engineer swapping the generation model; no approval gate for model changes. |
| Rollback plan documented and tested | **NI** | Docker images are versioned so rollback is *possible*; no documented, tested procedure. |
| Drift and anomaly detection | **M** | No monitoring of retrieval or answer-quality drift as the corpus grows. |
| Model card / system documentation | **NI** | Architecture documentation is strong (diagrams, repo READMEs). No model card covering intended use, limitations, and known failure modes for *users*. |
| A/B testing framework | **N/A** | Acceptable at current maturity; becomes relevant if model changes begin. |

### Domain 2 — Data Risk & Privacy

| Control | Rating | Evidence & assessment notes |
|---|---|---|
| Sensitive data handling | **E** | Corpus is public data; local LLM means queries never leave the environment. Verified via architecture walkthrough and network egress review. |
| Audit logging | **NI** | Per-turn metadata (model, latency, vector store) is displayed but conversation logs are session-cookie based; no durable, reviewable log of what analysts asked and what the system answered. Matters if outputs inform client commentary. |
| Data retention and deletion | **NI** | No stated retention policy for conversations or the filing corpus. |
| Knowledge-base integrity | **E** | Idempotent ingestion keyed on accession number; source documents traceable to the regulator's site. |
| GDPR / data protection | **N/A** | No personal data in scope; confirm if user-level query logging is introduced. |

### Domain 3 — Security & Resilience

| Control | Rating | Evidence & assessment notes |
|---|---|---|
| Prompt injection defenses | **NI** | Filings are third-party documents ingested into the context window — indirect prompt injection is plausible (adversarial text in a filing could steer answers). No filtering or testing for this vector. |
| Jailbreak resistance tested / red-teaming | **M** | No adversarial testing performed. Lower urgency for an internal tool, but required before any output reaches clients. |
| Input validation; XSS on outputs | **NI** | LLM output is rendered in a web UI; sanitization not evidenced. |
| API keys and secrets secured | **E** | Local stack; secrets via environment configuration; no cloud LLM keys to leak. |
| Rate limiting / availability & fallback | **NI** | Single local LLM host is a single point of failure; acceptable for an internal research tool, but undocumented. |
| Least-privilege IAM | **NI** | Compose stack runs with broad defaults; database credentials shared across services. |

### Domain 4 — Third-Party & Vendor Risk

| Control | Rating | Evidence & assessment notes |
|---|---|---|
| Externally sourced model due diligence | **NI** | Open-source model weights adopted without documented evaluation of provenance, license terms, or known weaknesses — FHFA AB 2022-03 treats externally sourced technologies as requiring due diligence even absent a vendor contract. |
| Vendor lock-in mitigated | **E** | Dual vector backends and swappable models demonstrate genuine portability. |

### Domains 5–8 — Compliance, Cost, Monitoring, Governance (summary)

| Control | Rating | Notes |
|---|---|---|
| AI disclosure to users | **E** | Users are analysts who know they're using an AI tool; model shown per response. |
| Copyright/liability safeguards | **NI** | Public filings are fine to ingest; policy needed for whether AI-derived text may be pasted into client materials without review. |
| Cost controls (budget caps, token budgets) | **N/A** / **E** | Local hosting caps marginal cost; hardware utilization monitoring is a nice-to-have. |
| Latency/error tracking | **E** | Per-turn retrieval and generation timing surfaced in UI. |
| Token usage monitoring | **NI** | Displayed but not aggregated or alerted. |
| Human escalation path | **M** | No defined route for an analyst to report a materially wrong answer, and no feedback loop to the engineering team. |
| User feedback mechanism | **M** | None. |
| Use-case boundary definition | **M** | Nothing prevents scope creep from "research aid" to "source for client-facing numbers." No policy states what the tool may and may not be used for. **(F2)** |
| Accessibility | **NI** | Not evaluated by the team. |

---

## Step 3 — Findings register

| # | Severity | Finding | Why it matters |
|---|---|---|---|
| **F1** | **High** | No evaluation harness or citation-accuracy testing for a system whose core value claim is "grounded, cited answers." | The control the whole design leans on (citations) has never been tested for operating effectiveness. An answer can cite a real document yet misstate it. Must be remediated before outputs may inform client-facing material. |
| **F2** | **High** | No documented use-case boundary or acceptable-use policy; no human-review requirement before outputs reach client commentary. | The highest-impact failure path is not technical — it is an unreviewed hallucination propagating into client materials. A one-page policy plus mandatory review closes it cheaply. |
| **F3** | **Medium** | No model-change governance: any engineer can swap the generation model with no approval, logging, or regression test. | Combined with F1 (no benchmarks), a model swap could silently degrade accuracy. |
| **F4** | **Medium** | No durable audit log of queries and answers. | Without it, the institution cannot reconstruct what the system told an analyst — a problem if an output is later challenged. |
| **F5** | **Medium** | Indirect prompt-injection surface (adversarial content in ingested filings) untested. | Known LLM-specific attack vector (OWASP LLM01) with no compensating detection. |
| **F6** | **Medium** | No human escalation or feedback mechanism for wrong answers. | The users are the best drift detectors the system has; their observations currently evaporate. |
| **F7** | **Low** | Externally sourced model lacks documented due diligence (provenance, license, known limitations). | Documentation exercise; aligns with supervisory expectations for external technologies. |
| **F8** | **Low** | Retention policy, IAM hardening, output sanitization, accessibility review outstanding. | Standard hygiene; track to closure in normal course. |

**Note the pattern:** the first line's engineering is strong — event-driven design, idempotent ingestion, local privacy, citation grounding. The material gaps are exactly the ones an engineering roadmap deprioritizes: *proving* the system works (F1), *bounding* how it's used (F2), and *governing* change (F3). This is why independent second-line review exists.

## Step 4 — Residual risk

**MEDIUM** — conditional on remediation of F1 and F2 before any client-facing use. As an internal research aid with mandatory human review, residual risk is acceptable; without F1/F2 remediation, residual risk for client-facing use is **High** and outside appetite.

→ See the [effective challenge memo](effective-challenge-memo.md) for the formal recommendation, conditions, and re-assessment triggers.
