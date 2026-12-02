# SHEYI — Product Requirements Document

*Personal Finance Management & Financial Decision Assistant*

| **Document field**          | **Value**               |
|-----------------------------|-------------------------|
| Version                     | 1.0                     |
| Status                      | MVP build specification |
| Date                        | October 30, 2026        |
| Initial market              | Nigeria                 |
| Target users                | Individuals aged 18–45  |
| Default currency / timezone | NGN (₦) / Africa/Lagos  |

**Product promise:** Understand your money. Calculate what is possible. Decide what to do next.

# 1. Product Overview

Sheyi is a personal finance management and financial decision assistant that helps people understand their financial position, organize income and expenses, plan how to use their money, and make better-informed decisions. Users can enter information manually, upload supported bank statements, complete quick money check-ins, or combine these methods. Direct bank integration is not required.

Sheyi is not a bank, payment processor, investment platform, or financial institution. It does not hold money, execute transfers, or guarantee that recorded balances reflect live bank balances.

## 1.1 Product principles

- Use accurate, deterministic calculations for financial figures; AI may explain results but must not invent them.
- Make data source, freshness, assumptions, and missing information visible.
- Help users plan before spending and understand patterns after spending.
- Adapt to real constraints rather than enforcing one budgeting formula.
- Encourage progress without shaming users for setbacks or higher spending.
- Collect information progressively and make the product useful without bank connectivity.

# 2. Problem and Target Users

Users may not know how much money is truly available after obligations, where their money goes, whether a purchase is affordable, how close they are to a goal, or what they should change next month.

## 2.1 Initial user segments

| **Segment**                              | **Needs**                                                                          |
|------------------------------------------|------------------------------------------------------------------------------------|
| Students and early-career professionals  | Simple expense tracking, allocations, spending limits, savings goals.              |
| Salaried professionals                   | Monthly planning, recurring obligations, affordability checks, spending reviews.   |
| Freelancers and irregular-income earners | Record income as received, plan around confirmed money, adapt when income changes. |

These segments are hypotheses to validate through user research; the initial product should not assume every user has regular income.

# 3. Goals, Scope and Success Metrics

## 3.1 Product goals

- Create a financial profile and record accounts, balances, income, expenses, and obligations.
- Select a predefined budgeting framework or create a custom one.
- Track category spending and savings-goal progress.
- Ask questions grounded in the user's recorded financial data.
- Estimate purchase affordability using explicit assumptions.
- Generate a monthly financial overview and evidence-based character title.
- Provide data export and account-deletion workflows.

## 3.2 MVP scope

Include authentication, progressive onboarding, account records, income and transaction management, budgets, obligations, savings goals, dashboard, CSV and supported PDF statement imports, quick check-ins, Ask Sheyi, affordability assessment, Monthly Chapters, freshness indicators, configurable reminders, data export, and account deletion.

## 3.3 Out of scope for first release

- Direct bank integrations, payments, transfers, lending, credit scoring, investment execution, or custody of funds.
- Complex business accounting, social wealth leaderboards, or public sharing of financial data.
- Broad multi-currency accounting beyond the initial supported currency.

## 3.4 Proposed success metrics

| **Metric**                                        | **Initial target**                               |
|---------------------------------------------------|--------------------------------------------------|
| Onboarding completion                             | ≥70% of users who start                          |
| First financial record                            | ≥80% of users who complete onboarding            |
| Monthly review generated                          | ≥50% of users active for a full reporting period |
| Monthly return rate                               | ≥30%                                             |
| Validated calculation tests                       | 100% pass                                        |
| Undetected duplicate transactions in import tests | 0                                                |

Targets are hypotheses for measurement, not claims about current performance.

# 4. Core User Journey and Onboarding

Primary journey: Sign up → Set up financial profile → Add financial information → Choose a budget → Track activity → Ask questions → Review monthly progress → Adjust the plan.

## 4.1 Progressive onboarding

