# Engineering log · AltcoinHunter V7

[Project overview](README.md) · [Türkçe](DEVLOG.tr.md)

## 29 December 2026 — Separating collection from research

**Problem:** Continuous observation on a low-power device and heavier research workloads have different availability and resource requirements. Combining them indiscriminately makes interruptions harder to reason about.

The project separates public-market collection on a Raspberry Pi 4 from archival, replay and validation on an Ubuntu workstation. Durable local buffering and sealed exports preserve evidence across interruptions; the workstation synchronizes and maintains structured research datasets. An independent paper-simulation feed is kept distinct from historical exports.

**Engineering lesson:** Connectivity alone is not evidence of valid data. Freshness, continuity, persistence, integrity and provenance must be verified independently. Health reporting, controlled restart/recovery tests and explicit blocked states help preserve the meaning of the evidence.

**Next engineering steps:** Continue controlled qualification, document failure and recovery behavior, and evaluate research-data eligibility before expanding experiments.

Research and paper simulation only. No live trading authorization, performance claims, trading logic, operational thresholds, endpoints or private evidence are published.
