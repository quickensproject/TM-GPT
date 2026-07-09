# Quickens Talent Management OS — Product Requirements & Technical Plan

## 1. Product Requirement Summary

**Problem:** Partnership, Legal, Finance, and PM teams all edit the same master spreadsheet, causing overwritten data, no audit trail, no role separation, and no single source of truth.

**Solution:** A single internal web app where Partnership creates every project lead once (Partnership Logbook), and Legal/Finance/PM each get their own scoped view of the same underlying project record — populated automatically on confirmation, never re-entered.

**Core principle:**
Partnership creates the project → Legal manages the agreement → Finance manages invoice/tax/payment/talent payout → PM manages execution/deliverables → Admin monitors everything.

**Primary source of truth:** Partnership Logbook. Client Database is a *derived* view, not a separate data-entry step.

---

## 2. User Roles & Permission Matrix

| Module / Field Group | Admin | Partnership | Legal | Finance | PM |
|---|---|---|---|---|---|
| Partnership Logbook (create/edit) | Edit all | Create & edit own | View only (after handover) | View only | View only |
| Assign Legal / Finance / PM PIC | Edit | Edit | — | — | — |
| Talent Database | Edit all | Create & edit | View | View | View |
| Client Database (derived view) | View | View | — | — | — |
| Legal Tracker fields | Edit all | View (post-handover) | Edit own assigned | — | — |
| Finance Tracker fields | Edit all | View (post-handover) | — | Edit own assigned | — |
| PM / Deliverables fields | Edit all | View (post-handover) | — | — | Edit own assigned |
| Documents | Upload/view all | Upload/view | Upload/view | Upload/view | Upload/view |
| Activity Logs | Full visibility | Own projects | Own edits | Own edits | Own edits |
| Users & Roles | Manage | — | — | — | — |
| Dashboards | All dashboards | Own pipeline/locked/realized | Own legal queue | Own finance queue | Own PM queue |

Enforcement rule used throughout the prototype: a tracker's fields are only editable by its owning role (or Admin); everyone else sees them read-only once the project is confirmed and handed over.

---

## 3. Core User Flow

```
1. Partnership creates a Project Lead in Partnership Logbook
   (client/prospect data + brand + PIC + talent + SOW + value + pipeline stage)
        │
        ▼
2. Project lives in Partnership Logbook while:
   New Inquiry → Pitching → Negotiation → Verbal Lock
        │  (pipeline stage or project status changes trigger auto date-stamps)
        ▼
3. Project Status → "Confirmed"
        │
        ├── Auto-creates Legal record   → Legal Tracker
        ├── Auto-creates Finance record → Finance Tracker
        └── Auto-creates PM record      → PM Tracker
        ▼
4. Legal drafts SPK → Signed
   Finance invoices → collects payment → pays talent (gross-up tax applied)
   PM executes brief → storyline → deliverables → posting → report
        ▼
5. Project Status → "Realized" / "Completed"
        │
        ▼
6. Admin/Management monitors all of the above via role-based dashboards
   and the full Activity Log audit trail.
```

Client Database is generated continuously from step 1 onward — no separate client-creation step is ever required.

---

## 4. Database Schema (relational, Postgres-ready)

