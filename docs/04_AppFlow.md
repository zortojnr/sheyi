# Sheyi — App Flow

| Field | Value |
| --- | --- |
| Version | 1.0 |
| Status | Draft for approval |
| Product source | `01_PRD.md` |
| Calculation rules | `03_Framework_v3.md` |
| Technical rules | `02_TRD.md` |
| Screens and look | `05_UIUX_Brief.md`, `DESIGN.md` |

This document describes **what the user does and what Sheyi does in response**, journey by journey. Every journey lists its steps, system actions, edge cases, and acceptance scenarios that become Playwright end-to-end tests.

It assumes the navigation recommended in `05_UIUX_Brief.md` §4 (Home · Activity · Plans · Goals · More, plus a **+** action). If Richard changes that, update section 1.

---

## 1. Navigation map

```
Signed out
  └─ Landing (warms the worker) → Continue with Google (invite-only) | Try the demo (sample data)

Signed in
  ├─ Home (dashboard)
  │    ├─ Ask Sheyi entry → Ask Sheyi
  │    ├─ Spending breakdown → Category detail → Activity (filtered)
  │    ├─ Upcoming obligations → Plans › Obligations
  │    ├─ Goals → Goals
  │    └─ Chapter card → Monthly Chapter
  ├─ Activity (transactions)
  │    └─ Transaction detail / edit
  ├─ Plans
  │    ├─ Budget (framework, allocations, actual vs planned)
  │    └─ Obligations
  ├─ Goals
  │    └─ Goal detail (contributions)
  ├─ More
  │    ├─ Ask Sheyi
  │    ├─ Accounts
  │    ├─ Import statement
  │    ├─ Quick Money Check-In
  │    ├─ Monthly Chapters (history)
  │    ├─ Settings (profile, notifications, privacy, export, delete)
  │    └─ Help
  └─ + action (bottom sheet): Add expense · Add income · Record transfer ·
       Quick Check-In · Import statement
```

Desktop shows the same items in a left sidebar.

---

## 2. Global rules (apply to every journey)

1. **Everything is optional except an account.** Income, budget, goals, obligations, imports, and check-ins can all be skipped or done later. Nothing is forced on first use.
2. **No dead ends.** Every empty, error, and unsupported state offers a next action.
3. **Input is never lost.** Validation errors keep what the user typed. A dropped connection preserves form drafts for the session.
4. **Server decides.** The client never sends totals, user ids, or ownership. The server derives everything from the session and re-validates all input.
5. **Destructive actions confirm and explain.** Deleting a transaction, account, goal, or the whole account shows what will change ("This will reduce your October spending by ₦12,500").
6. **Everything that changes a number updates every affected number.** Editing or deleting a record updates dashboard, budget, goal, and report totals; a closed month's report is marked for recalculation (Framework §6.4).
7. **Estimated is labelled estimated.** Balances show source and last-confirmed date; stale data is flagged (Framework §5).
8. **Tone:** calm, encouraging, never shaming. British/Nigerian English.
9. **Every screen has** loading, empty, success, validation, and error states.
10. **Time:** all period logic uses the user's timezone (default Africa/Lagos).
11. **Session expiry:** the user is returned to sign-in with a "You were signed out" note, then to the page they were on.

---

## 3. Journeys

Format per journey: **Trigger → Steps → System actions → Edge cases → Acceptance scenarios.**

---

### J1 — Sign in (invite-only) and demo entry

**Trigger:** First visit, or a signed-out user opens the app.

**Steps (invited tester)**
1. Landing page: headline, three pillars (Plan / Track / Grow), two buttons: **Continue with Google** and **Try the demo**. In the background the page pings the worker so it is awake later.
2. User chooses **Continue with Google** and completes Google's sign-in.
3. Sheyi checks the verified email against the invite list.
   - **On the list:** the account is created (first time) and the user is signed in.
   - **Not on the list:** "Sheyi is invite-only right now. If you'd like to try it, use the demo, or ask Richard for an invite." No account is created.
4. First sign-in only: the **consent screen** (J2 step 0), then onboarding.
5. Returning user → Home.

**Steps (demo visitor):** see J20.

