# MarketPulse AI — Engineering case study
**Evidence update: 3 December 2026 | Non-commercial research portfolio**

## Problem and engineering objectives
Financial AI systems must distinguish data availability, operational success, model quality and actual predictive value. MarketPulse was built to investigate these separately, using a modular research architecture rather than a trading application.

## Development journey
| Phase | Engineering contribution | Why it matters |
|---|---|---|
| Data foundations | Python ingestion, OHLCV validation, PostgreSQL, SQLAlchemy, source lineage and exchange-aware timestamps | Makes data gaps and leakage risks inspectable |
| ML research | Chronological folds, deterministic baselines, five classical ML families and strategy evaluation | Prevents attractive but misleading backtests |
| Financial NLP | FinBERT sentiment, multilingual topic/event classification, normalized news and deduplication | Converts unstructured evidence into testable features |
| Agentic research | Four-role LangGraph control flow, bounded tools, local Ollama/Llama coordination, evidence review and checkpoints | Separates source discovery from evidence admission |
| Retrieval | Chroma, sentence-transformer embeddings, lexical/hybrid retrieval, citation and abstention checks | Makes unsupported responses detectable |
| Backend | FastAPI/Pydantic, OpenAPI contracts, read-only evidence routes, authenticated staging operations, job receipts | Exposes reusable services rather than coupling logic to the UI |
| Workflow integration | Docker-hosted n8n, MCP, manual and monitored workflows, guarded HTTP orchestration | Coordinates independent services with auditable outcomes |
| Application | Streamlit, Plotly research views, evidence readback, bilingual interface work | Communicates provenance and uncertainty to users |
| Reliability | Scoped workers, protected credentials, isolated databases, regression tests and idempotent Windows startup | Reduces manual operational recovery and limits unintended writes |

## Selected engineering challenges
**HTTP success is not business success.** A workflow can receive HTTP 200 while an application reports BLOCKED. The orchestration layer inspects typed terminal receipts and distinguishes successful execution, replay, insufficient evidence and blocked operations.

**Freshness is separate from connectivity.** A healthy reader may serve stale data. Per-symbol availability clocks and missing-session checks keep stale observations from being advertised as current market prices. Equity prices and commodity futures are distinct instrument types.

**Agent reliability requires evidence.** A retained real regulatory filing was recovered with hybrid retrieval and a local Llama coordinator. The API collection role used stored evidence, the evidence reviewer accepted one canonical source for a narrow question, and web discovery was explicitly skipped. Historical-cutoff and unrelated-earnings negative cases withheld evidence. These are bounded execution receipts, not proof of broad autonomous research or semantic answer quality.

**Benchmark evolution.** The original synthetic LLM run returned zero valid answers on 20 attempted answerable tasks. A subsequent deterministic extractive benchmark reported 16/16 grounded positives and 8/8 negative abstentions. Its correctness metric can fall back to citation matching, so it must not be interpreted as independent semantic accuracy or as an LLM score. Synthetic and real-evidence collections remain distinct.

**Operational resilience.** The private environment uses a central startup registry, protected credentials, scoped local services and health checks. A December recovery report records fresh-process startup and repeated-launch checks, with actual reboot verification still pending. Least-privilege staging writes remain an explicit gate.

## What makes the project technically valuable
The project combines AI application engineering, backend integration, data engineering, experimental ML, evaluation, reproducibility and operational diagnostics. The ability to identify and document failure is a deliberate engineering deliverable, not an omitted result.

## Evidence and boundaries
See [research results](RESEARCH_STATUS_2026-12-03.md), [architecture](ARCHITECTURE.md) and [workflow/API design](WORKFLOW_API_DESIGN.md). The public repository contains independently authored summaries and aggregate metrics only. No private source, credentials, internal topology, raw news, or datasets are published. Forecast NOT_READY; Production NO-GO.