1. Create an account using supported authentication methods.
2. Collect primary currency, timezone, income type/frequency where relevant, financial priorities, and optional account details.
3. Let users choose: Enter My Details, Upload My Bank Statement, Quick Money Check-In, or Combine Methods.
4. Offer a predefined budget or custom framework; allow skipping.
5. Offer an optional first savings goal.
6. Open the dashboard showing only known data and clearly identifying missing information.

Users must be able to change their preferred data-entry method later. Users without income must still be able to use Sheyi.

# 5. Accounts, Balances and Data Freshness

Users can create multiple records for bank accounts, savings accounts, cash, mobile money where applicable, and custom account types.

Each account stores: ID, owner, name, type, currency, opening balance if known, recorded balance, last-confirmed timestamp, source, and status.

A recorded balance is not a live bank balance. Display its last-confirmed date and source. Do not label stale or incomplete sums as definitive current net worth. A balance update must not automatically create income or expense records.

# 6. Income, Transactions and Categories

## 6.1 Income

Record amount, currency, source, date received, credited account if applicable, category, recurrence, notes, source, and timestamps. Support salary, business, freelance, allowance, scholarship/stipend, gifts, refunds, and other income. Scheduled income is an expectation until received.

## 6.2 Transactions

Record amount, currency, type, category, description/merchant, date, account, payment method if known, notes, source, import batch, reconciliation status, and timestamps. Users can add, edit, delete, search, filter, recategorize, and review records.

## 6.3 Default categories

| **Group**            | **Examples**                                                                                                                  |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Essentials           | Housing/rent, food, transportation, utilities, healthcare, education, communication, debt repayment, family responsibilities. |
| Lifestyle            | Entertainment, eating out, shopping, subscriptions, travel, personal care, hobbies.                                           |
| Financial activities | Savings contributions, investment contributions, charitable giving, tithe, other allocations.                                 |

Users can create and organize custom categories. Tithe is optional; Sheyi must never assume all users tithe.

## 6.4 Transaction integrity

- Internal transfers are not expenses or income.
- Distinguish spending, account transfers, reserved money, savings contributions, borrowing, repayments, refunds, and reversals.
- Do not count the same event twice when it appears in imported and manual records.
- Edits and deletions must update affected totals and reports.
- Use explicit transaction rules; do not treat every account outflow as consumption.

# 7. Bank Statement Import

Initial supported formats: CSV and supported PDF formats. Advertise a bank/format as supported only after testing. Scanned PDFs requiring OCR are a separate capability.

## 7.1 Import flow

1. User selects or creates an account and uploads a statement.
2. Validate file type/size and extract available transaction fields.
3. Show extracted transactions and proposed categories for user review.
4. Flag ambiguous values and possible duplicates; preserve original descriptions.
5. Allow correction and exclusion of individual rows.
6. Save only approved transactions, then recalculate summaries.
7. Show processing status, errors, and statement period.

Unreviewed transactions must not affect confirmed financial totals. Re-uploading the same statement must not silently duplicate transactions. If statement balances do not reconcile, show a warning rather than silently altering records.

# 8. Quick Money Check-In

A check-in can collect current recorded balances, income received since the last update, unrecorded expenses, upcoming obligations, savings contributions, and goal changes.

Show the previous update, let the user enter and review changes, identify possible overlap with existing records, then save confirmed changes. A change in balance alone must not be interpreted as spending.

# 9. Budgeting Frameworks

| **Framework** | **Allocation**                                                                |
|---------------|-------------------------------------------------------------------------------|
| 40/30/20/10   | 40% needs; 30% wants; 20% savings/investments; 10% tithe (optional category). |
| 50/30/20      | 50% needs; 30% wants; 20% savings and debt repayment.                         |
| 70/20/10      | 70% living expenses; 20% savings/investments; 10% giving.                     |
| Custom        | User-defined categories and percentages totaling 100%.                        |