**System actions:** Auth.js with the Google provider; database session; session rotation on sign-in; invite lookup is case-insensitive; the invite becomes `accepted` on first sign-in; sign-in attempts are rate-limited.

**Edge cases:** Google account without a verified email (refused with an explanation); invite revoked after the account exists (sign-in refused, data untouched until Richard decides); user signs in with a different Google account than the invited one (treated as uninvited); Google outage (clear message, try again later).

**Acceptance**
- Given an invited email, when the user signs in with Google, then a user and profile exist and the consent screen appears.
- Given an email that is not on the list, then no user row is created and the invite-only message is shown.
- Given a revoked invite, then sign-in is refused.
- Given six rapid sign-in attempts, then later ones are rate-limited with a calm message.


---

### J2 — Progressive onboarding

**Trigger:** First sign-in, or "Finish setting up" from the dashboard.

**Principle:** one question at a time, every step skippable, progress saved after each step. The dashboard is usable the moment an account exists.

```mermaid
flowchart TD
  A[Welcome] --> B[Name, currency, timezone]
  B --> C[Income situation]
  C --> D[Priorities]
  D --> E{How do you want to start?}
  E -->|Enter my details| F[Add accounts and balances]
  E -->|Upload my bank statement| G[J9 Statement import]
  E -->|Quick money check-in| H[J8 Quick check-in]
  E -->|Combine methods| F
  F --> I[Optional: budget J10]
  G --> I
  H --> I
  I --> J[Optional: first goal J12]
  J --> K[Dashboard]
```

