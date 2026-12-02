# Sheyi — Claude Code Build Script

| Field | Value |
| --- | --- |
| Version | 0.1 (living document) |
| Last updated | 28 Nov 2026 |
| Written by | Claude (chat), with Richard |
| Read by | Claude Code, at the start of every session, **after** `00_Claude_Rules.md` |

**This file is the session-by-session instruction set.** It grows as we build. A session is written only when Richard is about to start it, using the real state of the Build Log and Feature Tracker. Nothing here overrides `00_Claude_Rules.md`; if they conflict, the rules win and the conflict is flagged to Richard.

---

## 1. How a session runs

1. **Richard** pastes the session starter (§2) into Claude Code.
2. **Claude Code reads**, in this order: `docs/00_Claude_Rules.md` → `docs/07_Build_Log.md` → `docs/08_Feature_Tracker.md` → this session's section → the docs it cites.
3. **First session of a phase only:** Claude Code reports the phase plan (Rule 12) and waits for Richard's go-ahead.
4. **Every session:** Claude Code answers the four gate questions (Rule 4) with specific reasoning, **before writing code**, and shows them to Richard.
5. Claude Code builds exactly what the session says (Rule 1), on its own branch (Rule 8).
6. Claude Code runs the checks and **pastes real output** (Rule 5).
7. Claude Code writes the Build Log entry and updates the Feature Tracker **in the files themselves** (Rule 9), commits, opens a PR, reports the URL, and **stops**. It never merges.
8. **Richard** reviews, tests by hand where the session says so, and merges (or sends it back).

### 1.1 What a session section contains

```
Session N — <title>
Feature(s):        F-xxx
Phase:             <n>
Branch:            feature/<name>
Cite (read first): docs and sections
Preconditions:     what must already be true
Goal:              one paragraph
In scope:          the only things to build
Out of scope:      things Claude Code must not touch
Deliverables:      files and behaviours
Gate prompts:      specific points for the four Rule 4 questions
Required tests:    exact cases
Proof to paste:    commands and expected results
Richard checks:    manual steps
Definition of done
```

---

## 2. Session starter (Richard pastes this)

```
Read docs/00_Claude_Rules.md in full and follow it. Then read
docs/07_Build_Log.md and docs/08_Feature_Tracker.md. Then run
Session <N> from docs/00_Claude_Code_Build_Script.md.

Before writing any code, show me your answers to the four Rule 4
gate questions for this session. If this is the first session of
a phase, show me the Rule 12 phase plan first and wait for my
go-ahead. If anything is ambiguous, stop and ask. Do not merge
your own pull request.
```

---

## 3. Phase 1 — Foundation: plan for Claude Code to confirm (Rule 12)

Claude Code must verify this plan against the real repo state, correct anything that is wrong, and report it before Session 1 starts.

### 3.1 Sessions in this phase

| Session | Feature | What it delivers | Depends on |
| --- | --- | --- | --- |
| 1 | F-101 | Monorepo scaffold, CI | D-01 (accepted) |
| 2 | F-102 | Database baseline, RLS wrapper, **pooled-connection isolation test** | S1, D-14 |
| 3 | F-103 | Google sign-in, invite allow-list, sessions, rate limits | S2 |
| 4 | F-105 | Design system: tokens, base components, ₦ font check | S1, D-07, D-08 |
| 5 | F-104 | User profile and settings shell | S3, S4 |
| 6 | F-107 | Job table, signed worker, `/run`, `/tick`, warm-up ping, hourly GitHub Action | S2 |
| 7 | F-106 | Logging, `/healthz`, Sentry (optional), `audit_events` | S2 |
| 8 | F-109 | Invite script, consent screen, privacy notice | S3, S4, D-15 |
| 9 | F-108 | Onboarding shell | S5, S4 |

Only Sessions 1 and 2 are written below. Later sessions are added when Richard is ready to start them.

### 3.2 What Phase 1 must anticipate from later phases (from Tracker §5.1)

