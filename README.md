# WC 2026 Match Tracker

Personalized FIFA World Cup 2026 match feed — no login required.

## Stack

- **Next.js 14** (App Router)
- **Tailwind CSS**
- **Supabase** (database only)
- **Resend** (email notifications)
- **Vercel Cron Jobs** (scheduled alerts + match sync)
- **football-data.org** (live match data)

## Quick Start

### 1. Install dependencies

```bash
npm install
```

### 2. Set up Supabase

1. Create a project at [supabase.com](https://supabase.com)
2. Run `supabase/schema.sql` in the SQL editor
3. Copy your project URL and keys

### 3. Configure environment

```bash
cp .env.example .env.local
```

Fill in all values in `.env.local`.

### 4. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Deploy to Vercel

1. Push to GitHub and import in Vercel
2. Add all env vars from `.env.example`
3. Set `CRON_SECRET` — Vercel sends this as `Authorization: Bearer <secret>` on cron invocations
4. Cron jobs are configured in `vercel.json`:
   - **send-alerts** — every 15 minutes
   - **sync-matches** — every 6 hours

## How It Works

1. User enters name, email, favorite teams (48 WC 2026 teams), and timezone
2. Data saves to Supabase; user sees their personalized match feed immediately
3. Resend sends a magic link (`/edit/[token]`) to update preferences later
4. Cron job checks upcoming matches and sends 24h / 1h / live alerts via email

## API Routes

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/users` | POST | Create or update user (upsert by email) |
| `/api/users` | PUT | Update user via edit token |
| `/api/matches` | GET | List all matches |
| `/api/cron/send-alerts` | GET | Send match alert emails (cron) |
| `/api/cron/sync-matches` | GET | Sync from football-data.org (cron) |

## Database Schema

See `supabase/schema.sql` for the full schema including placeholder match seed data.
