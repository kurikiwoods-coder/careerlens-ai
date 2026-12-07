# Data source policy

Based on PRD V5.2 §09A, Provider Policy Registry. For each source, record: terms_version, personal / commercial use, cache_allowed, TTL, attribution, export, redistribution, access restrictions, and review date.

Status for every source below: permission unconfirmed — deny restricted collection, caching, and export until confirmed. Enforce these controls in code, not just in this document.

## Australia (AU)

- ABN Lookup — legal entity
- JSA / ABS — occupation and pay data
- Fair Work — labour policy
- Home Affairs — visa policy

## United States (US)

- SEC EDGAR — filings (does not cover all private firms)
- O*NET / BLS — occupation and pay data
- USCIS / DOL — visa and labour policy

## United Kingdom (GB)

- Companies House — company records
- ONS — statistics
- GOV.UK Register of Licensed Sponsors — sponsor status (does not prove role-specific willingness)

## Common

- Tavily — search (P0 core)
- Brave — search backup, only when authorised, configured, and within budget
- Greenhouse, Lever, Ashby — permitted public ATS / JobPosting data
- Adzuna — candidate only; M00 decides admission and use
