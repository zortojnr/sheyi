# Sheyi — Financial Logic Framework (v3)

Single source of truth for **how Sheyi calculates and classifies money**. Code in `modules/calculations/domain/` must implement exactly what is written here. If code and this document disagree, fix one of them and log it in `architecture_decisions.md`.

All rules marked **PROPOSED** fill gaps the PRD left open and need approval.

---

## 1. Conventions

- Money: integer kobo (`bigint`). ₦1 = 100 kobo.
- Percentages: basis points (1% = 100 bps).
- A **reporting period** is a calendar month in the user's timezone (default `Africa/Lagos`), from `00:00` on day 1 to the last day inclusive, using `occurred_on`.
- **Recorded** means entered by the user or approved from an import. Nothing else counts.
- Every calculation returns `{ value, as_of, completeness, assumptions[] }`, not a bare number.

## 2. Transaction classification

| Kind | Counts as income | Counts as spending | Counts toward savings | Notes |
| --- | :-: | :-: | :-: | --- |
| `income` | Yes | No | No | Salary, business, freelance, allowance, stipend, gifts, other |
| `expense` | No | Yes | No | Includes essentials, lifestyle, giving |
| `transfer_in` / `transfer_out` | No | No | No | Linked pair between the user's own accounts |
| `savings_contribution` | No | No | Yes (if linked to a goal) | Moves money into a goal; not consumption |
| `savings_withdrawal` | No | No | Reduces goal balance | Linked withdrawals reduce confirmed saved amount |
| `borrowing` | No | No | No | Shown separately; not income |
| `repayment` | No | Yes (debt repayment category) | No | Principal and interest recorded as the user enters them |
| `refund` | No | Reduces spending in the original category | No | Net against the category in the period received |
| `reversal` | Mirrors the reversed record | Mirrors the reversed record | Mirrors | Cancels the original's effect; both rows remain visible |

Rules:
1. An account outflow is **not** automatically consumption. It must be classified.
2. Scheduled income and obligations are expectations until a matching transaction exists.
3. A change in recorded balance never creates a transaction.
4. Category group "Financial activities" (savings, investment, giving, tithe) contributes to spending only when the kind is `expense`. Savings and investment contributions use `savings_contribution`.
5. **PROPOSED:** Tithe and charitable giving count as `expense` in the "giving" categories so they show against their budget allocation. They are optional and never assumed.

## 3. Core formulas

### 3.1 Totals
- **Income** = Σ `income` amounts in period.
- **Spending** = Σ `expense` + `repayment` amounts in period − Σ `refund` amounts applied in period, floored at 0 per category.
- **Category spending** = same, grouped by category.
- **Confirmed savings** = Σ `savings_contribution` − Σ `savings_withdrawal` linked to goals.
- **Net recorded flow** = Income − Spending (informational; never labelled "profit" or "net worth").

### 3.2 Change
- `change = current − previous`
- `pct_change_bps = ((current − previous) × 10000) / previous` (integer division, round half away from zero)
- If `previous = 0` → `not_comparable`. Never show `0%`, `∞`, or a fake number.
- Comparison only shown when both periods have data and `completeness ≥ partial`.

### 3.3 Budget allocation
- `planned_amount = floor(planned_income × bps / 10000)`
- Sum of `bps` must equal 10000 to be "fully allocated".
- Rounding remainder = `planned_income − Σ planned_amounts`. Assign by largest-remainder across categories; display as "rounding difference" if the user views raw figures.
- A framework is a plan. It creates no transactions and changes no balances.

### 3.4 Predefined frameworks

| Framework | Needs / Living | Wants | Savings & investment | Other |
| --- | --- | --- | --- | --- |
| 40/30/20/10 | 40% | 30% | 20% | 10% tithe (optional category) |
| 50/30/20 | 50% | 30% | 20% (savings + debt repayment) | — |
| 70/20/10 | 70% living | — | 20% | 10% giving |
| Custom | user-defined | | | must total 100% to activate |

