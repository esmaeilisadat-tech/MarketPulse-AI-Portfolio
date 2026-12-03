# Research and engineering evidence — 3 December 2026

## Retrospective research scale
| Experiment | Recorded scope |
|---|---:|
| Historical price panel | 629,939 rows / 94 symbols |
| Retained deduplicated historical headlines | 131,132 |
| Historical news event study | 116,955 events / 84 symbols |
| E1 probabilistic forecasts | 430,398 prediction rows / 14 assets |
| E1 metric rows | 3,690 |
| Combined news-feature ablation | 7,560 aggregate rows / 72 assets |
| Forecast horizons | 1–5 trading sessions |

These are separate experiments with different universes. Prediction rows are repeated model/horizon observations, not independent samples. The retained historical news subset spans May 2009–June 2020; it does not fill the recent news gap. Only four of the original target assets have verified direct historical-news coverage in this subset. Historical availability provenance is incomplete.

## Probabilistic modeling
Empirical quantiles, EWMA scaling, linear quantile regression, LightGBM quantile regression and conformal variants were compared at 80%, 90% and 95% nominal coverage using three chronological folds (May 2024–November 2026).

| Model configuration | Mean coverage across levels | Mean pinball loss |
|---|---:|---:|
| Empirical baseline | 87.32% | 0.005160 |
| EWMA scaled | 87.93% | 0.005243 |
| Linear quantile regression | 79.26% | 0.011521 |
| LightGBM quantile regression | 79.30% | 0.005644 |
| Conformal LightGBM | 89.31% | 0.005450 |
| Conformal linear QR | 85.79% | 0.008234 |

Coverage is averaged over different nominal levels; higher is not necessarily better. Original E1 reported quantile crossing in some configurations and needs calibration checks. Zero of 30 comparisons passed the reported BH-FDR threshold. No model demonstrated lower mean pinball loss than the empirical baseline.

## News feature ablation
| Features | Mean pinball loss |
|---|---:|
| Price only | 0.004470 |
| Price + sentiment | 0.004508 |
| Price + event types | 0.004497 |
| Combined news features | 0.004512 |

News features did not improve this retrospective comparison. Repeated and dependent observations prevent treating naive paired-test significance as definitive. Historical event associations are not causal evidence.

## Operational evidence
December live workflow readback verified read-only research aggregates, a retained real regulatory filing research receipt using hybrid retrieval and local Llama coordination, and correct withholding for historical-cutoff and irrelevant-earnings cases. Web discovery was skipped in that particular stored-source run. A separate gold-focused source-intake job admitted one candidate to staging metadata, not to training. A market refresh was blocked before provider requests by missing staging permissions. The latest startup repair report records restored worker access and fresh-launch/idempotency checks; reboot acceptance is pending. Local focused regression reports are not cloud CI evidence.

## RAG evaluation
Original synthetic LLM benchmark: 0/20 valid answers on attempted answerable questions. Later deterministic extractive evaluation reported 16/16 grounded positives and 8/8 negative abstentions on a different 24-task fixture. The correctness proxy uses citation matches where independent expected facts are absent; no claim of independently validated 100% semantic accuracy. Hybrid real-evidence research and synthetic benchmark results must not be conflated.

## Scientific status
Forecast NOT_READY | Production NO-GO. Retrospective work is exploratory. Recent freshness, point-in-time news/macro provenance, staging access, independent prospective evaluation and semantic RAG quality remain open. No financial recommendation or profitable trading claim.

Sources: dated private scientific delivery, news-feature and calibration reports; inspected evaluator and graph implementation; authenticated n8n execution receipts and development handoff report. Only aggregate findings and original summaries are released here.