Example: on ₦300,000 planned income, 40/30/20/10 produces ₦120,000 needs, ₦90,000 wants, ₦60,000 savings/investments, and ₦30,000 tithe.

## 9.1 Rules

- Category allocation = planned budget income × category percentage.
- A fully allocated framework must total 100%; identify rounding differences.
- A framework is a plan, not evidence that money was spent, transferred, or saved.
- Preserve historical budget snapshots when the user changes a framework.
- If a framework is unrealistic for the user's essential costs, explain the mismatch and help adjust it.
- Keep planned allocation, actual spending, remaining budget, recorded balance, reserved money, and confirmed savings distinct.

# 10. Financial Obligations

Users can record rent, school fees, loan repayments, subscriptions, utilities, family support, insurance, and other recurring or one-time commitments.

Fields: name, amount, currency, due date, frequency, status, category, linked transaction if applicable, notes, and whether confirmed or estimated. Statuses: upcoming, due, paid, overdue, cancelled.

Recording an obligation does not mean it has been paid. When marking it paid, check whether a matching transaction already exists to prevent double counting.

# 11. Savings Goals

Users can create goals for an emergency fund, laptop, rent, education, travel, business capital, personal development, or other purposes.

Fields: name, target amount, confirmed amount saved, target date, contribution plan, linked account/records where relevant, status, and timestamps.

| **Calculation**       | **Rule**                                                |
|-----------------------|---------------------------------------------------------|
| Remaining amount      | Target amount − confirmed amount saved                  |
| Progress              | (Confirmed amount saved ÷ target amount) × 100          |
| Required contribution | Remaining amount ÷ remaining valid contribution periods |

Handle zero targets, completed goals, overfunding, and past target dates explicitly. A planned allocation is not a contribution. Linked withdrawals should reduce the goal balance when recorded.

# 12. Financial Dashboard

The dashboard should prioritize clarity and include, where supported by available data:

- Greeting, current reporting month, and last-updated information.
- Recorded account balances with source and last-confirmed dates.
- Income received and recorded spending for the current month.
- Spending by category and previous-month comparisons when valid.
- Budget framework, planned allocations, actual spending, and remaining category budgets.
- Savings goals and confirmed progress.
- Upcoming obligations and payment status.
- Ask Sheyi entry point and latest Monthly Chapter.

Design states for new users, partial data, stale balances, no income, irregular income, overdue obligations, and import failures. Never show fabricated sample figures as real user data.

# 13. Ask Sheyi: Financial Assistant

Example questions include: “How much did I spend this month?”, “What is my biggest spending category?”, “How much remains in my food budget?”, “Can I afford a ₦50,000 purchase?”, and “If I save ₦20,000 monthly, when will I reach ₦300,000?”

## 13.1 Required workflow

1. Interpret the question and identify required financial data.
2. Verify the authenticated user's permissions.
3. Retrieve only relevant records and assess freshness/completeness.
4. Calculate figures using application logic or database queries.
5. Let the language model explain the results, assumptions, and useful next steps.
6. Ask a follow-up question or disclose limitations when information is missing.

The language model is not the source of truth for arithmetic. It must not invent balances, transactions, income, or patterns. If AI is unavailable, core financial tracking and deterministic calculations must continue to work.

# 14. Purchase Affordability

The user enters a proposed purchase amount and optionally a description/category. Sheyi evaluates eligible recorded liquid balances, unpaid obligations, and explicit reserves.

Simplified model: Estimated available money = eligible recorded liquid balances − unpaid obligations reserved from those balances − other explicit reserves. Estimated money after purchase = estimated available money − purchase amount.

Define reserve and account-linking rules to prevent double subtraction. Do not treat credit limits or unreceived income as cash. Results: “Affordable based on recorded information”, “Caution”, or “Not affordable based on recorded information”. Disclose stale or incomplete data.

# 15. Sheyi Monthly Chapters

