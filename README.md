---
title: WhatsApp Business Assistant
emoji: 💬
colorFrom: green
colorTo: blue
sdk: docker
app_port: 7860
pinned: false
license: mit
startup_duration_timeout: 60s
---

# WhatsApp Toolkit

A WhatsApp automation toolkit for small businesses: a web dashboard with subscription-based login, an admin verification panel and calendar-based auto-expiry, backed by Supabase.

## What's in the repo

| Folder | Purpose |
|---|---|
| `dashboard/` | Web dashboard (HTML/CSS/JS): login, WhatsApp connection and admin views |
| `backend/` | Node.js + Express API: auth middleware, routes and services |
| `bulk-sender/` | Campaign-style messaging tool with scheduling, delays and blacklist |
| `whatsapp-mcp/` | MCP server so Claude can work with WhatsApp |

## Features

- Supabase-backed subscription login
- Admin panel to verify users live
- Subscriptions that expire automatically on their calendar date
- Environment-based configuration (see `.env.example`)

## Tech stack

HTML · CSS · JavaScript · Node.js · Express · Supabase (PostgreSQL) · Docker

## Run locally

Requires Node.js 16+ and a Supabase project.

```bash
cp .env.example .env     # set SUPABASE_URL and SUPABASE_ANON_KEY
npm install
npm start
```

See `MAIN_README.md` for per-folder instructions (dashboard, bulk sender, MCP server).

## Responsible use

Only message people who have opted in, respect opt-outs, and follow WhatsApp's terms and your local regulations.

## Author

Syed Izhan · [GitHub](https://github.com/syedizhan007) · [LinkedIn](https://www.linkedin.com/in/syed-izhan/)
