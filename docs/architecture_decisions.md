# Sheyi — Architecture Decision Log

Format: one entry per decision. Never delete an entry; supersede it with a new one.
Statuses: **Proposed** → **Accepted** → **Superseded** / **Rejected**.

---

## ADR-001 — Modular monolith with a separate worker process
- **Status:** Accepted, amended by ADR-019 (the two deployables are now a Vercel app and a Render worker)
- **Context:** PRD §19 says microservices are not needed for the MVP, but imports, monthly reports, and reminders must be retryable background work.
- **Decision:** One Next.js codebase deployed as two services: `web` and `worker`, sharing modules and one PostgreSQL database.
- **Consequences:** Simple deploys and shared types. Worker and web must stay on compatible migrations.

## ADR-002 — Money stored as BIGINT kobo
- **Status:** Proposed
- **Decision:** All money columns are `BIGINT` minor units with a currency code. No floats anywhere, including JSON.
- **Consequences:** Exact arithmetic. Display formatting is centralized.

## ADR-003 — Percentages as basis points
- **Status:** Proposed
- **Decision:** Budget percentages and percentage changes use integer basis points (1% = 100 bps).
- **Consequences:** Allocation rounding is explicit; remainders are surfaced, not hidden.

## ADR-004 — Authorization enforced twice (app + PostgreSQL RLS)
- **Status:** Proposed
- **Context:** PRD §21 requires ownership enforcement at application and database levels.
- **Decision:** RLS on every user-owned table, with `app.user_id` set per transaction. The app DB role cannot bypass RLS.
- **Consequences:** A bug in application code cannot leak cross-user data. All queries must go through one data-access wrapper.

## ADR-005 — Postgres-backed jobs (pg-boss), no Redis
- **Status:** Superseded by ADR-020 (still no Redis; pg-boss replaced by an on-demand job table)
- **Decision:** Use `pg-boss` for imports, monthly reports, reminders, export, and deletion.
- **Consequences:** One fewer service and lower hosting cost. Idempotency keys live in `job_runs`.

## ADR-006 — Auth.js v5 with database sessions
- **Status:** Accepted, amended by ADR-021 (Google only, invite allow-list)
- **Decision:** Email magic link plus Google sign-in. Sessions stored in the database.
- **Alternatives considered:** Clerk (managed, vendor lock-in and per-user cost), Better Auth.
- **Consequences:** Full control of user data. We own account recovery flows and rate limiting.

## ADR-007 — Cloudflare R2 for private statement storage
- **Status:** Proposed
- **Decision:** Private bucket, UUID keys, presigned short-lived URLs, no public access.
- **Consequences:** Files expire per the retention policy (30 days after commit).

## ADR-008 — AI is explainer, not calculator
- **Status:** Proposed (amended by ADR-014)
- **Decision:** Ask Sheyi runs deterministic calculations. Any model only rephrases computed results and never produces figures itself.
- **Consequences:** Answers are testable. Provider outages degrade only the Ask Sheyi feature.

## ADR-009 — Per-bank PDF parsers, advertised only when tested
- **Status:** Proposed
- **Decision:** PDF statements are parsed by bank-specific modules backed by fixtures. CSV uses a column-mapping parser. Scanned PDFs are rejected until OCR is a separate project.
- **Consequences:** Narrow but honest launch list of supported banks.

## ADR-010 — Transfers are linked pairs, not expenses
- **Status:** Proposed
- **Decision:** An internal transfer is two rows (`transfer_out`, `transfer_in`) sharing a `transfer_group_id`. They are excluded from spending and income.
- **Consequences:** Import must detect likely transfers between the user's own accounts and ask the user to confirm.

## ADR-011 — Monthly reports are unique per user per month and versioned
- **Status:** Proposed
- **Decision:** `UNIQUE(user_id, period_month)`, `calc_version` stored, late edits mark `needs_recalculation`.
- **Consequences:** Retries cannot duplicate. History stays reproducible.

