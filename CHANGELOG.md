# Design changelog

This log tracks product requirements and review decisions. The [English V5.2 PRD](docs/prd/en/PRD-V5.2.md) is the current engineering review baseline.

## Public repository · 2026-12-07

- Changed visibility from Private to Public on 2026-12-07.
- English README records "Repository is public as of 2026-12-07."
-  Chinese README synced in PR #3.
 
 ## V5.2 English review baseline · 2026-11-26

- Added FR-13 for one P0 extension build with English by default and selectable Simplified Chinese. The bilingual demo starts in M01, with bilingual regression at the AU and M11 gates.
- Defined stable translation keys and language-neutral API values. UI locale, market, job language, source language and model calibration version are recorded separately.
- Reserved the CN Country Pack and provider interface. China-market data integration and Chinese-language model calibration remain future work.
- Retained the V5.2 market sequence, decision rules and conditional M00 entry. The [original English document](docs/prd/en/CareerLens_AI_PRD_V5.2_EN_Review.docx) is retained alongside the browsable Markdown.

## V5.2 Chinese revised review baseline · 2026-11-26

| Area | Change from V5.1 |
| --- | --- |
| Market delivery | Established a standalone AU MVP acceptance gate, separate US and GB extensions, and M11 joint acceptance. |
| Evidence and decisions | Defined the proposed coverage bands and the rule to seek evidence when the score bounds cross a priority cutoff. Formalised hard-constraint `PASS`, `FAIL` and `UNKNOWN` states. |
| Preference model | Specified one global profile with country-specific overrides. Tracked current work rights, expiry and future sponsorship separately. |
| Models and sources | Refined Jev task responsibilities, controlled batching or concurrency where permitted, Profile redaction and the limited role of employee reviews. Left Adzuna and a generator to M00 review. |
| Reuse and release | Required a pinned VOC revision and four-category file audit. Confirmed that packaging exploration follows M02 acceptance and specified store, provider and privacy review. |
| Quality | Required M07 calibration, independent acceptance sets and a synthetic default demo. Added the explicit M00 acceptance and TDD freeze conditions before M01. |

The [Chinese review original](docs/prd/zh-CN/CareerLens_AI_PRD_V5.2_Review.docx) is archived as issued. Its English-only P0 UI scope predates FR-13 in the English edition.

## V5.1 review draft · 2026-11-26

- Recorded the Chrome and Edge extension, local FastAPI service, local-first BYOK deployment, and AU → US → GB market order.
- Defined six scoring dimensions, four adjustable presets, evidence bounds and separate risk gates. Specified the verified master resume and narrow Jev judgment tasks.
- Mapped M00–M11 delivery, provider and licensing checks, local history and replay, and provisional calibration criteria. This draft was used to verify the V5.2 changes above.

## Earlier design decisions

| Version | Documented decision | Evidence |
| --- | --- | --- |
| V5.0 | Selected the extension-first architecture with a local backend. | Earlier project notes record the architecture decision. The full V5.0 draft is unavailable. |
| V2 | Used five scoring dimensions. A later design introduced sponsorship feasibility as a sixth dimension. | [V5.2 scoring section](docs/prd/en/PRD-V5.2.md#05a-six-dimensional-scoring-and-evidence-bounds). The full V2 draft is unavailable. |

The available records do not establish separate entries for V1, V3 or V4.
