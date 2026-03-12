# The Signage – Operations Platform

Enterprise operations dashboard for signage project management, manufacturing, installations, and maintenance.

## Prerequisites

- Node.js 18+ (Node 20+ recommended)
- npm (already works; `pnpm` is optional)

## 1. Install dependencies

From the project root:

```bash
cd "d:\signage_windsurf"
npm install
```

## 2. Configure Supabase

Copy the example env file and fill in your real values:

```bash
cd "d:\signage_windsurf"
copy .env.local.example .env.local
```

Then edit `.env.local` and set:

```bash
NEXT_PUBLIC_SUPABASE_URL=your-real-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-real-anon-key
```

You can find these in your Supabase project under **Settings → API**.

> Without valid values here, any pages that talk to the database (customers, projects, installations, maintenance, etc.) will fail at runtime.

## 3. Run the app

Start the Next.js dev server:

```bash
npm run dev
```

Then open `http://localhost:3000` in your browser.

- `/` – main dashboard with KPIs, charts, installations, maintenance alerts, and activity feed
- `/customers`, `/projects`, `/installations`, `/manufacturing`, `/maintenance`, etc. – data screens wired to Supabase

## 4. Production build (optional)

```bash
npm run build
npm start
```

This will run a production build and start the app on port 3000 (or the port configured in your environment).

