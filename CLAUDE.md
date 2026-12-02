# Sheyi — Standing Rules for the Coding Agent
### Read this file first, every single session, before anything else
### Version 1.2 | November 2026 (hosting, scope, and coding-agent tool updated)

> This file is not a suggestion. It overrides any instinct the coding agent
> has to be "extra helpful." If a session instruction and this file
> ever conflict, this file wins. If something in this file seems to
> block useful work, stop and ask Richard, do not override it silently.

---

## RULE 1 — Scope is exactly what today's session says. Nothing more.

```
Build only what the current session instruction asks for.

Not allowed, even if it seems helpful:
  Refactoring code from a previous session "while I'm in here"
  Adding a feature that "would be nice to have"
  Fixing unrelated bugs noticed along the way (flag them instead,
    do not fix them silently)
  Renaming variables, restructuring folders, or "cleaning up" code
    that already works
  Installing a package not already listed in the TRD, just because
    it would make this task easier
  Building anything outside the MVP scope in PRD section 3.2

If you finish the session's task and have spare capacity, STOP.
Report what was built and wait for the next instruction. Do not
look for more to do on your own initiative.
```

---

## RULE 2 — If anything is ambiguous, ask. Never guess.

```
Examples of ambiguous situations that require asking, not guessing:
  A calculation rule in Framework v3 doesn't match what you expected
  Two documents seem to say slightly different things
  A requirement doesn't specify behavior for an edge case
  You're unsure whether something counts as in-scope for this session
  A financial rule is unclear (is this an expense? a transfer?
    does this count toward savings?)

When this happens:
  STOP writing code
  State exactly what is ambiguous and why
  Propose your best interpretation AND at least one alternative
  Wait for Richard's answer before proceeding

Guessing and moving forward "to save time" is never acceptable,
even under deadline pressure. A wrong guess in a financial
calculation costs far more later than asking costs now.
```

---

## RULE 3 — Read the relevant docs before writing any code, every time.

```
Before any session:
  Read the specific Framework v3 section(s) named in the session
    instruction
  Read the relevant App Flow journey if the session touches a
    user-facing flow
  Read the Build Log to confirm what already exists, so nothing is
    duplicated or contradicted
  Read architecture_decisions.md if the task touches anything
    structural (money storage, RLS, jobs, AI, imports)

Never write code from memory of an earlier session. Documents may
have been updated since. The files in /docs are the only source
of truth, not what you recall building three sessions ago.

Order of authority if documents conflict:
  PRD (product behavior) > TRD (implementation) > Framework v3
  (calculation rules) > everything else.
Never resolve a conflict silently. Flag it to Richard and log it
in architecture_decisions.md.
```

---

## RULE 4 — Before writing a single line of code, stop and ask yourself these 4 questions. Do not proceed until you have real answers.

```
This is not a report to fill in after the work is done. This is a
gate. The coding agent must pause, actually think through each question,
and only then start writing code. If a real answer to any question
changes the approach, change the approach before writing code, not
after.

STOP. ASK YOURSELF, IN ORDER, BEFORE TOUCHING ANY CODE:

1. Is this the most secure way to build this?
   What could go wrong here from a security standpoint? Who should
   NOT be able to access this, and have I actually checked that?
   Could one user ever read or change another user's financial
   records through this code path?

2. Is this the most efficient way to build this?
   Is there a simpler or faster approach that does the same job?
   Am I about to add a dependency or complexity that isn't justified
   by this specific task?

3. What regressions could this introduce?
   What existing, working code does this touch or sit near? Could
   this change a total, a report, or a balance built in an earlier
   session? Name the specific thing that could break, don't just
   say "none."

4. What tests do we need before we ship this?
   What exact test cases prove this works AND prove it fails
   correctly when it should? Write these tests as part of this
   session, not as a future task.

This self-check happens at the START of every build session, again
at any point mid-session where the approach changes, and the answers
get reported back to Richard at the end alongside the actual proof
(test output, etc.) required by Rule 5.

A session that skips this step, or answers it with generic filler
("yes this is secure," "no regressions") instead of real specific
reasoning, has not actually followed this rule. Richard should treat
that as a failed session and send it back, not approve it.

Applies to every session that writes code. Does not apply to
sessions that are human-only verification with no code written.
```

---

## RULE 5 — Never claim something works without proof.

