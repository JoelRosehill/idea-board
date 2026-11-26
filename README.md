<h1 align="center">AUTOFLOW</h1>

<p align="center">
  <em>A self-hosted, real-time kanban board for a two person team, with no external services.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/node.js-18%2B-3c873a?style=flat-square&labelColor=0a0a0a&logo=node.js&logoColor=white">
  <img src="https://img.shields.io/badge/express-4-000000?style=flat-square&labelColor=0a0a0a&logo=express&logoColor=white">
  <img src="https://img.shields.io/badge/realtime-websockets-8a8a8a?style=flat-square&labelColor=0a0a0a">
  <img src="https://img.shields.io/badge/storage-json%20files-6b7280?style=flat-square&labelColor=0a0a0a">
</p>

---

## Overview

AUTOFLOW is a task board for small teams who want to run their own tool rather than rent one. It holds tasks across three columns, syncs changes between two users instantly over WebSockets, and stores everything in JSON files on disk.

It was built for an agency workflow: every card carries a service type, a priority, an assignee and an estimated pipeline value, with an intake checklist attached to each service type.

## Features

| Area | What it does |
|---|---|
| Kanban board | To Do, In Progress and Review columns |
| Drag and drop | Move cards between columns, order is persisted |
| Real-time sync | Changes appear on the other user's screen immediately |
| Authentication | Two user accounts, password login, session tokens |
| Intake checklists | Service specific onboarding steps inside each card |
| Filtering | By service type, priority, assignee and status |
| Pipeline value | Estimated revenue tracked per card |
| Keyboard shortcuts | `Ctrl+K` new task, `Ctrl+F` search, `Esc` close modal |
| Export | Download the full board as JSON |

## Quick start

Requires Node.js 18 or newer.

```bash
cd autoflow
npm install
npm start
```

Open `http://localhost:3000`.

The server creates `data/tasks.json` and `data/users.json` on first run.

## Accounts

On first start the server writes `data/users.json` with two default accounts:

| User | Password |
|---|---|
| JK | `autoflow1` |
| MV | `autoflow2` |

`data/` is not tracked in git, so no real accounts are stored in the repository.
Edit `data/users.json` after the first run to change names and passwords, then
restart the server.

```json
[
  { "id": "user1", "name": "JK", "fullName": "Your Name", "color": "#7c6aff", "password": "a-strong-password" },
  { "id": "user2", "name": "MV", "fullName": "Colleague Name", "color": "#3ecf6e", "password": "another-strong-password" }
]
```

Passwords are stored in plain text in that file. That is acceptable only because the app is designed to run on a trusted private network. Do not expose it to the open internet with the default accounts in place.

## Running it safely

The app has no HTTPS, no rate limiting and no account lockout, so treat it as a LAN tool.

- Run it on a machine inside your network and reach it over a VPN such as Tailscale or WireGuard.
- If it must be reachable from outside, put it behind a reverse proxy that terminates TLS and restricts access by IP or identity provider.
- Do not forward port 3000 directly from your router. Plain HTTP would send the login credentials in clear text.

## Running in the background

```bash
npm install -g pm2
pm2 start server.js --name autoflow
pm2 save
pm2 startup
```

On Linux, `screen` or a systemd unit works equally well.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `DATA_DIR` | `./data` | Where `tasks.json` and `users.json` live |

```bash
PORT=8080 npm start
```

## Data storage

| File | Contents |
|---|---|
| `data/tasks.json` | All cards, order and metadata |
| `data/users.json` | Accounts and plain text passwords |

Back up `data/` to keep your board. There is no database and no migration layer.

## Project layout

```text
autoflow/
├── server.js          # Express + WebSocket server, JSON persistence
├── package.json
├── data/              # created at runtime
│   ├── tasks.json
│   └── users.json
└── public/
    └── index.html     # single page client
```

## Status

Archived. It ran a two person agency workflow and is preserved as a working reference for WebSocket based collaboration.
