# Sheyi — Feature Tracker

| Field | Value |
| --- | --- |
| Version | 1.0 |
| Last updated | 28 Nov 2026 |
| Purpose | One place showing every MVP feature, what it depends on, what tests prove it, and where it stands |
| Sources | `01_PRD.md` §3.2 and §25, `04_AppFlow.md` §6, `03_Framework_v3.md`, `02_TRD.md` |
| Updated by | The coding agent at the end of every session (`00_Claude_Rules.md` Rule 9) |

---

## 1. How to use this file

**Status values**

| Status | Meaning | Who sets it |
| --- | --- | --- |
| Not started | Nothing built | Default |
| Planned | A session for it is written in `00_Claude_Code_Build_Script.md` | The coding agent or Richard |
| In progress | A session is running on a feature branch | The coding agent |
| In review | PR open, tests passing, waiting for Richard | The coding agent |
| Done | Merged by Richard, tests passing, logged in `07_Build_Log.md` | Richard (or the coding agent once Richard confirms the merge) |
| Blocked | Needs a decision or input (see §4) | The coding agent or Richard |

**Rules**
- A feature is **Done** only when it meets the Definition of Done: PRD behaviour works, server validation and authorisation exist, loading/empty/success/error states exist, tests written and passing, migrations apply to a clean database, docs and build log updated, and it integrates with related modules.
- The coding agent never marks a feature Done itself and never merges its own PR (Rule 8).
- Never delete a row. If a feature is dropped, set it to **Dropped** with a reason.
- Feature IDs are permanent. Sessions in the Build Script cite them.

---

## 2. Progress summary

| Phase | Features | Done | In progress or review | Blocked | Dropped | Not started or planned |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Foundation | 9 | 0 | 0 | 0 | 0 | 9 |
| 2. Financial records | 9 | 0 | 0 | 0 | 0 | 9 |
| 3. Budget and goals | 6 | 0 | 0 | 0 | 0 | 6 |
| 4. Dashboard and import | 8 | 0 | 0 | 0 | 0 | 8 |
| 5. Financial intelligence | 5 | 0 | 0 | 0 | 0 | 5 |
| 6. Monthly Chapters | 5 | 0 | 0 | 0 | 0 | 5 |
| 7. Release readiness | 11 | 0 | 0 | 0 | 1 | 10 |
| **Total** | **53** | **0** | **0** | **0** | **1** | **52** |

Update this table whenever a status changes.

---

## 3. Feature list

Columns: **ID** · **Feature** · **Journeys** (`04_AppFlow.md`) · **Depends on** · **Must be proven by** · **Status**

### Phase 1 — Foundation

| ID | Feature | Journeys | Depends on | Must be proven by | Status |
| --- | --- | --- | --- | --- | --- |
| F-101 | Monorepo scaffold: `apps/web` (Next.js), `apps/worker` (Fastify), `packages/core`; strict TypeScript, Tailwind, shadcn/ui, lint, CI | — | D-01 (accepted) | CI runs type-check, lint, tests on every PR; both apps build | Planned |
| F-102 | Database baseline on Neon: Prisma, migrations, three roles, RLS data-access wrapper, test harness (Testcontainers), **pooled-connection isolation test (ADR-025)** | — | F-101, D-14 | Migration applies to a clean DB; query outside the wrapper fails; cross-user isolation holds on a pooled connection; `sheyi_app` cannot bypass RLS | Planned |
| F-103 | Authentication: Google sign-in, **invite allow-list**, database sessions, rate limits | J1 | F-102 | Invited email creates a user; uninvited email is refused and creates no user row; session rotation; unauthenticated request returns 401 | Not started |
| F-104 | User profile and settings shell | J2, J18 | F-103 | Profile saved per step; resume onboarding; RLS isolation | Not started |
| F-105 | Design system: tokens, base components, font and ₦ check | — | F-101, D-03, D-07, D-08 (resolved) | axe-core passes on component gallery; ₦ renders at all weights | Not started |
| F-106 | Observability: structured logs, Sentry, `/healthz`, `audit_events` | — | F-102 | No secrets or statement text in logs; health endpoint reports DB status | Not started |
| F-107 | Job runner: `jobs` table, **signed requests**, Render worker skeleton (`/run`, `/tick`, `/healthz`), hourly GitHub Actions tick, landing-page warm-up ping | — | F-102 | Unsigned, stale, and replayed requests rejected; worker never takes a user id from a request; retried job does not duplicate effects; no timers or polling when idle | Not started |
| F-108 | Onboarding shell (all steps, skippable, resumable) | J2 | F-104, F-105 | Skipping every optional step lands on the empty dashboard with no fabricated data | Not started |
| F-109 | Invite management script, beta consent screen, and privacy notice shown at first sign-in | J1, J2 | F-103, D-15 | Invite add and revoke; consent required before any data entry; notice states what is stored and how to export or delete | Not started |

