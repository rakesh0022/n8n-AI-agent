# Prompts & Node Configuration

Exact text used in the AI Agent node, reconstructed from the build session. Replace the
placeholder URL with your own server/VM public IP.

## Agent Prompt

Set **Source for Prompt** → `Define below`, then use:

```
Check the following URLs:
- https://google.com
- http://<YOUR_VM_PUBLIC_IP>

Check for HTTP/HTTPS status. Report if the website/server is up or down.
```

> Replace `<YOUR_VM_PUBLIC_IP>` with the public IP of the server you want monitored.

## System Message

```
You are a DevOps monitoring agent. You will receive a list of URLs in your prompt.

Check each URL. If any URL returns an error status (500, 404, or anything other than 200),
that means the server is not running and you must trigger an alert.

The alert message must start with "CRITICAL ALERT" and include:
- Server Offline
- Error Details
- Recommended troubleshooting steps

If all URLs return 200, that means the system is up and running — do not send an alert,
just confirm everything is healthy.
```

## Chat Model

- Node: `OpenAI Chat Model`
- Model: `gpt-4.1` (use `gpt-4.1-mini` for a lower-cost run)

## Memory

- Node: `Simple Memory`
- Session ID: `Define below` → key: `default`
- Context Window Length: `5` (remembers the last 5 messages)

## HTTP Request Tool

- Node: `HTTP Request Tool` (under Tools)
- URL field → switch to **Expression**:

```
{{ $fromAI('url', 'The URL to check', 'string') }}
```

- Description:

```
Look for URL and report if server/website is up or down.
```

This lets the AI Agent itself decide which URL (from the prompt) to pass into the tool call,
rather than hardcoding it.

## Switch Node (routing logic)

- Mode: `Rules`
- Value 1: `{{ $json.output }}` (output of the AI Agent node)
- Operation: `Contains`
- Value 2: `CRITICAL ALERT`
- True branch → Google Sheets + Slack
- False branch → nothing (no alert needed)

## Google Sheets Node

- Operation: `Append`
- Sheet: `Server Status Report` (create this sheet ahead of time — do **not** use "Create Spreadsheet")
- Requires: Google OAuth credential connected in n8n → Credentials

## Slack Node

- Operation: `Send Message`
- Channel: your DevOps/alerts channel
- Message: pass through the AI Agent's `output` field
- Requires: Slack credential (OAuth) connected in n8n → Credentials

## Production trigger

Once the manual test works end-to-end, replace the Manual Trigger with a **Schedule Trigger**
(e.g. every 5 or 10 minutes) so the whole flow runs autonomously with zero manual intervention.