## ADR-012 — Budget periods snapshot their framework
- **Status:** Proposed
- **Decision:** Activating a budget period freezes allocations in `snapshot_json`. Later framework edits affect only future periods.
- **Consequences:** Historical reports stay accurate (PRD §9.1).

## ADR-013 — Retention defaults
- **Status:** Amended by ADR-023 (statement files now deleted right after parsing)
- **Decision:** Statement files 30 days after commit; AI interactions 90 days; logs 30 days; backups 30 days rolling.

## ADR-014 — No Anthropic API; provider-agnostic, zero-cost-by-default AI
- **Status:** Accepted (owner decision: avoid paid API charges)
- **Context:** The owner does not want recurring Anthropic API costs. Supersedes the earlier assumption of Anthropic as the AI provider.
- **Decision:** (1) Ask Sheyi uses rule-based intent routing plus deterministic calculations and template answers by default (`AI_PROVIDER=none`). (2) An optional `AiProvider` interface allows an adapter (e.g. Gemini free tier) to rephrase computed results. (3) A mandatory number guard rejects any model text containing figures not in the computed result. (4) Per-user and global caps degrade to templates; nothing bills silently.
- **Alternatives considered:** Paid hosted LLM with tool use (rejected: cost); self-hosted open model (deferred: hosting cost and ops burden).
- **Consequences:** Answers are cheaper, testable, and available offline of any provider. Free-form questions are limited to supported intents at launch. Before real user financial data goes to any external provider, its current data-use terms must be checked, the privacy policy updated, and this log amended.

## ADR-015 — Debt repayment maps to the budget bucket the framework defines
- **Status:** Proposed — Richard to confirm
- **Context:** PRD §6.3 puts debt repayment under Essentials; PRD §9 puts it in the 20% savings bucket for 50/30/20.
- **Decision:** Needs/Living for 40/30/20/10, 70/20/10, and custom; Savings & debt repayment for 50/30/20. Stored on the budget period snapshot.
- **Consequences:** Budget-vs-actual stays consistent with each framework's own definition. Historical periods never change.

## ADR-016 — Accounts carry a liquidity class
- **Status:** Proposed
- **Context:** Affordability (Framework §4) must only count money the user can actually spend.
- **Decision:** `financial_accounts.liquidity_class` is `spendable`, `locked`, or `goal_only`, default `spendable`, editable by the user in the Accounts screen.
- **Consequences:** Affordability stays accurate without guessing. The Accounts screen needs a simple "Can I spend from this account?" control.

## ADR-017 — Chapter title evidence comes from recorded events
- **Status:** Proposed
- **Decision:** Titles that depend on user actions (budget created or adjusted, framework changed, goal milestone reached) read from `audit_events`; titles that depend on priorities read `financial_profiles.priorities`.
- **Consequences:** Titles stay evidence-based and reproducible. These events must be written whenever the user performs those actions.

## ADR-018 — Portfolio scope: public demo plus invite-only beta of about 20 users
- **Status:** Accepted (owner decision)
- **Context:** Sheyi is a personal portfolio project, not a client engagement or a commercial launch. Hosting must cost about $0. Real testers are limited to roughly 20.
- **Decision:** Two modes. (1) A **public demo** where every visitor gets an isolated sandbox with synthetic data. (2) An **invite-only beta** for about 20 named testers using real accounts. No payments, no ads.
- **Consequences:** Scale is a non-issue; free tiers suffice. Real data still carries responsibility, so consent, export, deletion, early file deletion, and quick legal advice stay in scope. Scope cut line: web push, email reminders, and the admin UI are deferred; PDF import limited to one bank at most.

