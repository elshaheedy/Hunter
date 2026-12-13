# Hunter 0.8.3 — Investigation Agent Reliability Fix

## Fixes

- Increased the configurable maximum LLM tool-call rounds from a hard-coded 6 to a default of 12, capped at 20. Override with `HUNTER_LLM_MAX_TOOL_ROUNDS`.
- Added a final synthesis request with tools disabled when the tool-call budget is exhausted. The agent now reports collected evidence and explicitly states gaps instead of returning a generic maximum-rounds error.
- Corrected the `query_splunk` tool description so it no longer tells the model to restrict every query to the last 24 hours. Historical BOTSv1 searches with `earliest=0` are explicitly permitted.
- Added regression tests for historical SPL guidance and read-only command enforcement.

## Why this matters

Index discovery, sourcetype discovery, historical searches and evidence correlation can require multiple LLM/tool exchanges. Previously, the investigation failed after six rounds even when useful evidence had already been collected. The fallback final synthesis ensures the user receives a report grounded in collected evidence.

## Safety

The fallback does not execute additional tools. It asks the model to summarize only already-collected tool results and errors. Existing read-only SPL validation remains in place. All-time searches should still be narrowed to the discovered index and relevant time window when possible.

## Deployment

Upgrade the Hunter API image using the same Compose project and existing `.env` and volumes. No database migration or new secret is required.
