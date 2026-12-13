## 0.16.7 — Premium Case Intelligence Workspace

- Replaces the text-only case intelligence section with an analyst-oriented evidence workspace.
- Adds an entity inventory with type filters, selected-entity detail, linked findings and copy action.
- Adds a relationship map connecting findings to exact shared entities; the graph is explicitly limited to supported exact matches.
- Adds a chronological timeline with event-kind markers, timestamps, source and finding references.
- Adds responsive layouts, empty states, evidence provenance labels and clear no-inference messaging.
- No database schema changes, new permissions, external dependencies or automatic response actions.

## 0.16.6 — Investigation Intelligence & Case Correlation

- Added deterministic extraction of IP addresses, domains, email addresses and MD5/SHA1/SHA256 hashes from linked case finding context and stored investigation evidence.
- Added case timeline entries for finding creation, investigation activity and timestamped evidence collection.
- Added exact-match entity relationships across findings in the same case, with linked finding references.
- Added entity pivots and timeline/relationship panels to the Case workspace.
- Explicitly labels relationships as exact entity matches; does not infer causality, threat attribution or unsupported relationships.
- Uses existing case and investigation records; no new database tables, external services or environment variables.
- Preserves existing cases, findings, investigations, conversations, memory, integrations and persistent volumes.

## 0.16.5 — Live Investigation Progress

- Added persisted, user-scoped progress records for specialized-agent runs.
- Added a conversation progress endpoint that reports the actual current backend stage and completed tool/search counts.
- Instrumented agent execution stages for planning, Splunk index discovery, sourcetype discovery, Splunk searches, Defender hunting, ServiceNow lookups and evidence synthesis.
- Updated Agent Studio to poll the authenticated progress endpoint and display real execution stages, tool-call counts, search counts and elapsed time.
- Progress is recorded in a new additive database table created by the existing metadata initialization; existing conversations, memory, configuration and persistent volumes are preserved.
- Progress access is scoped to the owning user and conversation.
- No simulated progress stages, streaming claims, response actions or production changes were introduced.

# Changelog

## 0.16.1 — Specialized SOC Agents

- Added Threat Hunter and Detection Engineering specialist agents with independent system prompts.
- Added per-user, per-agent conversation histories and persistent memory notes with explicit confidence labels.
- Added administrator-only agent system-prompt configuration.
- Added read-only Splunk index/sourcetype discovery and bounded SPL search tools for both agents.
- Detection Engineering can propose and evaluate SPL/Sigma logic; production deployment remains outside agent permissions and requires human approval.
- Replaced the AI Agents and Threat Hunting placeholders with the Agent Studio chat interface.
- Preserved the 0.16.0 Threat Intelligence functionality and existing database/volume model.

## 0.16.0 — Threat Intelligence & Investigation Enrichment

- Added configurable VirusTotal, AbuseIPDB, AlienVault OTX and MISP enrichment providers.
- Added extraction of public IPv4 addresses, domains and MD5/SHA1/SHA256 hashes from finding and case evidence.
- Added case-level and finding-level enrichment APIs with per-provider attribution, timestamps and normalized match results.
- Added configurable 1–168 hour cache (six-hour default), bounded provider responses, concurrent lookups and independent provider failure handling.
- Added Threat Intelligence workspace for provider status, case enrichment and enrichment history.
- Provider secrets use the existing encrypted Configuration Center; no credentials are returned to the browser.
- Manual enrichment and automatic enrichment during AI investigations are independently opt-in and disabled by default; no alert closure, suppression or response actions are performed.
- Added regression tests for IOC extraction, private IP exclusion, deduplication, caching keys, provider isolation and result summaries.

# Hunter release notes

## 0.15.3 — Investigation dashboard and analyst review
- Added investigation summary metrics for queued, running, completed, failed, pending review, approved, rejected and escalated runs.
- Added investigation history filters by execution status, review status and scope.
- Expanded report review presentation with timeline context, cross-alert relationships, source evidence and explicit analyst decisions.
- Preserved analyst attribution and audit events; review does not close findings or execute response actions.

## 0.15.2 — Autonomous duplicate handling
- Added duplicate-candidate summary and review APIs.
- Added dry-run preview and explicit execution for exact-fingerprint duplicate link reconciliation.
- Automatically links only when the original finding has a valid active case and the duplicate does not already belong to a different active case.
- Preserves both original and duplicate findings and their existing open/closed state; never deletes, suppresses, closes or responds to alerts.
- Added system and analyst audit records for completed duplicate linking.
- Added a Duplicate Handling workspace with preview-before-apply controls and conflict visibility.

