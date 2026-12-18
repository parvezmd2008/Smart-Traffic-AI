# Implementation roadmap

This roadmap describes planned work, not completed features. The initial repository contains the AI lifecycle design.

| Phase | Deliverable | Completion criteria |
| --- | --- | --- |
| 1 — Scope and baseline | Define a single simulated intersection, target metrics, and fixed-time baseline | Document assumptions, traffic demand scenarios, and baseline waiting time, throughput, and queue length |
| 2 — Data pipeline | Collect authorized traffic footage and simulated sensor logs; label and preprocess samples | Reproducible data schema, quality checks, and chronological or intersection-separated train/validation/test splits |
| 3 — Vehicle detection | Train or fine-tune a YOLO detector | Report held-out precision, recall, mAP, and inference latency across lighting and weather conditions |
| 4 — Congestion forecasting | Train an LSTM and compare with persistence and simple statistical baselines | Report MAE/RMSE at defined prediction horizons; verify there is no future-data leakage |
| 5 — Signal optimization | Implement a SUMO simulation and evaluate rule-based control before reinforcement learning | Compare waiting time, queue length, throughput, fairness, and safety constraints with fixed-time signals |
| 6 — Integration | Connect model inference to a FastAPI service and monitoring dashboard | End-to-end simulated data flow, logged decisions, exception handling, and fixed-time fallback |
| 7 — Validation | Stress-test unusual demand, sensor failures, and model drift | Document results, limitations, rollback behavior, and human override |
| 8 — Feedback and maintenance | Design a review and retraining pipeline | Version datasets and models, review feedback, re-evaluate changes before promotion |

## Safety and privacy

- Use simulated or appropriately authorized, privacy-preserving footage.
- Do not capture unnecessary personal identifiers; limit retention and access.
- Never connect experimental AI control directly to public-road signals. Any real-world pilot requires qualified traffic-engineering review, regulatory approval, verified signal-phase constraints, manual override, and fail-safe operation.
- Monitor model drift and keep a validated fixed-time fallback. Retraining must pass validation before deployment.

## Evaluation

Avoid reporting improvements until experiments have been run. Compare all proposed controllers on matching traffic scenarios and report variability, not just a single favorable run.
