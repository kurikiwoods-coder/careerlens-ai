# CareerLens AI

CareerLens AI is a planned Chrome and Edge extension for researching employers, deciding which jobs to pursue, and tailoring applications with verified experience. A local backend handles research, scoring, and history while the extension presents the results beside the job listing.

[简体中文](README.zh-CN.md) · [English PRD V5.2](docs/prd/en/PRD-V5.2.md) · [Design changelog](CHANGELOG.md)

**Project status:** Architecture frozen. V5.2 is the English engineering review baseline with conditional entry to M00. The extension is in planning, and M01 requires M00 acceptance and a frozen Technical Design Document (TDD). Repository is public as of 2026-12-07.

## What a job seeker sees

| Step | Planned result |
| --- | --- |
| Research an employer | Confirm the legal entity and work location. Review dated sources for company quality, recruitment risks, pay, and sponsorship. |
| Decide whether to apply | See a recommendation, the reasons and top risks, six adjustable dimensions, evidence coverage, and conditions to verify. |
| Prepare an application | Match job requirements to confirmed resume facts. Copy tailored wording and questions to verify with the employer. |
| Revisit a decision | Open the saved evidence and decision snapshot. Change weights or country preferences and recalculate locally. |

## Job-to-decision workflow

```mermaid
flowchart TD
    JD["Job link or pasted description"] --> Identity["Confirm employer, role and location"]
    Identity --> Screen["Free local screening"]
    Screen --> Budget{"Research budget approved?"}
    Budget -->|No| Local["Show available local evidence"]
    Budget -->|Yes| Research["Use cache and permitted sources"]
    Research --> Judge["Check evidence and run structured judgments"]
    Judge --> Rules["Apply scoring rules and hard constraints"]
    Profile["Verified profile and country preferences"] --> Rules
    Rules --> Advice["Decision, resume advice and questions"]
    Advice --> Snapshot["Save a versioned decision snapshot"]
    Snapshot -->|Local recalculation| Rules
```

The planned extension accepts pasted job descriptions and permitted recruitment or ATS data. Research uses a bring-your-own-key (BYOK) setup with provider permissions and budget checks. Resume advice traces each proposed change to a fact the user has confirmed.

## Decision logic

```mermaid
flowchart TD
    Identity{"Employer identity resolved?"}
    Identity -->|No| Confirm["Confirm identity or suspend scoring"]
    Identity -->|Yes| Gate{"Hard-constraint outcome"}
    Gate -->|FAIL| Reject["Do not recommend"]
    Gate -->|UNKNOWN| VerifyGate["Verify the condition first"]
    Gate -->|PASS| Coverage{"Weighted evidence coverage"}
    Coverage -->|Below 50%| Insufficient["Show insufficient evidence"]
    Coverage -->|50% to below 70%| Range["Show score bounds only"]
    Coverage -->|70% or more| Boundary{"Bounds cross a priority cutoff?"}
    Boundary -->|Yes| VerifyEvidence["Find more evidence"]
    Boundary -->|No| Priority["Show application priority"]
```

A confirmed hard-constraint failure or serious verified risk determines the recommendation even when the weighted score is high. Unverified salary or sponsorship leaves the corresponding hard constraint at `UNKNOWN`. The coverage levels of 50% and 70%, the priority cutoffs of 65 and 80, and the preset weights below are proposals for M07 calibration.

| Dimension | Growth | Salary | Visa | Stability |
| --- | ---: | ---: | ---: | ---: |
| Company quality | 15% | 15% | 15% | 35% |
| Job quality | 20% | 15% | 10% | 20% |
| Personal fit | 20% | 15% | 15% | 15% |
| Career growth | 30% | 15% | 15% | 10% |
| Salary and benefits | 10% | 30% | 15% | 15% |
| Sponsorship feasibility | 5% | 10% | 30% | 5% |

The user can adjust all six weights. Once the user confirms sponsorship is inapplicable, its weight is removed and the remaining weights are normalised. Unknown sponsorship stays in the calculation as missing evidence. The global profile holds one master resume, and country preferences add local overrides for weights, pay floors, location and work rights.

For normalised applicable weights, coverage `C` is the sum of weights with known scores. Known contribution `K` is the sum of each known score multiplied by its weight. The known-evidence score is `K / C` for `C > 0`, and the evidence bounds are `[K, K + 100 × (1 − C)]`. For example, 78% coverage and a known-evidence score of 84 give displayed bounds of **65–88** after outward rounding. Those bounds cross the proposed 80-point cutoff, so the result calls for further verification.

