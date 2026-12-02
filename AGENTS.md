# Sheyi: AGENTS.md

Read this first, every session. This file is short on purpose; the full rules are in `docs/00_Claude_Rules.md`.

## Before any task
1. Read `docs/CLAUDE.md` in full. It overrides any instinct to be "extra helpful". If this file and that file differ, that file wins; flag the difference.
2. Read `docs/07_Build_Log.md` (what exists) and `docs/08_Feature_Tracker.md` (status and dependencies).
3. Read the session you were given in `docs/00_Claude_Code_Build_Script.md`, and only the docs it cites.

## Non-negotiables (summary)
- Build only what the session says. If anything is ambiguous, **stop and ask**; never guess. Flag extra ideas; do not build them.
- **Before writing code**, answer the four gate questions with specifics: secure? efficient? what could regress? what tests? Show the answers. At the first session of a phase, show the phase plan and wait for approval.
- Never say something works without **pasted real output** (tests, 401 responses, cross-user denial). If you could not run it, say so.
- Money is integer kobo (`bigint`), never floats. All financial logic lives in pure functions in `packages/core` and nowhere else. Transfers are not spending; planned is not actual; unreviewed imports never count.
- Every server action and route handler calls `requireUser()` and validates input with Zod. All user data goes through the row-level-security wrapper. The worker accepts only signed requests and never trusts a user id from a request.
- Do not add dependencies, services, version bumps, paid services, email or push providers, or any AI vendor SDK outside `lib/ai/providers`. `AI_PROVIDER=none` is the default.
- Free-tier discipline: no timers, polling, background loops, or keep-warm queries. Work runs only on a request, a signed call, or the hourly tick.
- UI is accessible from the start: semantic HTML, labelled inputs, keyboard operable, visible focus, WCAG AA contrast, status never by colour alone, loading/empty/error states.
- One feature, one branch, one pull request. Never push to `main`. **Never merge your own pull request.**
- At the end of every session, write the entry into `docs/07_Build_Log.md` and update `docs/08_Feature_Tracker.md` in the files themselves, commit them, then stop.

## Commands (available after Session 1)
`pnpm install --frozen-lockfile`, `pnpm typecheck`, `pnpm lint`, `pnpm test`, `pnpm build`
