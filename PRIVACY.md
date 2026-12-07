# Privacy

CareerLens AI is local-first. There is no CareerLens account, cloud sync, or central server for your job research.

## What stays local

- Your master resume and verified facts are stored locally.
- Resumes are parsed locally (PDF / DOCX). Stored personal data is encrypted.
- Research tasks, evidence, caches, and decision snapshots are stored in local SQLite.

## What is sent, and how

- Inputs to models are redacted, minimised, and authorised first. Jev receives only structured questions and the evidence needed to answer them.
- Never send a full resume or personal data to a search API.
- Treat job descriptions, web pages, and employee reviews as untrusted inputs.

## Deletion

Deleting a resume deletes the original files, extracted text, evidence tables, rewritten versions, related caches, personal snapshots, and temporary files. Handle SQLite WAL files, backups, and log remnants. Retain only necessary PII-free billing records. We cannot recall data already sent to a third-party provider, or eliminate physical device remnants.