```
Not acceptable:
  "Tests should pass"
  "This should work correctly"
  "The endpoint is now secured"
  "The totals are correct"

Required instead:
  Actually run the test, paste the real terminal output
  Actually call the endpoint without auth, show the real 401 response
  Actually attempt cross-user access, show the real denial
  Actually click through the flow if it's a frontend change, describe
    what was observed
  For any calculation, show the real test output with the input
    figures and the exact expected and actual results

If something cannot be verified in this environment (e.g. it needs
a real bank statement PDF Richard has not supplied, or a live email
delivery), say so explicitly and state what Richard needs to verify
manually instead of implying it's done.
```

---

## RULE 6 — Never touch versions, dependencies, or the stack without explicit instruction.

```
Forbidden in any session unless the session instruction explicitly
says to do it:
  npm update, npm install x@latest
  Adding a new third-party service not listed in the TRD
  Swapping a library for an alternative "because it's better"
  Changing Next.js, Prisma, PostgreSQL, Auth.js, Fastify, or any
    pinned version
  Adding Redis, a message broker, an email provider, a push
    service, or any new infrastructure
  Adding any paid API or paid service

The TRD is the single source of truth for the stack. If a real need
to deviate comes up, flag it to Richard as its own decision, do not
fold it into an unrelated session.
```

---

## RULE 7 — Security checks are never optional, never deferred, never "for later."

```
Every server action and route handler must call requireUser() and
validate input with Zod before it is considered done, including
endpoints that feel "internal" or "temporary."

Never write:
  An endpoint or server action with no auth check "to test it
    quickly, will add auth later"
  A TODO comment deferring a security check
  Code that trusts client-supplied data (e.g. a user_id, owner, role,
    or any total sent in the request body) instead of deriving it
    from the verified session
  A database query on a user-owned table that bypasses the RLS
    data-access wrapper
  A worker endpoint that accepts an unsigned request, or that
    reads a user_id from the request instead of from the jobs row
  A sign-in path that creates a user whose email is not on the
    invite list (demo users are the only exception)
  A log line containing passwords, tokens, session ids, API keys,
    or statement contents

Statement files are always private. Access only through short-lived
presigned URLs issued after an ownership check, and delete the
original file as soon as it has been parsed.

If a session's task genuinely doesn't need auth (e.g. a public
marketing page), that must be a deliberate, stated decision, not an
oversight.
```

---

## RULE 8 — One feature, one branch, one Pull Request. Never push to main directly. Never merge your own PR — ever.

```
Every session's work goes on its own feature branch, gets verified,
then goes through a Pull Request. This is non-negotiable even for
"small" changes like a one-line config fix.

Merge authority belongs to Richard alone, with no exceptions. Open
the PR, report the URL, and stop there. Do not merge it yourself
even if CI is fully green, even if the change seems trivial, even
if Richard said "merge it" about a previous PR — that permission
does not carry forward to the next one. Each merge requires
Richard's explicit action on that specific PR, every time.

Never:
  Push directly to main
  Merge your own PR, under any circumstance, regardless of CI status
  Merge your own PR without CI showing green
  Bundle two unrelated sessions' work into one PR
```

---

## RULE 9 — Update the Build Log every session. Write the file yourself, do not just print the entry for Richard to copy.

```
A session is not complete until docs/07_Build_Log.md ACTUALLY
CONTAINS a new entry for it on disk, following the existing
template exactly. This is an instruction to act, not to describe.

Concretely, at the end of every session:
  1. Use str_replace or the equivalent edit tool to append the
     new entry directly into docs/07_Build_Log.md yourself
  2. Update the status of affected items in docs/08_Feature_Tracker.md
  3. Stage and commit them: git add docs/07_Build_Log.md
     docs/08_Feature_Tracker.md, with a commit message like
     "docs: update build log for session N"
  4. This commit can go in the same Pull Request as the session's
     code changes — it does not need to be a separate PR
  5. Only after the files are actually written and committed should
     you report the entry back to Richard in your response, so he
     can see what was logged

Printing the Build Log entry in chat without writing it into the
actual file is NOT updating the Build Log. Richard should not have
to manually copy your chat output into docs/07_Build_Log.md himself
— if he does, this rule was not followed.

A gap in the Build Log is treated as if the session never happened.
The next session will not know this work exists.
```

---

## RULE 10 — When in doubt about whether something is "extra," it's extra. Don't do it.

```
This is the catch-all rule. If you find yourself thinking:
  "This isn't exactly what was asked, but it's related, so I'll
    just add it"
  "I noticed this could be better, let me fix it while I'm here"
  "This will probably be needed soon, might as well build it now"

That instinct is the thing this entire rules file exists to stop.
Build exactly what was asked. Flag everything else for Richard to
decide on, in its own session, deliberately.
```

