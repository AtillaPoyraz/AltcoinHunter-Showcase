# Engineering log · AltcoinHunter

[Project overview](README.md) · [Türkçe](DEVLOG.tr.md)

## 31 December 2026 — Funding research and storage validation

Public naming is now **AltcoinHunter**; V7 and Funding V3 refer to internal development iterations rather than separate public product names.

- Continued Funding V3 paper-research validation, independent of collection and historical replay.
- Refined the strict NVMe identity and transport qualification candidate, including integrity checks and explicit blocked states.
- Developer-reported checks: 304/304 Funding V3, 46/46 regression, 90/90 offline candidate and 20/20 storage identity. SMART health check reported PASS.
- Offline candidate validation is distinct from operational endurance and launch readiness. Operational qualification remains pending; new paper execution is not implied or authorized.

**Next:** Verify operational prerequisites and complete separately authorized endurance/transport qualification before promotion. No private run logs, thresholds, trading rules or performance results are published.

## 29 December 2026 — Separating collection from research

**Problem:** Continuous observation on a low-power device and heavier research workloads have different availability and resource requirements. Combining them indiscriminately makes interruptions harder to reason about.

The project separates public-market collection on a Raspberry Pi 4 from archival, replay and validation on an Ubuntu workstation. Durable local buffering and sealed exports preserve evidence across interruptions; the workstation synchronizes and maintains structured research datasets. An independent paper-simulation feed is kept distinct from historical exports.

**Engineering lesson:** Connectivity alone is not evidence of valid data. Freshness, continuity, persistence, integrity and provenance must be verified independently. Health reporting, controlled restart/recovery tests and explicit blocked states help preserve the meaning of the evidence.

**Next engineering steps:** Continue controlled qualification, document failure and recovery behavior, and evaluate research-data eligibility before expanding experiments.

Research and paper simulation only. No live trading authorization, performance claims, trading logic, operational thresholds, endpoints or private evidence are published.
