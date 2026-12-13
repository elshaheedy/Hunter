# Hunter 0.16.2 — Agent Studio Premium

## Agent Studio UX
- Added structured rendering for assistant Markdown: headings, emphasis, lists, tables, inline code and fenced code blocks.
- Added language-labelled code panels with one-click copy.
- Added conversation rename and delete controls.
- Added clearer active conversation styling and improved responsive chat typography/layout.

## API
- Added user-scoped conversation rename (`PATCH`) and delete (`DELETE`) endpoints.
- Delete removes only the selected user's conversation messages and conversation record.
- No database schema changes; existing agent history, memory and integrations remain intact.

## Safety
- Existing read-only Splunk tool permissions are unchanged.
- Detection rules remain proposal/test only; no production deployment action was added.
