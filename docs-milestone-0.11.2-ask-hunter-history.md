# Hunter 0.11.2 — Ask Hunter conversation history

## Changes
- Adds a clock/history control in the Ask Hunter header.
- Opens a conversation list showing topic title, context type and last-updated time.
- Selecting a row loads the complete persisted conversation and permits continuing it.
- New conversation starts a separate thread without deleting prior conversations.
- Loads up to 100 saved conversations from the existing API; refresh is available in the history panel.
- Restores the latest conversation matching the active context when Ask Hunter opens.
- New conversation titles are derived from the first user prompt, with whitespace and trailing punctuation normalized.
## Data
Uses existing `chat_conversations` and `chat_messages` database tables and existing conversation endpoints. No schema migration or data reset is required.
