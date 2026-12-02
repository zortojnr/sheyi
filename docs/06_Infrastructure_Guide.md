# Sheyi — Infrastructure Guide

| Field | Value |
| --- | --- |
| Version | 2.0 (replaces the Railway-based v1.0) |
| Status | Stack accepted by Richard (ADR-018 to ADR-025) |
| Context | Personal portfolio project. Public synthetic-data demo plus an invite-only beta of about 20 testers. Hosting target: **$0** |
| Owner | Richard (performs all provisioning by hand) |
| Related | `02_TRD.md` §3, §8, §13, §17; `architecture_decisions.md`; `08_Feature_Tracker.md` |
| Limits checked | 28 Nov 2026 from the providers' own pages. Free tiers change, so re-check before relying on them |

**Who does what.** Richard creates accounts and secrets. Claude Code writes application code, workflow files, and migrations, but **never provisions infrastructure, creates accounts, or adds paid services** (`00_Claude_Rules.md` Rule 6).

---

## 1. Architecture

```
Browser ──HTTPS──► Vercel Hobby: Next.js app
                     │  UI, Google sign-in, server actions, reads/writes (RLS wrapper)
                     │  signed HTTPS call: enqueue + wake
                     ▼
              Render free web service: worker (Fastify)
                     │  imports, reports, purges, exports, deletions
                     ▼
        Neon Postgres (Free)  ◄──►  Cloudflare R2 (private buckets)
                     ▲
        GitHub Actions: CI, hourly tick, weekly backup
```

- The browser only talks to the Vercel domain. The app calls the worker server to server.
- The worker has no public user routes. It accepts only signed requests.
- Nothing polls. Idle means idle, so Neon can scale to zero and Render can sleep.

---

## 2. Environments

| Environment | App | Worker | Database |
| --- | --- | --- | --- |
| Local | `pnpm dev` | `pnpm worker` locally | Docker Postgres, fake data |
| Preview (per PR) | Vercel preview deployment | Local or none | A **Neon branch** (free), synthetic data |
| Production | Vercel production | Render free web service | Neon main branch |

Render's free tier shares one 750-hour monthly allowance across services, so there is **one** Render worker, production only. Previews and tests run the worker locally.

---

## 3. Accounts Richard needs

| # | Account | Used for | Needed before |
| --- | --- | --- | --- |
| 1 | GitHub | Repo, CI, schedules, backups, secret scanning | F-101 |
| 2 | Neon | Postgres | F-102 |
| 3 | Vercel (Hobby) | Next.js app | F-101 |
| 4 | Render (free) | Worker | F-107 |
| 5 | Cloudflare | R2 storage (DNS only if you buy a domain) | F-403 |
| 6 | Google Cloud | OAuth client for sign-in | F-103 |
| 7 | Sentry (optional) | Error reports | F-106 |
| 8 | Domain registrar (optional) | Custom domain; the free `*.vercel.app` address works without it | Portfolio release |

**Turn on two-factor authentication on every one of these on day one** and keep the recovery codes offline in two places.

---

## 4. Cost and limits

| Item | Plan | Cost | What to watch |
| --- | --- | --- | --- |
| Vercel | Hobby | $0 | **Personal, non-commercial use only.** No payments or ads. Function time limit not confirmed; keep in-request work small |
| Render | Free web service | $0 | Sleeps after 15 minutes idle, about a minute to wake. 750 free instance hours a month. **Never put a database on Render** (free Postgres expires after 30 days) |
| Neon | Free | $0 | 1 GB storage per project; 100 compute-hours a month; scales to zero after 5 minutes idle; hitting a limit suspends compute until the next billing month |
| Cloudflare R2 | Free tier | $0 | Small storage and operations allowance, no egress fee |
| GitHub Actions | Free | $0 | Scheduled runs can be delayed and may be disabled on inactive repositories |
| Google sign-in | Free | $0 | Testing mode lists up to 100 test users |
| AI | `AI_PROVIDER=none` | $0 | — |
| Domain | Optional | Yearly fee | — |

Check each provider's usage page monthly. If Neon storage nears 1 GB, purge demo users and old data first.

---

## 5. Setup procedure

### 5.1 GitHub
1. Create a repository `sheyi` (private while building; public later is fine if no secrets were ever committed).
2. **Settings › Branches:** protect `main`: require a pull request, require CI to pass, block direct pushes, and let only Richard merge (Rule 8).
3. Enable secret scanning with push protection and Dependabot security alerts. Add `CODEOWNERS` naming Richard.
4. Put the docs in `/docs` and `CLAUDE.md` at the root.
5. Add repository secrets as each service is created (listed in §6).