If the user skips tithe/giving, the 10% is reassigned only by explicit user choice, never silently.

**Group mapping** (default categories): Essentials → Needs/Living; Lifestyle → Wants; Financial activities → Savings/Investment/Giving.

### 3.5 Budget vs actual
- `remaining = planned_amount − actual_spending` (negative = over budget, shown as "over by ₦X", never as a failure).
- `used_bps = actual × 10000 / planned` (planned = 0 → `no_plan`).
- Status labels use text and icon, not color alone: `On track` (< 80%), `Close to limit` (80–100%), `Over budget` (> 100%).

### 3.6 Unrealistic framework detection
If recorded essential obligations in the period exceed the Needs/Living allocation, flag "Your essential costs are higher than this plan allows" and offer to adjust. Do not block activation.

### 3.7 Savings goals
- `remaining = max(target − confirmed_saved, 0)`
- `progress_bps = min(confirmed_saved × 10000 / target, 10000)` for display; keep `overfunded_by = max(confirmed_saved − target, 0)` separately.
- `required_contribution = ceil(remaining / remaining_valid_periods)`
- Edge cases: `target = 0` → invalid, rejected at input; completed → status `completed`, no required contribution; overfunded → show 100% plus overfunded amount; target date in the past and not complete → status `overdue`, ask the user to set a new date; no remaining valid periods → `not_calculable`.
- A planned contribution is not a contribution until a contribution record exists.
- Projection ("If I save ₦20,000 monthly, when will I reach ₦300,000?") = `ceil(remaining / monthly)` months from the current month, returned with its assumptions.

### 3.8 Obligations
- Status derivation: `upcoming` (due > 7 days), `due` (within 7 days), `overdue` (past due and unpaid), `paid`, `cancelled`.
- Marking paid: search for a matching transaction (same user, amount within the obligation amount, date within ±5 days, same category or similar description). If found, link it. If not, offer to create one. Never create a second expense for an already-recorded payment.

## 4. Affordability (PROPOSED — fills PRD §14 gaps)

```
eligible_liquid = Σ recorded balances of accounts flagged "spendable"
                  (cash, current/savings accounts the user marks spendable;
                   excludes accounts the user marks "locked" or "goal-only")

obligation_reserve = Σ unpaid obligations due on or before the end of the
                     current reporting month (status upcoming/due/overdue),
                     counting each obligation once

explicit_reserve = Σ active rows in `reserves` NOT already represented
                   by an obligation (obligation-linked reserves are skipped)

available = eligible_liquid − obligation_reserve − explicit_reserve
after_purchase = available − purchase_amount
```

**Anti-double-subtraction rules**
1. Each obligation is subtracted at most once, whether or not it also has a reserve row.
2. A reserve with `obligation_id` set is ignored if that obligation is already in `obligation_reserve`.
3. A goal-linked reserve is subtracted only if the linked account is in `eligible_liquid`.
4. Credit limits and unreceived/scheduled income are never added.
5. Paid obligations are excluded.

**Result**

| Condition | Label |
| --- | --- |
| `after_purchase ≥ buffer` | Affordable based on recorded information |
| `0 ≤ after_purchase < buffer` | Caution |
| `after_purchase < 0` | Not affordable based on recorded information |

`buffer` = 10% of the user's average monthly recorded spending over the last 3 complete months, or ₦0 if fewer than 1 complete month exists (stated in the output).

**Always disclose:** balance freshness (flag any balance older than 14 days), missing obligations, whether the buffer was applied, and that the result depends on recorded data only.

## 5. Data freshness and completeness

- **Balance freshness:** `fresh` ≤ 7 days, `aging` 8–30 days, `stale` > 30 days since `last_confirmed_at`. Shown with text, not color alone.
- **Net position:** shown only when all counted accounts are `fresh` or `aging`; otherwise show "Recorded balances (some are out of date)" and never "net worth".
- **Period completeness:** `complete` if the user has recorded activity on at least 3 distinct weeks of the month or imported a statement covering the full month; `partial` if some activity exists; `empty` otherwise. Reports label totals "recorded" and state completeness.

