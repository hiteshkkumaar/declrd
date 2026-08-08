# Declrd — The Founder's Operating Memory

AI-native organizational memory for founders. Every decision, metric, conversation, and lesson — remembered forever. Now with real accounts, push notifications, and billing.

---

## What's new in this build

- **Real backend** — Supabase Postgres + Auth (magic link + Google), multi-user, row-level security
- **Installable app** — add Declrd to your phone's home screen or install it as a desktop app (PWA)
- **Push notifications** — daily reflection reminders and weekly summary nudges land on your phone/desktop even when the tab is closed
- **Billing** — Stripe subscriptions ($29/mo Professional plan)
- **Path to the Play Store** — see the section at the bottom

---

## Setup (15–20 minutes)

### 1 — Supabase (database + auth)

1. Create a free project at [supabase.com](https://supabase.com)
2. Go to **SQL Editor → New query**, paste the contents of `supabase/schema.sql`, and run it. This creates all tables, row-level security policies, and an auto-provisioning trigger (new signup → new org + profile).
3. Go to **Project Settings → API** and copy:
   - `Project URL` → `NEXT_PUBLIC_SUPABASE_URL`
   - `anon public` key → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `service_role` key → `SUPABASE_SERVICE_ROLE_KEY` (keep secret — server only)
4. **Enable magic link email:** Authentication → Providers → Email is on by default.
5. **Enable Google sign-in (optional):** Authentication → Providers → Google → add your OAuth client ID/secret ([Google Cloud Console](https://console.cloud.google.com/apis/credentials) → OAuth client → Web application → add `https://<your-project>.supabase.co/auth/v1/callback` as an authorized redirect URI).
6. **Set your site URL:** Authentication → URL Configuration → Site URL = your deployed URL (or `http://localhost:3000` for local dev), and add `<url>/auth/callback` to Redirect URLs.

### 2 — AI (OpenRouter — same as before)

Get a free key at [openrouter.ai](https://openrouter.ai) → Settings → Keys.

### 3 — Push notifications (VAPID keys)

```bash
npx web-push generate-vapid-keys
```

Paste the output into `NEXT_PUBLIC_VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY`.

### 4 — Stripe (billing) — optional, skip if you're not charging yet

1. Create a Stripe account, switch to **Test mode**
2. Product catalog → Add product → "Professional" → Recurring → $29/month → copy the **Price ID** into `STRIPE_PRO_PRICE_ID`
3. Developers → API keys → copy the **Secret key** into `STRIPE_SECRET_KEY`
4. Developers → Webhooks → Add endpoint → URL: `<your-url>/api/billing/webhook` → events: `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted` → copy the **Signing secret** into `STRIPE_WEBHOOK_SECRET`

### 5 — Install and run

```bash
cp .env.example .env.local   # fill in the values from steps 1–4
npm install
npm run dev
```

Open **http://localhost:3000** — you'll be redirected to sign in, then land on the dashboard.

---

## What's inside

| Page | URL | What it does |
|------|-----|--------------|
| Dashboard | `/dashboard` | Command central — stats, Brain Dump, recent memory |
| Memory | `/memory` | Full memory browser with filters |
| Search | `/search` | AI chat — ask your company's memory anything |
| Timeline | `/timeline` | Chronological company history |
| Reports | `/reports` | Generate investor updates, weekly summaries, decision reviews |
| Settings | `/settings` | Notifications, integrations, billing, sign out |
| Pricing | `/pricing` | Public plan comparison |

All data is scoped to your organization (`profiles.organization_id`) via Postgres row-level security — one user can't see another org's memory.

## Notifications & reminders

- Settings → Notifications → **Enable** → grants browser permission and registers a push subscription tied to your account
- **Daily reflection** and **Weekly summary** reminders are toggled per-user, stored in `reminder_settings`
- `/api/cron/reminders` checks who's due every hour and sends pushes via `web-push`. On Vercel this is wired up automatically through `vercel.json` (Vercel Cron, hourly). Running elsewhere? Point any scheduler (cron, GitHub Actions, etc.) at that URL with header `Authorization: Bearer <CRON_SECRET>` once an hour.

## Installing the app

- **Desktop (Chrome/Edge):** address bar → install icon, or the in-app "Install Declrd" banner
- **Android:** Chrome → in-app banner → Install (adds a real app icon, opens in its own window)
- **iOS:** Safari → Share → Add to Home Screen (the in-app banner will walk you through it)

---

## Tech stack

- **Next.js 16** (App Router) + TypeScript
- **Supabase** — Postgres, Auth (magic link + Google OAuth), row-level security
- **Tailwind CSS v4**
- **Zustand** — local UI state + a thin cache hydrated from Supabase on load
- **OpenRouter** — AI (brain dump parsing, search, report generation)
- **web-push** — VAPID-based push notifications, service worker in `public/sw.js`
- **Stripe** — subscription billing

---

## Going to production

```bash
npm run build
npm start
```

Deploy to **Vercel**:
1. Push to GitHub, import the repo on vercel.com
2. Add every variable from `.env.example` in Vercel → Project → Settings → Environment Variables
3. Vercel auto-detects `vercel.json` and schedules the reminders cron for you
4. Update your Supabase Auth **Site URL** and **Redirect URLs**, and your Stripe webhook endpoint, to the production domain

## Path to the Play Store

You don't need to rewrite this in React Native to get onto the Play Store. Once deployed, an installable PWA like this one can be wrapped as a **Trusted Web Activity (TWA)** — a real Android app that opens your live site full-screen, with your icon, that Google Play accepts:

1. Deploy the app (Vercel) so it's live over HTTPS
2. Use [PWABuilder.com](https://www.pwabuilder.com) (Microsoft's free tool) — paste your URL, it reads `manifest.json`, and generates a signed Android App Bundle (`.aab`)
3. Upload the `.aab` to the [Google Play Console](https://play.google.com/console) ($25 one-time developer fee)

This gets you a real Play Store listing in days, not weeks, while you're still one codebase. If you outgrow the TWA (need native camera, contacts, background location, etc.), that's when a true React Native rewrite becomes worth it — not before.

## Roadmap (not yet built)

- Slack / Notion / Linear webhooks (Settings page has connect buttons stubbed, no live sync yet)
- Team invites (multi-member orgs beyond the auto-created owner)
- pgvector for real semantic search (current search re-ranks by recency + importance and lets the LLM read the top 200 entries)
