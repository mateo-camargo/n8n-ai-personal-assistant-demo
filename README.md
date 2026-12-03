# n8n AI Personal Assistant (demo)

An end-to-end **AI personal assistant** built in [n8n](https://n8n.io): chat with it, and it manages your
calendar, email, and notes for you — powered by an LLM agent with tools. This is a **sanitized demo template**
(mock credentials, no real data) of the personal-assistant architecture I use across projects.

> Public demo — the real systems run private on self-hosted infra. No secrets, no real data in this repo.

## What it does
- **One chat interface** (Telegram in this demo; swap for WhatsApp/web) → talk to your assistant in natural language.
- **Calendar agent** — create / read events on Google Calendar.
- **Email agent** — read and draft Gmail messages.
- **Notes agent** — log and query a Notion database.
- **Router + LLM agent** — understands the request, picks the right tool, and replies. Designed so a human can
  step in on anything it shouldn't decide alone.

## Architecture
```
Chat trigger ──▶ LLM agent (router) ──▶ ┌─ Calendar tool (Google Calendar)
                                        ├─ Email tool (Gmail)
                                        └─ Notes tool (Notion)
                              ▲                       │
                              └──────── reply ◀───────┘
```
~24 nodes: trigger → intent routing (switch) → tool calls → function nodes for shaping data → reply.

## Stack
n8n · OpenAI (LLM agent + tools) · Google Calendar · Gmail · Notion · Telegram (swappable channel)

> The LLM step is OpenAI-compatible, so any provider can plug in. My production bots run GLM-5.3-flash through Ollama Cloud.

## Run it
1. Import `workflow.json` into your n8n.
2. Set your own credentials in n8n's Credentials manager (this template ships none).
3. Connect Google Calendar, Gmail, Notion, and your chat channel.
4. Activate. Message your bot: *"Schedule a call tomorrow at 3pm"* / *"What's on my calendar Friday?"* / *"Note: idea for the landing page."*

## Notes
- Built originally as my own personal command-center assistant ("ChaCha"); this is the reusable, anonymized template.
- The production version adds dashboards, budget/finance tools, and runs on private infra — not included here.

## License
MIT — use it, fork it, build on it.

— **Mateo Camargo** · AI Automation Engineer · [LinkedIn](https://linkedin.com/in/mateo-camargo) · [site](https://mateo-camargo.com)