## 6. Monthly Chapters

### 6.1 Generation
- Available after the month ends in the user's timezone (e.g. October → from 1 Nov 00:00 Lagos).
- One row per user per month. Retries upsert.
- Contents: character title + reason, income and change, spending and change, top categories, budget vs actual, savings progress, one focus for next month, completeness status.

### 6.2 Character title selection (PROPOSED thresholds)

Evaluate in the order below. Choose the **first** title whose condition is met. Ties are impossible because order is fixed. Every title returns a reason string built from the actual numbers.

Minimum data gate: at least 5 recorded transactions across at least 2 distinct weeks. Otherwise → **The Beginner** (first complete month) or **The Explorer** (later months), flagged "early snapshot".

| Order | Title | Condition (all must hold) |
| --- | --- | --- |
| 1 | The Breakthrough | A goal reached 100% this month, or the user marked a milestone they defined |
| 2 | The Transformer | At least two of: Saver, Optimizer, Disciplined, Strategist conditions met this month **and** also met last month |
| 3 | The Comeback | Previous month was over budget or had no savings, and this month is within budget with savings contribution > 0 |
| 4 | The Builder | Confirmed goal progress this month ≥ 500 bps of any goal's target |
| 5 | The Saver | Confirmed savings contributions > 0 this month and ≥ 500 bps of recorded income |
| 6 | The Optimizer | A top-3 category's spending fell ≥ 1000 bps vs last month while essential categories did not drop > 1000 bps |
| 7 | The Disciplined | Recorded activity in ≥ 4 distinct weeks and overall spending ≤ planned spending |
| 8 | The Strategist | Budget period created or adjusted before day 5 of the month and activity followed |
| 9 | The Rising | Savings rate or budget adherence improved vs the user's own 3-month average |
| 10 | The Resilient | Income dropped ≥ 2000 bps vs last month and the user adjusted the budget or reduced discretionary spending |
| 11 | The Wise | User made a documented plan adjustment (framework or allocation change) that improved a measured outcome |
| 12 | The Focused | Measurable progress (> 0) on the user's stated top priority |
| 13 | The Balanced | All category groups within planned allocation ± 1000 bps |
| 14 | The Planner | ≥ 3 obligations recorded for the upcoming month and a budget period exists |
| 15 | The Consistent | Recorded activity in ≥ 3 distinct weeks in each of the last 2 months |

If none match but the data gate passes → **The Explorer**. Never assign a title that implies failure or shame.

### 6.3 Versioning
`CALC_VERSION` is stored on each report. Rule changes bump the version; old reports are not silently rewritten.

### 6.4 Recalculation policy
If a transaction in a closed month is created, edited, or deleted, mark that month's report `needs_recalculation` and the following month's comparison stale. Recalculate on user action or on the next job pass; keep the previous generated copy in history.

## 7. Required test cases (minimum)

| Area | Cases |
| --- | --- |
| Allocation | ₦300,000 at 40/30/20/10 → 120,000 / 90,000 / 60,000 / 30,000; 33.33% splits; 95% custom blocked |
| Transfers | ₦20,000 between accounts → spending unchanged |
| Goals | ₦90,000 of ₦300,000 → 30% and ₦210,000 remaining; overfunded; past date; zero target rejected |
| Change | Previous = 0; negative change; equal totals |
| Refunds | Refund larger than category spend; refund in a later month |
| Duplicates | Same event manual + import counted once |
| Month bounds | 31 Oct 23:30 Lagos vs UTC; February leap year |
| Affordability | Obligation + reserve for the same item subtracted once; stale balance warning; no spendable accounts |
| Titles | Each title's boundary; data gate; deterministic ordering |
| Reports | Retry creates no duplicate; edit marks recalculation |
