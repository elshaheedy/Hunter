# Hunter 0.11.0 — Case-Centric SOC Operations

## Scope delivered
- Case detail API returns linked findings, recent investigation summaries and analyst notes.
- Case list includes linked finding counts.
- Analysts can update case title, severity, owner and lifecycle status.
- Analysts can add durable notes. Note creation is attributed to the authenticated user and written to the audit log.
- Analysts can link a finding to an existing case.
- Analysts can merge one case into another. All source findings move to the destination; the source remains with status `merged` and a `merged_into` reference. Merge is audited on both cases.
- UI provides a case workspace with editable metadata, finding list, notes and manual merge controls.
- Database changes are additive: `case_notes` table and nullable case merge metadata.

## Guardrails
- Correlation suggestions are not yet autonomous. This release requires an analyst to choose the destination case.
- Merge never deletes a finding, source payload, investigation, or source case.
- Merged cases are read-only for case edits, notes and new finding links.
- No alert closure, endpoint containment, or external connector actions are performed.

## Validation
Backend compilation and automated API tests are run as part of packaging. Frontend build is validated where project dependencies are available.
