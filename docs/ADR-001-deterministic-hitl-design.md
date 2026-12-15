# ADR-001: Separating Probabilistic LLM Extraction from Deterministic Governance & HITL Routing

* Status: Accepted
* Date: December 2026
* Author: Dheeraj Ravi (Enterprise AI & Data Solutions Consultant)
* Domain: Regulated Document Verification (Telecom/FCC BEAD, Municipal Zoning, Financial Compliance)

---

## 1. Context & Problem Statement
Unstructured regulatory filings (municipal zoning notices, broadband eligibility claims, compliance attestations) contain inconsistent formatting, ambiguous legal edge cases, and occasional adversarial text. Purely rule-based regex pipelines break on unstructured prose, while purely autonomous LLM agents suffer from silent hallucinations, non-deterministic policy enforcement, and prompt-injection exposure—making them unacceptable for audited enterprise workflows.

## 2. Architectural Decision
We split the workflow into **two strictly decoupled layers**:
1. Bounded Probabilistic Layer (Gemini + Structured Output Parser):** Restricted solely to structured entity extraction, verbatim evidence quotation, and ambiguity scoring at `temperature = 0`. Raw applicant text is fenced inside `<unstructured_filing>` tags with explicit OWASP Agentic (`ASI01` / `ASI02`) system guardrails.
2. Deterministic Verification & Governance Layer (JavaScript Code Node + Conditional HITL Gate):** Executes hard cross-checks against authoritative ground-truth FCC/municipal records, enforces policy thresholds (`confidence >= 0.85`, zero contradictions, zero PII, zero unresolved zoning overlays), and triggers a blocking Human-in-the-Loop (HITL) email approval gate whenever any rule fails. **The LLM never controls the approval gate.**

## 3. Alternatives Considered

| Option | Pros | Cons | Verdict |
 A. Single Autonomous AI Agent (LLM decides Approve/Reject) | Fast to prototype; fewer nodes | Non-deterministic decisions; vulnerable to prompt injection (`ASI01`); fails enterprise auditability | Rejected |
| B. Manual Human Review Only | High compliance comfort | Bottlenecked at scale; high operational cost per record | Rejected |
| C. Hybrid: Bounded LLM Extraction + Deterministic Code Gate + Selective HITL (Chosen) | Automates routine clean filings while guaranteeing 100% deterministic catch rate on known contradictions and full audit trails | Requires maintaining explicit policy rules and a lightweight human review queue | Accepted |

## 4. Resilience, FinOps & Production Scaling Path
* Fail-Safe Guardrails: Defensive JSON fence-stripping and conservative fallback defaults ensure that malformed model outputs, missing zoning codes, or parser errors route safely to `HITL_REVIEW` rather than silently auto-approving.
* FinOps Cost Control: Using a fast Flash-tier model strictly for single-pass structured extraction (instead of multi-turn agent loops) keeps token consumption predictable and low-cost per 1,000 filings while maintaining accuracy through deterministic verification.
* Enterprise Upgrade Path (Phase 2):
  * Replace Google Sheets with GCP BigQuery (immutable partitioned audit sink) and BigQuery GIS / PostGIS exposed via a Model Context Protocol (MCP) server.
  * Add an automated Golden Evaluation Harness (15–20 adversarial test cases) to regression-test prompt or model changes before production rollout.
  * Emit structured execution traces and token-cost telemetry to Langfuse or Cloud Logging.