- `user_id` on every user-owned table, RLS policies, and `audit_events` from the first migration.
- `invites`, `users.is_demo`, `users.demo_expires_at`, and the `jobs` table (with a unique `idempotency_key`) before Phase 2 needs them.
- `financial_profiles.priorities[]` (The Focused title) when the profile is built.
- Ids use `gen_random_uuid()` (ADR-026).

### 3.3 What Phase 1 depends on from before

Nothing in code. In the world outside the repo, Richard must have done these (see `06_Infrastructure_Guide.md` §3 and §5):

- GitHub repo created, `main` protected, only Richard can merge, secret scanning on.
- For Session 2: a Neon project exists and its two connection strings (pooled and direct) are available to Richard. Claude Code never receives production secrets.

### 3.4 Flags for Richard before Phase 1 starts

| Flag | Why it matters |
| --- | --- |
| D-14: can Neon create `sheyi_app` with NOBYPASSRLS and `sheyi_backup` with BYPASSRLS? | ADR-004 depends on it. Test during Session 2; stop if it fails |
| D-12: Vercel Hobby function time limit | Affects import design in Phase 4, not Phase 1 |
| D-13: Neon and Render regions | Set when the projects are created |
| D-15: quick legal advice | Must be done before the first tester is invited (Session 8 release, not before) |
| D-08: SVG logo | Session 4 uses a text placeholder wordmark until it arrives |
| ADR-020 to ADR-025 are still **Proposed** | Each is accepted only after the session that proves it (ADR-025 in Session 2, ADR-020 and ADR-024 in Session 6) |

---

## Session 1 — Monorepo scaffold and CI

```
Feature(s):        F-101
Phase:             1 (first session: run the Rule 12 plan first)
Branch:            feature/f-101-scaffold
Cite (read first): 02_TRD.md §3, §4.1, §16, §17; 06_Infrastructure_Guide.md §5.1, §7;
                   00_Claude_Rules.md Rules 1, 4, 5, 6, 11
Preconditions:     Empty GitHub repo with branch protection on main.
                   Docs copied into /docs and CLAUDE.md at the repo root.
```

### Goal
A clean monorepo that installs, type-checks, lints, tests, and builds on a fresh clone and in CI, with an empty Next.js app, an empty Fastify worker, and an empty shared `core` package. No product features.

### In scope
- pnpm workspace with `apps/web` (Next.js App Router), `apps/worker` (Fastify), `packages/core`.
- Strict TypeScript, shared base config, path aliases between packages.
- ESLint and Prettier (one config for all packages).
- Vitest in all three packages.
- Tailwind CSS and shadcn/ui initialised in `apps/web` (init only; **no components yet**).
- `apps/web`: a placeholder landing page with semantic HTML (Rule 11): one `main`, one `h1`, no images.
- `apps/worker`: `GET /healthz` returning exactly `{ "status": "ok" }`. **No other routes.**
- `packages/core`: one exported function with a test, to prove cross-package imports work.
- GitHub Actions CI on pull requests: install with frozen lockfile, type-check, lint, test, build both apps.
- `.gitignore`, `.env.example` (names only, empty values), `.nvmrc` or `engines` for the Node version, and a short root `README.md`.
- A pinned `pnpm-lock.yaml`.

### Out of scope (Rule 1)
Authentication, Prisma or any database code, design tokens (Session 4), environment validation, Sentry, logging libraries, any email or push dependency, Docker files, deployment configuration, and any package not listed above.

### Deliverables
- Repo layout exactly as `02_TRD.md` §4.1 (without the `modules/` content).
- Exact installed versions of Node, pnpm, Next.js, React, TypeScript, Tailwind, Fastify, Vitest, ESLint, and Prettier recorded in the Build Log with the reason each was chosen. **Pin exact versions; never use `latest` or ranges for these** (Rule 6). Choose the current stable release of each.
- CI workflow file `.github/workflows/ci.yml`.