At the end of each month, generate a financial overview using the user's local timezone. The default is Africa/Lagos. October's report becomes available after October ends, normally on November 1. Generation must be retryable and idempotent.

## 15.1 Report contents

- One personalized character title.
- Total income received and comparison with the previous month where comparable.
- Total recorded spending, highest-spending categories, and meaningful changes.
- Budget versus actual performance.
- Confirmed savings contributions and goal progress.
- Evidence-based insights and one practical focus for the next month.
- Data completeness/freshness status and clear caveats.

## 15.2 Character titles

Possible titles: The Builder, The Strategist, The Disciplined, The Saver, The Optimizer, The Resilient, The Consistent, The Planner, The Wise, The Comeback, The Rising, The Balanced, The Focused, The Breakthrough, and The Transformer. Do not include “The Month of” in titles.

| **Title**        | **Possible evidence**                                            |
|------------------|------------------------------------------------------------------|
| The Builder      | Meaningful confirmed progress toward a financial goal.           |
| The Strategist   | Created or adjusted a realistic plan before spending.            |
| The Disciplined  | Consistently recorded activity and followed the plan.            |
| The Saver        | Made confirmed savings contributions.                            |
| The Optimizer    | Improved a spending pattern without undermining essentials.      |
| The Resilient    | Adapted the plan to a difficult financial change.                |
| The Consistent   | Maintained useful financial habits across the period.            |
| The Planner      | Recorded upcoming obligations and planned allocations.           |
| The Wise         | Made a meaningful, evidence-supported adjustment.                |
| The Comeback     | Recovered from a setback through a measurable action.            |
| The Rising       | Improved against a meaningful personal baseline.                 |
| The Balanced     | Managed competing priorities within realistic constraints.       |
| The Focused      | Made measurable progress toward a stated priority.               |
| The Breakthrough | Reached a significant user-defined or product-defined milestone. |
| The Transformer  | Sustained improvement across more than one financial habit.      |

Formalize these into testable thresholds. Use deterministic tie-breaking. If data is insufficient, use a neutral title such as The Beginner or The Explorer, or mark the report as an early snapshot. Never assign a humiliating title.

## 15.3 Monthly calculations

| **Metric**            | **Calculation rule**                                                      |
|-----------------------|---------------------------------------------------------------------------|
| Income                | Sum qualifying income records within the reporting period.                |
| Spending              | Sum qualifying expense records within the reporting period.               |
| Savings contributions | Sum confirmed contributions linked to savings records/goals.              |
| Category spending     | Sum qualifying expenses grouped by category.                              |
| Change                | Current month total − previous month total.                               |
| Percentage change     | ((Current − Previous) ÷ Previous) × 100; handle zero baseline explicitly. |

Use transaction dates and timezone-aware month boundaries. Preserve historical periods and calculation versions. If transactions are later corrected, refresh or mark the report for recalculation under a documented policy.

# 16. Notifications

Support optional reminders for expense recording, weekly check-ins, upcoming obligations, goal milestones, month-end reports, and stale information. Users control reminder types and schedules. Avoid excessive notifications and do not reveal sensitive amounts on lock screens unless explicitly enabled.

# 17. UI and Accessibility

Design should feel clear, trustworthy, calm, modern, personal, and encouraging. Avoid trading-terminal complexity and clutter.

- Responsive desktop, tablet, and mobile layouts.
- Semantic structure, keyboard navigation, visible focus states, accessible labels, and sufficient contrast.
- Status indicators must not rely on color alone.
- Consistent NGN formatting, rounding, date handling, and negative-value display.
- Clear loading, empty, success, validation, and error states.

# 18. Functional Requirements and Priorities