### 5.2 Neon
1. Create a project. Choose the region closest to Nigeria that Neon offers. **Check the list in the dashboard; I did not verify regions.**
2. Create three database roles (one-time SQL):

```sql
-- app role: used by Vercel and the worker. Cannot bypass RLS.
CREATE ROLE sheyi_app LOGIN PASSWORD '<generated>' NOBYPASSRLS NOSUPERUSER NOCREATEDB NOCREATEROLE;
-- admin role: migrations and the deletion job
CREATE ROLE sheyi_admin LOGIN PASSWORD '<generated>' NOSUPERUSER;
-- backup role: read-only, can read all rows for pg_dump
CREATE ROLE sheyi_backup LOGIN PASSWORD '<generated>' BYPASSRLS NOSUPERUSER;

GRANT CONNECT ON DATABASE <db> TO sheyi_app, sheyi_backup;
GRANT USAGE ON SCHEMA public TO sheyi_app, sheyi_backup;
ALTER DEFAULT PRIVILEGES FOR ROLE sheyi_admin IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO sheyi_app;
ALTER DEFAULT PRIVILEGES FOR ROLE sheyi_admin IN SCHEMA public
  GRANT USAGE, SELECT ON SEQUENCES TO sheyi_app;
ALTER DEFAULT PRIVILEGES FOR ROLE sheyi_admin IN SCHEMA public
  GRANT SELECT ON TABLES TO sheyi_backup;
```

3. **Check that Neon lets you create these roles with these attributes.** If it does not, stop and tell Claude Code; ADR-004 depends on `sheyi_app` being unable to bypass RLS.
4. Copy two connection strings per role: the **pooled** one (used by Vercel) and the **direct** one (used by migrations, the worker, and backups). Always require TLS (`sslmode=require`).
5. Branching: create a `preview` branch for PR previews and tests. Never copy production data into it.

### 5.3 Vercel
1. Import the GitHub repo. Set the **root directory to `apps/web`**.
2. Set the function region to the one nearest your Neon region.
3. Add environment variables from `02_TRD.md` §17 (production and preview values differ; previews point at the Neon `preview` branch).
4. Production deploys from `main`. Every PR gets a preview deployment.
5. Do not add payments, ads, or paid features while on Hobby.

### 5.4 Render (worker)
1. New **Web Service** from the same repo, root directory `apps/worker`, free instance type.
2. Region: the closest to your Neon region. **Check the dashboard; I did not verify regions.**
3. Build and start commands per the worker's `package.json`; health check path `/healthz`.
4. Add worker variables from `02_TRD.md` §17, including `WORKER_SIGNING_SECRET`.
5. Auto-deploy from `main`.

### 5.5 Cloudflare R2
Create buckets (all private, no public access, no public domain):

| Bucket | Contents | Lifecycle |
| --- | --- | --- |
| `sheyi-imports` | Uploaded statements `imports/{user_id}/{uuid}` | Safety-net delete after 2 days (the worker deletes right after parsing) |
| `sheyi-exports` | Export ZIPs | Delete after 7 days |
| `sheyi-backups` | Encrypted weekly dumps | Delete after 35 days |

1. One API token **per bucket**, object read/write only. The backups token is used only by GitHub Actions.
2. CORS on `sheyi-imports`: allow only the app's origin and only `PUT`.
3. Uploads and downloads use short-lived presigned URLs issued after an ownership check.

### 5.6 Google sign-in
1. In Google Cloud, create an OAuth client and configure the consent screen with only the sign-in scopes (openid, email, profile).
2. Add redirect URIs: production, Vercel preview pattern (or a fixed preview domain), and `http://localhost:3000`.
3. Keep the app in Testing mode and list your testers (limit 100), or publish it; sign-in-only scopes are exempt from most review. **Confirm the current rules in the consent-screen page.**
4. Store the client id and secret as environment variables only.

### 5.7 Invites and demo seed
- **Invites:** Richard adds tester emails to the `invites` table with a small script (`pnpm invite add name@example.com`). Revoke with `pnpm invite revoke`.
- **Demo seed:** the synthetic dataset and sample statements are generated by a seed script in the repo and copied into each new demo user.

