# CareerLens AI Product Requirements Document V5.2

**English review baseline · 26 November 2026**

AI Company Due Diligence & Career Decision Browser Extension

This GitHub edition preserves the requirements of the English Word original and adds section navigation.

[Original English Word document](CareerLens_AI_PRD_V5.2_EN_Review.docx) · [Chinese review archive](../zh-CN/CareerLens_AI_PRD_V5.2_Review.docx) · [Repository overview](../../../README.md)

## Contents

- [01 Product definition and scope](#01-product-definition-and-scope)
-  [02 User journey and extension UI](#02-user-journey-and-extension-ui)
-   [02A FR-13 Localisation and Chinese UI](#02a-fr-13-localisation-and-chinese-ui)
-    [03 Country data and providers](#03-country-data-and-providers)
-     [04 Company research and evidence engine](#04-company-research-and-evidence-engine)
-     [05A Six-dimensional scoring and evidence bounds](#05a-six-dimensional-scoring-and-evidence-bounds)
-  [05B Personal preferences and hard gates](#05b-personal-preferences-and-hard-gates)
-   [06 Jev judgments and resume engine](#06-jev-judgments-and-resume-engine)
-    [07 Architecture, reuse and deployment](#07-architecture-reuse-and-deployment)
-     [08 API contracts and persistent tasks](#08-api-contracts-and-persistent-tasks)
-  [09A Security, licensing and release](#09a-security-licensing-and-release)
-   [09B Cost, caching and decision snapshots](#09b-cost-caching-and-decision-snapshots)
-    [10A Milestones and phased delivery](#10a-milestones-and-phased-delivery)
 - [10B M00 deliverables and M01 entry](#10b-m00-deliverables-and-m01-entry)
 -  [11 Acceptance criteria and review status](#11-acceptance-criteria-and-review-status)
 -   [Appendix A Candidate APIs and open-source references](#appendix-a-candidate-apis-and-open-source-references)
 -    [Appendix B V5.1 → V5.2 change log](#appendix-b-v51--v52-change-log)
  
## Overview

### Product mission

Help job seekers decide whether an employer is worth joining, whether a role is worth applying for, and how to improve an application using verified personal experience. Not a mass-application bot or a predictor of hiring probability.

| **Frozen item**   | **Approved direction**                                                                               |
|-------------------|------------------------------------------------------------------------------------------------------|
| Product form      | Chrome / Edge extension + local FastAPI backend; no standalone workbench.                            |
| Delivery scope    | P0-MVP: AU; full P0: AU → US → GB through separate gates.                                            |
| Core model        | jev-1.14.0; structured judgments only; separate optional generator.                                  |
| Deployment        | Local-first, BYOK, Windows developer edition first; English default and Simplified Chinese UI in P0. |
| Evidence strategy | Official sources + Tavily + permitted ATS; Adzuna is a candidate enhancement.                        |
| Approval status   | Architecture frozen; conditional M00 entry. M01 requires M00 acceptance and TDD freeze.              |

### Revision highlights

Consolidates both review rounds: phased P0 delivery, six dimensions and country preferences, low-coverage rules, Jev safeguards and batch validation, VOC reuse audit, data licensing, extension-store compliance, quality calibration and release gates. This English edition also incorporates bilingual extension UI and a reserved China-market adapter boundary.

## 01 Product definition and scope

Freeze the product architecture; separate the first usable release from the full three-market P0.

| **User**                    | **Core problem**                                                        |
|-----------------------------|-------------------------------------------------------------------------|
| Active job seekers          | Establish employer authenticity, role quality and potential risks.      |
| Career changers / graduates | Understand capability gaps, transferable skills and career progression. |
| Cross-border applicants     | Compare local pay, work rights and employer sponsorship.                |
| Open-source developers      | Auditable and reusable research and country adaptation.                 |

### Eight frozen principles

Extension First; Local Backend; Local First; Research Core Reuse; Evidence First; Cost by Design; Privacy by Design; Provider Independence. Mark insufficient evidence as unknown; never guess. Hard risks cannot be offset by scores.

| **Delivery phase** | **In scope / out of scope**                                                                                                                                                                          |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| P0-MVP · AU        | M01–M05, M06-A, minimum M07–M10 and AU acceptance: manual/permitted import, six-dimensional scoring, resume advice, preferences, history/recalculation, security, budget and bilingual extension UI. |
| Full P0            | After MVP, independently extend and calibrate US then GB, followed by M11 joint acceptance. Not a single delivery batch.                                                                             |
| P1 candidates      | Deep VOE, Career Twin, multi-job and offer comparison, formatted resume export, Chinese-language model validation; CA/SG/NZ and CN market adapters are candidates, not commitments.                  |
| Excluded           | Standalone workbench, accounts/cloud sync, mobile, auto-application, unauthorised private APIs, fabricated resumes; no Docker/VPS/microservices in P0.                                               |

### Definition of success

Complete JD import, entity confirmation, evidence research, explainable application decisions and tailored resume advice alongside a job site. If an API is unavailable, return partial results or explicitly abstain. The MVP does not require US or GB availability and does not guarantee hiring, visa or career outcomes.

## 02 User journey and extension UI

All user-facing operations remain inside the extension. P0 targets English-speaking markets with English as the default UI and a Simplified Chinese (zh-CN) UI option. Chinese-language model evaluation and China-market data are separate future work.

| **UI / ID**      | **Core interaction and acceptance**                                                                                    |
|------------------|------------------------------------------------------------------------------------------------------------------------|
| UI-01 Popup      | Open side panel; check backend health; show developer startup help if disconnected.                                    |
| UI-02 Side Panel | Import job, confirm country/budget, view progress and cancel; first screen: recommendation, reasons and top two risks. |
| UI-03 Detail     | Expand six or applicable five dimensions, coverage, bounds, sources, dates and unknowns.                               |
| UI-04 Profile    | Master resume, confirmed facts, global/local preferences, weights, work rights, hard constraints and deletion.         |
| UI-05 Settings   | BYOK setup, connectivity, budget, usage, provider licensing and language switch (en / zh-CN).                          |
| UI-06 History    | Task list, historical snapshots and local recalculation; no multi-job comparison.                                      |
| UI-07 Demo       | No key or backend required. Clearly labelled synthetic data only. Real Fantuan case is not the P0 demo.                |

### Primary workflow

Import JD/link → confirm legal employer, role and work location → free local screening → user confirms research budget → cache or evidence retrieval → Jev structured judgments → rule-based scoring and gates → resume advice / questions to verify → save decision.

### First-screen example (synthetic)

| **Field**                   | **Display**                                                                   |
|-----------------------------|-------------------------------------------------------------------------------|
| Business Analyst · Brisbane | Conditional fit / verify first; do not imply all conditions pass.             |
| Company / Job / Match       | Individual scores and evidence states; overall result follows coverage rules. |
| Key risks                   | Sponsorship unconfirmed; salary is only a third-party prediction.             |
| Next step                   | View evidence, copy advice, confirm with HR.                                  |

Three seconds is a reading target, not an API response SLA. Show actual task stages, not invented progress percentages.

## 02A FR-13 Localisation and Chinese UI

English-speaking markets remain the initial business scope. Localisation of the extension is independent of market-data coverage and language-model evaluation.

### P0 bilingual product experience

The same extension build must support English (en) by default and Simplified Chinese (zh-CN) as a selectable language. Translate Popup, Side Panel, Detail, Profile, Settings, History, Demo, onboarding, error messages, status labels, tooltips, risk gates and structured report templates. Keep the original evidence and JD available; do not silently translate or replace source facts. A UI language switch must not re-run paid research or change the decision.

### Implementation contract

Use versioned locale resource bundles and stable message keys (for example, i18next). Never hard-code business labels in components. Persist ui_locale separately from country_code, source_language, job_language and model calibration version. Use locale-aware date, number and currency formatting without changing underlying values. API errors, decision enums and evidence IDs remain language-neutral; the UI localises the presentation. TDD defines translation-key coverage, fallback to English, and locale discovery through /v1/capabilities.

### Reserved Chinese-language and China-market integration

Keep Unicode-safe storage, input and export; provider interfaces, Country Pack and occupation mappings must allow a future CN adapter, including locale zh-CN and currency CNY. Reserve the interface/configuration only: no China provider calls, BOSS/enterprise-data adapters, Chinese regulatory rules or China scoring claims in P0. Chinese-language model inputs and inference quality require independent calibration before advertised support. An English JD may be analysed and its structured decision displayed in Chinese; source passages remain intact.

### Acceptance gates

M01: implement locale framework and synthetic bilingual demo. Each later module supplies both locale resources for its UI. AU MVP: both languages usable end to end on Chrome and Edge; switch/reopen preserves language preference, all required strings resolve, layouts handle Chinese characters, and scores, bounds, gates, citations and budgets are unchanged. M11 repeats bilingual regression for all three markets. No expansion of market coverage or new provider authorisation is implied.

## 03 Country data and providers

All sources are candidates, not confirmed authorisations or tested integrations. M00 uses minimal authorised probes, prioritising AU.

| **Market**       | **Sources**                                                      | **Usage boundary**                                                                                       |
|------------------|------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| AU · MVP         | ABN Lookup; JSA / ABS; Fair Work / Home Affairs                  | Legal entity, occupation/pay, labour and visa policy.                                                    |
| US · Extension A | SEC EDGAR; O\*NET / BLS; USCIS / DOL; permitted state registries | SEC does not cover all private firms; missing state data remains unknown, never substitute headquarters. |
| GB · Extension B | Companies House; ONS; GOV.UK Sponsor Register                    | Licensed sponsor status does not prove role-specific willingness.                                        |
| Common           | Tavily; Brave backup; Greenhouse, Lever, Ashby; optional Adzuna  | Search and original JD; aggregation and salary require licence and cost review.                          |

### FR-01 · Job capture

Prioritise user-supplied JDs, permitted public ATS/JobPosting data and authorised recruitment APIs. LinkedIn, SEEK and Indeed links serve as discovery clues only; ask users to paste the JD when lawful access is unavailable. Do not access unauthorised private APIs or bypass paywalls.

### FR-02 · Country Pack

Use country_code (AU/US/GB; CN reserved but inactive), jurisdiction, locale, currency, occupation_system/version, provider_policy, effective_date and source_id. Resolve the legal employer and job location separately. TDD defines types, missing states, version mappings, effective_date, expiry and conflict rules. Preserve ANZSCO/OSCA, SOC/O\*NET-SOC and UK SOC versions; map by duties.

### Salary and sponsorship

Salary fields: min/max, currency, period, employment_type, includes_super, bonus, salary_is_predicted (true/false/unknown), source and verified_at. Separate predictions from employer-disclosed pay; unknown is not disclosed pay. Benchmark by local occupation, seniority and location. Shortage status does not imply visa eligibility.

Display sponsorship authorisation, role-specific willingness, role conditions and user work rights separately. Date policy evidence; do not assert definitive immigration eligibility. M00 decides whether Adzuna is enabled for salary reference alone or also job aggregation. Non-admission does not block the core workflow.

## 04 Company research and evidence engine

FR-03: entity resolution. FR-04: evidence collection, independence, conflicts, licensing and provenance.

| **Level** | **Source**                                                                       | **Evidentiary purpose**                                           |
|-----------|----------------------------------------------------------------------------------|-------------------------------------------------------------------|
| E1        | Official registers, regulator decisions, court rulings, formal financial filings | Directly establish corresponding facts, not workplace conditions. |
| E2        | Company websites, official JDs, corporate statements                             | Distinguish corporate statements from promotion.                  |
| E3        | Independent media, industry research, professional reports                       | Independently verify operations and industry trends.              |
| E4        | Anonymous reviews, forums, social media                                          | Experience and risk leads, not definitive findings.               |
| E0        | Unsourced inference, unverified hearsay                                          | Excluded from factual scoring.                                    |

### Entity and job authenticity

Cross-check company name, official domain, registration number and jurisdiction. Distinguish brand, parent/subsidiary, recruiter and legal employer. Fuzzy matches generate candidates only; resolve conflicts manually or suspend scoring. Check original JD, date, work location and employer. Repeated listings are clues, not proof of a ghost job.

### Eight CIP research areas and VOE scope

Identity, business model, operating health, market position, employer reputation, labour and recruitment risk, talent strategy, and career value. The MVP gathers decision-relevant evidence rather than requiring all eight. P0 VOE is limited to topics, relevance and auxiliary sentiment classification; no standalone score or mass collection. Missing reviews remain unknown without penalty.

### Evidence structure and adjudication

evidence_id, entity_id, claim_id, url, source_type, level, published_at, retrieved_at, effective_at, excerpt (where permitted), independence_group, relevance, stance, license_policy, expires_at. States: verified/disputed/pending/unknown/stale. Source rank is not a universal weight: check entity, freshness and claim relevance.

Risk findings normally require two independent sources. A direct authoritative source may establish only the fact it explicitly documents. Syndication is not independent; a single anonymous allegation remains pending. Preserve conflicting evidence. Expired, mismatched or insufficient evidence is not verified.

## 05A Six-dimensional scoring and evidence bounds

FR-05 / FR-05-A/B/C: adjustable weights; recalculate weighted coverage using effective weights; unknown is not a penalty.

| **Dimension**           | **Growth** | **Salary** | **Visa** | **Stability** |
|-------------------------|------------|------------|----------|---------------|
| Company quality         | 15         | 15         | 15       | 35            |
| Job quality             | 20         | 15         | 10       | 20            |
| Personal fit            | 20         | 15         | 15       | 15            |
| Career growth           | 30         | 15         | 15       | 10            |
| Salary / benefits       | 10         | 30         | 15       | 15            |
| Sponsorship feasibility | 5          | 10         | 30       | 5             |
| Total                   | 100        | 100        | 100      | 100           |

Six dimensions replace the five in V2; sponsorship is separate from pay and career value. These proposed presets require calibration: Growth emphasises capability fit (20%) and skills accumulation; Salary emphasises economic return; Visa emphasises employment feasibility; Stability emphasises business continuity and employment risk (company 35%).

### Calculation and normalisation

Applicable weights wᵢ ≥ 0 sum to 1; sliders normalise automatically. If sponsorship is not applicable (N/A), remove it before normalising the remaining weights; do not remove UNKNOWN. Reject all-zero weights. Display actual effective weights, not the old weight of an excluded dimension.

Let C = Σ known wᵢ and K = Σ known(wᵢ × sᵢ), where sᵢ ∈ \[0,100\]. Coverage = 100C%; known-evidence score = K/C (unknown when C=0). Overall evidence bounds = \[K, K+100(1−C)\]. Display integer scores, rounding bounds outward; this is not a statistical confidence interval.

Example: C=0.78, known score=84, K=65.52, bounds 65–88. If the other five dimensions are known and average 85, with sponsorship unknown: a 30% sponsorship weight yields C=70%, bounds 59–90; a 10% weight yields C=90%, bounds 76–87. Evidence is unchanged, but weighted coverage changes.

### Proposed display thresholds (not frozen)

C\<50%: show insufficient evidence and individual evidence only. 50%≤C\<70%: show bounds only, without application priority. C≥70%: check whether bounds cross the proposed thresholds (80/65) and evaluate independent gates. If they cross, seek more evidence. M07 must calibrate and approve thresholds before use as formal criteria.

## 05B Personal preferences and hard gates

FR-06 / FR-08-A/B/C / FR-12-A: separate personal decisions from factual research.

### Global profile and country preferences

Global Profile holds one master resume, fact/skill evidence, long-term career goals and default preferences. Country Preferences stores only local overrides: weights, salary floor and currency/period, cities, work rights, sponsorship requirements and other hard constraints. Inherit global defaults unless explicitly overridden; resetting restores inheritance. Missing visa facts remain unknown; do not inherit them as confirmed across countries.

| **Work rights / sponsorship**                         | **Rule**                                                                                                                          |
|-------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| No sponsorship needed                                 | User confirms N/A; exclude the dimension and renormalise.                                                                         |
| Current work rights; future sponsorship may be needed | Record current rights and expiry separately. User determines future sponsorship weight; do not automatically treat it as a bonus. |
| Sponsorship needed now or insufficient work rights    | May be a hard constraint; confirmed mismatch = FAIL. Never infer visa status from nationality or education.                       |
| Unknown                                               | Do not automatically mark PASS or N/A; ask the user to clarify.                                                                   |

Core fields: current_work_rights, work_rights_expiry, future_sponsorship_required, sponsorship_is_dealbreaker. Evaluate against the target role date; version and date visa policies separately.

### Hard constraints are independent of scores

| **State** | **Decision rule**                                                                                                                |
|-----------|----------------------------------------------------------------------------------------------------------------------------------|
| FAIL      | Confirmed hard-constraint violation or serious verified risk: not recommended; high scores cannot override.                      |
| UNKNOWN   | Unverified pay, sponsorship, location or work intensity: verify first, not passed. Predicted salary cannot pass the salary gate. |
| PASS      | All applicable hard constraints are adequately evidenced; then evaluate coverage and score bounds.                               |

AU MVP implements Global Profile + AU Preferences. Enable US/GB preferences only after their packs pass. Retain each country’s settings without duplicating the resume. Weight, gate and preference changes recalculate locally using existing evidence; any necessary new evidence requires user authorisation. Save preferences, effective weights and rule versions in historical snapshots.

## 06 Jev judgments and resume engine

FR-07: model tasks. FR-08: master resume. FR-09: tailored advice and reverse-interview questions.

| **Task pack** | **Narrow judgments**                                                      |
|---------------|---------------------------------------------------------------------------|
| Company       | Whether evidence supports a defined operating or risk category.           |
| Job           | Duty category, skill requirements and job quality.                        |
| Reputation    | Review topics, relevance and auxiliary sentiment; no aggregate VOE score. |
| Career        | Occupation candidates, skill accumulation and transferability.            |
| Profile       | Match redacted verified resume facts to JD requirements.                  |
| Review        | Evidence sufficiency, applicability and conflict checks.                  |

Pin jev-1.14.0. Choice classifies, Score uses a rubric, Noul checks eligibility and evidence sufficiency, and code implements Abstain. None is only a meaningful classification option, not mandatory for every question. Six task roles do not mean six models. M00 verifies official batch support, version, rate limits and billing; use batches or controlled concurrency when allowed, otherwise serial execution.

Record question/model/calibration versions, evidence IDs and raw structured outputs. Redact Profile inputs; send only authorised, necessary facts. Jev does not browse, extract open-ended text or write reports. Use rules/templates for JD extraction, query planning and narrative. A separate optional generator handles complex extraction and rewriting; decide at M00. Mark extraction failures unknown, never guess.

### Resume workflow

Parse PDF/DOCX locally → JSON Resume master + verified fact/skill evidence table → user confirms facts → JD requirements and gaps → rewrite wording/reorder using evidence IDs → user confirms → save versions and rationale. Never fabricate experience, skills or metrics. Template advice works without a generator.

P0 delivers copyable structured recommendations and text drafts only; formatted resume export is deferred. Turn unknown salary, sponsorship, hiring reason and duty allocation into reverse-interview questions. Record HR confirmations as user-provided evidence with date and source. Calibrate AU/US/GB separately. Chinese UI does not imply Chinese-language inference validation; independent Chinese model calibration is deferred.

## 07 Architecture, reuse and deployment

A local backend, but no standalone workbench. All user operations stay in the browser extension.

| **Layer**     | **Technology and responsibility**                                                                                           |
|---------------|-----------------------------------------------------------------------------------------------------------------------------|
| Extension     | WXT + React + TypeScript + MV3; shared Chrome/Edge code; side panel, settings, task polling; en and zh-CN locale resources. |
| Local API     | Python + FastAPI + Pydantic; 127.0.0.1; /v1 contract.                                                                       |
| Research Core | Provider Hub, Evidence Engine, Jev Adapter, Token Center, Security Core, Policy Registry.                                   |
| Domain        | Country Packs, company/job models, CIP, scoring/gates, Resume Evidence, templates.                                          |
| Persistence   | SQLite, persistent queue, cache, snapshots, audit; OS credential store and encrypted personal data.                         |
| QA            | Pytest, Vitest, Playwright, GitHub Actions; authorised live probes only.                                                    |

### M00 reuse audit

Verify actual VOC P0 acceptance status, real/synthetic data boundaries and a pinned Git commit first. Review files, licenses, dependencies, test coverage and portability. Classify each file as direct reuse, adapted reuse, specification-only reuse or new development. Unaccepted code is not automatically reusable. Do not claim a reuse percentage before audit.

Prioritise Jev adapters, budget gates, evidence schema, provider policy, redaction and credentials. Country Packs, company/job models, CIP, resumes and scoring are new domain work. CareerLens installs and runs independently of VOC; no premature generic-framework refactor. If VOC is not accepted, isolate reuse risk or use independently validated alternatives.

### Deployment and recovery

P0 Windows developer edition: python -m backend plus a one-click developer launcher. After M02 passes, investigate PyInstaller, port conflicts, false positives, auto-start and cross-platform packaging. Do not block M00 or core AU research. Closing the extension does not stop backend tasks; recovery after backend restart depends on persisted state, not BackgroundTasks.

## 08 API contracts and persistent tasks

Initial contract: /v1 with pairing authentication. Freeze the complete OpenAPI design in the TDD before M01.

| **Endpoint (all under /v1)**                      | **Responsibility**                                                                                              |
|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| GET /health; GET /capabilities                    | Minimal health; protocol, supported countries, locales, models, features, minimum extension version.            |
| POST /research; GET /tasks                        | 202 + task_id; paginated task list and idempotency key.                                                         |
| GET /tasks/{id}; POST /tasks/{id}/cancel          | Status, partial results and halt remaining steps.                                                               |
| GET /company/{id}; POST /score                    | Cached company evidence; local recalculation.                                                                   |
| POST /resume/import; GET /resume                  | Import and list master resumes.                                                                                 |
| POST /resume/match; POST /resume/advice           | Matching and traceable advice.                                                                                  |
| DELETE /resume/{id}                               | Delete and report associated cleanup state.                                                                     |
| GET /providers/status; PUT /providers/{id}/config | Redacted configuration and connectivity.                                                                        |
| GET /usage                                        | Actual/estimated costs, unknown charges and budget.                                                             |
| Additional contracts: pairing / preferences       | TDD defines pairing, global/country preference read/update, version/conflict handling and UI-locale preference. |

### Two-layer idempotency and state

Tasks: QUEUED → RUNNING → PARTIAL / SUCCEEDED / FAILED / CANCELLED. Use task key + normalised request hash; reject the same key with a different request. Resume completed steps without re-executing them. Provider calls: PENDING → IN_FLIGHT → SUCCEEDED / FAILED / BILLING_UNKNOWN / CANCELLED. Ledger records hashes, receipts, cost and task ID.

Do not automatically retry unknown billing. Verify provider receipts or get explicit approval before retrying. Cancellation does not guarantee a refund or recall of a submitted request; retain partial results. TDD defines transitions, cancellation races, recovery, error codes, pairing, permissions, preference snapshots and schemas. M01 implements and verifies the frozen contract.

## 09A Security, licensing and release

FR-10 / FR-11: local-first is not absolute security; external provider data remains subject to licensing.

### Local service and personal privacy

Store API keys in the OS credential store or encrypted storage with explicit key management; never in JS, logs or repositories. Bind to 127.0.0.1 only; validate Host, allowlist extension Origin, require random pairing tokens and rate limits. Validate URLs, redirects and private addresses against SSRF/DNS rebinding; check file types, sizes and malicious content.

Parse resumes locally and encrypt stored personal data. Redact, minimise and authorise inputs before sending to models. Never send full resumes or PII to search APIs. Treat JDs, webpages and employee reviews as untrusted inputs; constrain tools, output schema and execution permissions.

Deletion includes original files, extracted text, evidence tables, rewritten versions, related caches, personal snapshots and temp files. Handle WAL, backups and log remnants. Retain only necessary PII-free billing records. Do not promise to recall third-party data or eliminate physical device remnants. Administrator-level malware is outside the security guarantee.

### Provider Policy Registry

Record terms_version, personal/commercial_use, cache_allowed, TTL, attribution, export, redistribution, access restrictions and review date. Deny restricted collection, caching and export when permission is unconfirmed. Enforce attribution, rate limits, storage and export controls in code, not just README. Never bypass login, paywalls, CAPTCHA or platform authorisation.

### Extension stores and open-source release

P0-MVP may use developer-loaded builds. Before full P0 release, review current Chrome Web Store and Microsoft Edge Add-ons policies, least-privilege permissions, data disclosures, privacy policy, and BYOK/local backend installation instructions. Keys are not uploaded to a CareerLens service; authorised necessary information may be sent to providers. Store approval is an external dependency, not guaranteed.

Maintain LICENSE, THIRD_PARTY_NOTICES, ATTRIBUTION, DATA_SOURCE_POLICY, PRIVACY, SECURITY and SBOM. Core code is proposed as MIT; preserve third-party licenses, NOTICE, copyright and modification notices as required.

## 09B Cost, caching and decision snapshots

FR-10 / FR-12: screen first, then research; hard budget gates and two-layer idempotency.

| **Policy**     | **Proposed defaults (approve after testing)**                                                                                                                |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Budget         | If free quota is 1,000 credits: 600 routine, 200 priority, 200 contingency; hard limit follows actual account.                                               |
| Quick research | Three Basic Search queries, extract 2–3 key pages; Research endpoint disabled by default.                                                                    |
| Fallback       | Brave only when authorised, configured and within budget; otherwise cache or partial results.                                                                |
| Call ledger    | Reserve estimated cost; record actual charges, tokens/credits, status and receipt. Reserve budget for unknown charges.                                       |
| Cache TTL      | Registry 90 days; business 30; news 7; risks 1–3; jobs 1; filings/policies by version and effective period.                                                  |
| Recalculation  | Zero API calls for weight/constraint/preference changes; resume changes rerun only necessary matching; refresh stale evidence with budget and authorisation. |

### History and replay

Save evidence versions, source and expiry, Jev question/model/calibration versions, outputs, weights, preference version, gate rules, costs and decisions. P0 includes history and local recalculation; multi-job comparisons are P1 candidates. Replay rules using the original snapshot. Create a new record for comparisons with newer versions. On resume deletion, invalidate or anonymise related replays; auditing is not a reason to retain personal data.

### Cost and boundary acceptance

M00 records actual provider plans, billing units and authorised budgets. M02 tests latency, retry, cancellation and unknown billing. Explicitly mark missing configuration, quota exhaustion, timeout and license denial. Failover cannot bypass budget. Without Adzuna or a generator, allow unknown salary, rule-based extraction and template advice.

## 10A Milestones and phased delivery

M00 is conditionally authorised; do not start M01 before M00 acceptance and TDD freeze.

| **Module**    | **Deliverables and gates**                                                                                                         |
|---------------|------------------------------------------------------------------------------------------------------------------------------------|
| M00           | Feasibility, VOC audit, minimal live probes, provider choices and cost baseline.                                                   |
| M01           | Chrome/Edge + FastAPI + SQLite foundation, synthetic demo, CI, frozen OpenAPI; en/zh-CN locale framework and initial resources.    |
| M02           | Jev/Tavily, credentials, budget, persistence, licence gates and live receipts; packaging spike only after pass.                    |
| M03           | Manual/permitted ATS import, JD normalisation, authenticity clues.                                                                 |
| M04           | Domain, registry ID and legal employer; human resolution of ambiguous names.                                                       |
| M05           | Evidence ranking, independence, provenance, conflicts, cache and minimal CIP.                                                      |
| M06-A · AU    | Australian company, occupation, salary, visa and policy data.                                                                      |
| M07           | Six Jev task packs, rubrics, abstention, AU calibration and approved thresholds.                                                   |
| M08           | Master resume, skill evidence, country preferences and privacy deletion.                                                           |
| M09           | Six dimensions, coverage, bounds, hard gates and zero-API recalculation.                                                           |
| M10           | Resume advice, questions to confirm, history list and template reports.                                                            |
| AU Gate · MVP | E2E case + independent labelled tests + security, cost and bilingual UI acceptance. Fantuan only one permitted personal test case. |
| M06-B · US    | After AU Gate, US pack + independent calibration, regression and acceptance.                                                       |
| M06-C · GB    | After US Gate, GB pack + independent calibration, regression and acceptance.                                                       |
| M11 · P0-R    | Three-market joint acceptance, security review, release materials, both browsers, bilingual UI and replay.                         |

The AU MVP is usable upon acceptance without waiting for US/GB. Extensions reuse the core and meet individually approved data and quality gates. Do not pre-build other countries.

## 10B M00 deliverables and M01 entry

M00 is not product development. No PyInstaller spike; no fabricated probes or billing records.

| **Deliverable** | **Content**                                                                             |
|-----------------|-----------------------------------------------------------------------------------------|
| M00-01          | VOC acceptance, pinned commit and four-category file-level reuse matrix.                |
| M00-02          | Third-party components, versions, licences, dependency risks and attribution.           |
| M00-03          | Provider authorisation, licence, cache/export and use-scope matrix.                     |
| M00-04          | Minimal real API or official data retrieval receipts for AU/US/GB, recorded separately. |
| M00-05          | Jev 1.14.0 protocol, Choice/Score/Noul, batch/concurrency/rate limits.                  |
| M00-06          | Adzuna decision: coverage, predicted salary, summaries, actual price and licence.       |
| M00-07          | Generator decision, costs, redaction and template fallback.                             |
| M00-08          | Authorised budget, billing and latency baseline; success, failure and unknown billing.  |
| M00-09 / 10     | Risks/blockers, final feasibility report and owner sign-off.                            |

### TDD requirements before M01

Architecture and dependencies; complete OpenAPI schemas and errors; SQLite and task state machines; Country Pack fields and effective_date rules; six scoring rubrics, evidence requirements and calibration plan; Jev questions/redaction/abstention/replay; security/licensing/budget/idempotency; test matrix and store compliance; bilingual UI and future locale/country adapter contracts.

Draft the TDD first; revise and freeze after M00 evidence. Fix rubric anchors, minimum evidence and calculation contracts before M01. Calibrate and approve empirical thresholds and sample sizes in M07. Mark suppliers lacking credentials, authorisation or receipts BLOCKED/UNVERIFIED, never PASS. The owner must explicitly approve deferral of optional or later-market blockers; AU mandatory dependencies cannot pass without evidence.

## 11 Acceptance criteria and review status

Conditionally approved, pending M00 and TDD gates. Proposed numeric thresholds are not approved results.

| **Scenario**                           | **Mandatory behaviour**                                                                                                                  |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Entity confusion / stale evidence      | No automatic merge; suspend or confirm manually; stale is not verified.                                                                  |
| Anonymous allegation / no VOE          | Pending; syndicated sources not independent; unknown is not penalised.                                                                   |
| Predicted salary / unknown sponsorship | Cannot pass hard constraints; confirmed mismatch = FAIL.                                                                                 |
| Low coverage / weight changes          | Approved thresholds; recalculate coverage and bounds without external calls.                                                             |
| Country preferences / sponsorship N/A  | AU settings and inheritance; remove N/A and renormalise; retain UNKNOWN.                                                                 |
| Resume and injection                   | No fabricated facts, credential leaks or malicious-text rule changes.                                                                    |
| Recovery, timeout, cancellation        | Reuse completed steps; no automatic retry of unknown billing.                                                                            |
| Budget and licence                     | Hard stop or permitted fallback; prevent unauthorised access/storage/export.                                                             |
| Deletion / local attack                | Related cleanup; deny unauthorised requests; test residue boundaries.                                                                    |
| Localisation                           | English default and zh-CN switch; equivalent decision meaning, language persistence, no clipping or missing keys; source text preserved. |
| Extensions and joint acceptance        | Independent labelled tests and regression per country; both browsers, replay and release materials.                                      |

### Quality calibration and approval

Coverage thresholds of 50/70%, score boundaries of 80/65, four presets and roughly 30 initial labelled jobs per country are proposals. Approve AU in M07; approve US/GB individually. Separate calibration and independent acceptance sets; cover private firms, public companies, unknown pay and same-name entities. Report sample limitations.

Measure entity mismatch, risk false positives, evidence citation accuracy, Jev abstention/judgment, resume factual fidelity, cost and latency. All critical safety and no-fabrication cases must pass. M11 checks approved quality thresholds, not merely flow completion; do not impose unapproved numbers.

Pending sign-off: provider admission, Adzuna/generator, M00 probe budget, thresholds/sample approval, real-case permission, bilingual UI scope update and TDD freeze. M01 is not authorised.

## Appendix A Candidate APIs and open-source references

Official reference pages and candidate repositories below are for M00 validation. No live calls, licensing audit or source-code audit have been completed for this revision.

| Category | Reference |
| --- | --- |
| AU | <https://abr.business.gov.au/Tools/WebServices><br><https://www.jobsandskills.gov.au/data><br><https://www.abs.gov.au/><br><https://www.fairwork.gov.au/><br><https://immi.homeaffairs.gov.au/> |
| US | <https://data.sec.gov/><br><https://www.onetcenter.org/database.html><br><https://www.bls.gov/developers/><br><https://www.uscis.gov/> · <https://www.dol.gov/> |
| GB | <https://developer.company-information.service.gov.uk/><br><https://www.ons.gov.uk/><br><https://www.gov.uk/government/publications/register-of-licensed-sponsors-workers> |
| Search / ATS | <https://docs.tavily.com/> · <https://brave.com/search/api/><br><https://developers.greenhouse.io/><br><https://github.com/lever/postings-api><br><https://developers.ashbyhq.com/docs/public-job-posting-api><br><https://developer.adzuna.com/> |
| Open-source candidates | <https://github.com/wxt-dev/wxt> · <https://github.com/shadcn-ui/ui><br><https://github.com/Dipeshtripathi13/jevmatch><br><https://github.com/srbhr/Resume-Matcher><br><https://github.com/jsonresume/resume-schema><br><https://github.com/rapidfuzz/RapidFuzz> · <https://github.com/microsoft/presidio><br><https://github.com/speedyapply/JobSpy> (adapter design reference only) |

M00 verifies the actual Jev provider protocol and authorisation, PyMuPDF/python-docx licenses, dependency compatibility and security. Candidate components are not approved dependencies.

## Appendix B V5.1 → V5.2 change log

Retain the frozen architecture; do not reopen pure-extension versus local-backend debate.

| **Review topic**                     | **Disposition / location**                                                                                                   |
|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| P0 scope and markets                 | Accepted: AU MVP → US → GB through separate gates; other countries are candidates. §01, §10                                  |
| UI, history and demo                 | Accepted: list/recalculate, synthetic demo, no formatted export. Updated for English-default / zh-CN UI in P0. §02, §06, §07 |
| Six dimensions, coverage and weights | Accepted/corrected: exclude N/A; weights change coverage; obtain more evidence when bounds cross thresholds. §05A            |
| Country preferences and visas        | Accepted: global master + local overrides; work rights, expiry and future needs; PASS/FAIL/UNKNOWN. §05B                     |
| Jev and VOE                          | Frozen roles; None not mandatory; controlled concurrency candidate; Profile redaction; no standalone VOE score. §04, §06     |
| Adzuna / generator                   | Accepted: M00 decides admission and use; optional dependencies. §03, §10B                                                    |
| VOC reuse                            | Accepted: verify status and pinned commit, then four-category audit; no promised reuse rate. §07                             |
| Packaging and cases                  | Corrected: packaging spike after M02; real Fantuan not sole test or default demo. §07, §10A                                  |
| Thresholds and testing               | Corrected: M07 calibration and approval; separate acceptance set; M11 verifies approved thresholds and mandatory safety. §11 |
| Store compliance                     | Accepted: current policy, privacy disclosure, licence gates, minimum privileges. §09A                                        |

### Document boundaries and next steps

This document translates the Chinese V5.2 baseline and incorporates the requested bilingual UI scope update. VOC source reuse, live APIs, account prices and data rights remain unverified; full TDD/OpenAPI and calibration are not yet completed. Weights and thresholds are proposals. M00 evidence and owner sign-off are required before TDD freeze and M01.

Sequence: V5.2 → TDD draft → M00 implementation instructions → M00 acceptance → TDD freeze → M01.