### Phase 2 — Financial records

| ID | Feature | Journeys | Depends on | Must be proven by | Status |
| --- | --- | --- | --- | --- | --- |
| F-201 | Money module (`bigint` kobo), NGN formatter, date and timezone helpers | — | F-101 | Property tests for rounding; month boundary at 31 Oct 23:30 Lagos vs UTC; leap February | Not started |
| F-202 | Categories: system defaults, custom, groups | J5 | F-102 | Defaults seeded; custom category isolated per user | Not started |
| F-203 | Accounts: balances, source, last-confirmed, freshness, liquidity class, confirm balance | J3 | F-102, F-201 | Confirm balance creates no transaction; stale thresholds (7 / 30 days) | Not started |
| F-204 | Record income | J4 | F-203, F-201 | Income totals; future date is an expectation only | Not started |
| F-205 | Record expense (quick add) | J5 | F-203, F-202 | Totals update; closed-month edit flags report | Not started |
| F-206 | Activity list, edit, recategorise, delete with ripple | J6 | F-204, F-205, F-208 | Edit or delete updates every affected total; date move across months updates both | Not started |
| F-207 | Transfers (linked pair) | J7 | F-203 | Transfer excluded from income and spending; deleting one half deletes the pair | Not started |
| F-208 | Classification engine and totals (`modules/calculations`) | — | F-201 | Every kind in Framework §2; refunds; reversals; percentage change with zero baseline | Not started |
| F-209 | Quick Money Check-In | J8 | F-203, F-205, F-208 | Balance change alone creates no transaction; overlap warning | Not started |

### Phase 3 — Budget and goals

| ID | Feature | Journeys | Depends on | Must be proven by | Status |
| --- | --- | --- | --- | --- | --- |
| F-301 | Budget frameworks and allocation calculator (basis points, largest-remainder rounding) | J10 | F-208, D-02 | ₦300,000 at 40/30/20/10 → 120k/90k/60k/30k; custom 95% blocked | Not started |
| F-302 | Budget periods, snapshot on activation, budget vs actual and status | J10 | F-301, F-205 | Framework change does not alter an activated period; status labels at 80% and 100% | Not started |
| F-303 | Obligations, derived status, mark-paid matching | J11 | F-205, F-202 | Match links without a second expense; no match creates exactly one | Not started |
| F-304 | Savings goals and contributions (deposit, withdrawal, link) | J12 | F-203, F-208 | ₦90k of ₦300k = 30%; zero target rejected; overfunded; overdue | Not started |
| F-305 | Goal projection and required contribution | J12 | F-304 | "₦20,000 monthly to reach ₦300,000" assumptions stated; no valid periods → not calculable | Not started |
| F-306 | Reserves (explicit and obligation-linked) | J15 | F-303, F-304 | Obligation-linked reserve not double-subtracted | Not started |

### Phase 4 — Dashboard and import