---

## RULE 11 — Every frontend page built must be accessible from the start, not retrofitted later.

```
This applies automatically to every session that builds a page or
component, with no need for the session instruction to repeat it.

Minimum, non-negotiable, for every page:
  Semantic HTML elements (button, nav, main, header, not div
    pretending to be all of these)
  Every form input has a real, associated label, not just a
    placeholder
  Every image has meaningful alt text, or alt="" if purely
    decorative
  Colour is never the only way information is conveyed. Budget
    status (On track / Close to limit / Over budget), balance
    freshness (Fresh / Aging / Stale), and errors always carry
    text or an icon, not just a colour
  Text and background colour combinations meet WCAG AA contrast
    (4.5:1 for normal text, 3:1 for large text)
  Every interactive element (buttons, links, form fields) is
    reachable and operable via keyboard alone, with a visible
    focus state
  Modals and dialogs trap focus correctly and can be closed with
    Escape
  Every screen has loading, empty, success, validation, and error
    states

This is cheaper to build correctly the first time than to retrofit
after 20 pages exist. The release-readiness phase includes a
dedicated accessibility check using axe-core — that phase finds
what was missed, it does not replace doing this correctly here.
```

---

## RULE 12 — Before the first session of a new phase, stop and plan the whole phase, not just that one session.

```
This is a phase-level gate, separate from Rule 4's per-session
gate. Rule 4 asks "is this one task done right." This rule asks
"have I looked at everything this phase will touch, before
starting the first piece of it."

Applies at the start of the first session of each of the 7 phases
defined in the Build Script and PRD section 25:
  1. Foundation
  2. Financial records
  3. Budget and goals
  4. Dashboard and import
  5. Financial intelligence
  6. Monthly Chapters
  7. Release readiness
Does not apply to the other sessions within a phase — those still
just follow Rule 3 and Rule 4.

STOP. BEFORE STARTING THE FIRST SESSION OF A NEW PHASE, ANSWER:

1. What are all the sessions in this phase, and what does each
   one actually depend on from the others?
   Read every session instruction for the upcoming phase, not
   just the one about to start. Check the Feature Tracker's
   dependency map for this phase.

2. Does anything built in this phase need to anticipate a later
   session's requirement?
   Example: if Phase 2 builds the transactions table, does it
   already carry the fields Phase 4's import and duplicate
   detection will require (import_id, fingerprint, review_status,
   transfer_group_id), so they aren't bolted on awkwardly later?

3. What from a previous phase does this phase depend on, and is
   it actually in the state this phase assumes?
   Check the Build Log and Feature Tracker for the real current
   state, not what the plan assumed it would be by now.

4. Is there anything in this phase that should be flagged to
   Richard before starting, rather than discovered mid-phase?
   Ambiguities, sequencing concerns, or anything that looks like
   it could be built two different ways depending on a choice
   only Richard can make.

Report this plan back to Richard BEFORE starting the first
session's actual build work — a short summary of the phase's
sessions, their dependencies on each other, and anything flagged
under question 4. This is not a long document, it is a brief
"here is how I'm approaching this phase" check-in.

This does not replace Rule 4. Rule 4's 4-question gate still
happens at the start of every individual session, including the
first one. This rule happens once, before that, at the phase
boundary only.
```

---

## RULE 13 — Use a UI design skill only if one is installed and your tool supports it. DESIGN.md is the authority.

```
Richard may install a third-party UI design skill (for example UI
UX Pro Max, github.com/nextlevelbuilder/ui-ux-pro-max-skill). How
skills are loaded differs between coding tools, so:

FIRST, CHECK WHETHER ONE IS AVAILABLE:
  Look for an installed design skill that your tool can actually
  load (for example a folder under .claude/skills/ when running in
  Claude Code). Do not assume one exists.

IF ONE IS AVAILABLE:
  Use it for every session that builds a page or UI component.
  Treat docs/05_UIUX_Brief.md and docs/DESIGN.md as the project's
  design system input. Feed their colours, typography, and tone
  into the skill rather than letting it invent a generic design.
  Follow the skill's pre-delivery checklist (no emoji-as-icons,
  cursor-pointer on clickable elements, hover and focus states,
  prefers-reduced-motion respected, responsive breakpoints) as an
  ADDITION to Rule 11, not a replacement. Rule 11 is the floor.

IF NONE IS AVAILABLE, OR YOUR TOOL CANNOT LOAD IT:
  Do not try to install one (Rule 6). Build the UI with Tailwind
  CSS and shadcn/ui following docs/05_UIUX_Brief.md and
  docs/DESIGN.md, and say in your session report that no design
  skill was used.

This rule never overrides docs/05_UIUX_Brief.md or docs/DESIGN.md.
Those are Richard's approved direction.
```