**Steps**
0. **Consent and privacy notice (first sign-in only):** a short, plain screen: this is a portfolio project in testing; what is stored (your entries and imported statements' rows), that uploaded statement files are deleted right after reading, that you can export or delete everything any time, and that you should use figures you're comfortable sharing. The user must agree to continue.
1. **Welcome:** one sentence on what Sheyi does and does not do ("Sheyi records and calculates. It does not move your money").
2. **Basics:** display name, currency (NGN default), timezone (detected, editable).
3. **Income situation** (single choice): Salary · Business · Freelance · Allowance or support · Irregular · **I don't have regular income** · Prefer to skip. Optional frequency.
4. **Priorities** (multi-select, optional): understand my spending, save for a goal, build an emergency fund, plan monthly, pay off debt, other.
5. **How to start:** four cards: Enter My Details · Upload My Bank Statement · Quick Money Check-In · Combine Methods.
6. Complete the chosen path (J3, J9, J8).
7. **Optional budget** (J10) and **optional first goal** (J12), each with a visible "Do this later".
8. Land on Home with a dismissible "Finish setting up" card listing only what's left.

**System actions:** saves `financial_profiles` after each step; sets `onboarding_state`; never assumes tithe, salary, or any income.

**Edge cases:** user leaves mid-way (resumes at the same step); chooses "no regular income" (budget and dashboard wording stays neutral); skips everything (dashboard shows the new-user state, no sample figures).

**Acceptance**
- Given a user who skips every optional step, when they finish, then the dashboard loads with the empty state and no fabricated numbers.
- Given "I don't have regular income", then no screen asks them to enter a salary.

---

### J3 — Add and manage accounts

**Trigger:** Onboarding, **More › Accounts**, or while adding a transaction ("Add account").

**Steps**
1. Tap **Add account**.
2. Enter name, type (cash, current/savings, mobile money, wallet, other), currency, **recorded balance**, balance date (defaults today), and "Can I spend from this account?" (spendable / locked / goal-only).
3. Save. The account appears with its balance, source (Entered by you), last-confirmed date, and a freshness badge.

**Confirm balance:** a one-tap action on any account that sets `last_confirmed_at` (and optionally updates the amount). **This never creates a transaction.**

**Edit / archive / delete:** archive hides from active lists but keeps history. Delete is allowed only after the user chooses what happens to its transactions (reassign, or delete with a clear warning).

**Edge cases:** zero balance (allowed); negative balance (allowed for overdrafts, labelled); duplicate account name (warn, allow); currency other than NGN (store, but warn that multi-currency totals are not combined in the MVP).

**Acceptance**
- Given an account with a balance recorded 41 days ago, then it shows "Out of date · 41 days" with text and icon, and the hero card shows "Recorded balances (some are out of date)".
- Given the user taps "Confirm balance", then `last_confirmed_at` updates and no transaction is created.

---

### J4 — Record income

**Trigger:** **+ › Add income**, or Activity.

**Steps**
1. Enter amount (₦ prefix, numeric keyboard).
2. Choose source type (salary, business, freelance, allowance/stipend, gift, other) and optional description.
3. Choose account and date (defaults today).
4. Optional: mark as **recurring expectation** (weekly, monthly, custom). This creates an *expectation*, not a transaction.
5. Save. Toast: "Income recorded · ₦300,000". Dashboard income total updates.

**System actions:** inserts `transactions.kind = income`; updates affected totals; if recurring, schedules an expectation and later asks "Did this arrive?" rather than recording it automatically.

**Edge cases:** future date (recorded as expected, not counted until the date passes or the user confirms); amount zero or negative (validation message); very large amount (confirm "Is this correct?").

**Acceptance**
- Given ₦300,000 income recorded for October, then October income = ₦300,000 and the budget's planned income can use it.
- Given a recurring expectation, then no income is counted until the user confirms receipt.

---

### J5 — Record an expense (quick add)

**Trigger:** **+ › Add expense**.

**Steps**
1. Amount first (the keyboard opens on it).
2. Category (recent and suggested categories first; search; "Create category").
3. Account (defaults to last used).
4. Date (defaults today), optional description, payment method, notes.
5. Save. The sheet closes; toast with the amount and category. If the category has a budget, the toast adds "₦X left in Food this month" (or "Over by ₦X", neutral wording).

**System actions:** inserts an `expense`; updates category and budget totals; if the date falls in a closed month, marks that month's report `needs_recalculation`.

**Edge cases:** missing category (saved as **Uncategorised**, with a gentle prompt later); duplicate-looking entry (same amount, date, description within a minute: "Looks like you just added this. Add anyway?"); expense larger than any balance (allowed, no blocking).

**Acceptance**
- Given a ₦5,000 Food expense, then Food actual increases by ₦5,000 and remaining planned Food decreases by ₦5,000.
- Given an expense dated in a closed month, then that month's Chapter shows "Updated records — refresh your Chapter".

---

### J6 — Edit, recategorise, or delete a transaction

**Trigger:** tap a row in Activity.

**Steps**
1. Detail view shows all fields, source badge (Manual / Imported / Check-in), and linked items (goal contribution, obligation).
2. **Edit:** any field. Save shows a one-line summary of what changed in totals.
3. **Delete:** confirmation states the effect ("This reduces October spending by ₦12,500 and may change your October Chapter").
4. **Recategorise many:** multi-select in Activity → set category.

**Rules:** imported transactions can be edited like any other, and keep their `import_id` and original description. Deleting a transaction linked to a goal contribution or a paid obligation asks what to do with the link (keep the contribution as a manual record, or remove both).

**Acceptance**
- Given a deleted expense, then dashboard, budget, category, and any closed-month report totals reflect it.
- Given an edit that changes the date to another month, then both months' totals update.

---

### J7 — Record a transfer between accounts

**Trigger:** **+ › Record transfer**, or suggested during import review.

**Steps**
1. Choose **from** and **to** accounts (must differ), amount, date, optional note.
2. Save. Sheyi creates a linked pair (`transfer_out`, `transfer_in`) sharing a `transfer_group_id`.

**Rules:** transfers never count as income or spending (Framework §2). Both accounts' recorded balances are **not** auto-changed unless the user chooses "Update balances", because balances are user-recorded.

**Edge cases:** same account (blocked); different currencies (blocked in MVP, with explanation); deleting one half (deletes the pair after confirmation).

**Acceptance**
- Given a ₦20,000 transfer, then spending and income totals are unchanged.

---

### J8 — Quick Money Check-In

**Trigger:** **+ › Quick Check-In**, onboarding path, a reminder, or the Home prompt "It's been 9 days since your last update".

**Purpose:** let a user bring Sheyi up to date in under two minutes without recording every transaction.

**Steps**
1. **Intro:** shows the previous check-in date and what was recorded then.
2. **Balances:** for each account, "What's the balance now?" (prefilled with the last recorded value).
3. **Income since last update:** add amounts (optional).
4. **Spending since last update:** either a rough total per category or "I'll add details later". Items entered here are stored as `source = checkin` and labelled as approximate.
5. **Upcoming obligations:** anything due soon (optional).
6. **Savings:** contributions since last time (optional, linkable to goals).
7. **Review:** a plain summary with **overlap warnings** (e.g. spending entered here that already exists as transactions in the same period).
8. Confirm → saved. Balances update with `balance_source = checkin` and a new last-confirmed date.

**Rules:** a balance change alone never becomes income or spending. The user must record those separately.

**Edge cases:** user skips every section (nothing saved, polite message); overlap detected (user chooses keep both / merge / discard check-in amounts); user abandons mid-way (draft saved for the session).

**Acceptance**
- Given a balance that dropped ₦30,000 since the last check-in and no spending entered, then no expense is created and Sheyi says "Your balance changed by ₦30,000. Add what it went on, or leave it as is."
- Given spending already recorded for the same week, then the review shows an overlap warning before saving.

---

### J9 — Statement import

**Trigger:** **More › Import**, **+ › Import statement**, or the onboarding path.

```mermaid
flowchart TD
  A[Choose account] --> B[Upload CSV or PDF]
  B --> C{Valid file?}
  C -->|No: type, size, scanned| X[Clear error + what to try]
  C -->|Yes| D{Already uploaded for this account?}
  D -->|Yes| Y[Show earlier import, offer open or cancel]
  D -->|No| E[Processing: parsing in background]
  E --> F{Parsed?}
  F -->|Failed or unsupported bank| Z[Explain, suggest CSV or manual entry]
  F -->|Yes| G[Review table]
  G --> H[User approves, excludes, recategorises, resolves duplicates]
  H --> I[Confirm import]
  I --> J[Approved rows become transactions; totals update]
  J --> K[Balance reconciliation note]
```

**Steps**
1. **Choose account** (or create one).
2. **Upload** a CSV (≤ 2 MB), or a PDF (≤ 5 MB) only for the one bank that has a tested parser. Drag and drop or file picker. For CSV, a **column mapping** step (date, description, amount or debit/credit, balance) with a preview.
3. **Processing:** a status screen ("Reading your statement…") with progress that survives leaving and returning. If the worker is asleep, it says "Waking up the server… this can take up to a minute". The user may leave; an in-app notification says when it's ready.
4. **Review table:** every parsed row with date, original description, amount, direction, proposed category, and **flags**: possible duplicate, ambiguous date, missing amount, likely transfer between own accounts, balance mismatch.
5. User actions: approve, **exclude**, change category, mark as transfer (links to the other account), resolve duplicate (keep existing / keep both / exclude), bulk approve.
6. Summary: "42 to approve · 3 possible duplicates · 1 excluded".
7. **Confirm import:** only approved rows are inserted in one transaction; `import_id` is set on each.
8. **Reconciliation:** if the statement's opening/closing balance doesn't match the rows, show a warning with the difference. Sheyi never changes records to force a match.

**Rules**
- **Unreviewed rows never affect confirmed totals.** Until step 7, nothing counts.
- Original descriptions are preserved.
- Only banks and formats with tested parsers are listed as supported. Scanned PDFs are rejected with "Scanned statements aren't supported yet. Try a CSV export from your bank's app."
- The uploaded file is **deleted as soon as it has been read**. If reading fails, it is kept up to 24 hours so the user can retry, then deleted (TRD §13).

**Edge cases:** same file re-uploaded for the same account (detected by hash); overlapping periods with an earlier import (duplicate flags handle it); mixed date formats (ambiguous-date flag); statement in another currency (blocked with explanation); user cancels at review (nothing saved; the file is already gone, and the parsed rows are discarded); parse job fails (retries, then a clear failure state with a way back).

**Acceptance**
- Given a statement with 40 rows where 5 match existing transactions, then 5 are flagged possible duplicate and none are inserted until the user decides.
- Given the user excludes a row, then it never becomes a transaction and totals don't change.
- Given the same file uploaded twice for one account, then the second upload is rejected with a link to the first.
- Given an import is cancelled, then confirmed totals are unchanged.

---

### J10 — Choose and activate a budget framework

**Trigger:** **Plans › Budget**, onboarding step, or the Home prompt.

**Steps**
1. **Planned income** for the month: defaults to recorded income so far or an amount the user enters ("Plan around ₦300,000"). Irregular earners can plan around confirmed income only.
2. **Choose a framework** (cards, each with a one-line plain explanation and an example in naira): 40/30/20/10 · 50/30/20 · 70/20/10 · Custom.
3. **Preview:** shows planned amount per group and per category (floor-rounded with any rounding difference shown).
4. **Custom:** user sets percentages by group or category; a live total must equal exactly 100% before **Activate** is enabled.
5. **Warn, don't block:** if recorded essential obligations exceed the Needs/Living allocation: "Your essential costs are higher than this plan allows. Adjust?"
6. **Activate:** the period's allocations are frozen as a snapshot. Later framework changes affect only future periods.

**Rules:** a framework is a plan. It creates no transactions and changes no balances. The 10% "tithe/giving" bucket is optional; skipping it means the user chooses where that share goes, never silently.

**Budget view:** per group and category: planned, actual, remaining, status badge (On track / Close to limit / Over budget) with icon and text.

**Acceptance**
- Given ₦300,000 at 40/30/20/10, then planned amounts are ₦120,000 / ₦90,000 / ₦60,000 / ₦30,000.
- Given a custom plan totalling 95%, then Activate is disabled and the message says how much is unallocated.
- Given a framework change next month, then this month's activated snapshot is unchanged.

---

### J11 — Obligations

**Trigger:** **Plans › Obligations**, or from Home.

**Steps (add)**
1. Name, amount, due date, frequency (one-time, weekly, monthly, custom), category, optional note, "amount is an estimate".
2. Save. Status is derived: **upcoming** (more than 7 days away), **due** (within 7 days), **overdue**, **paid**, **cancelled**.

**Steps (mark paid)**
1. User taps **Mark as paid**.
2. Sheyi searches the user's transactions for a match (same amount range, within ±5 days, same category or similar description).
3. If found: "We found this payment: ₦45,000 on 3 Nov. Link it?" → link, or "Not this one".
4. If not found: "Record the payment now?" → pre-filled expense.
5. Status becomes paid; recurring obligations roll forward to the next due date.

**Rule:** never create a second expense for a payment already recorded.

**Acceptance**
- Given an obligation with a matching transaction, when marked paid, then it links to that transaction and spending is unchanged.
- Given no match, when the user records the payment, then exactly one expense is created and linked.
- Given an unpaid obligation past its due date, then it shows "Overdue" with text and icon and appears on Home.

---

### J12 — Savings goals

**Trigger:** **Goals**, onboarding, or Home.

**Create:** name, target amount (must be greater than zero), optional target date, optional planned contribution, optional milestones.

**Goal detail:** confirmed saved, remaining, progress bar with text, **required contribution** to hit the date (or "Not calculable" when no valid periods remain), planned vs confirmed contributions clearly separated.

**Contribute:** amount, date, source account (optional), optional link to an existing transaction. Creates a `savings_contribution` record.
**Withdraw:** reduces confirmed saved and records a `savings_withdrawal`.

**What-if:** "If I save ₦20,000 monthly, when will I reach ₦300,000?" computes with stated assumptions.

**States:** active · completed (100% reached) · overfunded (shows 100% plus "₦X over target") · overdue (date passed, not complete → prompts for a new date) · paused/cancelled.

**Rules:** a planned contribution is not savings until a contribution record exists (Framework §3.7).

**Acceptance**
- Given ₦90,000 of ₦300,000, then progress is 30% and remaining ₦210,000.
- Given a target of ₦0, then the form rejects it.
- Given contributions exceeding the target, then status is completed/overfunded and no further contribution is required.

---

### J13 — Dashboard (daily use)

**Trigger:** every app open.

**What the user sees (mobile order, see `05_UIUX_Brief.md` §3.3):** greeting and month · hero balance with freshness line and hide/show toggle · income received and spending recorded · Ask Sheyi entry · budget progress · spending breakdown · upcoming obligations · goals · Chapter card · at most one missing-information prompt.

**Behaviour**
- Every figure is clickable through to the records behind it.
- Prompts are prioritised and capped at one at a time: overdue obligation → stale balance → no income recorded this month → no budget → no goal.
- **Hide balances** (eye icon) masks amounts; the choice is remembered.
- Pull-to-refresh and focus refresh update totals.

**States:** new user · partial data · stale balances · no income · irregular income · overdue obligation · import in progress or failed · month rolled over (new period, last month's Chapter ready).

**Acceptance**
- Given a brand-new user, then the dashboard shows the welcome state with three first actions and no sample figures.
- Given any stale balance, then the hero card does not show a single definitive total.

---

### J14 — Ask Sheyi

**Trigger:** the Home entry field, **More › Ask Sheyi**, or a deep link from a category or goal.

```mermaid
flowchart TD
  A[User types or taps a suggested question] --> B[Intent routing]
  B -->|Matched| C[Deterministic calculation for this user]
  B -->|Not matched| U[Unsupported message + suggested questions]
  C --> D{Missing required input?}
  D -->|Yes| Q[Ask one follow-up]
  D -->|No| E[Template answer]
  E --> F{AI phrasing enabled and within caps?}
  F -->|No| G[Show template answer]
  F -->|Yes| H[Rephrase computed result]
  H --> I{Number guard passes?}
  I -->|No| G
  I -->|Yes| J[Show rephrased answer]
  G --> K[Footer: data used, as-of date, assumptions]
  J --> K
```

**Supported questions (MVP):** spending this month or period · biggest category · remaining in a category budget · "Can I afford ₦X?" (J15) · "When will I reach ₦X if I save ₦Y monthly?" · progress on a goal · upcoming obligations · account balances with freshness.

**Steps**
1. Empty state shows 4–6 **suggested question chips**.
2. User asks. Sheyi shows a short "Working it out…" state.
3. **Answer card:** plain-language answer, key figures, assumptions, missing-data notes, and a footer "Based on: {records used} · as of {date}".
4. If a required input is missing, Sheyi asks **one** follow-up (e.g. "How much does it cost?").
5. If the question isn't supported: "I can't answer that one yet. Here's what I can help with:" plus chips. No guessing, no invented answers.

**Rules:** Sheyi never produces figures outside the deterministic calculation. It gives no investment, tax, or legal advice. If the AI phrasing layer is off, errors out, or hits a cap, the template answer is shown with no visible error.

**Acceptance**
- Given "How much did I spend on food this month?", then the answer equals the Food total from the Activity filter for the month.
- Given an unsupported question, then the response lists supported questions and invents nothing.
- Given AI phrasing returns a figure not in the computed result, then the template answer is shown instead.

---

### J15 — Purchase affordability

**Trigger:** "Can I afford…?" in Ask Sheyi, a button on Home, or **+**.

**Steps**
1. Enter purchase amount (required), optional description and category, optional "when" (today / this month).
2. Sheyi calculates per Framework §4: eligible spendable balances minus unpaid obligations due this month minus explicit reserves (each counted once), then compares to the buffer.
3. **Result card:** one of **Affordable based on recorded information**, **Caution**, **Not affordable based on recorded information**, with a clear breakdown: available now, reserved for obligations, after purchase, buffer used.
4. **Warnings shown when relevant:** balances older than 14 days, no spendable accounts, obligations missing, buffer unavailable (less than one complete month of data).
5. Next actions: "Add this to a savings goal", "Plan it in your budget", or "Done".

**Rules:** credit limits and expected-but-unreceived income are never added. The result always states it depends on recorded data.

**Acceptance**
- Given an obligation that also has a reserve row, then it is subtracted once.
- Given no spendable account, then the result says it cannot be calculated and explains why, instead of showing a number.

---

### J16 — Monthly Chapter

**Trigger:** a notification at month end, the Chapter card on Home, or **More › Monthly Chapters**.

**Generation (system):** when the user opens Home or Chapters after month M has ended and no report exists, Sheyi generates it then ("Preparing your Chapter…"). An hourly safety-net job also generates missing reports in small batches. Either way it is idempotent per user and month. It picks the character title by the ordered rules in Framework §6.2, builds insights from computed facts, and stores `calc_version`.

**Steps (user)**
1. Open the Chapter: title, a one-line reason built from real numbers, income and change, spending and change, top categories, budget vs actual, savings progress, **one focus for next month**, and a completeness note.
2. Thin data shows an **Early snapshot** label and a neutral title (The Beginner / The Explorer).
3. Share/export is optional and off by default.
4. History lists prior Chapters.

**Before the month ends:** the Home card reads "Your {Month} Chapter is on its way · ready {date}". No title is shown early.

**Late edits:** if a record in a closed month changes, the Chapter shows "Updated records — refresh your Chapter". Refreshing recalculates, keeps the previous version in history, and marks the next month's comparison stale.

**Acceptance**
- Given October ends in Lagos, then the report becomes available from 1 November local time and is created only once, whether it was triggered by opening the page or by the hourly job.
- Given fewer than five transactions across two weeks, then the title is The Beginner/The Explorer with an early-snapshot label.
- Given an October expense edited in November, then the October Chapter is flagged for recalculation.

---

### J17 — Reminders and notifications (in-app only)

**Types:** record-your-spending nudge · weekly check-in · upcoming obligation · goal milestone · month-end Chapter ready · stale information.

**How:** notifications are worked out when the app opens (from current data) and shown in a **notification bell** and as at most one prompt card on Home. There is no email and no push in the MVP.

**Setup:** per type on/off. A cap of one non-critical notification per day. Tapping one opens the exact screen.

**Tone:** encouraging, never alarming.

**Acceptance**
- Given two eligible reminders on one day, then only the higher-priority one is shown as non-critical.
- Given a type switched off, then it never appears.


---

### J18 — Privacy: export, deletion, and settings

**Settings:** profile, currency and timezone, hide balances, notification preferences, connected sign-in methods.

**Export:** user taps **Export my data** → background job → the screen shows "Preparing your export…" and then "Ready to download" with a short-lived link to a ZIP (CSV per entity plus JSON). The link expires after 7 days. No email is sent.

**Delete account**
1. User taps **Delete my account**; Sheyi explains what is deleted and that it can't be undone.
2. **Re-authentication** required: the user signs in with Google again.
3. Account is soft-deleted immediately (access revoked, sessions ended).
4. A deletion job removes all owned rows and stored files at the next hourly run (and within 7 days at the latest); an audit event is kept without personal data.
5. A confirmation screen explains that copies in weekly backups age out within 5 weeks.

**Acceptance**
- Given a completed deletion, then no user-owned rows or files remain, and another user's data is unaffected.
- Given an export, then it contains only the requesting user's records.

---

### J19 — Operational view (dropped for the MVP)

Dropped (ADR-018). Operations use the platform log viewers, the failure emails from GitHub Actions, and the status-only `/healthz` endpoint. No in-app admin screen exists, so no admin endpoint can expose financial data.

---

### J20 — Public demo mode

**Trigger:** "Try the demo" on the landing page.

**Steps**
1. Visitor taps **Try the demo**. If the worker is asleep, the page already warmed it.
2. Sheyi creates a **fresh sandbox** for this visitor (a disposable demo user with a 24-hour life) and fills it with the synthetic sample dataset: accounts, a few months of transactions, a budget, goals, obligations, and one finished Monthly Chapter.
3. The visitor lands on Home with a persistent banner: "This is a demo with sample data. Please don't enter real financial information."
4. The visitor can do everything a normal user can, with these exceptions: statement import uses **sample statements** (a picker), not file upload; export and account deletion are disabled; no real sign-in details are collected.
5. At any time the visitor can tap **Reset the demo** (a new sandbox) or **Sign in with Google** (invited testers).
6. After 24 hours the sandbox and all its data are deleted automatically.

**Limits:** demo creation is rate-limited per IP and there is a cap on active sandboxes. If the cap is reached: "The demo is busy right now. Please try again in a few minutes."

**Edge cases:** the visitor closes the tab (the sandbox expires on its own); the worker is still waking (imports show the "Waking up" state, everything else works); two visitors at once (fully isolated by row-level security).

**Acceptance**
- Given two visitors at the same time, then neither can see the other's data.
- Given a sandbox older than 24 hours, then it and its data no longer exist after the next hourly run.
- Given a demo visitor, then there is no file upload, no export, and no account deletion.
- Given the global cap is reached, then a new visitor sees the busy message and no sandbox is created.

---

## 4. Cross-journey interactions

| When this happens | These update |
| --- | --- |
| Transaction created, edited, or deleted | Activity, dashboard totals, category totals, budget actual, linked goal/obligation, any affected closed-month report (flagged) |
| Import committed | Activity, totals, duplicates resolved, reconciliation note, Chapter completeness |
| Balance confirmed or check-in saved | Account freshness, hero card, affordability inputs |
| Budget activated or adjusted | Budget view, dashboard progress, `audit_events` (used for Chapter titles) |
| Goal contribution added | Goal progress, confirmed savings, Chapter savings insight |
| Obligation marked paid | Obligation status, linked transaction, upcoming list, reserves |
| Account archived | Active lists, net recorded balances, affordability |
| Month ends | Chapter generation job, new budget period prompt, Home state change |

---

## 5. Error and edge-state catalogue

| Situation | What the user sees | What Sheyi does |
| --- | --- | --- |
| Network lost during save | "Couldn't save. Your entry is kept. Try again" | Preserves form draft; retries safely |
| Validation failure | Field-level message with icon and text | Keeps input, focuses first error |
| Unsupported statement format | "We can't read this bank's PDF yet. Try a CSV export" | Offers CSV import and manual entry |
| Scanned PDF | "Scanned statements aren't supported yet" | Rejects before parsing |
| Parse job failed | "We couldn't read this file" | Retries per policy; shows failure state with a way back |
| AI unavailable | Template answer, no error shown | Falls back silently |
| Ask Sheyi cap reached | "You've reached today's limit for extra wording. Answers still work" | Template answers continue |
| Session expired | "You were signed out" | Returns to sign-in, then to the same page |
| Rate limited | Calm cool-down message | Logs, does not reveal invite or account status |
| Not invited | "Sheyi is invite-only right now" with a link to the demo | Creates no user |
| Worker is waking up | "Waking up the server… this can take up to a minute" | Keeps the job queued; everything not worker-backed keeps working |
| Demo busy | "The demo is busy right now. Please try again shortly" | Creates no sandbox |
| Report generation failed | Chapter shows "We're still preparing this" | Retries; operator sees it in the admin view |
| Data conflict (edited elsewhere) | "This changed on another device. Reload to continue" | No silent overwrite |

---

## 6. Journey-to-phase map

| Phase (PRD §25) | Journeys |
| --- | --- |
| 1. Foundation | J1, J2 (shell), J18 (settings shell) |
| 2. Financial records | J3, J4, J5, J6, J7, J8 |
| 3. Budget and goals | J10, J11, J12 |
| 4. Dashboard and import | J9, J13 |
| 5. Financial intelligence | J14, J15 |
| 6. Monthly Chapters | J16, J17 |
| 7. Release readiness | J18 (export, deletion), J20 (demo mode), full accessibility pass. J19 dropped |

---

## 7. Open flow questions for Richard

| # | Question | Default if not answered |
| --- | --- | --- |
| 1 | Should recurring income auto-record on its due date, or always ask "Did this arrive?" | Always ask (avoids counting income that didn't arrive) |
| 2 | When a transfer is recorded, should Sheyi offer to update both accounts' balances? | Offer, off by default |
| 3 | Should deleting a transaction have a short undo, or only a confirmation? | Confirmation only |
| 4 | Should the check-in accept rough category totals, or total spending only? | Rough category totals, labelled approximate |
| 5 | How many demo sandboxes may be active at once? | 25 (protects Neon's 1 GB) |
