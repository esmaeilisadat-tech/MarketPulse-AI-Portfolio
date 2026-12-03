# MarketPulse AI — Public system architecture

Updated 3 December 2026. Conceptual view of the private research implementation, not an executable deployment specification.

```mermaid
flowchart TD
    O[Authorized operator and assistants] --> N[n8n workflows / MCP]
    N --> G{Request scope and approval}
    G --> R[Read-only FastAPI]
    G --> W[Authenticated staging FastAPI]
    W --> M[Market and macro acquisition]
    W --> I[News discovery and admission]
    M --> V[Instrument / quality / temporal validation]
    I --> P[Financial NLP and event extraction]
    V --> DB[(PostgreSQL)]
    P --> DB
    P --> C[(Chroma)]
    C --> A[LangGraph: coordinator / collector / discovery / reviewer]
    L[Local Ollama Llama] --> A
    DB --> F[Feature engineering]
    F --> Q[Quantile models and baselines]
    Q --> E[Calibration and retrospective evaluation]
    R --> U[Streamlit / Plotly]
    E --> U
    A --> U
    W --> J[Durable job receipts]
    J --> N
```

| Layer | Responsibility |
|---|---|
| Sources | Approved observations, regulatory filings and permitted news; discovery alone is not admission |
| Data | Publication, availability, ingestion and analysis timestamps; canonical instrument/source identity; explicit missingness |
| Operations | FastAPI/Pydantic contracts, server-side stage approval, bounded calls, staging database identity and job receipts |
| AI | Financial NLP, vector/lexical retrieval, local LLM coordination, evidence review and withholding |
| Research | Chronological evaluation, baselines, calibration, interval coverage and dependent-observation caveats |
| Presentation | Streamlit research evidence and freshness; no live trade execution |
| Reliability | n8n/MCP orchestration, scoped local workers, isolated test DBs, protected credentials and idempotent startup |

## Four research roles
The coordinator selects a bounded permitted action. Collection retrieves approved evidence; web discovery is conditional. The reviewer checks identity, timing and source sufficiency. A single canonical filing can support a narrow document question, not a broad market conclusion. Checkpoints distinguish executed, skipped and rejected steps.

## Operational evidence
December executions demonstrated authenticated read-only research retrieval and bounded stored-filing hybrid retrieval. An intake workflow stored discovery metadata, while missing staging privileges blocked price refresh before external requests. The startup repair report records fresh-launch checks; reboot verification remains open.

The public static showcase, private synthetic API demonstration and private real-evidence mode are distinct. Readiness is distinct from liveness; operational success is distinct from predictive value.

See [workflow/API design](WORKFLOW_API_DESIGN.md), [engineering case study](ENGINEERING_CASE_STUDY.md) and [research evidence](RESEARCH_STATUS_2026-12-03.md).

Forecast NOT_READY; Production NO-GO. No internal endpoints, credentials, private deployment configuration or raw data are published.
