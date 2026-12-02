# Sheyi — UI/UX Brief

| Field | Value |
| --- | --- |
| Version | 1.0 |
| Status | Draft for Richard's approval |
| Visual source | Brand graphic `Sheyi__Better_Financial_Futures.png` (logo, palette, type feel, phone dashboard mockup) |
| Product source | `01_PRD.md` §12 (dashboard), §17 (UI and accessibility) |
| Companion | `DESIGN.md` (tokens and components), `04_AppFlow.md` (journeys) |

Where the graphic and the PRD disagree, the PRD wins. Every such case is listed in section 4 for a decision. Nothing in section 4 is built until Richard approves it.

---

## 1. Brand summary

| Element | Value (from the graphic) |
| --- | --- |
| Name | Sheyi |
| Descriptor | Your Financial Growth Partner |
| Headline | Understand your money. Build your future. |
| Supporting line | Sheyi is your personal finance assistant, helping you track, plan and make smarter money decisions — at every stage of your journey. |
| Pillars | PLAN / TRACK / GROW |
| Hand-written accent | Better decisions. Brighter tomorrows. |
| Primary call to action | Start your journey today → |
| Four feature promises | Track & Analyse · Plan & Save · Ask Sheyi · Grow |

The PRD's internal product promise ("Understand your money. Calculate what is possible. Decide what to do next.") stays the product's working principle. The graphic's headline is the public-facing line. Use the graphic's wording on marketing and onboarding screens.

### 1.1 Personality
Clear, trustworthy, calm, modern, personal, encouraging (PRD §17). The graphic delivers this with deep green, generous white space, soft pastel icon tiles, rounded cards, and a warm human tone. It looks like a supportive coach, not a trading terminal and not a stern bank.

### 1.2 Voice and copy rules
- **British/Nigerian English** in all UI copy: "Analyse", "colour", "organise". (The graphic already uses "Analyse".)
- Plain words, short sentences, active voice.
- Say "recorded", "estimated", "based on your records". Do not state certainty about money Sheyi cannot verify.
- Encourage, never shame. "You spent ₦40,000 more than last month" is information. "You overspent" is not allowed.
- No jargon, no finance slang, no exclamation overload (one per screen at most).
- Never assume the user tithes, earns a salary, or earns at all.
- Marketing claims: avoid "proven", "guaranteed", "bank-grade", "fully secure", "NDPA compliant". The graphic's "proven frameworks" line should read **"popular budgeting frameworks"** until Richard decides otherwise.

---

## 2. Visual language established by the graphic

### 2.1 Logo
- A two-tone green "S" mark (lighter green top, deep green lower half, a leaf/growth feel) beside the wordmark "Sheyi" in a heavy geometric sans, deep teal.
- The descriptor "Your Financial Growth Partner" sits below in mid-green.
- **Needed from Richard:** the original vector files (SVG): full logo, mark only, and a one-colour white version for dark surfaces. The graphic is a flattened raster, so the logo must not be traced from it.

### 2.2 Colour
Deep green family as the brand anchor, warm off-white surfaces, soft pastel tints for feature icons, and a multi-colour chart set. Exact tokens and contrast ratios are in `DESIGN.md`.

### 2.3 Typography
Geometric humanist sans in heavy weights for headlines, regular for body, large friendly numerals for money. The graphic also uses a handwritten script for one accent line, **marketing only**. It is not used inside the app UI. Font choice and the ₦ glyph check are in `DESIGN.md`.

### 2.4 Shapes and surfaces
- Rounded cards with soft, low shadows on warm off-white.
- Pill-shaped primary buttons with a trailing arrow.
- Feature icons sit on pastel rounded-square tiles: green (chart), lavender (target), blue (calculator), peach (growth arrow).
- A dark teal "hero" card holds the main balance, with white text.

### 2.5 Photography
The woman using her phone is marketing art for the landing page and social posts. **Do not ship photos in the product UI.** Inside the app, warmth comes from copy, colour, and small illustrations, not stock imagery.

---

## 3. Dashboard (the screen the graphic shows)