```sql
-- USERS ---------------------------------------------------------------
users (
  id UUID PK, name TEXT, email TEXT UNIQUE, role TEXT CHECK (role IN
    ('admin','partnership','legal','finance','pm')),
  created_at TIMESTAMPTZ
)

-- TALENT ---------------------------------------------------------------
talents (
  id UUID PK, name TEXT, category TEXT, talent_type TEXT, status TEXT,
  ig_username TEXT, tiktok_username TEXT, youtube_channel TEXT, other_links JSONB,
  followers JSONB, engagement_rate NUMERIC, audience_demographic TEXT, audience_location TEXT,
  rate_card NUMERIC, talent_fee NUMERIC, management_fee NUMERIC,
  contact_person TEXT, whatsapp TEXT, email TEXT,
  contract_status TEXT, exclusivity_status TEXT, internal_notes TEXT,
  created_by UUID FK->users, updated_by UUID FK->users, created_at, updated_at
)

talent_tax_profiles (
  id UUID PK, talent_id UUID FK->talents UNIQUE,
  tax_entity_type TEXT, npwp_status TEXT, default_tax_rate NUMERIC,
  tax_notes TEXT, bank_name TEXT, bank_account_name TEXT, bank_account_number TEXT,
  default_gross_up BOOLEAN
)

-- CLIENTS (rolled up view; also persisted for fast querying) ------------
clients (
  id UUID PK, brand_name TEXT, company_name TEXT, agency_name TEXT,
  pic_name TEXT, pic_position TEXT, pic_whatsapp TEXT, pic_email TEXT,
  client_status TEXT, partnership_pic UUID FK->users, notes TEXT,
  created_at, updated_at
)
-- populated/refreshed from projects; a project can also reference clients.id directly
-- once the same brand/company key has been seen before (dedupe key = company_name || brand_name)

agencies ( id UUID PK, name TEXT, contact_info TEXT )

client_pics ( id UUID PK, client_id UUID FK->clients, name TEXT, position TEXT,
  whatsapp TEXT, email TEXT )

-- PROJECTS / PARTNERSHIP LOGBOOK ---------------------------------------
projects (
  id UUID PK, project_code TEXT UNIQUE,               -- e.g. PRJ-0001
  partnership_pic UUID FK->users, legal_pic UUID FK->users,
  finance_pic UUID FK->users, pm_pic UUID FK->users,
  client_id UUID FK->clients,
  project_name TEXT, prospective_client TEXT, brand_name TEXT, company_name TEXT,
  agency_name TEXT, pic_name TEXT, pic_position TEXT, pic_whatsapp TEXT, pic_email TEXT,
  lead_source TEXT, client_status TEXT, project_source TEXT,
  sow TEXT, expected_timeline TEXT, project_status TEXT, pipeline_stage TEXT,
  top_agreement TEXT, notes TEXT, group_name TEXT,
  pipeline_value NUMERIC, locked_value NUMERIC, realized_value NUMERIC,
  total_price NUMERIC, net_talent_fee NUMERIC, management_fee NUMERIC,
  dpp_gross_up NUMERIC, tax_applied BOOLEAN, default_tax NUMERIC, custom_tax NUMERIC,
  tax_used NUMERIC, tax_method TEXT,
  date_inserted DATE, date_updated DATE, date_first_contacted DATE, date_pitch_sent DATE,
  date_verbal_lock DATE, date_confirmed DATE, date_realized DATE, date_cancelled DATE,
  created_at, updated_at
)

project_talents ( project_id UUID FK->projects, talent_id UUID FK->talents,
  PRIMARY KEY (project_id, talent_id) )   -- many-to-many

project_confirmation_messages (
  id UUID PK, project_id UUID FK->projects, message TEXT, version INT,
  created_by UUID FK->users, created_at TIMESTAMPTZ
)

-- LEGAL ------------------------------------------------------------------
legal_records (
  id UUID PK, project_id UUID FK->projects UNIQUE,
  agreement_issuer TEXT, nama_perusahaan TEXT, alamat_perusahaan TEXT,
  nama_penanggung_jawab TEXT, jabatan TEXT,
  spk_file_name TEXT, spk_link TEXT, spk_due_date DATE,
  legal_notes TEXT, legal_status TEXT, last_edit_legal TIMESTAMPTZ
)

-- FINANCE ------------------------------------------------------------------
finance_records (
  id UUID PK, project_id UUID FK->projects UNIQUE,
  invoice_number TEXT, invoice_attachment TEXT, invoicing_date DATE, payment_due_date DATE,
  paid_by_client BOOLEAN, payment_success BOOLEAN,
  nama_bukti_bayar TEXT, bukti_bayar_attachment TEXT, bukti_potong_pajak TEXT,
  sudah_follow_up BOOLEAN, status_rebate_kol TEXT,
  finance_notes TEXT, finance_status TEXT, last_edit_finance TIMESTAMPTZ
)

-- PROJECT MANAGER ------------------------------------------------------------------
pm_records (
  id UUID PK, project_id UUID FK->projects UNIQUE, id_helper TEXT,
  product_received TEXT, brief TEXT, brief_notes TEXT,
  storyline_required TEXT, storyline_status TEXT, storyline_notes TEXT,
  storyline_link TEXT, storyline_due_date DATE,
  progress TEXT, need_action BOOLEAN, notes_project TEXT,
  estimated_execution_date DATE, estimated_posting_due_date DATE,
  content_submission_due_date DATE, brand_approval_due_date DATE,
  final_posting_date DATE, date_project_deliver DATE, timeline_notes TEXT,
  last_edited_pm TIMESTAMPTZ
)

-- DELIVERABLES ------------------------------------------------------------------
deliverables (
  id UUID PK, project_id UUID FK->projects, talent_id UUID FK->talents,
  deliverable_type TEXT, description TEXT,
  due_date DATE, draft_submission_date DATE, revision_deadline DATE, approval_date DATE,
  posting_date DATE, posted_link TEXT, report_link TEXT, status TEXT, notes TEXT,
  created_by UUID FK->users, updated_by UUID FK->users, created_at, updated_at
)

-- DOCUMENTS ------------------------------------------------------------------
documents (
  id UUID PK, project_id UUID FK->projects, document_type TEXT, document_name TEXT,
  file_link TEXT, uploaded_by UUID FK->users, uploaded_at TIMESTAMPTZ, notes TEXT
)

-- ACTIVITY LOGS ------------------------------------------------------------------
activity_logs (
  id UUID PK, user_id UUID FK->users, action_type TEXT, module TEXT,
  project_id UUID FK->projects NULL, field_changed TEXT,
  previous_value TEXT, new_value TEXT, timestamp TIMESTAMPTZ
)
```

