# Hunter 0.15.1–0.15.3 — Investigation lifecycle completion

## 0.15.1 — Multi-alert investigation and timeline

- Case investigations use a queue-time snapshot of up to 50 linked findings.
- Reports expose a deterministic chronology using stored finding creation timestamps, source, severity, status, triage verdict and risk score.
- Strong-indicator relationships are calculated using Hunter's existing correlation rules. Host-only overlap is not considered sufficient evidence.
- Relationship records include matched indicator evidence and explicitly state that correlation is not proof of causation.
- Raw event payloads remain excluded from LLM prompts unless `HUNTER_LLM_INCLUDE_RAW_PAYLOAD=true`.

## 0.15.2 — Autonomous duplicate handling

- Ingestion-time exact fingerprint matches are identified as duplicate candidates and linked to the original finding's active case when safe.
- `GET /api/v1/duplicates/summary` reports linked, unlinked and conflicting candidates.
- `GET /api/v1/duplicates` lists duplicate and original finding references.
- `POST /api/v1/duplicates/process` supports a dry-run preview by default and an explicit apply operation.
- Automatic relinking requires the original finding to exist, the exact fingerprint to match, and the original to have a valid active case.
- A duplicate already attached to another active case is a conflict and is not moved automatically.
- The original and duplicate records remain intact. No closure, deletion, suppression, benign disposition, containment or response action occurs.

## 0.15.3 — Investigation dashboard and analyst review

- `GET /api/v1/investigations/summary` provides execution and analyst-review counts.
- Investigation history filters by status, review status and finding/case scope.
- Reports display the timeline, cross-alert relationships, AI report, evidence records and analyst review.
- Analysts can approve, reject or escalate a completed investigation, record a verdict and notes, and retain authenticated attribution in the audit log.
- Review decisions do not alter finding status or trigger response actions.

## Database and compatibility

- No new database tables or destructive migrations are introduced in 0.15.1–0.15.3.
- Existing 0.15.0 `investigations`, `findings`, `cases`, `platform_configs` and `audit_events` structures are reused.
- Existing authentication, RBAC, encrypted configuration, Splunk/Defender/ServiceNow connectors and case workflow remain in place.
