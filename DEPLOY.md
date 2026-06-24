# Deploying Letterpress

Two options, choose one.

---

## Option A — Everything on Vercel (recommended)

Vercel hosts the frontend (React/Vite) and the API (Express serverless function) together.

### 1. Create a PostgreSQL database

Use any of these free-tier providers:
- **Neon** — https://neon.tech (easiest, serverless Postgres)
- **Supabase** — https://supabase.com
- **Railway Postgres** — https://railway.app

Copy the connection string, you'll need it in step 3.

### 2. Push the database schema

Run this once from your local machine (or a Railway/Render deploy hook):

```bash
DATABASE_URL="your-connection-string" pnpm --filter @workspace/db run push
```

### 3. Deploy to Vercel

1. Push this repo to GitHub (or GitLab / Bitbucket)
2. Go to https://vercel.com → **Add New Project** → import your repo
3. Vercel will auto-detect the `vercel.json` — do **not** change the Framework Preset
4. Under **Environment Variables**, add:
   - `DATABASE_URL` → your Postgres connection string
5. Click **Deploy**

That's it. Vercel runs:
- `pnpm install` to set up the monorepo
- `vite build` using `vite.config.vercel.ts` for the frontend
- The Express API is served as a serverless function at `/api/*`

---

## Option B — Frontend on Vercel + API on Railway

Use this if you prefer to keep the Express server as a regular long-running process.

### 1. Deploy the API to Railway

1. Go to https://railway.app → **New Project** → **Deploy from GitHub repo**
2. Railway will read `railway.toml` automatically
3. Add the environment variable: `DATABASE_URL`
4. Note the public URL Railway gives you (e.g. `https://letterpress-api.up.railway.app`)

### 2. Deploy the frontend to Vercel

1. Delete `vercel.json` from the root (or set `outputDirectory` only)
2. In Vercel, set the **Root Directory** to `artifacts/letterpress`
3. Set **Build Command** to: `vite build --config vite.config.vercel.ts`
4. Set **Output Directory** to: `dist`
5. Add environment variable: `VITE_API_URL=https://your-railway-api-url`

> Then update your `api-client-react` base URL to read `import.meta.env.VITE_API_URL`.

---

## Required environment variables

| Variable | Where | Description |
|---|---|---|
| `DATABASE_URL` | API server | Postgres connection string |

## Tech stack

- **Frontend**: React 18, Vite 7, Tailwind CSS, shadcn/ui, Wouter, Framer Motion
- **API**: Express 5, Drizzle ORM, Zod
- **Database**: PostgreSQL (Drizzle schema in `lib/db/src/schema/`)
- **Runtime**: Node.js 24, pnpm workspaces