### Relationship notes
- One `user` → many `projects` (as any PIC role).
- One `client` → many `projects`; client rollups (pipeline/locked/realized totals, related project names) are computed from `projects` grouped by `client_id` (fallback dedupe key: `company_name` + `brand_name`).
- `projects` ↔ `talents` is many-to-many via `project_talents`.
- `projects` 1:1 `legal_records`, 1:1 `finance_records`, 1:1 `pm_records` — all three are created automatically by a DB trigger (or application-layer hook) the moment `project_status` transitions into `Confirmed`/`On Going`/`Completed`/`Realized`.
- `projects` 1:many `deliverables`, 1:many `documents`, 1:many `activity_logs`, 1:many `project_confirmation_messages` (each edit saved as a new version, "latest" = highest `version`).

---

## 5. Page Structure

1. Login Page (Supabase Auth email/password or magic link)
2. Dashboard (role-aware)
3. Partnership Logbook (list + filters + search)
4. Create/Edit Project Lead (modal or dedicated page)
5. Project Detail Page — tabs: Overview / Partnership / Legal / Finance / PM+Deliverables / Documents / Activity Logs
6. Talent Database (list) + Talent Detail/Edit (modal)
7. Client Database (derived, read-only rollup)
8. Legal Tracker (list, inline status edit)
9. Finance Tracker (list, inline status edit)
10. PM Tracker (list, inline status edit)
11. Deliverables (cross-project list)
12. Documents (cross-project list)
13. Reports (exportable views built on the same underlying tables/filters as the dashboards)
14. Users & Roles (Admin only)
15. Activity Logs (Admin only; also embedded per-project)

---

## 6. UI Layout Plan

- **Shell:** fixed left sidebar (module nav + role switch in MVP demo, real auth session in production), top area reserved for search/breadcrumbs, main content area scrollable.
- **List pages:** searchable/filterable data table, status shown as colored badges, row click → detail page. Overdue items get a small red "Overdue" tag next to the relevant date.
- **Detail page:** header with key identifiers + status badges, tabbed body matching the module boundaries (so each role only edits its own tab).
- **Forms:** modal-based for creation (Project Lead, Talent) to keep the list view as the default landing surface.
- **Visual language:** neutral slate background, white cards, a single indigo accent for primary actions and links — kept deliberately restrained since this is a daily-use operations tool, not a marketing surface.