| **ID** | **Requirement**                            | **Priority** |
|--------|--------------------------------------------|--------------|
| FR-001 | Authentication and profile setup           | Must         |
| FR-002 | Accounts and recorded balances             | Must         |
| FR-003 | Income and transaction management          | Must         |
| FR-004 | Predefined and custom budgets              | Must         |
| FR-005 | Budget versus actual spending              | Must         |
| FR-006 | Obligations and savings goals              | Must         |
| FR-007 | Financial dashboard                        | Must         |
| FR-008 | CSV and supported PDF statement import     | Must         |
| FR-009 | Review-before-save and duplicate detection | Must         |
| FR-010 | Quick Money Check-In                       | Must         |
| FR-011 | Deterministic calculation services         | Must         |
| FR-012 | Ask Sheyi                                  | Must         |
| FR-013 | Affordability assessment                   | Must         |
| FR-014 | Monthly Chapters and history               | Must         |
| FR-015 | Data freshness/completeness indicators     | Must         |
| FR-016 | Configurable reminders                     | Should       |
| FR-017 | Data export and account deletion           | Must         |
| FR-018 | Operational/admin visibility               | Must         |

# 19. Recommended Technical Architecture

These are implementation recommendations, not previously finalized product decisions.

| **Layer**       | **Recommended baseline**                                                           |
|-----------------|------------------------------------------------------------------------------------|
| Frontend        | Next.js, React, TypeScript, responsive component system.                           |
| Backend         | Structured server-side TypeScript application, validated endpoints/server actions. |
| Database        | PostgreSQL with migrations, constraints, foreign keys, and transactions.           |
| Authentication  | Reputable solution with secure sessions and account recovery.                      |
| File storage    | Private object storage for statements.                                             |
| Background jobs | Retryable jobs for imports, monthly reports, and reminders.                        |
| AI              | Server-side provider integration; credentials never exposed in browser code.       |
| Observability   | Structured logs, error reporting, job status, and security-event logging.          |

Keep modules logical within one application; microservices are not required for the MVP.

## 19.1 Application modules

Authentication; profiles; accounts/balances; income; transactions; categories; budgets; obligations; savings goals; statement imports; check-ins; calculations; affordability; Ask Sheyi; Monthly Chapters; notifications; privacy/export; administrative operations.

# 20. Logical Data Model

| **Entity**          | **Key fields / notes**                                                                                            |
|---------------------|-------------------------------------------------------------------------------------------------------------------|
| User                | id, email, display_name, currency, timezone, timestamps.                                                          |
| FinancialProfile    | user_id, income type/frequency, preferred data sources, onboarding state.                                         |
| FinancialAccount    | owner, name, type, currency, opening/recorded balance, source, last confirmed date.                               |
| Transaction         | owner, account, type, amount_minor, currency, category, date, source, import batch, links, review status.         |
| Category            | owner or system default, name, type, parent category.                                                             |
| BudgetFramework     | owner, name, type, active status.                                                                                 |
| BudgetPeriod        | owner, framework, start/end, planned income, currency, status.                                                    |
| BudgetAllocation    | budget period, category, percentage, planned amount.                                                              |
| FinancialObligation | owner, name, amount, due date, frequency, status, category, linked transaction.                                   |
| SavingsGoal         | owner, name, target amount, currency, target date, status.                                                        |
| SavingsContribution | owner, goal, amount, date, linked transaction, source.                                                            |
| StatementImport     | owner, account, private file key, period, status, counts, errors.                                                 |
| QuickCheckIn        | owner, date, status, notes; explicit records for resulting financial events.                                      |
| MonthlyReport       | owner, period, character title/reason, totals, completeness, generation/recalculation dates, calculation version. |

Use integer minor currency units where supported, never binary floating point for money. Enforce ownership and relationships, index user/date/report fields, and define deletion/reversal behavior. Do not independently maintain duplicate income totals if income is represented as transactions.

# 21. Security, Privacy and Trust