| ID | Feature | Journeys | Depends on | Must be proven by | Status |
| --- | --- | --- | --- | --- | --- |
| F-401 | Dashboard (all states) | J13 | F-208, F-302, F-303, F-304, D-03 | Empty, partial, stale, no-income, overdue states; no single total when any balance is stale | Not started |
| F-402 | Spending breakdown with table alternative | J13 | F-208, F-105 | Max six slices plus Others; labels not colour-only; table matches chart | Not started |
| F-403 | Import: presigned upload, private storage, hash, re-upload detection, **file deleted after parsing** | J9 | F-102, F-107, D-12 | File type and size validated; same file twice rejected; no public URL; file deleted on parse success and purged within 24 hours on failure | Not started |
| F-404 | Import: CSV parser and column mapping | J9 | F-403 | Fixture CSVs; ambiguous dates flagged | Not started |
| F-405 | Import: PDF parser for **one bank only (optional)** | J9 | F-403, D-04 | Fixtures for that bank; scanned PDF rejected; unsupported bank message | Not started |
| F-406 | Import: normalise, fingerprint, duplicate and transfer flags | J9 | F-404, F-208 | Manual plus import event counted once; own-account transfers flagged | Not started |
| F-407 | Import: review UI and commit | J9 | F-406, F-105 | Unreviewed rows never affect totals; excluded rows never inserted; commit is one transaction | Not started |
| F-408 | Import: balance reconciliation warning | J9 | F-407 | Mismatch warns; records never altered to force a match | Not started |

### Phase 5 — Financial intelligence

| ID | Feature | Journeys | Depends on | Must be proven by | Status |
| --- | --- | --- | --- | --- | --- |
| F-501 | Ask Sheyi intent router | J14 | F-208 | Supported intents matched; unsupported returns suggestions, never an invented answer | Not started |
| F-502 | Ask Sheyi calculations and template renderer | J14 | F-501, F-302, F-304, F-303 | Answer equals the Activity total for the same filter; footer lists records and as-of date | Not started |
| F-503 | Affordability engine and UI | J15 | F-306, F-203, F-303 | Each obligation subtracted once; stale-balance warning; no spendable account → cannot calculate | Not started |
| F-504 | `AiProvider` interface, number guard, caps, fallback (optional adapter) | J14 | F-502, D-09 | Guard rejects any figure not in the result; cap or error falls back silently; `AI_PROVIDER=none` is fully functional | Not started |
| F-505 | `ai_interactions` logging and retention job | J14 | F-502, D-05 | No statement text stored; 90-day purge | Not started |

### Phase 6 — Monthly Chapters

| ID | Feature | Journeys | Depends on | Must be proven by | Status |
| --- | --- | --- | --- | --- | --- |
| F-601 | Report generation job (hourly check, idempotent, timezone-aware) | J16 | F-107, F-208 | Retry creates no duplicate; Lagos month end triggers on local 1st | Not started |
| F-602 | Title selection engine (ordered rules, evidence reason) | J16 | F-601, D-06 | Boundary tests for each title; deterministic order; data gate | Not started |
| F-603 | Chapter UI and history | J16 | F-601, F-105 | Early-snapshot label; pre-generation card shows no title | Not started |
| F-604 | Late-edit recalculation and versioning | J16 | F-601, F-206 | Edit in closed month flags report; previous version kept | Not started |
| F-605 | Notifications: **in-app only** (bell, one prompt card, preferences, one non-critical per day) | J17 | F-208 | Generated when the app opens; at most one non-critical per day; per-type toggles respected | Not started |

### Phase 7 — Release readiness

