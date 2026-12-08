# Kurtis Bradley | IT & AI Project Manager · GRC & AI Governance Architect

Bridging **Agile/IT delivery** and **enterprise Governance, Risk & Compliance (GRC)** by building governed, auditable AI workflows with deterministic guardrails, privacy sanitization, and human-in-the-loop accountability.

---

### Core Competencies & Frameworks
* **IT & AI Project Management:** Hybrid Agile / SDLC Governance, AI Definition of Done (DoD), Change Advisory Board (CAB) Release Gates, SLA Incident Triage, LLM Evaluation & Drift Controls.
* **Governance, Risk & Compliance (GRC):** NIST AI RMF 1.0, ISO/IEC 42001:2023 (AIMS), EU AI Act, OWASP Top 10 for LLMs, HIPAA Security & Privacy Rules (45 CFR Part 164), HITRUST CSF, NIST SP 800-53, NIST OSCAL v1.1.2, SOC 2 (TSC), ISO/IEC 27001:2022, NIST CSF 2.0, GDPR, PCI-DSS v4.0.
* **GRC Engineering & Technical Stack:** Python, Google Gemini API (Structured Outputs), Pydantic Schema Validation, Terraform (IaC), Open Policy Agent (OPA / Rego / Conftest), Checkov, GitHub Actions CI/CD Gates, Pandas, `ipywidgets`, Regex Sanitization, Audit Logging.


---

### Track 1: IT & AI Project Management Portfolio
*End-to-end delivery workflows demonstrating scope control, production readiness gates, and operational SLA reliability.*

| Project Repository | Problem Solved | Key Guardrails & Delivery Controls |
| :--- | :--- | :--- |
| **[Governed AI Meeting-to-Action Tracker](https://github.com/kurtisbradley254-dot/Governed-Ai-Meeting-Tracker)** | Converts unstructured meeting transcripts into validated project action items without leaking sensitive data or guessing owners. | Pre-call regex PII redaction, API 503 retry/fallback, strict Pydantic JSON schemas, confidence routing (`<0.80`), and HITL approval logging. |
| **[AI Feature Readiness & Change-Impact Gatekeeper](https://github.com/kurtisbradley254-dot/AI-Feature-Readiness-Gatekeeper)** | Evaluates AI release tickets against production Definition of Done (DoD) standards prior to sprint deployment. | Credential/IP sanitization, deterministic `NO_GO` hard-blocks when eval benchmarks, rollback plans, or token spend caps are missing, and CAB sign-off logs. |
| **[IT Incident Post-Mortem & Sprint Blocker Triage](https://github.com/kurtisbradley254-dot/IT-Incident-Sprint-Blocker-Triage)** | Triages live IT incident logs and sprint blockers to prevent SLA breaches and infrastructure secret exposure. | Secret/token/IP scrubbing, deterministic `Sev-1/Sev-2` on-call paging escalation, low-confidence backlog routing, and owner override audit trails. |

---

### Track 2: Governance, Risk & Compliance (GRC) Portfolio
*Evidence-grounded compliance engines enforcing zero-hallucination citations, Safe Harbor PHI redaction, and multi-framework control mapping.*

| Project Repository | Target Frameworks | Key Guardrails & Assurance Controls |
| :--- | :--- | :--- |
| **[HIPAA & HITRUST PHI Sanitizer + BAA Auditor](https://github.com/kurtisbradley254-dot/HIPAA-PHI-Sanitizer-BAA-Auditor)** | **HIPAA (45 CFR Part 164)**, **NIST SP 800-66**, **HITRUST CSF** | Automated Safe Harbor PHI de-identification (SSN, MRN, DOB, IP, contact info), zero-trust BAA and encryption hard-stops, and Privacy Officer remediation logs. |
| **[AI Governance & Shadow AI Risk Assessor](https://github.com/kurtisbradley254-dot/AI-Governance-Shadow-AI-Assessor)** | **NIST AI RMF 1.0**, **ISO/IEC 42001**, **EU AI Act**, **OWASP LLM Top 10** | Prompt-injection neutralization (`OWASP LLM01`), EU AI Act high-risk tiering, hard-stops on unapproved PII/training retention, and Governance Committee registers. |
| **[Multi-Framework GRC Control Cross-Walk & Gap Analyzer](https://github.com/kurtisbradley254-dot/Multi-Framework-GRC-Control-Crosswalk)** | **SOC 2 TSC**, **ISO/IEC 27001:2022**, **NIST CSF 2.0**, **NIST 800-53**, **GDPR**, **PCI-DSS** | Cloud ARN/IP sanitization, verbatim evidence-only citation gate (zero inferred compliance), automated POA&M gap classification, and auditor sign-off exports. |
| **[Security Baseline & Vulnerability Compliance Auditor](https://github.com/kurtisbradley254-dot/Security-Baseline-Vulnerability-Compliance-Auditor)** | **NIST SP 800-53, CIS Controls v8, SOC 2, CompTIA Security+** | Ordered ARN/IP sanitization, structural IAM wildcard & public SSH/RDP (`0.0.0.0/0`, `::/0`) hard-stops, CVSS >= 9.0 & legacy TLS gates, and POA&M sign-off exports. |
| **[HIPAA Telehealth Compliance Pipeline](https://github.com/kurtisbradley254-dot/hipaa-telehealth-compliance-pipeline)** |**HIPAA Security Rule (45 CFR Part 164), NIST OSCAL v1.1.2**| Customer-managed KMS CMK rotation, TLS-only S3 Object Lock vault, Open Policy Agent (`Conftest`/Rego) fail-closed PR gates blocking wildcard IAM (`:*`), and GitHub Actions SARIF evidence artifacts. |


---

### Architectural Design Philosophy
Every workflow in this portfolio separates **probabilistic AI reasoning** (extracting, classifying, and cross-walking unstructured text) from **deterministic governance controls** (pre-call redaction, strict schema enforcement, hard-stop policy gates, and human-in-the-loop audit logs).
