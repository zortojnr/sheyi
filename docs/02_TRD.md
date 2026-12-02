# Sheyi — Technical Requirements Document (TRD)

| Field | Value |
| --- | --- |
| Version | 1.1 (hosting and scope updated: portfolio project, about 20 users, $0 hosting; see ADR-018 to ADR-025) |
| Status | Stack ACCEPTED by Richard for the MVP. Items marked **PROPOSED** still need sign-off |
| Source of truth for product behavior | `01_PRD.md` |
| Related | `03_Framework_v3.md` (calculation rules), `architecture_decisions.md` (decision log), `00_Claude_Rules.md` |

If this document conflicts with the PRD on product behavior, the PRD wins. If it conflicts on implementation, this document wins. Log every conflict in `architecture_decisions.md`.

---

## 1. Purpose and scope

This TRD translates the Sheyi PRD (v1.0, 30 Oct 2026) into an implementable technical design for the MVP: a Next.js application on Vercel, a thin worker on Render, a Neon PostgreSQL database, private R2 file storage, and an optional server-side AI integration. It is a personal portfolio project: a public synthetic-data demo plus an invite-only beta of about 20 testers, hosted at $0.

**In scope:** everything in PRD §3.2.
**Out of scope:** bank integrations, payments, OCR for scanned PDFs, multi-currency accounting, social features, native mobile apps, email and push notifications, an operational admin UI (PRD operational-view requirement deferred; use platform logs and `/healthz`).

## 2. Technical principles

1. **Deterministic money.** All financial figures come from tested application code or SQL. The language model never produces a number that is shown as fact.
2. **Integer minor units.** Money is stored as `BIGINT` kobo. No floats, anywhere, including JSON payloads.
3. **Authorization twice.** Every protected operation is checked in the application layer and enforced again by PostgreSQL Row-Level Security.
4. **Nothing unreviewed becomes confirmed.** Imported and AI-suggested data stays pending until the user approves it.
5. **Idempotent by design.** Imports, monthly reports, and reminders can be retried safely.
6. **One codebase, two small deployables.** A modular monolith in one repository, deployed as the Next.js app (Vercel) and a thin worker (Render). No microservices.
7. **Core works without AI.** If the AI provider is down, tracking, budgets, calculations, and existing reports keep working.

## 3. Stack — ACCEPTED for the MVP

Context: a personal portfolio project with roughly 20 invited testers and a public synthetic-data demo. Target hosting cost: **$0**. Free-tier behaviour is treated as a design constraint, not an afterthought.

| Layer | Choice | Reason |
| --- | --- | --- |
| Language | TypeScript (strict) | Shared types across app, worker, and core |
| App | Next.js (App Router) + React on **Vercel Hobby** | UI, sign-in, server actions, everyday reads and writes. Hobby is for personal, non-commercial use: no payments or ads while on it |
| UI | Tailwind CSS + shadcn/ui (Radix) | Accessible primitives |
| Validation | Zod | One schema for forms, actions, and worker payloads |
| Database | **Neon Postgres (Free plan)**, pooled connection string from Vercel | Constraints, transactions, RLS. Scales to zero when idle |
| ORM / migrations | Prisma + raw SQL migrations for RLS and constraints | Familiar; raw SQL where Prisma cannot express a rule |
| Authentication | Auth.js v5, **Google sign-in only**, invite allow-list, database sessions; demo sessions (§8) | No email service needed |
| Worker | Small Node service (Fastify) on a **Render free web service** | Imports, report generation, purges, exports, deletions |
| Job queue | Postgres `jobs` table with an on-demand runner (ADR-020) | The worker sleeps when idle and Neon must be allowed to sleep, so no polling queue |
| Scheduler and backups | **GitHub Actions**: an hourly schedule sends a signed call to the worker (plus lazy generation when a user opens a page that needs it); a weekly workflow takes an encrypted `pg_dump` with a read-only role | Free and independent of the sleeping worker |
| File storage | Cloudflare R2, private buckets | Presigned URLs, free tier |
| AI | Provider-agnostic `AiProvider`; default `AI_PROVIDER=none` (ADR-014) | No paid API |
| Email / push | **None in the MVP.** In-app notifications only | Removes an email service and deliverability work |
| Observability | `pino` logs (Vercel and Render log viewers), `/healthz`, Sentry free tier (optional) | Enough for ~20 users |
| Testing | Vitest, Playwright, Testcontainers Postgres | PRD §24 |

