<div align="center">

# XeleronAI — Medical Document Generation Assistant

### *Hexagonal Modular Monolith · Applied Generative AI & OCR · Human-in-the-Loop Clinical Drafting*

<p>
  <img src="https://img.shields.io/badge/Internship_Project_2026-0A1F44?style=flat-square&logo=fastapi&logoColor=38BDF8" alt="Internship Project 2026" />
  <img src="https://img.shields.io/badge/Python_3.12_%C2%B7_FastAPI-0E2A5C?style=flat-square&logo=python&logoColor=38BDF8" alt="Python FastAPI" />
  <img src="https://img.shields.io/badge/Keycloak_26_OIDC%2BTOTP-0E2A5C?style=flat-square&logo=keycloak&logoColor=38BDF8" alt="Keycloak OIDC TOTP" />
  <img src="https://img.shields.io/badge/OCR_%2B_LLM_%2B_Provenance-163A73?style=flat-square&logo=googlegemini&logoColor=BAE6FD" alt="OCR LLM Provenance" />
  <img src="https://img.shields.io/badge/Public_Showcase-EEF6FF?style=flat-square&logo=github&logoColor=0A1F44" alt="Public Showcase" />
</p>

<sub>Public architecture & domain showcase repository · Full source code is maintained privately · Synthetic data MVP only (not for live clinical use).</sub>

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/ouissal-jouhari/ouissal-jouhari/main/assets/svg/divider.svg" alt="" width="100%" />
</p>

## 1. Domain Context & The Healthcare Need

Clinicians spend a significant portion of their workday translating unstructured consultation notes and administrative superbills (PDFs, scans, ICD-10 diagnostic codes) into formal medical documents. This documentation burden directly reduces time available for patient care and increases clinician fatigue.

However, bringing Generative AI into healthcare introduces strict engineering and safety requirements:
* **Zero blind automation:** AI must assist with **drafting**, never bypass mandatory **human clinical review and approval**.
* **Hallucination control & traceability:** Every generated claim must be anchored to source inputs with an auditable **provenance trail**.
* **Strong identity, data governance & observability:** Sensitive workflows demand MFA/OIDC authentication, immutable version history, controlled retention/purge, and append-only audit logs.

---

## 2. How Applied AI & Clean Architecture Solve This Need

**XeleronAI** combines **Hexagonal Clean Architecture** with **bounded, verifiable AI pipelines**:

* **Automated Superbill Extraction (OCR + Deterministic Parsing):** Extracts structured data from PDF text layers or scanned images via **Docling / Tesseract OCR**, validated deterministically against the **ICD-10-CM FY2026** reference table.
* **Grounded LLM Draft Generation with Citation Anchoring:** Generates structured draft clinical documents from YAML templates and consultation notes (via Gemini or interchangeable local Ollama profile), enforcing strict output validation and source citation anchoring.
* **Human-in-the-Loop Governance Workflow:** Clinicians inspect immutable draft versions, edit, reject, regenerate, roll back, and explicitly approve before exporting both the **clinical PDF** and a separate **provenance report**.
* **Clean Ports & Adapters Architecture:** Pure domain rules (`backend/app/domain`) are fully isolated from external providers through explicit contracts (`OcrProvider`, `LlmProvider`, `IdentityProvider`, `DocumentExporter`), making AI models and infrastructure interchangeable without touching business logic.

<p align="center">
  <img src="https://raw.githubusercontent.com/ouissal-jouhari/ouissal-jouhari/main/assets/svg/divider.svg" alt="" width="100%" />
</p>

## 3. System Architecture

```mermaid
flowchart TB
    U["Clinician<br/>Web Browser (OIDC PKCE + TOTP)"] -->|HTTPS / TLS| C["Caddy Reverse Proxy<br/>TLS · Security Headers"]
    C --> FE["React + TypeScript + Vite UI"]
    C --> API["FastAPI REST API<br/>Hexagonal Modular Monolith"]

    subgraph CORE["Clean Architecture Core"]
        DOM["Domain Rules & Immutable Versioning"]
        PORTS["Ports: OcrProvider · LlmProvider · IdentityProvider · Exporter"]
    end

    API --> CORE
    CORE --> DB[("PostgreSQL 16<br/>Consultations · Versions · Append-Only Audit")]
    CORE --> KC["Keycloak 26<br/>OIDC PKCE · Mandatory TOTP · RBAC"]
    CORE --> AI["Interchangeable AI & Document Adapters<br/>Docling / Tesseract OCR · Gemini / Ollama · WeasyPrint PDF"]
    MON["Observability Stack<br/>structlog · Prometheus · Grafana"] -.- API
```

### End-to-End Clinical Workflow

| Step | Capability | Safeguard |
| :--- | :--- | :--- |
| **1. Secure Access** | Sign in via Keycloak OIDC (PKCE) + mandatory TOTP | `clinician` role enforcement, no unauthenticated access |
| **2. Superbill Ingestion** | Upload PDF/image, OCR extraction, ICD-10-CM FY2026 validation | Deterministic parsing + explicit human validation |
| **3. AI Draft Generation** | Consultation notes + YAML templates → structured draft | Citation anchoring + strict AI output schema validation |
| **4. Review & Approval** | Edit, reject, regenerate, rollback, or approve draft | Immutable version tracking for every state transition |
| **5. Traced Export & Retention** | Export approved clinical PDF + separate provenance report | Traced export audit trail + scheduled consultation purge |

<p align="center">
  <img src="https://raw.githubusercontent.com/ouissal-jouhari/ouissal-jouhari/main/assets/svg/divider.svg" alt="" width="100%" />
</p>

## 4. Verified Technology Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,react,ts,vite,postgres,prometheus,grafana,docker,githubactions&theme=light" alt="Verified Tech Stack" height="40" />
</div>

| Layer | Technologies |
| :--- | :--- |
| **Backend & Architecture** | Python 3.12, FastAPI, Pydantic v2, SQLAlchemy, Alembic, Hexagonal Modular Monolith, ADRs |
| **AI & Document Pipeline** | Docling, Tesseract OCR, Gemini LLM, Ollama (local profile), Jinja2, WeasyPrint |
| **Identity & Data** | Keycloak 26 (OIDC/PKCE + TOTP), PostgreSQL 16 |
| **Frontend & Testing** | React, TypeScript, Vite, pytest, Playwright E2E |
| **Operations & Observability** | Docker Compose, Caddy (HTTPS/TLS), structlog, Prometheus, Grafana, GitHub Actions CI/CD |

---

## 5. Project Context & Repository Notice

* **Context:** Engineering **Internship Project 2026** (Synthetic data MVP only — designed strictly for educational and architectural demonstration, not clinical deployment).
* **Source Code Availability:** This public repository documents the problem domain, AI safety workflow, and hexagonal architecture. The complete source code is maintained in a private repository.

<p align="center">
  <a href="https://github.com/ouissal-jouhari">← Back to <strong>Ouissal Jouhari</strong>'s GitHub Profile</a>
</p>