- Verify authentication and authorization on every protected operation; enforce ownership at application and database levels.
- Encrypt traffic and use managed encryption for stored data and backups.
- Keep secrets in secure configuration; never log passwords, tokens, or full bank statements.
- Keep uploaded files private, validate types and sizes, scan where supported, and use authorized short-lived download links.
- Rate-limit authentication, uploads, and AI requests.
- Send only the minimum financial data needed to answer an AI question.
- Define retention for statements, extracted data, records, logs, backups, and AI interactions.
- Provide clear export and deletion procedures, subject to applicable legal requirements.
- Review applicable Nigerian data protection obligations, including the Nigeria Data Protection Act 2023 where applicable, before public release.

Do not claim legal compliance until actual product practices have been reviewed.

# 22. Reliability and Performance

Initial performance targets: dashboard under 2 seconds at p95 for normal MVP workloads; standard transaction creation under 1 second at p95 excluding external processing; statement imports asynchronous with visible status; monthly jobs retryable and idempotent.

Test zero income, negative values, refunds, reversals, duplicate transactions, transfers, missing categories, empty periods, zero prior-month totals, rounding differences, funded goals, overdue goals, overlapping obligations/reserves, and incomplete history.

If AI is unavailable, transaction management, budgeting, deterministic calculations, and existing reports must continue to work.

# 23. Acceptance Criteria

| **Scenario**       | **Expected result**                                                                                                  |
|--------------------|----------------------------------------------------------------------------------------------------------------------|
| First-time user    | Can register, enter financial information, choose a framework, and see a dashboard based only on available records.  |
| Income and expense | Recording a qualifying expense updates spending and budget totals exactly once.                                      |
| Budget             | ₦300,000 at 40/30/20/10 yields ₦120,000, ₦90,000, ₦60,000, and ₦30,000; allocations are not actual spending/savings. |
| Custom framework   | A 95% allocation is flagged and cannot be activated as fully allocated until resolved.                               |
| Statement import   | Extracted transactions remain pending until user approval.                                                           |
| Duplicate import   | Re-upload identifies likely duplicates and prevents silent duplication.                                              |
| Internal transfer  | Moving ₦20,000 between accounts does not increase spending.                                                          |
| Savings goal       | ₦90,000 saved toward ₦300,000 displays 30% progress and ₦210,000 remaining.                                          |
| Affordability      | Uses eligible balances and applicable unpaid obligations/reserves without double subtraction.                        |
| Ask Sheyi          | Answers from records and deterministic calculations; discloses missing data.                                         |
| Monthly report     | Generates one timezone-correct report for a completed period; retry creates no duplicate.                            |
| Character title    | Title is evidence-based, deterministic, and accompanied by a reason.                                                 |
| Incomplete records | Report labels totals as recorded information and discloses incompleteness.                                           |
| Data isolation     | A user cannot retrieve or modify another user's records.                                                             |
| Deletion           | Authorized deletion follows documented deletion and retention policies.                                              |

# 24. Testing Strategy

- Unit tests: currency calculations, allocations, transaction classification, savings progress, affordability, month boundaries, character selection, completeness.
- Integration tests: persistence, authorization, transaction edits, import/approval, contributions, reports, AI retrieval/tool permissions.
- End-to-end tests: onboarding, income-to-budget update, statement import, savings goal, affordability, monthly report, export, deletion.
- Security tests: cross-user access, file validation, sessions, rate limits, secrets exposure, prompt injection, and AI data-scope enforcement.

# 25. Development Phases

| **Phase**                  | **Build**                                                                                   | **Exit criteria**                                                      |
|----------------------------|---------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| 1\. Foundation             | App structure, auth, profiles, schema/migrations, authorization, design system, logging.    | Users sign in and access only their own records.                       |
| 2\. Financial records      | Accounts, balances, income, transactions, categories, check-ins.                            | Core records and totals work correctly.                                |
| 3\. Budget and goals       | Frameworks, budget periods, obligations, goals, contributions.                              | Historical budgets preserved; transfers and savings handled correctly. |
| 4\. Dashboard/import       | Dashboard, CSV/PDF import, review, duplicate detection, freshness.                          | Users can inspect records and import without silent duplication.       |
| 5\. Financial intelligence | Calculation services, affordability, Ask Sheyi.                                             | Questions use actual records and tested calculations.                  |
| 6\. Monthly Chapters       | Period aggregation, comparisons, completeness, titles, insights, report history.            | Reports are accurate, reproducible, idempotent.                        |
| 7\. Release readiness      | Accessibility, security/privacy review, performance, backup/recovery, export/deletion, UAT. | Documented, tested release candidate.                                  |

