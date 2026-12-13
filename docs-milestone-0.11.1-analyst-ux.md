# Hunter 0.11.1 — Analyst UX & Auditability

## Ask Hunter output rendering
- Markdown headings, bold text, lists and fenced code blocks render as formatted content.
- Pipe-delimited Markdown result tables render as responsive tables.
- Copy controls are available for the full response, table data (tab-separated), and code blocks.

## Case audit history
- The Audit Logs workspace lists the latest 300 audit events.
- Filters: all activity, case activity, and user activity.
- Audit rows include actor display name and email in addition to the immutable actor user ID.
- Case updates, notes, finding links and merges are recorded by the existing case mutation endpoints.

## Case assignment
- The case owner field is now a selector populated from active registered users with Analyst, Senior Analyst or SOC Manager roles.
- Existing owner values remain selectable so legacy assignments are not silently erased.
- The API continues to store the selected display name in the existing owner field; no schema migration is required.

## Upgrade
This is an additive application update and does not require a database migration. Keep the existing `.env`, Compose project name and database volumes.
