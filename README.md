<div align="center">

# AltcoinHunter

### Market data and software engineering research

![Status](https://img.shields.io/badge/Status-Research%20%26%20Development-345995?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Development log](DEVLOG.md)

</div>

## Overview

AltcoinHunter is an independent market-data and software engineering research platform. Its central design principle is to separate continuous data collection from offline research, data qualification and controlled paper experiments. It is not a live trading service or an investment product.

## System architecture

```mermaid
flowchart TD
    M["Public market data"] --> P["Raspberry Pi 4 - collection"]
    P --> S["Durable local spool and sealed exports"]
    S --> U["Ubuntu workstation - raw archive"]
    U --> C["Canonical Parquet datasets"]
    C --> Q["Data qualification"]
    Q --> R["Offline replay and research"]
    M --> F["Independent Ubuntu public-data feed"]
    F --> G["Paper simulation and validation"]
    P --> O["Health monitoring and notifications"]
    G --> O
    A["Operator"] -.-> P
    A -.-> U
```

Conceptual architecture: the collection and paper-research paths are separate. The diagram omits deployment-specific addresses, service topology and operational settings.

## Hybrid infrastructure

| Platform | Responsibility |
| --- | --- |
| Raspberry Pi 4 | Continuous public-market observation, durable local buffering, export and notifications; no trading authority |
| Ubuntu Linux workstation | Raw and canonical storage, synchronization, offline replay, research and controlled paper workflows |
| Operator access | Monitoring, administration and inspection of evidence; not an additional market-data processing node |

The Raspberry Pi continues local capture when the workstation is unavailable; the archive can catch up after the workstation becomes available. The Ubuntu paper environment uses a separate public-data feed rather than treating delayed exports as live observations.

![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi%204-A22846?style=flat-square&logo=raspberrypi&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Parquet](https://img.shields.io/badge/Apache%20Parquet-326699?style=flat-square) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)

## Data lifecycle

| Layer | Engineering purpose |
| --- | --- |
| Ingestion | Decode public market observations and track timing, sequence and data quality |
| Durable local storage | Buffer and persist data using SQLite; retain recoverable collection state |
| Export | Publish sealed segments with manifests and integrity checks |
| Synchronization | Transfer immutable data to the workstation with repeat-safe import and checkpoint tracking |
| Canonical storage | Preserve raw evidence and structured Apache Parquet datasets for repeatable analysis |
| Research and paper simulation | Validate data eligibility and separate historical replay from independent paper observations |

## Reliability and observability

- **Point-in-Time (PIT) data:** Preserve when information became available rather than treating later observations as historically known.
- **Integrity and lineage:** Manifests, checksums and checkpoints support traceability from collection to research data.
- **Failure awareness:** Monitor freshness, continuity, queue behavior, restart events, resource usage and export progress.
- **Operational notifications:** Telegram supports health and status reporting.
- **Evidence-preserving testing:** Controlled qualification, regression checks and recovery testing investigate reliability without silently repairing historical gaps.
- **Fail-closed behavior:** When data or validation requirements are not satisfied, the affected research or paper decision is blocked rather than silently treating missing evidence as valid.

## Research and validation

Offline replay and paper simulation are separated from live trading. The project explores reproducibility, data quality, realistic evaluation constraints and independently testable system behavior. Qualification is ongoing; infrastructure functionality is not evidence of profitability or authorization to execute real orders.

## Development spotlight — funding research and storage qualification

The current development program extends the separate Ubuntu paper-research environment with funding-data experiments and storage/transport qualification. Funding V3 is a research candidate, not a live trading product.

| Workstream | Engineering focus |
| --- | --- |
| Funding research | Independent public-data observations, repeatable paper experiments, deterministic qualification checks and controlled promotion gates. |
| Storage identity | Verify the intended NVMe (Non-Volatile Memory Express) device and its health before trusting test evidence; distinguish fast working storage from long-term archival responsibilities. |
| Transport containment | Detect interruptions, stale or incomplete inputs and invalid storage/transport conditions; preserve evidence instead of silently accepting a degraded state. |
| Release-candidate validation | Pin source and artifact identity, check integrity and regression results, and separate offline verification from live operational qualification. |

### Qualification status — 31 December 2026

Developer-reported results indicate 304/304 Funding V3 checks, 46/46 regression checks, 90/90 offline strict-candidate checks and 20/20 storage identity checks; a separate SMART (Self-Monitoring, Analysis and Reporting Technology) health check was reported as passing. These are engineering validation counts, not performance or investment results. The public showcase has not rerun the suites or inspected private raw evidence.

**Operational qualification remains pending.** Offline checks do not establish endurance, continuous data eligibility or authorization to run a new experiment. Live execution is not authorized by this documentation.

## Status and limitations

Research and development only. No live trading authorization, profitability claims, or investment recommendations are provided.

## About this repository

This public showcase describes the high-level architecture and engineering approach. Trading logic, operational parameters, credentials, source code, unpublished test evidence and private research materials are not published.

Developed by: [Atilla Poyraz](https://github.com/AtillaPoyraz) · [LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/)
