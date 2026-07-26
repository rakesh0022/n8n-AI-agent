# Workflow export

`ai-devops-monitor.json` is a **best-effort reconstruction** of the n8n workflow built in
the video, assembled from the node types, parameters, and connections described in the
recording — it was not exported directly from the live n8n canvas.

Before you rely on it:

1. **Import it**: n8n → Overview → Import from File → select `ai-devops-monitor.json`.
2. **Replace every `REPLACE_ME*` placeholder**:
   - `<YOUR_VM_PUBLIC_IP>` in the AI Agent prompt (or your own target URL).
   - OpenAI, Google Sheets, and Slack credential IDs (pick your own saved credentials in
     each node — the placeholder IDs won't resolve).
   - `REPLACE_ME_SPREADSHEET_ID` → your Google Sheet's ID (the sheet must already have a
     tab named `Server Status Report`).
   - `REPLACE_ME_CHANNEL_ID` → your Slack channel.
3. Test with **Manual Trigger** first, confirm the Google Sheets row and Slack message both
   land correctly, then switch the live connection over to **Schedule Trigger**.

If you have the actual n8n instance this was built on, prefer exporting the real workflow
(⋯ menu → Download) and replacing this file with that export — it will be more accurate
than this reconstruction, especially for exact node IDs, credential references, and any
minor field defaults n8n's UI set that weren't spoken aloud in the video.

See [`../PROMPTS.md`](../PROMPTS.md) for the underlying prompts/config if you'd rather build
the workflow by hand, node by node, matching the video.