### 5.8 Signing secret
Generate one random secret (at least 32 bytes). Store it in Vercel, Render, and GitHub Actions as `WORKER_SIGNING_SECRET`. Rotate it if it may have leaked; deploy all three together.

---

## 6. Secrets by place

| Secret | Vercel | Render | GitHub Actions |
| --- | :-: | :-: | :-: |
| `DATABASE_URL` (pooled, `sheyi_app`) | ✔ | | |
| `DATABASE_URL` (direct, `sheyi_app`) | | ✔ | |
| `DATABASE_URL_ADMIN` (direct) | | deletion job only | migrations only |
| `DATABASE_URL_BACKUP` (direct, `sheyi_backup`) | | | ✔ (backup only) |
| `AUTH_SECRET`, `AUTH_URL`, Google id and secret | ✔ | | |
| `WORKER_URL` | ✔ | | ✔ |
| `WORKER_SIGNING_SECRET` | ✔ | ✔ | ✔ |
| R2 app tokens | ✔ | ✔ | |
| R2 backups token, `BACKUP_PUBLIC_KEY` (age) | | | ✔ |
| `AI_*`, `SENTRY_DSN` | optional | optional | |

A committed `.env.example` lists names only. Real `.env` files are git-ignored. Rotate every secret on any suspicion of exposure and at least yearly.

---

## 7. CI/CD

### 7.1 On every pull request
1. Install with a locked dependency file.
2. Type-check (strict) and lint.
3. Unit and integration tests against a real Postgres service container.
4. **Migration check:** apply all migrations to an empty database; run the RLS verification query (every user table has RLS enabled and forced; a query with no `app.user_id` returns zero rows).
5. **Pooled-connection isolation test** (ADR-025).
6. Build both apps.
7. Playwright end-to-end tests once pages exist.
8. Secret scan, dependency audit, axe-core on key pages.

Only Richard merges.

### 7.2 On merge to `main`
1. A GitHub Action runs `prisma migrate deploy` with `DATABASE_URL_ADMIN`.
2. Vercel and Render redeploy from `main` automatically.
3. **Migrations must be backward compatible** (add first, remove in a later release), because the database may briefly be ahead of the running code.

### 7.3 Migration rules
Forward-only and reviewed. Destructive changes take two releases. Every migration PR states how to recover if it fails.

---

## 8. Scheduler, warm-up, and backups

### 8.1 Hourly tick (GitHub Actions)
A workflow on an hourly schedule sends a **signed** `POST /tick` to the worker. The worker enqueues due work (month-end reports, expired demo purge, deletion jobs, file purge) and processes it. A failed run turns the workflow red and GitHub emails Richard, which also serves as a free heartbeat alert.

Scheduled workflows can run late and may be disabled on inactive repositories. Features that need them also work lazily (for example, a Chapter generates when opened), so a missed tick delays housekeeping but breaks nothing.

### 8.2 Warm-up ping
The landing page sends a request to the worker's public `GET /healthz` on load, so the worker is usually awake by the time someone clicks "Try the demo". `/healthz` returns only a status, never user data.

### 8.3 Weekly backup (GitHub Actions, not the worker)
1. Run `pg_dump` with `DATABASE_URL_BACKUP` (read-only role).
2. Encrypt the dump with `age` using a public key. **Keep the private key offline, never in GitHub.**
3. Upload to `sheyi-backups` with the backups-only R2 token.
4. Retention: 5 weeks via the bucket lifecycle rule.
5. **Restore drill every quarter:** decrypt a dump, restore it into a scratch Neon branch, run a verification script, then delete the branch.

Demo users are synthetic and may appear in dumps; they are purged daily in the live database.

---

## 9. Monitoring

| Signal | How | Alert |
| --- | --- | --- |
| Hourly tick and backup | GitHub Actions | Failed workflow emails you |
| Errors | Sentry free tier (optional) with request bodies, amounts, and descriptions scrubbed | Email on new error |
| Worker up | `/healthz` (also used by the warm-up) | Seen in Render dashboard |
| Usage | Neon, Render, Vercel, R2 usage pages | Check monthly; before inviting new testers |
| Security | GitHub secret scanning and Dependabot | Email |

Logs go to Vercel's and Render's log viewers. They never contain amounts, descriptions, statement text, tokens, or session ids.

---

## 10. Security baseline

