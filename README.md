# n8n AI DevOps Monitoring Agent

Part of the **Zero to Cloud** series. This repo contains the exact prompts, system messages,
and node configuration used to build a fully autonomous AI server-monitoring agent in n8n —
so you don't have to pause the video to copy anything.

Video walkthrough covers: what an AI agent is (vs. traditional rule-based automation), the
n8n interface, and a full step-by-step build of an agent that checks server/website health,
logs results to Google Sheets, and alerts a Slack channel — completely autonomously on a
schedule.

## What this agent does

1. Checks one or more URLs (websites / servers) on a schedule.
2. Uses an LLM to interpret the HTTP response (not just a hardcoded status-code check) —
   it reasons about the error, not just "is it 200 or not."
3. Remembers recent conversation context (short-term memory).
4. If something is down: logs it to a Google Sheet **and** posts a critical alert to a
   Slack channel with troubleshooting suggestions.
5. If everything is healthy: does nothing (no alert noise).

## Architecture

```
Schedule Trigger
      │
      ▼
   AI Agent ──── OpenAI Chat Model (GPT-4.1)   [brain]
      │      ──── Simple Memory (context window: 5)  [short-term memory]
      │      ──── HTTP Request Tool ($fromAI url)     [tool: checks the URL]
      ▼
    Switch  (does output contain "CRITICAL ALERT"?)
      │
      ├── Yes ──► Google Sheets (append row to "Server Status Report")
      │       └─► Slack (send message to DevOps channel)
      │
      └── No  ──► (end — no action)
```

## The three building blocks of any agent (recap from the video)

| Block | Role | Used here as |
|---|---|---|
| **Trigger** | Entry point / event listener that wakes the agent | Schedule Trigger (every 5–10 min in production; Manual Trigger while building) |
| **LLM** | The "brain" — reads input, decides what it means, decides next action | OpenAI Chat Model — GPT-4.1 |
| **Memory + Tools** | Memory = conversation recall (LLMs are stateless by default). Tools = integrations the agent can call (DB queries, web requests, APIs) | Simple Memory (last 5 messages) + HTTP Request Tool |

## Build steps

1. **Trigger** — add a Manual Trigger node (swap for Schedule Trigger once tested).
2. **AI Agent** node — add it after the trigger.
   - Source for Prompt: `Define below` → see [`PROMPTS.md`](./PROMPTS.md#agent-prompt) for the exact text.
   - System Message → see [`PROMPTS.md`](./PROMPTS.md#system-message).
3. **Chat Model** — attach `OpenAI Chat Model`, select `gpt-4.1` (or `gpt-4.1-mini` for a cheaper run).
4. **Memory** — attach `Simple Memory`, Session ID = `Define below` → key `default`, Context Window Length = `5`.
5. **Tool** — attach `HTTP Request Tool`. URL field uses an expression (not a static URL) so the
   agent decides which URL to hit — see [`PROMPTS.md`](./PROMPTS.md#http-tool-expression).
6. **Switch** — Rules mode. Value 1 = `{{ $json.output }}` (the AI Agent's output), Operation =
   `contains`, Value 2 = `CRITICAL ALERT`.
7. **Google Sheets** — Operation: `Append`, target an existing sheet (create one named
   `Server Status Report` first). Requires Google OAuth sign-in in n8n Credentials.
8. **Slack** — Operation: `Send Message`, pick your DevOps channel. Requires a Slack credential
   (OAuth) set up in n8n Credentials first.
9. Test with **Manual Trigger** by pointing the HTTP tool at a real VM, then shut the VM down to
   see the full alert path fire (Sheet row + Slack message).
10. Once verified, replace the Manual Trigger with a **Schedule Trigger** (every 5–10 minutes)
    so it runs autonomously with no manual clicks.

## Requirements

- A running n8n instance (cloud or self-hosted).
- An OpenAI API key (or any chat model supported by n8n — Anthropic, Gemini, etc.).
- A Google account (Sheets OAuth credential) with a sheet named `Server Status Report`.
- A Slack workspace + app credential with permission to post in your target channel.
- A server/website (e.g. a small AWS VM) to monitor.

## Repo contents

- [`PROMPTS.md`](./PROMPTS.md) — every prompt, system message, and expression used in the build, verbatim.
- [`SHOW_NOTES.md`](./SHOW_NOTES.md) — video title/description options, chapters, and tags.
- [`workflow/ai-devops-monitor.json`](./workflow/ai-devops-monitor.json) — importable n8n workflow
  (best-effort reconstruction — see [`workflow/README.md`](./workflow/README.md) before using it).

## License

MIT — reuse and adapt freely.
