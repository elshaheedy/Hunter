# Hunter 0.16.0 — Threat Intelligence & Investigation Enrichment

## Scope

Hunter can enrich public IP addresses, domains and file hashes found in finding or case evidence using optional external providers.

## Providers

- VirusTotal: IP, domain and file hash reputation.
- AbuseIPDB: public IPv4 reputation and report metadata.
- AlienVault OTX: IP, domain and file indicator pulse counts.
- MISP: configured instance attribute search.

Provider credentials are stored in the existing encrypted Platform Configuration store. Secrets are write-only in the browser. Provider integrations are optional and enrichment is disabled by default. The `THREAT_INTEL_AUTO_ENRICH` opt-in setting can attach enrichment results to AI investigations; it is also disabled by default and fails open if providers are unavailable.

## Workflow

1. Configure one or more providers in Settings → Threat Intelligence.
2. Enable enrichment and save the settings.
3. Optionally enable automatic enrichment during AI investigations in Settings → Threat Intelligence.\n4. Open Threat Intelligence.
4. Select a case and run Enrich case indicators.
5. Review the indicator, provider status, match result, timestamp and cache status.

## API

- `GET /api/v1/threat-intel/providers`
- `GET /api/v1/threat-intel/indicators`
- `POST /api/v1/threat-intel/test`
- `POST /api/v1/threat-intel/enrich/finding/{finding_id}`
- `POST /api/v1/threat-intel/enrich/case/{case_id}`

## Safety and limitations

- Enrichment is opt-in and disabled by default.
- Only public IPv4 addresses, domains and MD5/SHA1/SHA256 hashes are extracted.
- Private, loopback and reserved IP addresses are excluded.
- Case enrichment examines at most 50 findings and at most 100 unique indicators.
- Provider failures are isolated; one unavailable provider does not prevent other configured providers from returning results.
- Results are cached using a configurable 1–168 hour lifetime (default six hours).
- Provider matches mean the indicator was found by a source; they are not automatically a malicious verdict or proof of compromise. Analysts must inspect provider details and validate results against local telemetry.
- No alert is closed, suppressed, deleted or contained by this feature.
- MISP integration uses the instance's `/attributes/restSearch` API and requires a compatible MISP API.
