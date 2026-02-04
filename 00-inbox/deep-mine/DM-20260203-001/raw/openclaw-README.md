# OpenClaw README (Harvested)

**Source:** https://github.com/openclaw/openclaw
**Harvested:** 2026-02-03
**Batch:** DM-20260203-001
**Stars:** 153,552

---

# OpenClaw - Personal AI Assistant

**OpenClaw** is a _personal AI assistant_ you run on your own devices.
It answers you on the channels you already use (WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage, Microsoft Teams, WebChat), plus extension channels like BlueBubbles, Matrix, Zalo. It can speak and listen on macOS/iOS/Android, and can render a live Canvas you control.

## Core Architecture

```
WhatsApp / Telegram / Slack / Discord / Google Chat / Signal / iMessage / BlueBubbles / Microsoft Teams / Matrix / Zalo / WebChat
               │
               ▼
┌───────────────────────────────┐
│            Gateway            │
│       (control plane)         │
│     ws://127.0.0.1:18789      │
└──────────────┬────────────────┘
               │
               ├─ Pi agent (RPC)
               ├─ CLI (openclaw …)
               ├─ WebChat UI
               ├─ macOS app
               └─ iOS / Android nodes
```

## Key Subsystems

- **Gateway WebSocket network** — single WS control plane for clients, tools, and events
- **Tailscale exposure** — Serve/Funnel for the Gateway dashboard + WS
- **Browser control** — openclaw-managed Chrome/Chromium with CDP control
- **Canvas + A2UI** — agent-driven visual workspace
- **Voice Wake + Talk Mode** — always-on speech and continuous conversation
- **Nodes** — Canvas, camera snap/clip, screen record, location.get, notifications

## Agent Workspace + Skills

- Workspace root: `~/.openclaw/workspace`
- Injected prompt files: `AGENTS.md`, `SOUL.md`, `TOOLS.md`
- Skills: `~/.openclaw/workspace/skills/<skill>/SKILL.md`

## Security Model

- **Default:** tools run on the host for the **main** session
- **Group/channel safety:** set `agents.defaults.sandbox.mode: "non-main"` to run non-main sessions in Docker sandboxes
- **Sandbox defaults:** allowlist bash, process, read, write, edit, sessions_list, sessions_history, sessions_send, sessions_spawn

## Agent to Agent (sessions_* tools)

- `sessions_list` — discover active sessions (agents) and their metadata
- `sessions_history` — fetch transcript logs for a session
- `sessions_send` — message another session; optional reply-back ping-pong

## Skills Registry (ClawHub)

ClawHub is a minimal skill registry. With ClawHub enabled, the agent can search for skills automatically and pull in new ones as needed.

## Chat Commands

- `/status` — compact session status (model + tokens, cost when available)
- `/new` or `/reset` — reset the session
- `/compact` — compact session context (summary)
- `/think <level>` — off|minimal|low|medium|high|xhigh
- `/verbose on|off`
- `/usage off|tokens|full` — per-response usage footer
- `/restart` — restart the gateway

## Highlights

- **Local-first Gateway** — single control plane for sessions, channels, tools, and events
- **Multi-channel inbox** — WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage, BlueBubbles, Microsoft Teams, Matrix, Zalo, WebChat
- **Multi-agent routing** — route inbound channels/accounts/peers to isolated agents
- **Voice Wake + Talk Mode** — always-on speech for macOS/iOS/Android
- **Live Canvas** — agent-driven visual workspace with A2UI
- **First-class tools** — browser, canvas, nodes, cron, sessions, and Discord/Slack actions
- **Companion apps** — macOS menu bar app + iOS/Android nodes
- **Onboarding + skills** — wizard-driven setup with bundled/managed/workspace skills

## Model Recommendation

While any model is supported, strongly recommend **Anthropic Pro/Max (100/200) + Opus 4.5** for long-context strength and better prompt-injection resistance.