| ID | Feature | Journeys | Depends on | Must be proven by | Status |
| --- | --- | --- | --- | --- | --- |
| F-701 | Data export (worker builds ZIP in R2, in-app download link for 7 days) | J18 | F-107 | Contains only the requester's records; link expires | Not started |
| F-702 | Account deletion (Google re-auth, soft delete, hard delete job on the next tick) | J18 | F-107 | No owned rows or files remain; other users unaffected | Not started |
| F-703 | ~~Operational admin view~~ **Dropped for the MVP (ADR-018):** use platform logs, GitHub Actions failure emails, and `/healthz` | J19 | — | — | Dropped |
| F-704 | Security hardening and audit (`security_audit.md`) | — | all | Cross-user attempts, upload spoofing, rate limits, secrets in logs, prompt injection through descriptions | Not started |
| F-705 | Accessibility audit (axe-core plus manual keyboard and screen reader) | — | all UI | Zero critical axe violations; every core flow keyboard-operable | Not started |
| F-706 | Performance check, including cold Neon resume and worker wake-up | — | F-401 | Dashboard ≤ 2 s p95 and transaction create ≤ 1 s p95 with the database awake; cold-start behaviour measured and shown with progress states | Not started |
| F-707 | Privacy notice and short terms page finalised; quick legal advice obtained | — | D-05, D-15 | Advice recorded; no unsupported compliance claims | Not started |
| F-708 | Weekly encrypted backup (GitHub Actions, read-only role) and a restore drill | — | F-102 | A dump restores into a scratch Neon branch and passes a verification script | Not started |
| F-709 | Portfolio release checklist executed (`09_PreLaunch_Checklist.md`) | — | all | Every checklist item ticked with evidence | Not started |
| F-710 | Demo mode: sandbox users, seed dataset, sample statements, banner, per-IP limit, global cap, daily purge | J20 | F-401, F-407, F-503, F-603 | Visitors cannot see each other's data; expired demo users fully purged; no arbitrary upload; caps enforced | Not started |
| F-711 | Portfolio assets: README, architecture diagram, screen recordings, case-study write-up, live links | — | F-710 | README lets a stranger run the project locally; no secrets in the repository history | Not started |

---

## 4. Decisions blocking work

| ID | Decision | Blocks | Recommended | Status |
| --- | --- | --- | --- | --- |
| D-01 | Stack: Vercel Hobby, Render free worker, Neon Free, R2, Auth.js Google-only (ADR-018 to ADR-025) | Phase 1 | — | **Accepted** |
| D-02 | Debt repayment bucket mapping (ADR-015) | F-301 | Needs/Living except in 50/30/20 | **Accepted** (defaults, 28 Nov 2026) |
| D-03 | Nine UI decisions in `05_UIUX_Brief.md` §4 | F-105, F-401 | Accept all recommendations | **Accepted** (defaults, 28 Nov 2026) |
| D-04 | Which bank (if any) gets PDF import | F-405 | CSV first; one bank only if Richard supplies real statements | **Accepted**: CSV only for now; PDF stays optional and unscheduled |
| D-05 | Retention periods (`02_TRD.md` §13) | F-707 | Accept as proposed | **Accepted** (defaults); legal advice still tracked in D-15 |
| D-06 | Chapter title thresholds (`03_Framework_v3.md` §6.2) | F-602 | Accept as proposed | **Accepted** (defaults, 28 Nov 2026) |
| D-07 | Confirm typeface and ₦ glyph support | F-105 | Plus Jakarta Sans if it renders ₦; otherwise Inter for numerals | **Accepted**, subject to the ₦ glyph test in F-105 |
| D-08 | Supply SVG logo, mark, and white version | F-105 | — | **Resolved for the MVP:** transparent PNG supplied 28 Nov 2026; mark, wordmark, white versions, and icons derived (`assets/brand/`). An SVG is optional later |
| D-09 | Approve any external AI provider (default stays `none`) | F-504 adapter only | Keep `none`; no real data to an external provider | Open |
| D-10 | Five flow defaults (`04_AppFlow.md` §7) | F-204, F-207, F-209 | Accept defaults | **Accepted** (defaults, 28 Nov 2026) |
| D-11 | Monetisation | Nothing in the MVP | Not planned. Would require Vercel Pro and a legal review | Parked |
| D-12 | Vercel Hobby function time limit (sources disagree) | F-403 | Confirm in Vercel docs | Open |
| D-13 | Neon and Render regions | F-102, F-107 | Closest to each other and to Nigeria | Open |
| D-14 | Can Neon create `sheyi_app` (NOBYPASSRLS) and `sheyi_backup` (BYPASSRLS)? | F-102 | Verify first; stop if not | Open |
| D-15 | Quick legal advice on the Nigeria Data Protection Act | First tester invite (F-109, F-707) | Get advice before inviting anyone | Open |

---

## 5. Dependency map by phase

Read left to right. An arrow means "must be done before".