## Evidence chain

```mermaid
flowchart TD
    Source["Permitted source"] --> Claim["Record entity, claim, source and date"]
    Claim --> Check{"Relevant, current and substantiated?"}
    Check -->|Yes| Verified["Verified claim"]
    Check -->|Uncertain| Unresolved["Pending, disputed, stale or unknown"]
    Verified --> Judgment["Structured judgment with evidence IDs"]
    Judgment --> Snapshot["Versioned evidence and decision snapshot"]
    Unresolved --> Snapshot
```

Official records, employer statements, independent reporting and anonymous reviews serve different purposes. Risk findings normally require two independent sources. An authoritative record can establish the fact it explicitly documents. Syndicated copies share one source, and anonymous claims remain leads until corroborated. Each snapshot records evidence, effective weights, preference and rule versions, model judgments and costs.

## Markets and interface languages

| Scope | Planned delivery |
| --- | --- |
| Australia (AU) | First usable P0 release, including the Australian Country Pack and independent MVP acceptance. |
| United States (US) | Added after AU acceptance, with its own evidence, calibration and acceptance gate. |
| United Kingdom (GB) | Added after US acceptance, with its own evidence, calibration and acceptance gate. |
| China (CN) | Reserved Country Pack and provider interface for a future market phase. |

Engineering work uses English for code, APIs, documentation, issues and commits. The P0 extension defaults to English and offers Simplified Chinese (`zh-CN`) in the same build. Language switching preserves the original source text, judgement, evidence, scores and budget. Chinese-language model evaluation and CN market coverage are future work. [FR-13 in the PRD](docs/prd/en/PRD-V5.2.md#02a-fr-13-localisation-and-chinese-ui)

## Planned architecture

| Component | Responsibility |
| --- | --- |
| Extension | WXT, React, TypeScript and Manifest V3. Shared Chrome and Edge side panel, settings, history and locale resources. |
| Local service | FastAPI and Pydantic with a paired localhost `/v1` API. SQLite for research tasks, evidence, cache and snapshots. |
| Research and models | Licensed provider adapters, budget checks, evidence resolution and Jev `jev-1.14.0` for structured judgments. Application rules control scoring and gates. Templates provide a resume-advice path while an optional text generator awaits an M00 decision. |
| Data boundaries | Local resume parsing, redacted model inputs, OS-backed or managed encrypted credential storage, and versioned provider policy. |

Research core reuse from VOC Research Workbench requires a pinned commit, an acceptance check and a file-level audit in M00. CareerLens is designed to run independently. [Architecture overview](docs/architecture/OVERVIEW.md)

## Delivery roadmap

| Order | Milestone | Exit evidence |
| ---: | --- | --- |
| 1 | TDD draft → M00 implementation instructions → M00 acceptance → TDD freeze | Feasibility audit, verified provider permissions and receipts, approved boundaries, and owner sign-off. |
| 2 | M01–M05 | Extension and local service foundations, bilingual synthetic demo, provider controls, job capture, entity resolution and evidence engine. |
| 3 | M06-A → M07–M10 → AU MVP gate | AU data, calibrated judgments, verified profile, scoring, advice, history and independent acceptance. |
| 4 | M06-B → US gate → M06-C → GB gate | Each country passes its own data, quality and regression checks. |
| 5 | M11 / P0-R | Joint three-market acceptance on Chrome and Edge, bilingual regression, replay, and release materials. |

## Documentation

| Document | Purpose |
| --- | --- |
| [English PRD V5.2](docs/prd/en/PRD-V5.2.md) | Engineering review baseline, including the localisation contract and M00/M01 gates. |
| [English PRD V5.2 source](docs/prd/en/CareerLens_AI_PRD_V5.2_EN_Review.docx) | Original Word document. |
| [Chinese PRD V5.2 archive](docs/prd/zh-CN/CareerLens_AI_PRD_V5.2_Review.docx) | Original Chinese review document, preserved for reference. |
| [Design changelog](CHANGELOG.md) | Earlier PRD decisions and changes in V5.2. |
| [Contributing](CONTRIBUTING.md) | How to propose changes and document reviews. |