## ADR-019 — Hosting: Vercel Hobby + Render free worker + Neon Free + Cloudflare R2
- **Status:** Accepted (owner decision, "Variant 1: thin worker on Render")
- **Context:** Variant 1 keeps application logic in Next.js and moves only heavy or scheduled work to a small worker.
- **Decision:** Next.js (UI, sign-in, server actions) on Vercel Hobby. A small Fastify worker on a Render free web service. Postgres on Neon Free. Files on R2. All free.
- **Alternatives considered:** Railway or Render for everything (paid), Convex (weaker database-level isolation and constraints), Supabase (viable, held as the next step up), a full NestJS API on Render (Variant 2, more work and cross-domain complexity).
- **Consequences:** Two deployables share one `core` package. The browser talks only to the Vercel domain, so there are no cross-site cookies. The worker sleeps when idle (about a minute to wake), so only worker-backed features show a "waking up" state. Vercel Hobby forbids commercial use; monetising would need Vercel Pro.

## ADR-020 — Jobs: a Postgres `jobs` table with an on-demand runner (replaces pg-boss)
- **Status:** Proposed
- **Context:** The Render free worker sleeps after 15 minutes idle, and Neon only stays within its free compute-hours if the database can scale to zero. A polling queue like pg-boss would keep both awake.
- **Decision:** The app inserts a row in `jobs` and sends a signed `POST /run` to wake the worker. The worker claims rows with `FOR UPDATE SKIP LOCKED`, runs them idempotently, and goes idle. An hourly GitHub Actions tick is a safety net. Monthly Chapters are also generated lazily when a user opens a page that needs one.
- **Consequences:** No background polling anywhere. Jobs may wait while the worker wakes; the UI shows progress. A `dead` state surfaces permanent failures.

## ADR-021 — Auth: Google only with an invite allow-list; no email service
- **Status:** Proposed
- **Decision:** Auth.js with the Google provider (openid, email, profile). First sign-in requires the verified email to be in `invites`. Richard manages invites directly in the table.
- **Consequences:** No email provider, magic links, or deliverability work. Sign-in depends on Google accounts. Account deletion re-authenticates with Google.

## ADR-022 — Demo mode uses disposable sandbox users
- **Status:** Proposed
- **Decision:** "Try the demo" creates a new `is_demo` user with a seeded synthetic dataset and a 24-hour expiry. Visitors cannot upload arbitrary files (sample statements only), cannot export or delete real accounts, and see a persistent "sample data only" banner. A daily purge removes expired demo users. Creation is rate-limited per IP and capped globally.
- **Consequences:** Recruiters can explore with no sign-up and no risk to real data. Demo data counts against Neon's 1 GB, so the cap and purge are mandatory.

## ADR-023 — Retention: statement files are deleted right after parsing
- **Status:** Proposed
- **Decision:** The original uploaded file is deleted from R2 as soon as parsing succeeds, or after 24 hours if parsing failed. Parsed rows stay until the import is deleted. Backups are a weekly encrypted `pg_dump` run by GitHub Actions with a read-only role, kept 5 weeks; synthetic demo data may appear in dumps.
- **Consequences:** Much less sensitive data at rest. Users can't re-download their original statement.

## ADR-024 — Signed requests between the app, the scheduler, and the worker
- **Status:** Proposed
- **Decision:** HMAC-SHA256 over method, path, body hash, and timestamp, with a 5-minute window and replay protection. The worker takes `user_id` only from the `jobs` row, never from the request. Callers: the app and the hourly GitHub Actions tick. The weekly backup does not use the worker.
- **Consequences:** The worker needs no user authentication and cannot be driven by arbitrary callers. The signing secret is stored in Vercel, Render, and GitHub Actions secrets and rotated on suspicion of exposure.

## ADR-025 — Pooled database connections with transaction-scoped RLS settings
- **Status:** Proposed — must pass an automated test in F-102 before other work builds on it
- **Context:** Vercel functions are short-lived, so the app uses Neon's pooled connection string. Row-level security relies on `app.user_id`.
- **Decision:** Every request runs in a transaction that calls `set_config('app.user_id', ..., true)`. A CI test proves one user's setting never leaks to another request on a pooled connection.
- **Consequences:** If the test fails, fall back to Neon's direct connection for the app or switch drivers before continuing.

---

## Template

```
## ADR-XXX — Title
- Status:
- Context:
- Decision:
- Alternatives considered:
- Consequences:
```