### 3.1 What the mockup specifies
Top to bottom on mobile:
1. Header: Sheyi mark + wordmark (left), profile icon (right)
2. Greeting: "Good morning, {display_name}" and "Here's your financial overview"
3. **Hero card** (deep teal): "Total balance (estimated)", large naira figure, hide/show eye icon
4. **Income / Spent** split card: two figures, divided
5. **Spending breakdown** with "View all": donut chart and a legend of categories with percentages (Housing, Food, Transport, Utilities, Others)
6. **Chapter card** (pale green, bulb icon): "Your next chapter · The Builder", one encouraging line, chevron
7. Bottom navigation: Home, Plans, Goals, More

### 3.2 What the PRD requires that the mockup does not show
PRD §12 and §5 require the dashboard to also show, where data exists:
- **Last-updated and data-freshness** information, and each balance's **source and last-confirmed date**
- The **current reporting month**
- **Savings goals** with confirmed progress
- **Upcoming obligations** and their status
- An **Ask Sheyi** entry point
- **Budget framework status**: planned allocation vs actual vs remaining per category
- Designed states for: new user, partial data, stale balances, no income, irregular income, overdue obligations, import failure

### 3.3 Proposed dashboard order (mobile)
1. Header
2. Greeting + reporting month (e.g. "October 2026")
3. Hero balance card **with freshness line** ("Estimated from your records · updated 3 days ago")
4. Income received / Spending recorded for the month
5. **Ask Sheyi** entry (search-style field with 2–3 suggested question chips)
6. Budget progress (framework, per-group planned vs actual)
7. Spending breakdown (donut + legend + "View as table")
8. Upcoming obligations (next 3)
9. Savings goals (top 2)
10. Chapter card
11. Missing-information prompts (only when relevant, never more than one at a time)

Desktop and tablet re-flow this into a two-column grid (section 6).

---

## 4. Decisions needed: where the graphic and the PRD disagree

| # | Graphic shows | Issue | Recommended change | Decision |
| --- | --- | --- | --- | --- |
| 1 | "Total balance (estimated)" with no date | PRD §5: show last-confirmed date and source; never present stale or incomplete sums as definitive | Keep the word "estimated" (good). Add a freshness line. If any counted account is stale (>30 days), show "Recorded balances (some are out of date)" instead of a single total (Framework §5) | Pending |
| 2 | "Your next chapter · The Builder" mid-month | PRD §15: the title is generated **after** the month ends, from evidence. Showing a title early would be a prediction, not evidence | Before month end: "Your October Chapter is on its way · ready 1 Nov". After: "Your October Chapter · The Builder" with the reason line. Never show a title before it is generated. The "You're making real progress…" line may only appear when it is true (e.g. confirmed goal progress this month) | Pending |
| 3 | Donut legend dots in near-identical blue/purple shades | PRD §17: status and meaning must not rely on colour alone | Keep labels and percentages (already present). Add white separators between segments, a "View as table" toggle, and use the stronger chart colours in `DESIGN.md` | Pending |
| 4 | Bottom nav: Home, Plans, Goals, More | No home for Activity (transactions), quick add, check-in, or Ask Sheyi, all PRD "Must" features | Proposed nav: **Home · Activity · Plans · Goals · More**, plus a persistent **+** action for add expense/income and Quick Check-in. Ask Sheyi lives on Home and under More. Accounts, Imports and Chapters sit under More (and are reachable from Home cards) | Pending |
| 5 | Inactive nav labels pale grey | Measured contrast about 2.2:1 on white. Fails WCAG AA (needs 4.5:1) | Use the muted ink token (5.3:1) for inactive labels; active uses brand green plus a filled icon and a visible indicator | Pending |
| 6 | "Spent ₦185,000" with no period | Could be read as live or all-time | Label "Spending recorded · October". Use "Income received" (not "Income") so scheduled income is not implied | Pending |
| 7 | "Plan & Save — Use proven frameworks" | "Proven" is an unsupported claim | "Use popular budgeting frameworks that fit your life." | Pending |
| 8 | Tiny grey text on the phone (greeting sub-line, nav labels) | Small and low-contrast at phone size | Minimum 14 px for secondary text in-app, 12 px only for non-essential captions, all at ≥4.5:1 | Pending |
| 9 | Eye icon on balance | Good privacy feature, not in PRD | **Keep.** Remember the choice per user. Default: visible. Notifications are in-app only, so there is nothing to hide on a lock screen (PRD §16 matters again if push is added later) | Pending |

