# Hunter SOC Platform

Hunter is a hybrid SOC platform with a central web portal, a Chrome Manifest V3 extension, and a shared backend API.

## Architecture

- `clients/web`: Hunter portal (React + TypeScript + Vite)
- `clients/extension`: Chrome Manifest V3 investigation assistant derived from OpenTriage 0.4.1
- `services/api`: FastAPI API with SQLAlchemy persistence, connector adapters, and LLM tool-calling investigation engine
- `services/api/app/connectors`: Splunk, Microsoft Defender XDR, and ServiceNow connectors
- `services/api/app/investigations`: OpenAI-compatible LLM investigation and read-only tool execution
- `infra/docker`: Docker Compose services (PostgreSQL, Redis, API, connector worker, Web)
- `vendor/vigil-web-upstream/clients-web`: unmodified Vigil frontend reference snapshot

The portal uses Hunter-owned routes and API contracts. Vigil's authentication and API assumptions are not imported. The extension remains a separate client; authenticated extension-to-portal enrollment is not enabled yet.

## Quick start

```bash
cp .env.example .env
# Edit .env. Replace database/cache passwords and configure only the connectors/models you intend to use.
docker compose -f infra/docker/docker-compose.yml up --build -d
```

- Portal: http://localhost:3000
- API health: http://localhost:8000/health
- API docs (development only): http://localhost:8000/docs

Set `HUNTER_SEED_DEMO_DATA=false` when validating real provider data to avoid mixing demo records with live alerts.

## Security integrations and autonomous investigations

Implemented connector adapters:

- Splunk Enterprise / ES: token or username/password authentication; configured SPL alert search; read-only SPL investigation queries.
- Microsoft Defender XDR: Microsoft Graph `security/alerts_v2` ingestion and Graph Advanced Hunting KQL.
- ServiceNow: read-only Table API ingestion from `incident` or `security_incident`, plus related incident lookups.

The `connector-worker` polls configured sources every five minutes by default. The portal's Integrations page can test connections and manually pull alerts. New records are normalized and deduplicated in Findings. An LLM provider configured through `HUNTER_LLM_BASE_URL`, `HUNTER_LLM_API_KEY`, and `HUNTER_LLM_MODEL` can investigate a finding and call read-only provider tools to collect more context. Set `HUNTER_AUTO_INVESTIGATE=true` to queue a model investigation for each newly ingested finding. See:

- `docs/integrations/connector-setup.md`
- `docs/integrations/investigation-flow.md`
- `docs/contracts/api-v1.md`

Legacy deployment environment variables remain available for bootstrap and backward compatibility. In Milestone 0.8+, operational connector credentials are managed in the encrypted central configuration store and are never returned to the browser. Use dedicated least-privilege provider accounts and keep TLS verification enabled except for explicitly isolated self-signed lab certificates.

## Extension

Load `clients/extension` as an unpacked extension from `chrome://extensions` with Developer mode enabled. The Side Panel uses the centrally configured LLM through the Hunter API proxy; provider API keys are not stored in Chrome. Browser permissions, analyst approval controls, local memory and playbooks remain extension-managed.

## Tests

```bash
cd services/api
python -m compileall -q app tests
PYTHONPATH=. pytest -q tests/test_connectors.py
PYTHONPATH=. python tests/api_integration_smoke.py
HUNTER_DATABASE_URL=sqlite:////tmp/hunter-smoke.db HUNTER_SEED_DEMO_DATA=true python tests/smoke_test.py
```

The existing Chrome extension regression suite remains green (95 tests) and its hygiene check passes. The web frontend requires npm dependencies before `npm run build` can be executed; npm install timed out in this isolated build environment.

## Project status

Milestone 0.4 adds functioning connector adapters, scheduled polling, normalized alert ingestion, and LLM tool-calling investigation. This is still a development/lab build, **not production-ready**. The configuration and integration administration routes use a transitional shared bearer credential; general API authentication/RBAC and tenant isolation are not yet implemented. A managed secrets vault, immutable audit logs, migrations beyond the current additive migration, retry/backoff and watermarking, connector-specific schema validation, TLS ingress, backups, observability, and security/performance testing remain required. Do not expose this build to untrusted networks or send production SOC data until those controls are completed.

