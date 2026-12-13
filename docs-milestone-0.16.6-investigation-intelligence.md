# Hunter 0.16.6 — Investigation Intelligence & Case Correlation

## Objective

Make existing case evidence easier to investigate by presenting a reproducible timeline and exact-match pivots across findings linked to the same case.

## Delivered

- Deterministically extracts IPv4 addresses, domains, email addresses and MD5/SHA1/SHA256 hashes from finding entity, title, description and raw payload.
- Produces a case timeline from finding creation, investigation records and timestamped stored evidence.
- Identifies entities appearing in multiple findings in the same case.
- Exposes all extracted entities as pivots with the finding IDs where they appeared.
- Displays relationship summary, entity pivots and timeline in the existing Case workspace.

## Evidence semantics

Relationships are exact normalized entity matches only. The feature does not infer that two events are causally related, does not attribute activity to a threat actor, and does not claim that a pivot is malicious. Analysts should use the values to guide follow-up searches.

Timeline timestamps are those already stored in Hunter records/evidence. The feature does not fabricate event times or infer missing timestamps.

## Compatibility and data safety

- No database schema migration or new table is required.
- No new environment variables or external providers are required.
- Existing records are read only.
- Existing cases, findings, investigation runs, agent conversations, memory, configuration and integrations remain intact.
- Existing case APIs retain their fields and add an `intelligence` object to case detail responses.

## Validation

- Unit tests cover IOC extraction, exact-match relationships, timeline construction and the no-inference rule.
- Python compilation and the API test suite should be run before deployment.
- A full Docker/Vite production build must be verified in the deployment environment if it is unavailable during package preparation.