# 26. Instructions for the Build Team or Coding Agent

## 26.1 Before implementation

1. Inspect the existing repository and identify its framework, dependencies, conventions, and deployment setup.
2. Map existing code to this PRD and identify gaps before proposing rewrites.
3. Record conflicts and unresolved decisions that materially affect architecture.
4. Build and test incrementally; do not attempt the entire product in one enormous prompt.

## 26.2 Implementation rules

- Validate all inputs on the server and authorize every protected operation.
- Keep financial calculations separate from UI components and test them.
- Use migrations, constraints, and database transactions where appropriate.
- Never trust client-supplied totals or use AI as the arithmetic source of truth.
- Never treat internal transfers as expenses or planned allocations as completed savings.
- Never save unreviewed imported transactions into confirmed records.
- Never expose statement files publicly or AI credentials in browser code.
- Preserve historical reporting periods and calculation versions.
- Document assumptions and avoid features outside the agreed MVP.

## 26.3 Required deliverables

- Working responsive application and database migrations.
- Authentication, authorization, transaction, budget, obligation, and savings modules.
- Statement import pipeline, Ask Sheyi, affordability assessment, and Monthly Chapters.
- Automated tests, environment variable documentation, local setup and deployment instructions.
- Backup/recovery guidance, privacy/retention documentation, and known limitations.

Definition of done: expected behavior, server validation, authorization, loading/empty/success/error states, tests, migrations, documentation, and integration with related modules are complete. A visually complete interface without reliable underlying calculations is not done.

# 27. Open Decisions

| **Decision**                         | **Current status**                                               |
|--------------------------------------|------------------------------------------------------------------|
| Product name and promise             | Sheyi; understand money, calculate options, decide next steps.   |
| Initial market/currency/timezone     | Nigeria; NGN; Africa/Lagos defaults.                             |
| Direct bank integrations             | Not required for MVP.                                            |
| Data entry                           | Manual, statement upload, check-in, or combination.              |
| Budgeting                            | Predefined and custom; tithe optional.                           |
| Monthly review                       | Sheyi Monthly Chapters; character titles without “The Month of”. |
| Technical stack                      | Recommended in this document; not previously finalized.          |
| Authentication, hosting, AI provider | To be selected.                                                  |
| Monetization                         | Not finalized.                                                   |
| Competitive positioning              | Requires research and user validation.                           |
| Character thresholds                 | Need explicit, testable rules before implementation.             |
| Statement formats                    | CSV and tested PDF formats; OCR for scans is separate.           |

# 28. Final Product Definition

Sheyi is a personal finance management and financial decision assistant for individuals who want to understand their money and make better decisions with it. It helps users record financial information, organize income and expenses, create realistic budgets, monitor obligations and savings goals, evaluate purchases, and ask questions grounded in their own records.

Through Sheyi Monthly Chapters, users receive a monthly overview of recorded income, spending, savings progress, meaningful patterns, and a practical focus for the next month. Each report receives a character title supported by the user's demonstrated financial behavior.

The three product pillars are:

- Understand Your Money: see recorded balances, income, spending, and obligations.
- Calculate Your Options: use reliable calculations for budgets, goals, spending patterns, and affordability.
- Decide What to Do Next: turn financial information into clear explanations, practical actions, and measurable progress.

**Central principle:** Sheyi should not merely tell users what happened to their money. It should help them understand what the numbers mean and what they can reasonably do next.
