# margin-app

margin-app (the **JobMargin** web app) shows contribution margin per client job for AI agencies.
Log each job's revenue, record the costs that went into it (model usage, tooling, labor and so on),
and see what you actually earned on every job and across your workspace.

## What it does

- Sign in and create a workspace for your agency.
- Track jobs per client with their revenue and status.
- Keep a cost ledger and attach cost entries to jobs.
- See margins per job and an overview for the whole workspace.
- Export your data as CSV.

Money is handled exactly, in micro-dollars, so margins never suffer from rounding drift.

## How it is built

- **Frontend:** a Vite single-page app in [`web/`](web/README.md).
- **Backend:** Supabase (Postgres, auth). The schema lives in `supabase/migrations`, and row-level
  security in the database decides what each user can see.
- **Sample data:** `data/demo_seed.json` holds fictional demo jobs and costs.

## Getting started

```bash
cd web
npm install
npm run dev     # http://localhost:3000
npm test        # unit and data-layer tests
npm run build   # production bundle in web/dist
```

See [`web/README.md`](web/README.md) for configuration, the in-memory fake mode and the code layout.