### Gate prompts (Rule 4)
1. **Secure?** No secrets in the repo; `.env` ignored; CI uses no secrets; worker exposes only `/healthz` and returns no data.
2. **Efficient?** Every dependency justified in one line in the Build Log; prefer defaults; no state-management, form, or date libraries yet.
3. **Regressions?** Empty repo, so the risk is "works on my machine": prove a fresh clone and CI both pass.
4. **Tests?** See below.

### Required tests
- `packages/core`: the example function returns the expected value (and one failure case).
- `apps/worker`: `GET /healthz` returns 200 with exactly `{ "status": "ok" }`; any other path returns 404; the response contains no other fields.
- `apps/web`: the landing page renders one `h1` and one `main`.
- CI fails when a type error is introduced (prove once by pushing a deliberate error on a throwaway branch, then delete the branch).

### Proof to paste (Rule 5)
```
pnpm install --frozen-lockfile
pnpm typecheck
pnpm lint
pnpm test
pnpm build
curl -i http://localhost:<port>/healthz     # worker running locally
curl -i http://localhost:<port>/anything    # expect 404
```
Plus a link to a green CI run on the PR and a note of the deliberate-failure check.

### Richard checks
- Clone the repo fresh, run `pnpm install`, `pnpm dev`, and the worker; confirm both start.
- CI is green and `main` cannot be pushed to directly.

### Definition of done
All required tests pass; fresh clone works; CI green; versions and dependency reasons logged; Build Log and Feature Tracker updated in the PR (F-101 → In review); PR open and **not merged**.

---

## Session 2 — Database baseline, RLS wrapper, pooled-connection isolation test

```
Feature(s):        F-102
Phase:             1
Branch:            feature/f-102-database-rls
Cite (read first): 02_TRD.md §5, §5.1, §8.3, §16; 06_Infrastructure_Guide.md §5.2, §7.1;
                   architecture_decisions.md ADR-004, ADR-025, ADR-026;
                   00_Claude_Rules.md Rules 2, 4, 5, 7, 17
Preconditions:     Session 1 merged. Richard has a Neon project and will run the
                   role SQL himself (Claude Code never touches production).
```

### Goal
Prove, before anything else is built on the database, that **row-level security isolates users even through a pooled connection**, that the application role cannot bypass it, and that nothing can query user data outside the wrapper.

### In scope
- Prisma installed and configured for PostgreSQL. Connection settings read from environment variables (pooled URL for the app, direct URL for migrations).
- A first migration containing only what this session needs:
  - `users` (id, email nullable and unique, display_name, currency, timezone, is_demo, demo_expires_at, deleted_at, created_at, updated_at)
  - `audit_events` (id, user_id, actor, action, entity, entity_id, metadata_json, created_at)
  - IDs use `gen_random_uuid()` (ADR-026).
