# Hunter 0.15.0 — Case-level autonomous investigation

## Purpose

Extend single-finding AI investigation into one asynchronous, evidence-led investigation across all findings linked to a case.

## Included

- Case investigation queue endpoint: `POST /api/v1/cases/{case_id}/investigate`.
- Captures a chronological snapshot of up to 50 linked findings, including normalized fields, triage context and raw event payloads.
- Stores scope and context on the existing investigations table using additive columns; existing finding investigations remain compatible.
- Prevents duplicate queued/running case investigations for the same case.
- Worker passes the complete case context to the investigation engine.
- AI prompt requires a finding-by-finding assessment, combined chronology, evidence-backed relationship analysis, and explicit separation of observed facts from inference.
- Read-only evidence collection remains limited to configured Splunk, Defender and ServiceNow tools. No containment, alert closure, suppression, or other response action is performed.
- Case workspace includes an **Investigate entire case** action; runs are tracked in Investigations.

## Safety and limitations

- Investigation uses the current LLM provider and connected read-only integrations.
- Raw payload forwarding remains controlled by `HUNTER_LLM_INCLUDE_RAW_PAYLOAD`; when disabled, raw payloads are removed before the LLM request.
- A maximum of 50 findings is included per case run.
- The finding snapshot is taken when the job is queued; later case changes do not silently alter the investigation context.
- This milestone does not auto-trigger investigations on ingestion, assign verdicts to findings, close alerts, or execute response actions.

## Database compatibility

Three nullable-compatible/defaulted columns are added to `investigations`: `scope_type`, `scope_id`, and `context_json`. Existing rows default to finding scope and empty context. Migration is additive and does not rebuild tables.


## 0.15.0 corrected release additions

- Case-level investigation queues up to 50 linked findings in chronological context and prevents duplicate active case runs.
- The investigation report includes a deterministic event timeline built from linked finding timestamps and provenance fields.
- The Investigations workspace shows scope, progress, evidence, and analyst review state.
- Analysts can approve, reject, or escalate a completed investigation and record a verdict and notes. Every review is attributed to the authenticated user and written to the audit log.
- Exact duplicate findings are linked to the existing case as duplicate candidates; source findings are retained and are not automatically closed or deleted.
- Existing database upgrades are additive; no volume reset or destructive migration is required.
