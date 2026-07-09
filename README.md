# Quickens Talent Management OS

Internal talent & project management platform for Quickens Agency — a single source of truth replacing the shared spreadsheet workflow across **Partnership, Legal, Finance, and PM** teams.

> **Status: Phase 0 — MVP prototype.** All state is in-memory (React `useState`); no backend yet. The data model is structured 1:1 against the future Supabase/Postgres schema described in [`docs/PRD.md`](docs/PRD.md), so Phase 1 is a swap of state hooks for real queries — not a rebuild.

## Core flow

1. **Partnership** creates a project lead in the Partnership Logbook (pipeline value, talent, brand, TOP, SOW).
2. Lead moves through pipeline stages: New Lead → Pitching → Negotiation → **Verbal Lock** → **Confirmed**.
3. On confirmation, **Legal / Finance / PM tracker records auto-create** — no re-entry.
4. Each team executes its part; Admin/Management monitors everything via dashboards and a full Activity Log.

## Feature highlights

- **Role-based access** — Admin, Partnership, Legal, Finance, PM demo logins with scoped views and edit rights.
- **Partnership Dashboard** — packed one-page sales overview focused on editable target achievement, pipeline value, realization/lock value, remaining target, secured count, monthly/quarterly/yearly performance, and a collapsible whole-company report.
- **Clean IDs** — Talent Codes as initials + sequence (`VA001`, `JP004`); Project IDs as `QTM-26-0001-VA001-001`.
- **Talent Database** — multi-select creator niche tags, tax profiles (NPWP, entity type, default rates), bank info, management fee versioning, and rate card **file attachments** with latest-version tracking; no fixed talent fee master field.
- **Gross-up tax calculator** — Gross Up / Non Gross Up / No Tax / Custom Manual payout math.
- **Project Confirmation** — Brand & Talent confirmation messages now live inside Project Detail > Partnership Tab, where project owners/Admin can generate from project data, edit, save, copy, and track last editor metadata. Dashboard no longer carries template editing.
- **Sales Target Settings** — Admin/Management can create, edit, and delete yearly, quarterly, and monthly targets for the whole company or individual Partnership users; dashboards use those values and show a clear empty state when missing.
- **Activity Logs** — user, role, timestamp, module, field, old → new value for every meaningful change.

## Getting started

```bash
npm install
npm run dev
```

Open the printed local URL, pick a demo role on the login screen, and click around. `npm run build` produces a static production bundle in `dist/`.

## Project structure

```
├── docs/
│   └── PRD.md          # Full product requirements + future Supabase schema
├── src/
│   ├── App.jsx         # Entire prototype (intentionally single-file for Phase 0)
│   ├── main.jsx        # React entry point
│   └── index.css       # Tailwind directives
├── index.html
├── package.json
├── tailwind.config.js
└── vite.config.js
```

`src/App.jsx` is intentionally one file at this stage: every entity block (talents, projects, legal, finance, pm, deliverables, documents, activity logs) maps directly to a planned database table, which keeps the Phase 1 backend migration mechanical. Splitting into modules is planned alongside that migration.

## Roadmap (from the PRD)

- **Phase 1** — Supabase: Postgres schema, Auth, Storage, RLS-enforced permissions.
- **Phase 2** — Hardening, reporting, invoice generation.
- **Phase 3** — Integrations: WhatsApp, Google Drive, email.
