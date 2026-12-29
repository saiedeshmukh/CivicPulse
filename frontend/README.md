# CivicPulse frontend

Next.js 16 (App Router) frontend for CivicPulse. See the
[root README](../README.md) for setup, environment variables, and deployment.

```bash
cp .env.example .env.local   # set NEXT_PUBLIC_API_URL to the backend API
npm ci
npm run dev                  # http://localhost:3000
npm run build                # production build
```

On Vercel, set the project **Root Directory** to `frontend` and turn
Deployment Protection off for public access.