**Not chosen:** Redis, pg-boss, an email provider, web push, a separate admin app, any paid AI service, any paid hosting.

### 3.1 Free-tier limits that shape the design (checked 28 Nov 2026; re-check before relying on them)

| Platform | Limit | Design response |
| --- | --- | --- |
| Vercel Hobby | Non-commercial use only; function time limits (**current Hobby limit not confirmed; sources disagree**) | No payments or ads; keep in-request work small; heavy work goes to the worker |
| Render free web service | Sleeps after 15 minutes idle; about a minute to wake; 750 free instance hours a month; no free background worker; free Postgres expires after 30 days | Worker is a web service; warm-up ping from the landing page; never store data on Render; database stays on Neon |
| Neon Free | 1 GB storage per project; 100 compute-hours a month; scales to zero after 5 minutes idle; hitting a limit suspends compute until the next billing month | No polling anywhere; keep demo data small; purge demo users daily; watch the usage meter |
| Cloudflare R2 | Free tier covers a small amount of storage and operations, no egress fee | Delete statement files right after parsing |
| GitHub Actions | Scheduled runs can be delayed and may be disabled on inactive repositories | Lazy generation is the primary path; the hourly tick is a safety net |

## 4. System architecture

```
Browser (responsive PWA)
   │ HTTPS
   ▼
Vercel: Next.js app ── UI, Google sign-in, server actions, reads and writes
   │   (RLS data-access wrapper)        │ signed HTTPS call: enqueue + wake
   │                                    ▼
   │                    Render free web service: worker (imports, reports,
   │                    purges, exports, deletions)
   ▼                                    ▼
Neon Postgres (RLS on every user table)      Cloudflare R2 (private buckets)
   ▲
GitHub Actions: CI, hourly signed tick to the worker, weekly encrypted backup to R2
```

- The browser **only ever talks to the Vercel domain**. The app calls the worker server-to-server, so there are no cross-site cookies and no CORS surface on the worker.
- The worker has **no user-facing endpoints**. It accepts only signed requests (§8) and processes rows from the `jobs` table.
- Both deployables import the same `core` package, so financial logic exists once.

### 4.1 Repository layout

```
/apps
  /web                    # Next.js: routes, layouts, server actions (thin)
  /worker                 # Fastify: signed endpoints, job runner
/packages
  /core
    /modules              # one folder per PRD module
      auth/ profiles/ accounts/ income/ transactions/ categories/
      budgets/ obligations/ goals/ imports/ checkins/
      calculations/ affordability/ ask-sheyi/ monthly-chapters/
      notifications/ privacy/ demo/
        /domain           # pure functions, no I/O (unit-tested)
        /service          # orchestration, DB access
        /schema           # Zod schemas
    /lib                  # money, dates/timezones, logger, errors, rls helper, signing, ai providers
/prisma                   # schema + migrations (incl. raw SQL for RLS)
/tests                    # unit, integration, e2e, fixtures (statements)
/docs                     # this doc set
```

**Rule:** `domain/` contains no database or network calls. All financial logic lives there so the UI, worker, reports, and Ask Sheyi share it.

## 5. Data model

All tables have: `id` (UUID v7), `created_at`, `updated_at`. All user-owned tables have `user_id` (indexed, `NOT NULL`, FK with defined delete behavior). Money columns are `BIGINT` with a `_minor` suffix and a sibling `currency` (`CHAR(3)`, default `NGN`).