---

## 5. Screen inventory

Priority matches the phases in PRD §25. Each screen must ship with loading, empty, success, validation, and error states.

| # | Screen | Phase | Key content |
| --- | --- | --- | --- |
| 1 | Landing and sign in | 1 | Headline, pillars, **Continue with Google** (invite-only) and **Try the demo**; a friendly "Sheyi is invite-only right now" page for uninvited emails with a link to the demo; Google outage message |
| 1a | Consent and privacy notice | 1 | Shown once at first sign-in: portfolio project in testing, what is stored, that statement files are deleted after reading, how to export or delete, and a required agree button |
| 2 | Progressive onboarding | 1–2 | Currency/timezone, income type (with "I don't have regular income" as a first-class option), priorities, then choose: Enter My Details · Upload My Bank Statement · Quick Money Check-In · Combine Methods; optional budget; optional first goal; every step skippable |
| 3 | Dashboard | 4 | Section 3 |
| 4 | Activity (transactions) | 2 | Search, filters, group by day, edit/recategorise/delete, source badge (Manual / Imported / Check-in), pending-review badge |
| 5 | Add transaction / income | 2 | Bottom sheet on mobile, dialog on desktop; amount first; category; account; date; notes |
| 6 | Accounts | 2 | List with recorded balance, source, last confirmed, freshness badge; add, edit, "confirm balance" action that never creates a transaction, "Can I spend from this account?" control (spendable / locked / goal-only, ADR-016) |
| 7 | Quick Money Check-In | 2 | Shows previous update; enter balances, income, unrecorded expenses, upcoming obligations, savings; overlap warnings; review then save |
| 8 | Plans: budget | 3 | Choose framework (cards with plain explanation of each), custom builder with live total that must equal 100% before activation, per-group planned vs actual vs remaining |
| 9 | Plans: obligations | 3 | Upcoming / due / overdue / paid; "mark paid" with match-existing-transaction check |
| 10 | Goals | 3 | Goal cards, progress, remaining, required contribution, add contribution, overfunded and overdue states |
| 11 | Statement import | 4 | Choose account → upload → processing status → **review table** (approve, exclude, change category, duplicate flags) → confirm; error and "format not supported yet" states |
| 12 | Ask Sheyi | 5 | Suggested-question chips, question box, answer card with "data used" footer, limitation notes, graceful unsupported-question message listing what can be asked |
| 13 | Affordability | 5 | Amount input, optional description/category, result with the three labels, inputs used, assumptions, data warnings |
| 14 | Monthly Chapter | 6 | Title, reason, income, spending, categories, budget vs actual, savings, one focus for next month, completeness note, history list |
| 15 | Settings | 1/7 | Profile, in-app notification toggles (per type), data export (shows "Preparing…" then "Ready to download"), delete account (re-sign in with Google), hide balances |
| 16 | ~~Admin (operational)~~ | — | Dropped for the MVP (ADR-018). Operations use platform logs and GitHub Actions failure emails |
| 17 | Demo experience | 7 | Persistent "sample data only" banner, **Reset the demo** and **Sign in with Google** actions, sample-statement picker instead of file upload, disabled export and deletion with a short explanation, "The demo is busy" state |
| 18 | Waking-up state | 4 | A calm, reusable component for worker-backed screens: "Waking up the server… this can take up to a minute", with a progress indicator and a way to leave and come back |

### 5.1 Ask Sheyi screen specifics
Because answers are deterministic (ADR-014), the screen must set honest expectations:
- Empty state shows **suggested questions** as tappable chips drawn from the supported intents (spending this month, biggest category, remaining in a category budget, "Can I afford ₦…?", "When will I reach ₦… if I save ₦… monthly?", goal progress, upcoming obligations).
- If a question isn't understood: "I can't answer that one yet. Here's what I can help with:" plus the chips. Never invent an answer.
- Every answer card ends with **"Based on: {records used} · as of {date}"** and lists assumptions and missing data.
- No chat-bubble personality theatre. Calm answer cards.

