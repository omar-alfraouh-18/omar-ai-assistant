# Workflow setup (portfolio export)

These four sanitized n8n JSON exports are inactive by default. They are a source-code demonstration, not a connected live instance. The unfinished Gmail sending feature is excluded; Gmail search/read is retained.

## Configure a separate test instance

1. Import the create, update and delete event workflows, then the main workflow. Select the imported subworkflows in the three Call workflow tools (the exported IDs are synthetic and may be reassigned by n8n).
2. Reconnect Telegram, Google Calendar, Gmail and OpenAI credentials in the corresponding nodes. Select a model available to your account. The original export used the same Gmail credential for both read tools; configure separate credentials if separate inboxes are intended.
3. Replace `YOUR_TELEGRAM_CHAT_ID` in the main Filter and the three subworkflow validation nodes with your authorized private chat ID. Keep the validation enabled.
4. Replace `YOUR_WORK_CALENDAR_ID`, `YOUR_UNIVERSITY_CALENDAR_ID` and `YOUR_PERSONAL_CALENDAR_ID` with the appropriate calendar IDs. Use a dedicated test personal calendar for write operations. All personal calendar nodes must refer to the same calendar.
5. Create a Data Table named `Personal_Memory` with string columns `key` and `value`. Select it in both memory tools and verify their column mappings.
6. Configure a reachable HTTPS webhook URL for Telegram and approval links. Use a separate test bot to avoid replacing an existing bot webhook.
7. Test read operations, authorized/unauthorized messages, and calendar approval and rejection paths before publishing or activating. Never commit configured credentials or private data.

## Export notes

Removed instance metadata, credential references, webhook identifiers, cached resource metadata and the unfinished Gmail callback branch. Replaced private account/resource identifiers with placeholders and workflow IDs with consistent synthetic IDs. Retained the original prompts and approval logic except for generic calendar labels and message-only routing. The JSON structure and graph references were checked offline; live n8n execution was not tested. The update workflow changes event times, not arbitrary event fields. The original AI Agent has retry-on-failure enabled; review retry behavior and duplicate-write protection before production use.