| Table | Key columns and constraints |
| --- | --- |
| `users` | email (unique, null for demo users), display_name, currency, timezone (IANA, default `Africa/Lagos`), is_demo (bool), demo_expires_at?, deleted_at |
| `invites` | email (unique, lower-cased), status (`invited` / `accepted` / `revoked`), invited_at, accepted_at. Not user-owned; readable only by the sign-in path |
| `financial_profiles` | user_id (unique), income_type, income_frequency, preferred_sources[], priorities[] (user's stated financial priorities; used by the "The Focused" title), onboarding_state |
| `financial_accounts` | name, type, currency, opening_balance_minor?, recorded_balance_minor, last_confirmed_at, balance_source, status, liquidity_class (`spendable` / `locked` / `goal_only`, default `spendable`; used by affordability, Framework §4) |
| `categories` | user_id NULL for system defaults, name, group (`essentials`/`lifestyle`/`financial`), kind (`expense`/`income`/`allocation`), parent_id, is_tithe |
| `transactions` | account_id, kind, amount_minor (> 0), currency, category_id?, occurred_on (DATE), description_original, description_clean, payment_method?, source (`manual`/`import`/`checkin`), import_id?, review_status, transfer_group_id?, reversal_of_id?, fingerprint |
| `budget_frameworks` | name, type (`40_30_20_10`/`50_30_20`/`70_20_10`/`custom`), is_active |
| `budget_periods` | framework_id, starts_on, ends_on, planned_income_minor, status, snapshot_json (frozen at activation) |
| `budget_allocations` | period_id, category_id or group, basis_points (0–10000), planned_amount_minor |
| `obligations` | name, amount_minor, due_on, frequency, status, category_id, linked_transaction_id?, is_estimated |
| `reserves` | account_id?, obligation_id?, goal_id?, amount_minor, reason, released_at? |
| `savings_goals` | name, target_minor, target_date?, status, contribution_plan_json, milestones_json? (user-defined milestones; used by "The Breakthrough" title) |
| `savings_contributions` | goal_id, kind (`deposit`/`withdrawal`), amount_minor, occurred_on, linked_transaction_id?, source |
| `statement_imports` | account_id, file_key, file_sha256, period_start, period_end, status, counts_json, errors_json, file_deleted_at? |
| `import_rows` | import_id, raw_json, parsed fields, proposed_category_id, flags[], user_decision (`pending`/`approved`/`excluded`) |
| `quick_checkins` | status, notes, previous_checkin_id |
| `monthly_reports` | period_month (`YYYY-MM`), status, title_key, title_reason, totals_json, completeness_json, calc_version, generated_at, recalculated_at, UNIQUE(user_id, period_month) |
| `ai_interactions` | question, intent, provider (`none` or adapter name), data_scope_json, answer, fell_back_to_template (bool), created_at (retention per §13) |
| `jobs` | user_id?, type, payload_json, status (`pending` / `running` / `succeeded` / `failed` / `dead`), idempotency_key (unique), attempts, run_after, locked_at?, last_error?. Claimed with `FOR UPDATE SKIP LOCKED` |
| `audit_events` | actor, action, entity, entity_id, metadata_json (no secrets, no raw statements). Also the evidence source for Chapter titles: `budget.created`, `budget.adjusted`, `framework.changed`, `goal.milestone_reached` |

### 5.1 Integrity rules enforced in the database

- `CHECK (amount_minor > 0)` on transactions, obligations, goals, contributions. Direction is carried by `kind`, never by sign.
- Transfers are two linked rows sharing `transfer_group_id`; a trigger verifies the pair nets to zero and both accounts belong to the same user.
- `UNIQUE (user_id, file_sha256, account_id)` on statement imports (re-upload detection).
- `UNIQUE (user_id, period_month)` on monthly reports (idempotency).
- Budget allocations in a period must sum to exactly 10000 basis points before the period can move to `active` (enforced in the service and by a deferred constraint trigger).
- Deleting a user cascades to all owned rows via a documented deletion job (§13), not via ad-hoc cascades.
- No stored duplicate income totals. Income is `transactions.kind = 'income'`; totals are always queried.

### 5.2 Transaction kinds

`expense`, `income`, `transfer_out`, `transfer_in`, `savings_contribution`, `savings_withdrawal`, `borrowing`, `repayment`, `refund`, `reversal`.

Which kinds count toward spending, income, and savings is defined once, in `03_Framework_v3.md`, and implemented once, in `modules/calculations/domain/classification.ts`.

## 6. Money and calculation engine

- `Money` is an immutable wrapper around `bigint` kobo with the currency attached. Operations across currencies throw.
- Percentages use basis points. Allocation: `planned = floor(income_minor × bps / 10000)`; any rounding remainder is surfaced as an explicit "rounding difference" line and assigned by a documented rule (largest-remainder), never silently dropped.
- Percentage change: `((current − previous) × 10000) / previous` in integer math, returned in basis points; previous = 0 returns `not_comparable`, never `Infinity` or `0%`.
- Display formatting (`₦1,234.50`, negatives, rounding) is a single formatter used everywhere.
- Every calculation function takes plain data in and returns plain data out, with no clock or database access. The reporting period is passed in.
- Calculation functions carry a `CALC_VERSION` constant. Reports store the version used.

## 7. Time and timezones

- Transactions store `occurred_on` as a calendar `DATE` in the user's timezone at entry time.
- Month boundaries are computed from the user's IANA timezone (default `Africa/Lagos`) using a single helper, `monthBounds(tz, 'YYYY-MM')`.
- Servers run in UTC. No code outside `lib/dates` may call `new Date()` for period logic.

## 8. Authentication and authorization

### 8.1 Sign-in (invite-only beta)
- Auth.js v5 with the **Google provider only** (scopes: openid, email, profile). Database sessions, httpOnly secure cookies, session rotation on sign-in.
- **Invite allow-list:** at first sign-in the verified Google email is looked up (case-insensitively) in `invites`. If it is `invited`, the user is created and the invite becomes `accepted`. If not, the user sees "Sheyi is invite-only right now" and no user row is created.
- Richard manages invites by editing the `invites` table (a small script or SQL; no admin UI in the MVP).
- Re-authentication for sensitive actions (account deletion) means signing in with Google again.

### 8.2 Public demo mode (ADR-022)
- "Try the demo" runs a server action that creates a **fresh demo user** (`is_demo = true`, no email, `demo_expires_at` 24 hours ahead), copies in the seeded synthetic dataset, and starts a session for it. Every visitor gets an isolated sandbox.
- Limits: demo creation is rate-limited per IP; a global cap on active demo users protects Neon's storage; demo users cannot upload arbitrary files (they pick from sample statements), cannot export or delete real accounts, and see a persistent banner: "This is a demo with sample data. Please don't enter real financial information."
- The daily purge removes expired demo users and all their data.

### 8.3 Authorization
- Every server action and route handler starts with `requireUser()`; there is no unauthenticated data path except the landing page, `/healthz`, and the demo-start action.
- **Row-Level Security:** every user-owned table has `ENABLE` and `FORCE ROW LEVEL SECURITY` with policy `user_id = current_setting('app.user_id')::uuid`. The data-access layer wraps each request in a transaction that runs `SELECT set_config('app.user_id', $1, true)`. The application role has no `BYPASSRLS` and is not a superuser. The migration and deletion role is separate.
- **Pooling:** the app connects through Neon's pooled connection string. Transaction-scoped `set_config(..., true)` is designed to work with transaction pooling, but this is verified by an automated test in F-102 before anything else is built on it.

### 8.4 Worker authentication (ADR-024)
- Requests from the app and from the hourly GitHub Actions tick are **signed**: HMAC-SHA256 over method, path, body hash, and a timestamp, with a shared secret. The worker rejects requests older than 5 minutes and remembers nonces to block replay.
- The worker never trusts a user id from the request. It reads `user_id` from the `jobs` row, which the app created under RLS, and sets `app.user_id` itself.
- Worker endpoints: `POST /run` (process pending jobs now), `POST /tick` (hourly safety net: enqueue due reports, purges, deletions), `GET /healthz` (status only, public, used for the warm-up ping). No other routes.

## 9. Statement import pipeline

Supported formats for the MVP: **CSV first**. PDF for **one bank** is optional and ships only with fixtures and tests (decision D-04).

1. **Upload:** the app issues a presigned PUT URL (type and size validated server-side: CSV ≤ 2 MB, PDF ≤ 5 MB). The browser uploads directly to R2, which avoids Vercel's request-body limits. Key: `imports/{user_id}/{uuid}`. Demo users pick a sample statement instead of uploading.
2. **Register:** the app creates `statement_imports` (`status = uploaded`), computes the SHA-256, and rejects exact re-uploads for the same account.
3. **Enqueue and wake:** the app inserts a `parse_statement` row in `jobs` and sends a signed `POST /run` to the worker. If the worker is asleep, the status shows "Waking up the server… this can take up to a minute".
4. **Parse (worker):** CSV via a column-mapping parser; PDF via a text-layer extractor with a per-bank module. Scanned PDFs are rejected ("OCR not supported yet").
5. **Delete the file:** the original is **deleted from R2 as soon as parsing succeeds** (`file_deleted_at` set). If parsing fails, it is kept up to 24 hours so the user can retry, then purged.
6. **Normalize and flag:** original description preserved; amounts in kobo; `fingerprint = sha256(account_id | date | amount_minor | normalized_description | running_balance?)`; duplicates, ambiguous dates, missing amounts, likely transfers between the user's own accounts, and balance mismatches are flagged.
7. **Review (UI):** the user approves, excludes, recategorises, and resolves duplicates.
8. **Commit:** one DB transaction inserts only approved rows as `transactions` with `import_id` set; affected summaries recalculated. Idempotent via the import's status.
9. **Reconcile:** warn if opening or closing balances don't match; never alter records to force a match.

A bank or format is listed as supported only when it has fixtures and passing tests in `/tests/fixtures/statements/{bank}/`.

## 10. Ask Sheyi architecture

**Design goal:** Ask Sheyi must work with **no paid AI API**. The language model is an optional phrasing layer, never a dependency.

**Flow:** question → intent routing → deterministic calculation → answer rendering → "data used" footer.

1. **Intent routing.** A rule-based router (keywords, patterns, extracted amounts and dates) maps the question to a supported intent: `spending_total`, `top_category`, `category_remaining`, `affordability`, `goal_projection`, `goal_progress`, `upcoming_obligations`, `balances`. If no intent matches confidently, return the list of supported questions and offer to rephrase. An LLM may be used as an optional fallback classifier (JSON output only, validated by Zod), but is never required.
2. **Deterministic calculation.** Each intent calls a function in `modules/calculations` or `modules/affordability` for the authenticated user (RLS-scoped). Output includes `value`, `as_of`, `completeness`, `assumptions`, and `data_warnings`.
3. **Answer rendering.**
   - `AI_PROVIDER=none` (default): a template renderer turns the result object into a plain-language answer, including assumptions and missing data.
   - `AI_PROVIDER=<provider>`: the provider receives **only the computed result object** and rewrites it as a friendlier explanation. The prompt forbids adding, changing, or inferring numbers. After generation, a **number guard** extracts every figure from the text and rejects the response (falling back to the template) if any figure is not present in the result object.
4. **Footer.** Every answer lists the records and freshness it used.

### 10.0 AiProvider interface

```ts
interface AiProvider {
  name: string;
  generate(input: {
    system: string;
    userContent: string;          // computed facts only, delimited as untrusted data
    maxOutputTokens: number;
    timeoutMs: number;
  }): Promise<{ text: string; usage?: { inputTokens: number; outputTokens: number } }>;
}
```

Adapters live in `/lib/ai/providers/`. No other code imports a vendor SDK. Switching provider is an environment change plus an adapter.

### 10.0.1 Provider policy — PROPOSED
- **Production default:** `none` until a provider is explicitly approved.
- **Development and closed beta:** `gemini` adapter on a free tier is acceptable for synthetic/test data only.
- **Before sending real users' financial data to any provider:** confirm that provider's current data-use terms for the tier in use (some free tiers may use prompts for product improvement), update the privacy policy, and record the decision in `architecture_decisions.md`.
- **Cost controls:** per-user daily request cap, per-request output token cap, global monthly request ceiling, and automatic fallback to templates when any cap or provider error occurs. No cost surprises: if a cap is hit, the feature degrades, it never bills silently.

### 10.0.2 Safety
- Only the computed result object is sent to a provider, never raw tables, statements, or other users' data.
- User-entered text (descriptions, notes, merchant strings) is excluded from provider input unless the intent requires it, and when included is delimited and labelled untrusted.
- No provider tool access, no URL fetching, no write capability.
- The number guard is mandatory whenever a provider is enabled.
- Rate limits and caps apply per user. Provider keys are server-side only.
- Logging: store intent, data scope, provider name, and final answer in `ai_interactions`; never store full statements.
- Failure: on provider timeout or error, silently fall back to the template answer.

## 10.1 Purchase affordability

Implements the PRD formula with explicit anti-double-subtraction rules defined in `03_Framework_v3.md` (§ Affordability). Output is one of `affordable`, `caution`, `not_affordable`, plus `inputs_used`, `assumptions`, and `data_warnings` (stale balances, missing obligations).

## 11. Monthly Chapters

- **Primary path (lazy):** when a signed-in user opens Home or Chapters and month M has ended in their timezone with no `monthly_reports` row, the app enqueues `generate_monthly_report` (idempotency key `report:{user_id}:{YYYY-MM}`) and shows "Preparing your Chapter…".
- **Safety net:** the hourly `POST /tick` from GitHub Actions enqueues reports for users whose month has ended and who have none, in small batches.
- The handler computes totals via `modules/calculations`, selects the title by the ordered rules in `03_Framework_v3.md`, builds insights from computed facts using templates (optionally rephrased by the AI provider if enabled, with the number guard), and upserts the row.
- Retry-safe: the unique constraint and idempotency key mean a retry updates or no-ops, never duplicates.
- Late edits: a transaction edited in a closed period marks the report `needs_recalculation`; the user sees "Updated records — refresh your Chapter". Recalculation keeps the previous version in history.
- Insufficient data → neutral title (`The Beginner` / `The Explorer`) and an "early snapshot" label.

## 12. Notifications

**In-app only for the MVP** (no email, no web push). Types: expense-recording nudge, weekly check-in, upcoming obligation, goal milestone, month-end Chapter ready, stale information. Surfaces: a notification bell and at most one prompt card on Home. Per-user, per-type toggles; at most one non-critical notification per day. Notifications are generated when the user opens the app (computed from current data), so no background sender is needed. Email and push are post-MVP options.

## 13. Privacy, retention, export, deletion

| Data | Retention |
| --- | --- |
| Uploaded statement files | Deleted from R2 as soon as parsing succeeds; if parsing fails, kept up to 24 hours for retry, then purged |
| Parsed import rows | Kept until the import is deleted; approved rows live on as transactions |
| Transactions, accounts, goals, reports | Until the user deletes them or their account |
| Demo users and their data | Purged within 24 hours of creation |
| AI interactions | 90 days, then deleted (only written if a provider or intent logging is on) |
| Application logs | Platform default retention (Vercel, Render); no financial amounts or statement text in logs |
| Backups | Weekly encrypted `pg_dump` (GitHub Actions) to a separate R2 bucket, kept 5 weeks. Demo data is synthetic and may appear in dumps |

- **Export:** a worker job builds a ZIP (CSV per entity plus JSON) in R2; the app shows "Ready to download" with a short-lived signed link (7 days). No email is sent.
- **Deletion:** the user confirms by signing in with Google again; the account is soft-deleted immediately (access revoked, sessions ended), and a worker job hard-deletes all owned rows and R2 objects within 7 days (next hourly tick at the latest), writing an audit event without personal data. Deleted users age out of backups within 5 weeks (disclosed in the privacy notice).
- **Consent and notice:** a short privacy notice and a beta consent screen appear at first sign-in, stating what is stored, why, how to export or delete, and that this is a portfolio project in testing.
- **Legal:** quick professional advice on the Nigeria Data Protection Act 2023 is recommended before inviting testers. No compliance claims in the product until that is done.

## 14. Security requirements

- TLS everywhere; managed encryption at rest for database, backups, and R2.
- Secrets only in environment configuration; secret scanning in CI.
- Never log passwords, tokens, session ids, full statements, or AI keys.
- Upload validation: extension + MIME + magic-byte check; size caps; filenames discarded and replaced with UUID keys; antivirus scan if the storage provider supports it.
- Rate limits (Postgres-backed token bucket, checked only when a request arrives, never by polling): sign-in attempts, demo creation per IP, uploads, AI requests, export requests.
- Worker endpoints accept only signed requests (§8.4); the worker has no public user routes.
- Demo users are isolated sandboxes with expiry; they cannot export, delete real accounts, or upload arbitrary files.
- Security headers (CSP, HSTS, frame-ancestors none, referrer policy), CSRF protection on all mutations.
- Dependency audit in CI; lockfile committed.
- AI keys server-side only; the browser never talks to the AI provider.

## 15. Performance and reliability targets

- Dashboard ≤ 2 s p95 and transaction create ≤ 1 s p95, **measured when the database is awake**. A Neon cold resume after idle may add a short delay on the first request (to be measured in F-106).
- Only worker-backed features (imports, reports, exports, deletion) can hit the Render cold start of up to about a minute. They show clear progress states, and the landing page sends a warm-up ping to the worker's `/healthz` so the worker is usually awake before someone clicks "Try the demo".
- No code anywhere may poll the database on a timer. Idle must mean idle, so Neon can scale to zero and stay within its compute-hours.
- Imports and reports are asynchronous with visible status and retries (exponential backoff, max attempts, `dead` state surfaced in the UI as "Something went wrong, try again").
- Dashboard queries read from indexed tables; add materialized summaries only if measurements require it.
- Required indexes: `(user_id, occurred_on)`, `(user_id, category_id, occurred_on)`, `(user_id, import_id)`, `(user_id, fingerprint)`, `(user_id, period_month)`, and `jobs (status, run_after)`.

## 16. Testing requirements

- **Unit:** every function in `domain/` including allocations, percentage change, goal math, classification, month boundaries, title selection, affordability, completeness. Property tests for money rounding.
- **Integration:** RLS cross-user isolation on every table, import approve/exclude, edit-updates-totals, contribution linking, report idempotency, AI tool permissions.
- **E2E (Playwright):** onboarding, income → budget update, statement import with duplicates, savings goal, affordability, monthly report, export, deletion.
- **Security:** cross-user access attempts, file-type spoofing, session handling, rate limits, secrets in logs, prompt injection through transaction descriptions.
- **Worker and demo:** unsigned, stale, and replayed worker requests are rejected; the worker never accepts a user id from a request; a sign-in with an email not on the allow-list creates no user; demo users cannot see each other's data; expired demo users are fully purged; the pooled connection plus `set_config` isolation test passes.
- CI blocks merges on failing tests, type errors, lint, and migrations that cannot apply to a clean database.

## 17. Environment variables

| Variable | Vercel (app) | Render (worker) | Notes |
| --- | :-: | :-: | --- |
| `DATABASE_URL` | ✔ (pooled) | ✔ | `sheyi_app` role (RLS enforced) |
| `DATABASE_URL_ADMIN` | migrations only (via GitHub Action) | deletion job only | Never in client code |
| `DATABASE_URL_BACKUP` | | | GitHub Actions secret only: read-only role used by the weekly backup |
| `AUTH_SECRET`, `AUTH_URL` | ✔ | | Unique per environment |
| `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET` | ✔ | | |
| `WORKER_URL` | ✔ | | Where the app sends signed calls |
| `WORKER_SIGNING_SECRET` | ✔ | ✔ | HMAC secret; also stored as a GitHub Actions secret |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET` | ✔ | ✔ | Token per bucket; the backups bucket token lives only in GitHub Actions |
| `AI_PROVIDER` (`none` \| `gemini`), `AI_API_KEY`, `AI_MODEL` | optional | optional | Leave `AI_PROVIDER=none` |
| `AI_DAILY_REQUEST_CAP`, `AI_MONTHLY_REQUEST_CEILING` | ✔ | ✔ | Cost controls |
| `DEMO_MAX_ACTIVE`, `DEMO_CREATES_PER_IP_PER_HOUR` | ✔ | | Demo abuse limits |
| `SENTRY_DSN` | ✔ | ✔ | Optional |
| `APP_ENV`, `LOG_LEVEL` | ✔ | ✔ | |

Removed since v1.0: `RESEND_API_KEY`, `EMAIL_FROM`, `VAPID_*` (no email or push in the MVP).

## 18. Known risks

1. **Free-tier cold starts** (Render worker, Neon resume) — mitigated by warm-up ping, clear progress states, and keeping everyday features off the worker.
2. **Free-tier limits** (Neon storage and compute-hours, Render instance hours) — mitigated by no polling, demo purge, small file limits, and watching usage meters.
3. **Vercel Hobby terms** — a free invite-only beta with no payments or ads appears to fit, but Vercel interprets the rule. Moving to a paid plan or monetising would need Vercel Pro.
4. **RLS through a pooled connection** — mitigated by transaction-scoped settings, one data-access wrapper, and an isolation test that runs first (F-102).
5. **Scheduled runs can be late or stop** — lazy generation is primary; the hourly tick is a safety net.
6. **PDF statement parsing is bank-specific and brittle** — CSV first, PDF for one bank only if fixtures exist.
7. **Real financial data from real people** — invite-only, consent screen, early file deletion, export and deletion, weekly backup, and quick legal advice.
8. **Character-title thresholds can feel arbitrary** — evidence strings with every title and a documented rule set.
9. **Users may expect live balances** — freshness labels wherever a balance appears.

## 19. Open decisions

| # | Decision | Status |
| --- | --- | --- |
| 1 | Stack: Vercel, Render free, Neon Free, R2, Auth.js Google-only | **Accepted** (ADR-018 to ADR-025) |
| 2 | Neon and Render regions (closest to each other and to Nigeria) | Confirm in dashboards |
| 3 | AI provider | Default `none` (ADR-014); no external provider for real data |
| 4 | Which bank, if any, gets PDF import | Needs real statements from Richard; CSV first |
| 5 | Retention periods in §13 | Proposed; quick legal advice recommended |
| 6 | Character thresholds | Drafted in `03_Framework_v3.md`; needs approval |
| 7 | Vercel Hobby current function time limit | Confirm in Vercel docs before F-403 |
| 8 | Monetisation | Not planned. Would change hosting terms (Vercel Pro) |