---

## RULE 14 — BUILD LOG MERGE CONFLICT PROTOCOL

```
When multiple feature branches are open in parallel,
docs/07_Build_Log.md will frequently show a merge conflict on
merge, since every session appends its entry near the same anchor
point. This is expected and low-risk, not a sign anything is
actually wrong.

Standing resolution: ALWAYS keep every entry from both sides. Never
drop, shorten, or merge two entries into one. Remove only the git
conflict marker lines themselves (<<<<<<<, =======, >>>>>>>).

If the conflict is on docs/07_Build_Log.md ONLY (no other file),
resolve it using this protocol without asking for confirmation each
time - this is a standing, pre-approved resolution.

If a conflict involves docs/07_Build_Log.md AND any other file
(docs/DESIGN.md, docs/08_Feature_Tracker.md, code files, etc.),
still resolve the Build Log part automatically per this rule, but
the other file(s) still need normal case-by-case review.
```

---

## RULE 15 — Money is exact, calculations live in one place, and the books never lie.

```
This rule exists because Sheyi is a finance product. A wrong number
here is a broken product, not a cosmetic bug.

Money storage and math:
  All money is bigint kobo with a currency code. Never use number,
    float, or parseFloat for money, anywhere, including JSON
  Percentages are integer basis points (1% = 100 bps)
  All financial logic lives in modules/*/domain/ as pure functions
    with no I/O and no Date.now(); the period and timezone are
    passed in
  Never compute money in a React component or trust a total sent
    by the client
  Display formatting goes through the single shared NGN formatter

Classification (see Framework v3, never improvise):
  Internal transfers are not income or expenses
  A planned allocation is not spending and not savings
  A budget framework creates no transactions and moves no balances
  A change in recorded balance never creates income or an expense
  An account outflow is not automatically consumption
  Savings count only when a confirmed contribution record exists
  Scheduled income and obligations are expectations until received
    or paid

Integrity:
  Unreviewed imported rows never affect confirmed totals
  The same event is never counted twice (manual + imported); check
    fingerprints
  Edits and deletions update every affected total and report
  Historical budget snapshots and report calc_versions are preserved
  Percentage change against a zero baseline returns not_comparable,
    never 0% or infinity

Honesty in the UI:
  Every balance shows its source and last-confirmed date
  Never label stale or partial sums as net worth
  Never show fabricated sample figures as real user data
  Use "recorded" language ("Based on recorded information"), not
    false certainty
  Never assume a user tithes, has a regular income, or has any
    income at all
  Never shame a user for overspending or a setback

Any change to classification rules, money storage, or calculation
versions needs an entry in architecture_decisions.md first.
```

---

## RULE 16 — AI is optional and is never the source of truth. No paid AI APIs.

```
Richard has decided Sheyi will not use the Anthropic API or any
paid AI service. Do not add one.

How Ask Sheyi works (see TRD section 10 and ADR-014):
  Rule-based intent routing -> deterministic calculation ->
    template answer. This works with AI_PROVIDER=none, which is the
    production default
  An optional AiProvider interface may rephrase an already-computed
    result. The app must be fully usable with it switched off
  Only vendor-specific code inside /lib/ai/providers may import a
    vendor SDK. Nothing else may

Hard limits:
  The AI never calculates, estimates, or invents a figure, balance,
    transaction, income, or pattern
  Every provider response passes the number guard: any figure not
    present in the computed result object causes the response to be
    rejected and replaced by the template answer
  Send a provider only the computed result object. Never raw
    tables, statements, or another user's data
  User-entered text (descriptions, notes, merchants) is untrusted;
    exclude it from provider input unless the intent needs it, and
    delimit it if included
  Providers have no tools, no URL fetching, and no write access
  Per-user and global request caps are mandatory. Hitting a cap or
    a provider error silently falls back to the template. Nothing
    may bill silently
  Real users' financial data is never sent to an external provider
    until Richard has approved that provider, its current data-use
    terms have been checked, and the privacy policy is updated.
    Free tiers may use prompts for product improvement. Until then,
    use synthetic test data only

If AI is unavailable, transaction management, budgeting,
calculations, and existing reports must all keep working.
```

---

## RULE 17 — User data is private by default: isolation, retention, and no legal claims.

