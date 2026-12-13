# Hunter 0.8.2 — Splunk Discovery & Historical Search

## Why this release

The BOTSv1 lab contains historical data. A default `earliest=-24h` investigation window can return zero rows even when the index contains a large historical dataset. Hunter also previously rejected useful index-discovery SPL and did not expose a dedicated index-discovery tool to the investigation agent.

## Changes

- Added `discover_splunk_indexes`, which uses the Splunk management REST API `/services/data/indexes` and a read-only `| eventcount summarize=false index=*` search.
- Added `discover_splunk_sourcetypes`, which uses a read-only metadata search for the selected index.
- Added explicit support for safe discovery pipelines beginning with `| eventcount` and `| metadata`.
- Allowed ordinary searches beginning with index, sourcetype, host, or source filters, provided they include an explicit `earliest` bound.
- Explicit `earliest=0` is permitted for deliberate all-time historical searches. Result rows remain capped at 500.
- Updated the investigation agent instructions to discover indexes and sourcetypes before assuming that data exists in the last 24 hours.
- Retained blocking of SPL commands that can modify data or create external side effects.

## BOTSv1 evidence supplied during development

The user's Splunk Search & Reporting screenshot showed the output of:

```spl
| eventcount summarize=false index=*
| table index count
| sort - count
```

The visible results were:

| Index | Count |
|---|---:|
| botsv1 | 955,807 |
| history | 0 |
| main | 0 |
| summary | 0 |

This confirms that the BOTSv1 index contains historical events. It does not by itself prove which specific sourcetypes or events are accessible to every Splunk role.

## Deployment note

The Splunk URL used by the Hunter API container must be the Docker-reachable hostname, e.g. `https://bots1:8089`, not `https://127.0.0.1:8089`. `127.0.0.1` inside Hunter refers to the Hunter container itself.

For the current lab, both `hunter040-api-1` and `hunter040-connector-worker-1` need to be attached to `splunk-bots-docker_default`, and `bots1` needs to be reachable on that network. The self-signed Splunk lab certificate requires TLS verification to be disabled for this lab only.

## Validation

- Connector and unified configuration tests: 12 passed.
- Python compilation: passed.
- Live Splunk index discovery was not run from the build environment. Verify it from the user's Hunter deployment after installing this release.
