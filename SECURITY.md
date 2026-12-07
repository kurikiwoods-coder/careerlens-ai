# Security Policy

## Reporting a vulnerability

Do not report a vulnerability in a public issue, and do not post secrets, exploits, or personal data in a public issue. Use GitHub's private vulnerability reporting for this repository.

## Local backend and credentials

- API keys and other secrets are stored in the operating-system credential store or managed encrypted storage, never in JavaScript, logs, or the repository.
- The local backend binds to 127.0.0.1 only. It validates the Host header, allows only the extension Origin, and requires a random pairing token.
- Validate URLs, redirects, and private addresses against SSRF and DNS rebinding. Check file types, sizes, and malicious content on import.

## Resumes and personal data

- Resumes are parsed locally. Stored personal data is encrypted.
- Redact, minimise, and authorise inputs before sending anything to a model. Never send a full resume or personal data to a search API.
- Treat job descriptions, web pages, and employee reviews as untrusted inputs.

## Deletion

Deletion covers original files, extracted text, evidence tables, rewritten versions, related caches, personal snapshots, and temporary files. Handle SQLite WAL files, backups, and log remnants. Retain only necessary PII-free billing records.