## 0.15.1 — Multi-alert investigation and timeline
- Expanded case investigation output into a normalized chronological timeline with finding IDs, source, severity, status, risk score, triage verdict and event descriptions.
- Added strong-indicator cross-alert relationship edges with explicit evidence and a warning that shared indicators do not prove causation.
- Added timeline summary metadata and stable UTC ordering; timestamps are labelled as stored finding creation times rather than inferred source-event times.
- Preserved the case snapshot limit of 50 findings and existing asynchronous queue protections.

---

## 0.15.0 — Autonomous Case Investigation

- Added asynchronous multi-alert investigation across all findings linked to a case.
- Added case investigation snapshots, duplicate active-run protection, and case-level evidence synthesis.
- Added **Investigate entire case** to the case workspace and case scope to investigation history.
- Kept evidence collection read-only; no alert closure, suppression, containment, or response actions.

## 0.14.1 — Alert workflow UI hotfix

- Rendered the analyst workflow controls directly inside each repeated alert group on the Correlation page.
- Included persisted workflow state in the correlation API response so status, owner, disposition and notes appear after reload.
- Stabilized repeated-group identifiers using rule, host, user and the first finding so later alerts do not detach saved workflow state.
- No changes to source findings, case lifecycle or automatic response behavior.

## 0.14.0 — Intelligent Alert Lifecycle & Analyst Workflow

- Added persistent analyst workflow state for repeated-alert groups: new, acknowledged, investigating, escalated and resolved.
- Added group assignment, analyst disposition (undetermined, true positive, false positive, benign, duplicate) and investigation notes.
- Added stable repeated-group IDs based on detection rule, host, user and the first finding in the group so routine new alerts do not invalidate existing workflow state.
- Added `PATCH /api/v1/alert-groups/{group_id}/workflow` API with authenticated actor attribution.
- Added audit events for group workflow changes; notes include author and timestamp.
- Added Correlation workspace controls for status, assignment, disposition and notes.
- Preserved individual source findings and existing repeated-group identity rules; no automated closure, suppression, case merging or incident declaration.
- Read-only users cannot modify alert group workflows.
- Added regression tests for persistence, audit attribution and read-only access enforcement.

## 0.13.2 — Repeated Alert Grouping

- Added a separate repeated-detection grouping model, distinct from evidence-backed security incident correlation.
- Repeated groups are keyed by detection rule + affected host + triggered user; different hosts and different users are kept in separate groups.
- Extracts host/user scopes from each associated Splunk search result so one fired alert with multiple event results can contribute to the correct separate scopes.
- Missing host/user dimensions are explicitly represented as `not reported`; Hunter does not guess or merge missing identities with known ones.
- Groups only repeated occurrences within the selected maximum inter-trigger time gap; single occurrences remain individual findings.
- Added first-seen/last-seen, occurrence count, highest severity, scope explanation and individual finding list.
- Redesigned Correlation workspace into two distinct sections: Repeated Alert Groups and Evidence-backed Incident Relationships.
- Preserves all original findings; no automatic case merging, closure, suppression or incident declaration.
- Added regression tests for host separation, user separation, unknown identity handling and multiple host/user pairs in one alert result set.

## 0.13.1 — Correlation Quality Fix

- Excluded common service identities (including `NT AUTHORITY\\IUSR`) from correlation evidence.
- Excluded generic Windows processes (including `cmd.exe`, `powershell.exe`, `svchost.exe` and common system processes) as standalone correlation indicators.
- Reworked scoring: file hashes and IP addresses are primary evidence; user/process overlap must be specific and independently corroborated.
- Removed perfect scores caused by simply adding several low-specificity signals.
- Reworked the Correlation page to show concise group summaries and distinct evidence rather than repeating every pairwise edge.
- Added regression coverage for common service-account and generic-process noise.

## 0.13.0 — Advanced Alert Correlation

- Added weighted, explainable correlation evidence across shared file hashes, IP addresses, users and process indicators.
- Shared hash/IP/user/process indicators contribute different weights; multiple independent indicator types increase the score. Hostname overlap is contextual only and never sufficient by itself.
- Expanded ingestion-time correlation lookback from 30 minutes to 2 hours.
- Added read-only `GET /api/v1/correlation/clusters` endpoint with configurable 1–168 hour time window, cluster membership, edge evidence, confidence, timestamps and severity context.
- Added a Correlation workspace page with time-window selection, cluster summaries, finding timelines and evidence links.
- Correlation suggestions do not merge cases, close alerts or suppress findings.
- Added regression tests for multi-signal scoring and rejection of host-only correlation.

## 0.12.1 — Splunk fired-alert ingestion