### 5.2 Monthly Chapter screen specifics
- Hero: the title and a one-line reason built from real numbers ("Because you confirmed ₦60,000 toward your laptop goal").
- Early snapshot label when data is thin.
- Titles are text-first. If character illustrations exist, they are optional extras. **Richard: do you have artwork for the 15 titles?** If not, use one clean icon per title from the icon set.
- Never show a title that implies failure.
- "Updated records, refresh your Chapter" banner when a late edit changes a closed month.

---

## 6. Navigation and responsive layout

| Breakpoint | Layout |
| --- | --- |
| Mobile (< 640 px) | Single column, bottom nav (5 items), centred **+** action, bottom sheets for forms |
| Tablet (640–1023 px) | Single or two-column cards, bottom nav or compact rail |
| Desktop (≥ 1024 px) | Left sidebar nav, max content width ~1200 px, dashboard in a 12-column grid (hero and income/spending span the top, breakdown and budget side by side, goals and obligations below), dialogs instead of sheets |

The mockup is mobile-first. Design and build mobile first; desktop must be fully usable, not a stretched phone.

---

## 7. State design

| State | Treatment |
| --- | --- |
| New user, no data | Welcome card, 3 clear first actions, "Your dashboard fills in as you add information". **No sample figures shown as real** |
| Partial data | Show what is known; a single "Add X to see Y" prompt per missing item |
| Stale balances | Freshness badge ("Out of date · 41 days") with text and icon; hero shows "Recorded balances (some are out of date)" instead of a total |
| No income | Neutral wording; spending and budget still work; no nagging |
| Irregular income | Budget uses confirmed income only; copy explains "planned around money you've received" |
| Overdue obligation | Top-of-dashboard calm banner with action, never red alarm styling alone |
| Import failure | Specific message (unsupported format, scanned PDF needs OCR, duplicate file), what to try next, no data lost |
| Over budget | "Over by ₦X" with icon and text. Neutral tone |
| Offline / error | Clear message, retry, preserved form input |

---

## 8. Data visualisation rules
- The donut is allowed for category spending, **maximum 6 slices**; the rest group into "Others".
- Always show label + percentage + amount in the legend. Colour is never the only identifier.
- White 2 px separators between slices. Provide "View as table".
- Use the chart-strong palette in `DESIGN.md`.
- Budget progress uses a bar with text status ("On track", "Close to limit", "Over budget") plus an icon.
- No decorative 3D, gradients on data, or animation longer than 300 ms. Respect `prefers-reduced-motion`.

---

## 9. Accessibility (summary; full rules in `DESIGN.md` and `00_Claude_Rules.md` Rule 11)
- WCAG 2.2 AA as the floor.
- Semantic HTML, labelled inputs, keyboard operable, visible focus, focus trapped in dialogs and sheets, Escape closes.
- Touch targets at least 44 × 44 px.
- Money is announced clearly to screen readers ("two hundred and ten thousand naira") via a proper label, not the symbol alone.
- Colour never the sole signal (budget status, freshness, errors, chart slices).
- Respect `prefers-reduced-motion` and user text-size settings.

---

## 10. Assets and decisions needed from Richard

| # | Need | Why |
| --- | --- | --- |
| 1 | Logo files (SVG): full, mark-only, white version | Cannot be reliably extracted from the flattened graphic |
| 2 | Original design file (Figma or similar), if any | To confirm exact colours, fonts, spacing; this brief uses values sampled from the image |
| 3 | Confirm the typeface used in the graphic | The brief proposes the closest open-source match |
| 4 | Approve or change each row in section 4 | Blocks the dashboard build |
| 5 | Character artwork for Monthly Chapter titles | Otherwise icons are used |
| 6 | App icon and favicon | Derived from the mark |
| 7 | Dark mode: wanted for MVP? | The graphic shows light only. Recommended: light only for MVP |

---

## 11. Do and don't

| Do | Don't |
| --- | --- |
| Lead with the user's recorded reality | Show impressive sample numbers |
| Label estimated and stale data | Present balances as live |
| Use icons plus words for every status | Use colour alone |
| Keep one primary action per screen | Stack competing calls to action |
| Celebrate real, confirmed progress | Predict achievements that haven't happened |
| Let users skip anything in onboarding | Force income, tithe, or bank details |
| Use calm, neutral wording about overspending | Use red alarm styling or shaming copy |
