# Architecture overview

This design summary accompanies [English PRD V5.2](../prd/en/PRD-V5.2.md). The Technical Design Document (TDD) starts before M00 and is frozen after feasibility review and M00 acceptance.

## Component boundaries

| Component | Responsibility |
| --- | --- |
| Extension | WXT, React, TypeScript and Manifest V3. Side panel, settings, history, localised resources and the paired API client. |
| Local API | FastAPI and Pydantic on `127.0.0.1`. Versioned `/v1`, capability discovery, pairing and request validation. |
| Research core | Provider permissions, evidence provenance, budget control, provider-call ledger and Jev adapter. |
| CareerLens domain | Country Packs, employer and job entities, resume facts, scoring rules, hard constraints and advice templates. |
| Persistence | SQLite for durable tasks, caches, snapshots and audit. OS credential store or managed encrypted storage for secrets. |
| Quality | Pytest, Vitest, Playwright and GitHub Actions. Authorised feasibility probes with actual receipts. |

## Model boundary

```mermaid
flowchart TD
    Evidence["Evidence and redacted profile facts"] --> Questions["Versioned structured questions"]
    Questions --> Jev["Jev Choice, Score and Noul"]
    Jev --> Validation["Validate schema and apply abstention rules"]
    Validation --> Rules["Calculate bounds and evaluate hard gates"]
    Rules --> Template["Evidence-linked template advice"]
    Rules -.-> Generator["Optional generator drafts wording"]
```

Application code owns final scoring, risk gates and abstention. Jev judges structured questions against evidence. A separate, optional generator can propose wording tied to resume facts, subject to M00 admission. Locale resources translate the presentation while preserving the same evidence and rule outputs.

## Persistent execution

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> RUNNING
    QUEUED --> CANCELLED
    RUNNING --> PARTIAL
    RUNNING --> SUCCEEDED
    RUNNING --> FAILED
    RUNNING --> CANCELLED
```

Provider calls use a separate ledger with `PENDING`, `IN_FLIGHT`, `SUCCEEDED`, `FAILED`, `BILLING_UNKNOWN` and `CANCELLED`. Match each task key to a normalised request hash and keep completed stages and partial results for recovery. Reconcile unknown billing with a receipt or obtain explicit retry approval. The TDD defines transition, recovery and cancellation behaviour.

## Profile and localisation

One master resume holds verified facts. Country preferences override local constraints, currency, weights and work rights. Persist `ui_locale`, `country_code`, `source_language`, `job_language` and model calibration version independently. English is the default fallback for the P0 English and Simplified Chinese UI. The CN Country Pack boundary is reserved for a future release.

## Feasibility and design freeze

M00 audits actual VOC acceptance, selects a pinned revision, reviews the reuse of individual files and verifies provider terms and receipts. The TDD freeze covers OpenAPI, SQLite, evidence and rubric contracts, provider policy, locale keys, security, budgets and test design. M07 calibrates thresholds before independent acceptance.
