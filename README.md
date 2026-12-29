# CivicPulse

CivicPulse is a civic-issue reporting and tracking platform: citizens report
issues (with photos), track them through a public register, and vote in
community polls, while department officers and admins triage, assign, and
resolve them. It includes role-based dashboards (citizen / department /
admin), notifications, a departments directory, and **Sarthi**, an AI
assistant (NVIDIA + Gemini + Tavily, with deterministic fallbacks) that can
draft and track complaints.

This is the canonical CivicPulse repository. The older
[`Civic-Pulse`](https://github.com/saiedeshmukh/Civic-Pulse) repo is a legacy
Vite-based version kept for history.

## Live status

There is currently **no public live deployment**. An earlier Vercel URL
(`backend-infinix-7a63.vercel.app`) redirects to Vercel SSO (deployment
protection), so it does not open for the public. A redeploy with public
access (deployment protection off) is needed — see [Deployment](#deployment).

## Architecture

| Part | Stack | Location |
| --- | --- | --- |
| Frontend | Next.js 16 (App Router), React 19, framer-motion, lucide-react | `frontend/` |
| Backend | Node.js, Express 5, Mongoose 9 (MongoDB), JWT auth, multer uploads | `backend/` |
| AI | Sarthi hybrid orchestrator: NVIDIA, Google Gemini, Tavily providers | `backend/src/services/ai/` |

The frontend is a separate app that talks to the backend REST API
(`/api/auth`, `/api/users`, `/api/departments`, `/api/issues`,
`/api/notifications`, `/api/polls`, `/api/dashboard`, `/api/ai`).
The landing page renders without a backend and shows empty/error states for
live data, so the deployed frontend opens even before the API is wired up.

## Local setup

Prerequisites: Node.js 20+ and MongoDB (local or Atlas). Without MongoDB you
can set `ALLOW_MEMORY_DB_FALLBACK=true` in `backend/.env` for an ephemeral
in-memory demo database that auto-seeds demo data.

```bash
npm run install:all        # installs backend + frontend dependencies

cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
# edit backend/.env: at minimum MONGO_URI and a strong JWT_SECRET

npm run dev                # backend on :5000, frontend on :3000
# or separately: npm run dev:backend / npm run dev:frontend
```

Optional: `npm run seed` seeds departments, demo users, issues, and polls
into the configured database (demo credentials are printed by the seed
script — do not seed a production database with them).

Checks:

```bash
npm run build              # production build of the frontend
npm --prefix backend test  # backend test suite (node --test)
npm run lint               # frontend ESLint
```

## Environment variables

Frontend (`frontend/.env.local`, see `frontend/.env.example`):

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Backend API base URL, no trailing slash, e.g. `http://localhost:5000/api` locally or `https://<your-backend>/api` in production. Baked in at build time — redeploy after changing it. |

Backend (`backend/.env`, see `backend/.env.example` for the full list):

| Name | Required | Purpose |
| --- | --- | --- |
| `PORT` | no (default `5000`) | API port |
| `NODE_ENV` | production deploys | Set to `production` when deployed |
| `MONGO_URI` (or `MONGODB_URI`) | **yes in production** | MongoDB connection string |
| `JWT_SECRET` | **yes in production** | Long random secret for signing JWTs |
| `JWT_EXPIRES_IN` | no | Token lifetime (default `7d`) |
| `CLIENT_URL` | yes when deployed | Comma-separated allowed frontend origins for CORS |
| `ALLOW_MEMORY_DB_FALLBACK` | no | `true` only for local demo without MongoDB |
| `NVIDIA_API_KEY`, `NVIDIA_BASE_URL`, `NVIDIA_MODEL`, `NVIDIA_FALLBACK_MODEL` | no | Sarthi AI provider (falls back gracefully without it) |
| `GEMINI_API_KEY`, `GEMINI_MODEL`, `GEMINI_FALLBACK_MODEL` | no | Sarthi AI provider |
| `TAVILY_API_KEY` | no | Sarthi web-research provider |
| `AI_TIMEOUT_MS`, `AI_MAX_RETRIES`, `AI_RATE_LIMIT_WINDOW_MS`, `AI_RATE_LIMIT_MAX` | no | AI tuning / rate limits |
| `MONGO_IP_FAMILY`, `MONGO_SERVER_SELECTION_TIMEOUT_MS` | no | MongoDB connection tuning |

In production (`NODE_ENV=production`) the backend refuses to start without
`MONGO_URI`/`MONGODB_URI` and `JWT_SECRET` rather than silently using local
dev defaults. Never commit a real `.env` file.

## Deployment

The frontend and backend deploy separately.

### Frontend on Vercel (public)

1. Import this repo in Vercel and set **Root Directory** to `frontend`
   (`frontend/vercel.json` pins the Next.js framework preset).
2. Set `NEXT_PUBLIC_API_URL` to the deployed backend URL + `/api`.
3. Make sure **Deployment Protection / Vercel Authentication is off** for
   the production deployment, otherwise visitors get redirected to Vercel
   SSO instead of the site (this is what happened to the earlier URL).
4. Deploy, then set the backend's `CLIENT_URL` to the Vercel URL and
   redeploy/restart the backend.

### Backend on Render (or Railway/Fly)

The backend is a long-running Express server with file uploads, so it needs
a Node host rather than Vercel serverless. A Render blueprint is included:

1. On Render: **New → Blueprint**, point it at this repo (`render.yaml`
   defines the `civicpulse-api` web service rooted at `backend/`, health
   check `/api/health`).
2. Fill in the prompted env vars: `MONGO_URI` (MongoDB Atlas),
   `JWT_SECRET`, `CLIENT_URL` (the Vercel frontend origin), and optionally
   the AI provider keys.
3. In MongoDB Atlas, allow network access from the host (or `0.0.0.0/0`
   with a strong DB password for a demo).
4. Note: uploaded images are stored on local disk (`backend/uploads/`),
   which is ephemeral on most free hosts — use object storage for a
   permanent deployment.

Railway works the same way: root directory `backend`, start command
`npm start`, same env vars.

## Repository layout

```
frontend/   Next.js app (src/app routes, src/components, src/lib/api.js)
backend/    Express API (src/routes, src/controllers, src/models, src/services)
render.yaml Render blueprint for the backend
```