## Third-party notices

- Extension source is derived from OpenTriage 0.4.1 and retains its MIT license and attribution under `clients/extension/LICENSE`.
- Vigil SOC frontend reference source is Apache-2.0 and is preserved under `vendor/vigil-web-upstream`; see `NOTICE` and `docs/vigil-frontend-analysis.md`.
- Any copied upstream source must retain its applicable copyright and license notices and be identified in `NOTICE`.


## Milestone 0.5 – Ask Hunter

See `docs/milestone-0.5-ask-hunter.md` for the Portal assistant, persistent conversation API, read-only SIEM/EDR/ITSM tools, configuration, and current production limitations. The default local API host port is `18000` to avoid conflicts with common local services.

## Milestone 0.7 — Extension ↔ Portal bridge

The Chrome extension now includes a **Central** entry point that opens a shared Ask Hunter conversation client. It uses bearer-token protected `/api/v1/extension/*` endpoints and the same persisted conversation records and LLM investigation service as the Web Portal. Configure `HUNTER_EXTENSION_TOKEN` on the API, then connect from the extension's Central page. This is a transitional single-shared-token integration, not production user authentication; see `docs/milestone-0.7-extension-bridge.md` for setup and limitations.

## Milestone 0.8 — Unified Configuration Center

Hunter now includes a shared configuration center in Web Portal Settings and Chrome Extension Central. AI/LLM, Splunk, Defender, ServiceNow, automation, and selected platform settings are saved to the backend database. Secrets are encrypted at rest and are never returned to the frontend. See `docs/milestone-0.8-unified-configuration.md` for the one-time encryption-key bootstrap and security boundaries.


## Milestone 0.8.2 — Unified Configuration Integration Fix

See [docs/milestone-0.8.2-unified-runtime-fix.md](docs/milestone-0.8.2-unified-runtime-fix.md). The Extension Side Panel now uses the backend-managed LLM provider, and connection testing is available for all configured integrations.
\n\n## Milestone 0.8.2 — Splunk Discovery & Historical Search\n\nSee [docs-milestone-0.8.2-splunk-discovery.md](docs-milestone-0.8.2-splunk-discovery.md) for index discovery, sourcetype discovery, historical BOTSv1 search support, and Docker networking notes.\n\n\n## Milestone 0.8.3 — Investigation Agent Reliability\n\nSee [docs-milestone-0.8.3-agent-tool-rounds.md](docs-milestone-0.8.3-agent-tool-rounds.md).\n

## Milestone 0.9.0 — Identity, Access Control & SOC Workflow

See [docs-milestone-0.9-identity-rbac.md](docs-milestone-0.9-identity-rbac.md) for user accounts, roles, session authentication, audit events and migration limitations.


## Hunter 0.10.0
See `docs/hunter-0.10.0.md` for asynchronous investigation orchestration, persisted progress, evidence review, and investigation quality controls.


## Hunter 0.10.0
Hunter 0.10.0 introduces asynchronous investigation jobs, persisted progress, investigation history, expandable tool evidence, worker-restart recovery, and stricter evidence-grounded investigation instructions. See `docs/hunter-0.10.0.md`.


## Hunter 0.10.1
Case traceability, automatic case assignment per finding, and a modal investigation report viewer. See `docs/hunter-0.10.1-case-traceability-report-viewer.md`.


## Hunter 0.10.2
Ask Hunter tool-budget fallback and automatic Case ID context resolution. See `docs/hunter-0.10.2-ask-hunter-tool-budget-case-context.md`.


## Hunter 0.11.0
Case-centric SOC operations: case workspaces, linked finding review, editable case lifecycle, analyst notes, audited manual merges and finding-count rollups. See `docs-milestone-0.11.0-case-centric-soc.md`.
