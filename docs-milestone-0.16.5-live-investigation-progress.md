# Hunter 0.16.5 — Live Investigation Progress

## Objective

Expose real backend execution progress in Agent Studio while a specialized agent is investigating. The UI should show what the backend is actually doing rather than a generic animated waiting message.

## Backend

- `AgentRunProgress` stores the latest run status for an agent, conversation and user.
- The API updates progress at planning, discovery, individual tool execution and evidence-synthesis boundaries.
- `GET /api/v1/agents/{agent_id}/conversations/{conversation_id}/progress` returns the latest progress for the authenticated conversation owner.
- Progress is persisted in the new `agent_run_progress` table. Existing database initialization creates the table additively without resetting existing data.
- Search/tool counts are incremented after actual tool completion (including failed searches), not simulated.

## Frontend

- Agent Studio polls the progress endpoint while a message is being processed.
- The working panel displays the actual stage, detail, tool-call count, search count and elapsed time.
- Polling stops when the message request completes or fails.
- If a poll is temporarily unavailable, the UI retains the last known stage.

## Security and compatibility

- Progress lookup verifies agent and conversation ownership against the authenticated user.
- No credentials or raw SPL are exposed by the progress endpoint.
- No new environment variables are required.
- Existing `.env`, database volumes, agent conversations, memory, prompts and integrations remain in place.
- The existing synchronous message API remains compatible; progress is delivered through a separate authenticated polling endpoint.

## Known limitation

Progress reports the latest real execution stage, not token-by-token model output or a complete event timeline. The agent response is still returned when the existing synchronous request completes.
