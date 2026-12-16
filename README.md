# RegVerify HITL — Governed AI Verification & Human-in-the-Loop Audit Pipeline

**Production Reference Architecture:** Separating probabilistic LLM extraction from deterministic policy verification, prompt-injection defense, and Human-in-the-Loop (HITL) escalation for regulated data workflows.

[![Architecture](https://img.shields.io/badge/Pattern-80%2F20%20Governed%20AI-blue)](#architecture-overview)
[![Governance](https://img.shields.io/badge/Controls-OWASP%20Agentic%202026%20%7C%20EU%20AI%20Act-green)](#security--governance-controls)
[![Stack](https://img.shields.io/badge/Stack-n8n%20%7C%20Gemini%20%7C%20Deterministic%20Router%20%7C%20Audit%20Log-orange)](#repository-structure)

---

## The Enterprise Problem
Organizations in telecom, financial services, and regulatory compliance are racing to automate document review with LLMs. However, letting an LLM both **extract unstructured claims** and **approve its own decision** introduces a silent failure mode: when an applicant filing contradicts authoritative federal records—or embeds a prompt injection inside raw text—naive prompts fail quietly. In regulated domains, even a low silent-error rate breaks executive trust and stalls production rollouts.

## Architectural Solution
**RegVerify HITL** enforces strict separation of concerns across four stages:
1. **Probabilistic Extraction (Bounded):** Gemini extracts municipal zoning and US FCC/BEAD broadband claims under a strict JSON Schema (`temperature = 0`), citing verbatim evidence quotes and scoring source ambiguity.
2. **Untrusted Data Isolation:** Raw filing text is fenced inside `<unstructured_filing>` tags with explicit OWASP Agentic (`ASI01`/`ASI02`) system guardrails preventing embedded instructions from altering outputs.
3. **Deterministic Verification (Code Gate):** A dedicated deterministic code node cross-checks extracted claims against ground-truth FCC reference data, validates zoning codes, enforces a `>= 0.85` confidence floor, and checks overlay/PII flags. **The LLM never controls the approval gate.**
4. **Fail-Safe HITL Routing & Immutable Audit:** Clean matches auto-approve; contradictions, low-confidence extractions, PII detections, or zoning overlays pause in a **Human-in-the-Loop (HITL)** email approval gate before logging a traceable `AUD-XXXXXXXX` audit record.

---

## Architecture Overview

```mermaid
flowchart LR
    A[n8n Form Trigger<br/>Unstructured Filing] --> B[Ground-Truth Lookup<br/>FCC / Municipal Reference DB]
    B --> C[Basic LLM Chain<br/>Gemini + Strict JSON Schema<br/>Temp 0 + Evidence Quotes]
    C --> D[Deterministic Policy Engine<br/>FCC Cross-Check • Zone Check<br/>Confidence >= 0.85 • PII & Overlay Gates]
    D --> E{Route Decision}
    E -->|AUTO_APPROVE| F[(Immutable Audit Log<br/>Sheets / GCP BigQuery)]
    E -->|HITL_REVIEW| G[Human-in-the-Loop Email Gate<br/>Approve Override / Reject Filing]
    G --> F
```
## Author
**Dheeraj Ravi** — Enterprise AI & Data Solutions Consultant | [LinkedIn](https://www.linkedin.com/in/dheerajravi995)