```
Phase 1  D-01 ──► F-101 ──► F-102 ──► F-103 ──► F-104 ──► F-108
                                              └────► F-109 (invites, consent; also needs D-15)
                     │         ├────► F-106
                     │         └────► F-107
                     └──────► F-105 (also needs D-03, D-07, D-08) ──► F-108

Phase 2  F-201 ──► F-203 ──► F-204 ──► F-206
            │         ├────► F-205 ──┘
            │         ├────► F-207
            │         └────► F-209
            └────► F-208 ──► F-206, F-209
         F-202 ──► F-205

Phase 3  F-208 ──► F-301 ──► F-302
         F-205 ──► F-303 ──► F-306
         F-203 ──► F-304 ──► F-305, F-306

Phase 4  F-302, F-303, F-304, F-208 ──► F-401 ──► F-402
         F-403 ──► F-404 ──┐
                  └► F-405 ┴► F-406 ──► F-407 ──► F-408

Phase 5  F-501 ──► F-502 ──► F-504 ──► F-505
         F-306 ──► F-503

Phase 6  F-601 ──► F-602 ──► F-603
                └─► F-604
         F-605 (independent, needs F-107)

Phase 7  F-701, F-702 ──► F-704 ──► F-705 ──► F-706 ──► F-707 ──► F-708 ──► F-710 ──► F-711 ──► F-709
         (F-703 dropped)
```

### 5.1 What later phases need from earlier ones (for Rule 12)

| Built in | Must already include, because a later feature needs it |
| --- | --- |
| F-102 (baseline schema) | `user_id` on every user-owned table, RLS policies, `audit_events` |
| F-203 (accounts) | `liquidity_class`, `last_confirmed_at`, `balance_source` (affordability, freshness) |
| F-205 / F-206 (transactions) | `import_id`, `fingerprint`, `review_status`, `transfer_group_id`, `reversal_of_id`, `source` (import, transfers, refunds) |
| F-302 (budget periods) | `snapshot_json` and framework mapping (Chapters, history) |
| F-304 (goals) | `milestones_json` (The Breakthrough title) |
| F-301 / F-302 | Write `budget.created`, `budget.adjusted`, `framework.changed` to `audit_events` (Chapter titles) |
| F-104 (profile) | `priorities[]` (The Focused title) |
| F-103 / F-102 | `invites` table, `users.is_demo` and `demo_expires_at`, `jobs` table with `idempotency_key` (invites, demo mode, and the worker need them) |

---

## 6. Phase exit criteria

A phase is closed only when all its features are Done and:

| Phase | Also required |
| --- | --- |
| 1 | CI green on a clean clone; RLS isolation tests pass; empty dashboard reachable after sign-in |
| 2 | A user can add accounts and transactions and see correct totals; every calculation test in Framework §7 for these features passes |
| 3 | A user can activate a framework, track obligations, and fund a goal; budget snapshot behaviour proven |
| 4 | Dashboard works in all states; a real statement from each supported bank imports end to end with duplicate handling |
| 5 | Ask Sheyi answers every supported question correctly with `AI_PROVIDER=none`; affordability passes all double-subtraction tests |
| 6 | A Chapter generates once per user per month, in the right timezone, with an evidence-based title |
| 7 | Portfolio release checklist (`09_PreLaunch_Checklist.md`) fully ticked; demo works end to end; legal advice obtained before the first tester is invited; Richard signs off |

---

## 7. Known risks to watch

| Risk | Affects | Mitigation |
| --- | --- | --- |
| PDF formats vary and change | F-405 | Per-bank parsers, fixtures, honest supported list, CSV as the fallback |
| RLS with pooled connections | F-102 onward | One data-access wrapper; tests fail on any query outside it |
| Title rules feel arbitrary | F-602 | Evidence string with every title; documented ordered rules |
| Scope creep from "nice to have" | All | Rule 1 and Rule 10 in `00_Claude_Rules.md` |
| Solo workflow, single point of failure | All | `solo_workflow_safety_net.md` (to be written), weekly backups, build log discipline |
| Free-tier limits or suspension (Neon compute-hours, Render hours) | F-107, F-710 | No polling, demo cap and daily purge, monthly usage check |
| Worker cold start (about a minute) | F-403, F-601 | Warm-up ping, progress states, only worker-backed features affected |
| Vercel Hobby is non-commercial only | All | No payments or ads; revisit if monetising |
