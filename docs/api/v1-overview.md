# API v1 overview

Complete OpenAPI schemas and errors are frozen in the TDD before M01; this is an overview only.

All endpoints are under `/v1`, on 127.0.0.1, with pairing authentication.

| Endpoint | Responsibility |
| --- | --- |
| GET /health | Minimal health |
| GET /capabilities | Protocol, supported countries, locales, models, features, minimum extension version |
| POST /research | Start research; 202 + task_id |
| GET /tasks | Paginated task list, idempotency key |
| GET /tasks/{id} | Status, partial results |
| POST /tasks/{id}/cancel | Halt remaining steps |
| GET /company/{id} | Cached company evidence |
| POST /score | Local recalculation |
| POST /resume/import | Import a master resume |
| GET /resume | List master resumes |
| POST /resume/match | Match resume facts to JD requirements |
| POST /resume/advice | Traceable advice |
| DELETE /resume/{id} | Delete and report associated cleanup state |
| GET /providers/status | Redacted configuration and connectivity |
| PUT /providers/{id}/config | Provider configuration |
| GET /usage | Actual / estimated costs, unknown charges, and budget |

Pairing, global / country preference read and update, version / conflict handling, and UI-locale preference are defined in the TDD.
