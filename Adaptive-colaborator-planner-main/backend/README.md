# Backend Handoff Guide

This backend powers the Adaptive Collaborative Planner API, scheduling engine, recommendations, integrations, and realtime collaboration.

## Backend location

- Entry point: `backend/server.js`
- API + sockets: `backend/server.js`
- Task routes: `backend/tasks.js`
- Scheduler: `backend/scheduler.js`
- Recommender: `backend/recommender.js`
- DB schema: `backend/schema.sql`

## Prerequisites

- Node.js 18+
- npm 9+
- PostgreSQL 14+

## Install and run

From project root:

```bash
npm install
npm run db:init
npm start
```

Backend default URL: `http://localhost:3001`

Health check:

```bash
curl http://localhost:3001/health
```

## Environment variables

Create `.env` at project root.

Required for normal local use:

```env
PORT=3001
JWT_SECRET=change_this_secret

DB_HOST=localhost
DB_PORT=5432
DB_NAME=planner_db
DB_USER=postgres
DB_PASSWORD=your_db_password

FRONTEND_URL=http://localhost:5173
GOOGLE_REDIRECT_URI=http://localhost:3001/api/calendar/oauth/callback
```

Optional integrations:

```env
# Email (choose one provider)
FROM_EMAIL=no-reply@planner.local

# Option A: SendGrid
SENDGRID_API_KEY=

# Option B: SMTP
SMTP_HOST=
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=
SMTP_PASS=

# Google Calendar OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Reminder automation loop interval
REMINDER_INTERVAL_MIN=15
```

Notes:

- If Google OAuth vars are missing, `/api/calendar/sync` runs in `dry-run` mode.
- If no email provider vars are set, reminder/invite email uses `dry-run` behavior.

## Common scripts

From project root:

- Start backend: `npm start`
- Dev (nodemon): `npm run dev`
- Run tests: `npm test`
- Init DB schema: `npm run db:init`

## Quick API smoke checks

```bash
curl http://localhost:3001/health

curl -X POST http://localhost:3001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Demo User","email":"demo_user@example.com","password":"Passw0rd!"}'
```

## Realtime collaboration

- Socket server is attached in `backend/server.js`.
- Core events include `join-planner`, `typing`, `operation`, `operation-ack`, `remote-operation`.

## Test status

The current backend structure is validated with:

- `npm test` (7 suites passing)
- Includes API integration, OT transform/convergence, socket realtime, scheduler, recommender, and smoke tests.