- Two-factor everywhere; unique passwords in a password manager.
- Roles by least privilege: `sheyi_app` cannot bypass RLS; `sheyi_admin` only for migrations and deletion; `sheyi_backup` read-only.
- Neon endpoints are reachable over the internet with TLS and credentials, so protect connection strings like passwords and never commit them.
- R2 tokens are per bucket; the backups token is separate.
- Worker accepts only signed, fresh, non-replayed requests.
- Security headers (CSP, HSTS, frame-ancestors none, referrer policy) verified in CI against a preview URL.
- Dependency updates only through Richard-approved sessions (Rule 6), security patches first.
- Before inviting testers: `security_audit.md` checklist done and a consent screen live.

---

## 11. Runbooks

### 11.1 Roll back a bad deploy
Redeploy the previous successful deployment from the Vercel dashboard (app) or Render dashboard (worker). If a migration ran, do not roll the database back blindly; follow the PR's recovery note.

### 11.2 A migration fails
The workflow stops before code that needs it matters (migrations are backward compatible). Fix forward in a new PR. If the database looks wrong, restore the latest dump into a scratch Neon branch and compare.

### 11.3 Jobs stuck or failing
Look at `jobs` rows with status `failed` or `dead` and their `last_error`. Fix the cause; jobs are idempotent, so setting a row back to `pending` and calling `/run` is safe.

### 11.4 Neon limit reached
Compute is suspended until next month. Immediately: stop demo creation, purge demo users, check for polling or runaway loops, and consider upgrading only if the cause is genuine growth.

### 11.5 Suspected secret leak
Rotate in the provider dashboard, update Vercel, Render, and GitHub secrets together, redeploy, and check provider logs. Rotating `AUTH_SECRET` signs everyone out, which is acceptable. Record it in the Build Log.

### 11.6 Restore from backup
Decrypt, restore into a scratch branch, verify, then switch the app's connection to it or copy data back. Tell affected testers plainly what period of data may be missing.

### 11.7 Provider outage
AI provider (if enabled): automatic template fallback. R2: uploads and exports fail with a clear message. Render: imports and reports wait, everything else works. Neon or Vercel: the app is down; wait and tell testers.

---

## 12. Performance budget

| Target | Value |
| --- | --- |
| Dashboard load and transaction create | ≤ 2 s and ≤ 1 s p95 with the database awake (PRD) |
| Initial JavaScript on the dashboard route | ≤ 200 KB gzipped |
| Images in the app UI | None (brand photography stays on the landing page) |
| Fonts | Self-hosted, subset, `font-display: swap`, ₦ glyph verified |

Measure on a throttled "slow 4G" profile, not only a fast connection, and measure a cold Neon resume separately.

---

## 13. Done criteria (Richard ticks these)

| # | Item | Done |
| --- | --- | :-: |
| 1 | Two-factor on GitHub, Vercel, Render, Neon, Cloudflare, Google | ☐ |
| 2 | `main` protected; only Richard merges; secret scanning on | ☐ |
| 3 | Neon project, three roles created, `sheyi_app` verified unable to bypass RLS | ☐ |
| 4 | Pooled-connection isolation test passes | ☐ |
| 5 | Vercel and Render deploy from `main`; preview deployments use the Neon branch | ☐ |
| 6 | R2 buckets private; tokens per bucket; lifecycle rules set | ☐ |
| 7 | Google sign-in works; an uninvited email is refused | ☐ |
| 8 | Unsigned, stale, and replayed worker requests are rejected | ☐ |
| 9 | Hourly tick and weekly backup workflows run green | ☐ |
| 10 | One backup restored into a scratch branch and verified | ☐ |
| 11 | Demo mode: isolation between visitors, 24-hour purge, banner, per-IP limit | ☐ |
| 12 | Warm-up ping works after the worker has been idle 20 minutes | ☐ |
| 13 | Consent screen and privacy notice live before the first tester is invited | ☐ |

---

## 14. Open items

| # | Question | Default |
| --- | --- | --- |
| 1 | Neon and Render regions | Closest to each other and to Nigeria; confirm in dashboards |
| 2 | Vercel Hobby current function time limit | Confirm in Vercel docs before F-403 |
| 3 | Can Neon create `sheyi_app` with `NOBYPASSRLS` and the backup role with `BYPASSRLS`? | Verify during F-102; stop if not |
| 4 | Custom domain, or stay on `*.vercel.app`? | `*.vercel.app` for now |
| 5 | Quick legal advice on the Nigeria Data Protection Act before inviting testers | Recommended |