---

## 7. MVP Feature List (Phase 1 — what's in the prototype)

- Demo login / role switch (Admin, Partnership, Legal, Finance, PM)
- Role-based dashboard with pipeline/locked/realized totals, overdue counts, and per-role "my work" views
- Partnership Logbook: create + list + search, all core fields from the spec
- Client Database view, derived live from Partnership Logbook, showing related project names and rolled-up values
- Talent Database with full tax profile (entity type, default rate, gross-up setting)
- Gross-up tax calculator wired to talent selection, with manual override support
- Talent confirmation message generator (pre-filled, editable, saved as latest version)
- Project Detail Page with all 7 tabs
- Legal / Finance / PM Trackers, auto-created on project confirmation
- Deliverables Tracker (multiple per project)
- Documents module (link/attachment field, linked to project)
- Activity Logs capturing status/value/date/tax changes with old→new values
- Overdue flags: SPK, payment, posting due date, storyline due date, deliverable due date

**Explicitly deferred to Phase 2:** WhatsApp/Gmail/Drive integration, email notifications, calendar reminders, invoice/SPK document generation, advanced analytics, AI talent recommendation, client/talent portals.

---

## 8. Recommended Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js (App Router) + React | Fast to build, good SSR/CSR mix for dashboards |
| Styling | Tailwind CSS + shadcn/ui | Rapid, consistent, accessible components |
| Database | Supabase (Postgres) | Managed Postgres + instant REST/Realtime + Row Level Security for role-based access |
| Auth | Supabase Auth | Email/password to start; SSO later if needed |
| File storage | Supabase Storage | SPKs, invoices, bukti bayar, etc. |
| Hosting | Vercel | Zero-config Next.js deploys, preview environments |
| Row-level security | Postgres RLS policies keyed on `users.role` and PIC assignment columns | Enforces the permission matrix at the database layer, not just the UI |

This prototype is built with in-memory React state so the exact same component/data shape (projects, talents, deliverables, documents, activity_logs) can be swapped for Supabase queries without a UI rewrite — every "table" in the app maps 1:1 to a table in the schema above.

---

## 9. Implementation Plan

**Phase 0 — Foundation (this deliverable):** clickable, functional MVP prototype with mock data, all Phase 1 modules, working business logic (tax calc, auto date-stamps, auto-created trackers, overdue flags, activity logging).

**Phase 1 — Backend wiring (2–3 weeks):**
1. Stand up Supabase project, run the schema above as migrations.
2. Replace in-memory `useState` stores with Supabase queries (`select`/`insert`/`update`) — component structure unchanged.
3. Implement Supabase Auth + RLS policies matching the permission matrix.
4. Wire Supabase Storage for Documents module (real file upload instead of link-only).
5. Add DB triggers (or Postgres functions) for: auto project_code generation, auto date-stamps, auto-creation of legal/finance/pm records on confirmation, activity log writes.

**Phase 2 — Hardening (1–2 weeks):**
1. Reports/export module (CSV/PDF).
2. Notifications for overdue items (in-app first, email/WhatsApp later).
3. QA pass on role permissions and edge cases (e.g., reassigning PICs, cancelling confirmed projects).

**Phase 3 — Integrations (as prioritized):** WhatsApp, Google Drive, email, calendar, invoice/SPK auto-generation, analytics, portals.

---

## 10. Gross-Up Tax Logic (reference)

```
Gross Up:        Gross = Net / (1 - Rate);  Tax = Gross * Rate;  FinalPayout = Gross - Tax
Non Gross Up:     Tax = Fee * Rate;          FinalPayout = Fee - Tax
No Tax:           Tax = 0;                   FinalPayout = Fee
Custom Manual:    Tax = manually entered;    FinalPayout = Fee - Tax
```
Worked example (matches the prototype): net fee Rp2,000,000 at 2.5% → gross ≈ Rp2,051,282, tax ≈ Rp51,282, final payout = Rp2,000,000.