- Replaced generic SPL-based Splunk alert ingestion with the Splunk Enterprise fired-alert REST collection used by the Fired Alerts UI (`/servicesNS/-/-/alerts/fired_alerts/-`).
- Imports individual fired-alert instances, preserving saved-search name, severity, trigger timestamp, SID and source metadata.
- Uses a stable SHA-256-derived external ID to deduplicate repeated syncs without truncating long Splunk instance identifiers.
- Best-effort retrieves up to 20 associated search-job result rows per fired alert when its SID remains available; metadata ingestion still succeeds if a search job has expired or its results are unavailable.
- Removed the obsolete Alerts SPL search setting from Configuration Center and Compose wiring.
- Added regression coverage for fired-alert REST retrieval, severity mapping, stable identity and associated event results.

# Changelog

## 0.10.0 — Autonomous Investigation & Analyst Experience
- Queue investigations asynchronously and return immediately to the browser.
- Persist and expose investigation progress and execution stages.
- Run the investigation queue independently from the connector polling interval.
- Recover interrupted running jobs by re-queuing them after worker restart.
- Add an investigation history workspace and expandable reports/evidence.
- Strengthen investigation instructions to distinguish observed evidence from inference, avoid unsupported process-signature claims, and avoid mislabeling raw events as ES notables.
- Additive database migration for investigation progress metadata.


## 0.11.0 — Case-Centric SOC Operations
- Case workspace with linked findings and recent investigation summaries.
- Analyst-editable case title, severity, owner and lifecycle status.
- Case notes with authenticated author attribution and audit events.
- Manual case merge moves findings to the destination and retains the source as a merged record.
- Case list displays finding counts; case detail and all mutations are API-backed.
- Additive migration for case merge metadata and case notes; existing cases and findings are preserved.
- No automatic alert closure, evidence deletion or autonomous case merge is enabled.

## 0.11.1 — Analyst UX, Structured Ask Hunter Results & Case Auditability
- Render Ask Hunter Markdown headings, lists, fenced code and pipe-delimited result tables as readable UI elements.
- Add copy-response, copy-table and copy-code controls for investigation outputs.
- Add an Audit Logs workspace with all, case-only and user-only filters.
- Enrich audit records with actor display name and email while retaining actor user ID.
- Expose existing case update, note, finding-link and merge audit events in the UI.
- Replace free-text case owner entry with a dropdown of active registered analysts, senior analysts and SOC managers.
- No database schema change; existing cases, findings, users and audit records are preserved.


## 0.11.2 — Ask Hunter Conversation History
- Added a conversation-history panel to Ask Hunter with saved topic titles and last-updated times.
- Users can reopen previous conversations and continue them, or start a new conversation.
- History loads from the existing persisted chat-conversation API and is refreshed after each assistant response.
- Conversation titles are derived from the first prompt, cleaned and capped for readable display.
- Restores the latest conversation matching the active workspace/case/finding context when Ask Hunter opens.


## 0.12.0 — Intelligent Alert Triage & Correlation
- Added conservative first-pass triage with explainable risk score, review verdict, confidence and reasons.
- Added validated extraction of host, user, IP, hash and process indicators from retained source payloads.
- Added 30-minute strong-indicator correlation into existing cases; host-only matches do not merge findings.
- Added exact event fingerprint duplicate candidates; duplicates remain visible and are never silently closed.
- Added Triage workspace, summary endpoint and analyst-triggered batch triage.
- Added additive finding metadata migration and system audit events for correlation/duplicate candidates.
- No automatic benign verdict, alert closure, suppression, endpoint isolation or account action is performed.

## 0.15.0 — Autonomous Case Investigation (corrected package)

- Queue one investigation across up to 50 findings linked to a case, with active-run deduplication.
- Build a chronological, source-attributed timeline from the findings included in the case snapshot.
- Expose case-level scope and finding count in investigation history and reports.
- Add analyst review decisions (approve, reject, escalate), verdicts, notes, reviewer attribution, and audit events.
- Preserve exact duplicate findings and link duplicate candidates to their existing case; no automatic deletion or closure.
- Additive database migration only; existing PostgreSQL/Redis volumes remain in use.


## 0.16.3 – Agent Studio live interaction polish
- Keep the user's message visible immediately while the agent request is processing.
- Show a persistent working indicator with elapsed time while waiting for the agent response.
- Display local timestamps on every user and assistant message.
- Automatically synchronize the active conversation after a response and recover persisted history after request errors.
- Auto-scroll to the latest message and show conversation update timestamps in the sidebar.
- Preserve the existing synchronous agent API, agent memory, read-only tools, and conversation storage.

## 0.16.6 build correction
- Fixed Agent Studio live-progress React state declarations being scoped to the unrelated InvestigationReview component instead of AgentStudioPage.
- No API, database schema, environment, or persistent-volume changes.
