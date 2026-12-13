# Hunter 0.12.0 — Intelligent Alert Triage & Correlation

## Included
- Explainable deterministic first-pass triage: severity baseline, high-interest indicator hints, raw-evidence completeness penalty, risk score, confidence and rationale.
- Validated extraction of host, user, IP, file hash and process indicators.
- Conservative time-bounded correlation: 30-minute window and shared IP/user/hash/process required. A shared host alone is insufficient.
- Exact event fingerprint marks duplicate candidates and links them to the existing case; it does not close or delete either finding.
- New Triage workspace and API endpoints:
  - `GET /api/v1/triage/summary`
  - `POST /api/v1/triage/run?limit=500`
- Additive database migration for triage fields on findings.
- System audit events for correlation and duplicate candidates.

## Safety boundaries
This release does not claim a deterministic heuristic can establish a true or false positive. Verdicts remain `needs_review` or `duplicate_candidate`. No alerts are automatically closed, suppressed, deleted, or contained. Risk score is a prioritization hint, not a probability.

## Operational notes
- Existing data is retained. The new triage fields are added with safe defaults.
- Run triage from the Triage workspace after upgrade to assess existing findings.
- Ingestion applies the same first-pass triage to newly inserted findings.
- Correlation only considers non-demo findings within a 30-minute event-time window.
