# Workflow automation, API integration and agent orchestration
**Public design summary — 3 December 2026**

## Separation of responsibilities
- n8n: operational orchestration, HTTP integration, monitoring, manual test execution, task handoff and result tracking.
- MCP: authorized tool discovery, workflow inspection, execution and evidence readback by development assistants.
- FastAPI: typed business-service contracts, authorization, input validation, evidence queries and operation receipts.
- LangGraph: research-specific state transitions, four agent roles, checkpoints and evidence review.
- PostgreSQL and Chroma: structured observations and retrieval indexes, with distinct roles and evidence stores.
- Streamlit/Plotly: research presentation, diagnostic results and uncertainty.

```mermaid
flowchart LR
    H[Authorized operator] --> M[MCP interface]
    M --> N[n8n orchestration]
    N --> G{Scope and readiness checks}
    G --> R[Read-only FastAPI]
    G --> W[Authenticated staging operations]
    W --> J[Job registry and receipts]
    W --> P[Data and NLP services]
    W --> A[LangGraph research]
    P --> D[(PostgreSQL)]
    P --> C[(Chroma)]
    A --> C
    R --> D
    J --> N
    R --> U[Research dashboard]
    A --> U
```

## Workflow catalog (capability families)
| Family | Purpose | Evidence level |
|---|---|---|
| Market freshness and readiness | Missing sessions, source coverage, research gates | Executed read-only |
| News discovery and intake | Candidate metadata staging; evidence review before admission | Real bounded candidate intake executed |
| News NLP | Financial sentiment and topic classification | Isolated test and staged pilots |
| Stored research | Retrieve real retained filings and reject irrelevant or temporally unavailable evidence | Verified narrow stored-evidence receipt |
| Historical research | Market, news, NLP, index, research, forecast and dashboard stage contracts | Retrospective execution evidence; not live production acceptance |
| Monitoring and developer handoff | Service health, agent task queue, execution readback, scoped development | Operational monitoring and task handoff used |
| Gold-focused workflow | Source discovery plus bounded market refresh | Discovery accepted; market refresh blocked by staging write permissions on 3 December |

The private instance has grown from a small initial workflow set to more than forty visible workflow definitions, including diagnostics, tests and retired versions. This is not a count of production-ready pipelines.

## Representative API surface
The following names describe implemented contract families; no publicly callable deployment is provided.

| Interface | Responsibility |
|---|---|
| GET health/readiness | Service liveness versus scientific readiness |
| GET research sources and aggregate results | Bounded stored evidence and retrospective statistics |
| GET freshness and pipeline status | Per-asset observations and missing coverage |
| POST news / NLP / market / Chroma operations | Authenticated bounded staging operations with stage approvals |
| POST research operation | Typed ticker, question, cutoff, retrieval scope |
| GET job receipt | Inspect application result rather than infer success from HTTP status |
| Forecast research interfaces | Paper-only research contracts, gated issuance and maturity |

## Illustrative workflow pattern
```mermaid
flowchart TD
    T[Manual authorized trigger] --> H[Check service and staging scope]
    H --> S[Submit bounded typed request]
    S --> V{Validate application receipt}
    V -->|PASS| E[Read retained evidence]
    V -->|BLOCKED or FAILED| B[Record specific reason]
    V -->|Replay| R[Reuse original receipt]
    E --> D[Present result]
    B --> D
    R --> D
```

The example is intentionally conceptual rather than an importable private workflow. Runtime URLs, credentials, identifiers, private payloads and executable deployment settings are excluded.

## Engineering safeguards
Separate read-only and mutating paths; validate request bounds and database identity; use server-side approval, least privilege and idempotency; preserve temporal evidence and canonical source identity; limit provider/model work; distinguish negative cases and skipped roles. Keep experimental forecasts separate from production decisions. No claim of unrestricted autonomous execution.