- A raw SQL migration that enables **and forces** row-level security on both tables with the policy `user_id = current_setting('app.user_id', true)::uuid` (for `users`, the row's own `id`), plus a reusable SQL function or documented pattern for applying the policy to future tables.
- `scripts/db/roles.sql`: the three-role SQL from `06_Infrastructure_Guide.md` §5.2, **for Richard to run**. Claude Code runs it only against local test databases.
- `packages/core/lib/db`: the data-access wrapper `withUser(userId, fn)` that opens a transaction, runs `SELECT set_config('app.user_id', $1, true)`, runs `fn` with the transactional client, and commits.
- Lint rule and runtime guard so the raw Prisma client is **not exported** from the package and cannot be imported elsewhere (`no-restricted-imports` plus an unexported client).
- Test harness: Testcontainers Postgres, plus a **PgBouncer in transaction-pooling mode** container to simulate Neon's pooler.
- `scripts/db/verify.sql` and a `pnpm db:verify` command that prints role attributes and RLS flags (for Richard to run against Neon).

### Out of scope
Any table beyond the two above, sign-in, invites, jobs, seed data, backups, and any query code outside the wrapper.

### Gate prompts (Rule 4)
1. **Secure?** Who must not read whose rows; confirm `sheyi_app` is not a superuser and has no BYPASSRLS; confirm FORCE is on so even the table owner is restricted; confirm no code path exposes the raw client.
2. **Efficient?** Pooled URL for the app and direct URL for migrations; keep the pool small; explain how Prisma is configured for transaction pooling (for example the `pgbouncer=true` connection option) and verify rather than assume.
3. **Regressions?** Nothing exists yet; the risk is a design that later features cannot use. State how new tables will adopt the pattern in one migration line.
4. **Tests?** See below.

### Required tests (all must pass in CI)
1. **Clean migration:** all migrations apply to an empty database.
2. **RLS flags:** every table with a `user_id` (or the `users` table's `id` policy) has RLS **enabled and forced**.
3. **No context, no rows:** a query run without `app.user_id` returns zero rows.
4. **Isolation:** with users A and B, `withUser(A)` cannot read, update, or delete B's rows, and an insert with B's `user_id` while acting as A is rejected.
5. **Role safety:** the app role is not a superuser and cannot bypass RLS (check `pg_roles`).
6. **Wrapper only:** importing the raw client outside the wrapper fails lint, and calling a query helper with no user context fails at runtime.
7. **Pooled isolation (the gate):** through PgBouncer in transaction mode with a **server pool size of 1**, run many interleaved `withUser(A)` and `withUser(B)` transactions concurrently. No transaction may ever see the other user's data, and a transaction that does not set the user must see zero rows afterward. Repeat with at least 200 interleaved transactions.
8. **Rollback:** a failing transaction leaves no `app.user_id` residue for the next transaction on the same server connection.

### Proof to paste
```
pnpm test               # full output including the pooled isolation tests
pnpm db:verify          # against the local test database
```
List the test names and counts. If any pooled test is flaky, **stop** and report; do not retry until green.

### Richard checks (this decides D-14)
1. In Neon, run `scripts/db/roles.sql` (set real passwords first). Note any error.
2. Run `pnpm db:verify` against Neon using the direct connection string and paste the output into the PR. `sheyi_app` must show `rolbypassrls = false` and `rolsuper = false`; `sheyi_backup` must show `rolbypassrls = true`.
3. Run the pooled isolation test against Neon's **pooled** connection string (`pnpm test:pooled-neon`, using a Neon branch, never production data). It must pass.
4. If role creation fails or the Neon pooled test fails: **do not continue to Session 3.** Tell Claude (chat) the exact error; fallbacks are in ADR-025.

### Definition of done
All eight tests pass in CI; Richard's Neon checks pass and are pasted into the PR; ADR-025 can be marked Accepted; D-14 closed; Build Log and Feature Tracker updated; PR open and **not merged** until Richard confirms the Neon results.

---

## Sessions not yet written

Added when Richard is ready to start each one.

| Session | Feature | To cite when written |
| --- | --- | --- |
| 3 | F-103 | 02_TRD §8.1, §8.3; 04_AppFlow J1; ADR-021 |
| 4 | F-105 | DESIGN.md; 05_UIUX_Brief §4; Rules 11 and 13; D-07, D-08 |
| 5 | F-104 | 04_AppFlow J2, J18; 02_TRD §5 |
| 6 | F-107 | 02_TRD §8.4, §11; ADR-020, ADR-024; Rule 18 |
| 7 | F-106 | 02_TRD §14; 06_Infrastructure_Guide §9 |
| 8 | F-109 | 04_AppFlow J1, J2; 02_TRD §13; D-15 |
| 9 | F-108 | 04_AppFlow J2; 05_UIUX_Brief §5 |
| 10+ | Phase 2 onward | Feature Tracker §3 and §5 |

---

## Change log for this file

| Date | Change |
| --- | --- |
| 2026-11-28 | v0.1: session mechanics, Phase 1 plan, Sessions 1 and 2 |