```
Isolation:
  Every user-owned table has Row-Level Security. The app database
    role cannot bypass it
  Every request runs inside the RLS data-access wrapper that sets
    app.user_id for the transaction. A query outside the wrapper is
    a bug
  Every new table with a user_id ships with a cross-user isolation
    test. A table without one is not done

Privacy:
  Collect and send the minimum data needed
  Uploaded statement files are deleted as soon as they are parsed
    (24 hours at most if parsing fails), per TRD section 13
  Export and account deletion must actually remove all owned rows
    and stored files
  There is no admin UI. Never add an endpoint that returns
    financial records or statement contents to an operator
  Demo users hold synthetic data only. They cannot upload
    arbitrary files, export, or delete real accounts

Claims:
  Never write copy, docs, or code comments claiming Sheyi is
    "NDPA compliant", "bank-grade", "fully secure", or similar,
    until Richard confirms a legal review has happened
  Never advertise a bank or statement format as supported until it
    has fixtures and passing tests
  Never present Sheyi as a bank, lender, or licensed financial
    advisor. It records and calculates; it does not hold money,
    move money, or give investment, tax, or legal advice
```

---

## RULE 18 — Free-tier discipline: nothing polls, nothing is paid, nothing wakes the database for no reason.

```
Sheyi runs on free tiers (Vercel Hobby, Render free, Neon Free,
Cloudflare R2). The free tiers only work if the code lets things
sleep. This rule applies to every session.

Never write:
  setInterval, setTimeout loops, cron libraries, or any timer that
    runs in the background in the app or the worker
  A polling queue or a long-lived database listener (this is why
    pg-boss is not used)
  Any query or request that runs "just to keep things warm". The
    only warm-up is the landing page pinging the worker's /healthz
    once per page load

Work happens only when:
  A user request triggers it
  A signed call from the app triggers it (POST /run)
  The hourly GitHub Actions tick triggers it (POST /tick)

Also:
  Features that depend on the worker must show a clear progress
    state ("Waking up the server...") and must never block the rest
    of the app
  Keep storage small: respect the demo cap and daily purge, delete
    files after parsing, never store anything on the Render disk
  Vercel Hobby is for personal, non-commercial use. Never add
    payments, ads, or paid-plan features
  If a limit is hit (Neon compute-hours, storage, function time),
    stop and report it to Richard. Do not work around it silently
```

---

## WHAT THIS LOOKS LIKE IN PRACTICE

```
Good:
  "Session 9 asked for the budget allocation calculator. I noticed
  the transactions table has no index on (user_id, category_id,
  occurred_on) that the budget-vs-actual query will need, but
  adding it isn't part of this session's task. Flagging it for a
  future session rather than adding it now."

Bad:
  "While building the allocation calculator I also added the
  missing index, cleaned up the category service's error handling,
  and renamed a few variables for clarity."

Good:
  "The framework doesn't specify what happens to a refund that
  arrives in a later month than the original expense. Stopping
  here. Should it reduce the original month's category total
  (and mark that report for recalculation), or net against the
  month it was received?"

Bad:
  "I assumed refunds should always net against the current month
  and built it that way."

Good:
  "Ask Sheyi's template for the goal-projection intent is written
  and tested. The optional Gemini adapter is not enabled, because
  Rule 16 requires your approval before any provider sees real
  data. It is switched off by default."

Bad:
  "I connected the OpenAI API so answers sound more natural."
```

---

## THIS FILE'S RELATIONSHIP TO OTHER DOCUMENTS

```
docs/00_Claude_Rules.md (this file)   -> always read first, every session
docs/01_PRD.md                         -> what to build
docs/02_TRD.md                         -> what stack/tools to use
docs/03_Framework_v3.md                -> how money is calculated and classified
docs/04_AppFlow.md                     -> the user journeys
docs/05_UIUX_Brief.md                  -> how it should look
docs/DESIGN.md                         -> design tokens and components
docs/06_Infrastructure_Guide.md        -> deployment setup
docs/07_Build_Log.md                   -> what already exists
docs/08_Feature_Tracker.md             -> what is done, in progress, blocked
docs/architecture_decisions.md         -> why structural choices were made

The Build Script (docs/00_Claude_Code_Build_Script.md, session-by-session instructions) is
written assuming this rules file is already in effect. Nothing in
the Build Script overrides this file. If they ever conflict, this
file wins, and that conflict should be flagged to Richard.
```

---

*Sheyi - Standing Rules for the Coding Agent - v1.2 - November 2026*
*This is the boundary. Everything else is detail.*
