# Sheyi — DESIGN.md (tokens and components)

| Field | Value |
| --- | --- |
| Version | 1.0 |
| Status | Draft for approval |
| Derived from | `Sheyi__Better_Financial_Futures.png` (colours sampled from the image) and `05_UIUX_Brief.md` |
| Stack | Tailwind CSS + shadcn/ui (Radix), Next.js, TypeScript |

**Important:** colour values below were sampled from a flattened raster image. They are accurate to within a few shades and are the best available until the original design file or brand guide is supplied. If Richard provides exact brand hex values, update this file and nothing else needs to change, because components use tokens, never raw hex.

---

## 1. Colour tokens

### 1.1 Brand

| Token | Hex | Source | Use |
| --- | --- | --- | --- |
| `--brand-600` | `#187C58` | Logo mark (light half) | Primary brand green, links on light surfaces (with care, see contrast), progress fills, active icons |
| `--brand-700` | `#0F6B4B` | Derived, darker | Text links and small green text on white (6.5:1) |
| `--brand-800` | `#0C5C48` | Logo mark (dark half) | Pressed states, strong accents |
| `--brand-900` | `#043C3C` | CTA button | Primary buttons, deep teal surfaces |
| `--brand-hero` | `#0C4444` | Phone hero card | Hero balance card background |
| `--brand-tagline` | `#246854` | Tagline | Descriptor text on warm surfaces (5.9:1) |

### 1.1a Logo colours (official, sampled from the supplied logo PNG)

| Token | Hex | Where in the logo | Contrast note |
| --- | --- | --- | --- |
| `--logo-green` | `#0C904C` | Upper leaf of the mark | 4.1:1 on white. Graphic use only |
| `--logo-green-deep` | `#045438` | Lower leaf shading | Graphic use only |
| `--logo-wordmark` | `#003C30` | "Sheyi" wordmark | 12.4:1 on white |
| `--logo-tagline` | `#0C844C` | "Your Financial Growth Partner" | 4.8:1 on white, but **4.2:1 on the page background (`#F2F1F1`)**. Fine inside the logo; **do not use this colour for small text elsewhere** |

The UI tokens in 1.1 were sampled from the marketing graphic before the logo arrived. They sit in the same green family but are not identical. **Session 4 (F-105) decides whether `--brand-600` should equal `--logo-green`/`--logo-tagline`** and records the result here. Until then, the logo files are never recoloured to match the UI; the UI is adjusted to the logo.

### 1.2 Ink (text)

| Token | Hex | Use |
| --- | --- | --- |
| `--ink-900` | `#08141F` | Headlines, key figures (16.5:1 on page background) |
| `--ink-700` | `#444C58` | Body text, secondary headings (8.7:1 on white) |
| `--ink-500` | `#5F6E76` | Muted text, captions, inactive nav (5.3:1 on white, 4.7:1 on page background) |
| `--ink-300` | `#A8B0B8` | **Decorative only** (dividers, disabled hints). Never for text; 2.2:1 fails |
| `--on-brand` | `#FFFFFF` | Text on brand-900 (12.2:1) and brand-hero (10.9:1) |

### 1.3 Surfaces

| Token | Hex | Use |
| --- | --- | --- |
| `--surface-page` | `#F2F1F1` | App background (warm off-white) |
| `--surface-card` | `#FDFDFD` | Cards, sheets |
| `--surface-raised` | `#FFFFFF` | Dialogs, popovers, phone frame |
| `--tint-brand` | `#ECF4EC` | Chapter card, positive info panels |
| `--tint-brand-icon` | `#D4F5E1` | Icon circle on brand tint |

### 1.4 Feature tile tints (icon backgrounds)

| Token | Hex | Used for |
| --- | --- | --- |
| `--tile-green` | `#D4ECD8` | Track & Analyse, income, positive |
| `--tile-lavender` | `#E4D8F8` | Plan & Save, goals |
| `--tile-blue` | `#D0E0F8` | Ask Sheyi, calculations |
| `--tile-peach` | `#FCDCC8` | Grow, progress, trends |

Icon strokes on tiles use a darker shade of the same hue (≥ 3:1 against the tile): green `#187C58`, lavender `#6D4AD0`, blue `#2F5FC4`, peach `#C2540A`.

### 1.5 Semantic (proposed; not shown in the graphic)

| Token | Background | Text/Icon | Use |
| --- | --- | --- | --- |
| `--success` | `#ECF4EC` | `#0F6B4B` | Saved, on track, goal reached |
| `--warning` | `#FFF4D6` | `#8A5A00` (5.9:1 on white) | Close to limit, aging balance, caution |
| `--danger` | `#FEE4E2` | `#B42318` (6.6:1 on white) | Errors, over budget, stale and overdue |
| `--info` | `#D0E0F8` | `#1E3A8A` | Neutral notices |

Over-budget and stale states use **danger tones softly**: icon + text + tinted panel, never a bare red number.

### 1.6 Chart palette

Sampled from the graphic (marketing use, decorative):
`#5C84D8` blue · `#977FE5` purple · `#FEB905` gold · `#43AA81` green · `#FC9173` salmon · `#69BDB6` teal.
Several of these are below 3:1 against white (gold 1.7, teal 2.2, salmon 2.2, green 2.9).

**In-app chart colours (use these):** each is ≥ 3:1 against white.

| Order | Token | Hex | Contrast on white |
| --- | --- | --- | --- |
| 1 | `--chart-1` | `#4F74C9` | 4.5 |
| 2 | `--chart-2` | `#D9573A` | 3.9 |
| 3 | `--chart-3` | `#B87F00` | 3.5 |
| 4 | `--chart-4` | `#2A8562` | 4.5 |
| 5 | `--chart-5` | `#7A5FD0` | 4.8 |
| 6 | `--chart-6` | `#2F8E86` | 3.9 |
| Other | `--chart-other` | `#8A949B` | 3.1 |

Rules: max 6 slices plus "Others"; 2 px white separators; every slice labelled with text and percentage; "View as table" always available.

---

## 2. Contrast reference (measured)

| Pair | Ratio | Passes AA text |
| --- | --- | --- |
| White on `#043C3C` | 12.2 | Yes |
| White on `#0C4444` | 10.9 | Yes |
| `#187C58` on white | 5.2 | Yes |
| `#187C58` on `#F2F1F1` | 4.6 | Yes (barely; prefer `--brand-700` for small text) |
| `#246854` on `#F2F1F1` | 5.9 | Yes |
| `#444C58` on white | 8.7 | Yes |
| `#5F6E76` on white | 5.3 | Yes |
| `#5F6E76` on `#F2F1F1` | 4.7 | Yes |
| `#5F6E76` on `#ECF4EC` | 4.7 | Yes |
| `#A8B0B8` on white | 2.2 | **No: decorative only** |

Run an automated contrast check in CI (axe-core) on every built page.

---

## 3. Typography

### 3.1 Typeface — PROPOSED
The graphic uses a heavy geometric humanist sans. The closest widely available open-source match is **Plus Jakarta Sans** (variable, via `next/font`). **Richard to confirm the original typeface.**

| Role | Font |
| --- | --- |
| UI and headings | Plus Jakarta Sans (400, 500, 600, 700, 800) |
| Fallback | `Inter, ui-sans-serif, system-ui, sans-serif` |
| Marketing script accent | A handwritten script (e.g. Caveat). **Landing page only, never in the app** |

### 3.2 Naira sign check (blocking)
Before approval, verify the chosen font renders **₦ (U+20A6)** correctly at all weights. If it does not, either swap the numerals font (Inter supports ₦) or subset and self-host a font that does. A missing ₦ falling back to a different font mid-number looks broken and erodes trust. Add a visual test that renders `₦1,234,567.89` in each weight.

### 3.3 Scale

| Token | Size / line height | Weight | Use |
| --- | --- | --- | --- |
| `display` | 40 / 44 | 800 | Landing headline |
| `h1` | 28 / 34 | 700 | Screen titles |
| `h2` | 22 / 28 | 700 | Section titles |
| `h3` | 18 / 24 | 600 | Card titles |
| `body` | 16 / 24 | 400 | Default |
| `body-sm` | 14 / 20 | 400 | Secondary text, minimum for in-app secondary text |
| `caption` | 12 / 16 | 500 | Non-essential labels only |
| `money-xl` | 32 / 36 | 700 | Hero balance |
| `money-lg` | 20 / 24 | 600 | Card figures |
| `money-md` | 16 / 24 | 600 | List amounts |

Money always uses **tabular figures** (`font-variant-numeric: tabular-nums`) so columns align. Headlines are tight-tracked; do not letter-space body text. `PLAN / TRACK / GROW` style small-caps eyebrow text uses 12 px, 0.18em tracking, uppercase, `--ink-700`.

### 3.4 Money formatting
- One shared formatter. Format: `₦1,234,567.89`. No decimals on whole-naira figures in dense UI (`₦420,000`), decimals shown in transaction detail and edit views.
- Negative: `−₦5,000` with a true minus sign and the word "over" or "owed" where context needs it. Never parentheses, never red-only.
- Screen-reader label: "four hundred and twenty thousand naira". Provide `aria-label` on the amount element.
- Hidden balances render as `₦ ••••••` and an accessible name "Balance hidden".

---

## 4. Spacing, radius, elevation

| Token | Value |
| --- | --- |
| Spacing scale | 4 · 8 · 12 · 16 · 20 · 24 · 32 · 40 · 48 · 64 |
| Page padding | 16 (mobile), 24 (tablet), 32 (desktop) |
| Card padding | 16–20 |
| `radius-sm` | 8 (inputs, chips) |
| `radius-md` | 14 (icon tiles) |
| `radius-lg` | 20 (cards, hero) |
| `radius-pill` | 999 (buttons, badges) |
| Shadow card | `0 1px 2px rgba(8,20,31,.04), 0 4px 16px rgba(8,20,31,.06)` |
| Shadow sheet | `0 -8px 32px rgba(8,20,31,.16)` |
| Min touch target | 44 × 44 px |

---

## 5. Components

### 5.1 Buttons
| Variant | Style |
| --- | --- |
| Primary | `--brand-900` bg, white text, pill, 52 px tall on mobile, trailing arrow icon where it advances a flow (e.g. "Continue →") |
| Secondary | White bg, 1.5 px `--brand-900` border, `--brand-900` text |
| Tertiary / link | `--brand-700` text, underline on hover/focus |
| Destructive | `--danger` text on white with icon; confirm in a dialog |
| Disabled | Reduced opacity **and** `aria-disabled`; do not rely on colour only |

One primary button per screen. States: default, hover, pressed (`--brand-800`), focus, loading (spinner + label retained), disabled.

### 5.2 Hero balance card
Background `--brand-hero`, white text, `radius-lg`, label "Total balance (estimated)" at `body-sm`, figure at `money-xl`, eye toggle (44 px target, `aria-pressed`), **freshness line** beneath ("Estimated from your records · updated 3 days ago") at `body-sm` with 80% white opacity (verify ≥ 4.5:1). When any counted balance is stale, replace the label with "Recorded balances" and add a "Some are out of date" badge.

### 5.3 Stat card (Income received / Spending recorded)
White card, two columns with a divider, label `body-sm` `--ink-500`, figure `money-lg` `--ink-900`, period shown in the card heading.

### 5.4 Spending breakdown
Donut (stroke width 18% of diameter, centre empty or showing the total) with an adjacent legend: dot + category name + percentage + amount. Legend rows are buttons that open that category's transactions. "View as table" toggle switches to an accessible `<table>`.

### 5.5 Chapter card
`--tint-brand` background, `--tint-brand-icon` circle with a bulb/sparkle icon, eyebrow ("Your October Chapter"), title in `h3` `--brand-hero`, one supporting line `body-sm`, chevron. Entire card is one link. Pre-generation variant: "Ready on 1 November".

### 5.6 List row (transaction / obligation)
48–64 px tall, leading category icon on a pastel tile, title and secondary line, trailing amount (`money-md`, tabular), source badge (Manual / Imported / Check-in), pending-review badge where applicable. Swipe actions are an enhancement; the same actions must exist in a visible menu.

### 5.7 Feature tile
Pastel rounded square (`radius-md`, 56 px) with a 24 px stroke icon in the darker hue, title `h3`, description `body-sm`.

### 5.8 Inputs
Visible label above the field (never placeholder-only), 48 px tall, `radius-sm`, 1.5 px border `#8A949B` (3.1:1) → `--brand-600` on focus with the focus ring. Error state: danger border + icon + message text below, linked via `aria-describedby`. Money inputs: numeric keyboard (`inputmode="decimal"`), `₦` prefix, parse to kobo on blur, no floating point.

### 5.9 Chips (suggested questions, filters)
Pill, 40 px tall, white with 1 px border, selected state filled `--brand-900` with a check icon.

### 5.10 Badges (status)
Always icon + text.

| Status | Icon | Text | Tone |
| --- | --- | --- | --- |
| On track | check-circle | On track | success |
| Close to limit | alert-triangle | Close to limit | warning |
| Over budget | alert-circle | Over budget | danger (soft) |
| Fresh balance | check | Updated {n} days ago | success |
| Aging balance | clock | Updated {n} days ago | warning |
| Stale balance | alert-triangle | Out of date · {n} days | danger (soft) |
| Pending review | eye | Needs review | info |
| Possible duplicate | copy | Possible duplicate | warning |

### 5.11 Progress bar
8–10 px tall, `radius-pill`, track `#E3E8E6`, fill `--brand-600`. Always accompanied by a text value ("30% · ₦90,000 of ₦300,000"). Overfunded goals show 100% fill plus "₦X over target".

### 5.12 Navigation
- **Mobile bottom nav:** Home, Activity, Plans, Goals, More. 64 px tall plus safe-area inset. Active item: filled icon, `--brand-700` label, 3 px indicator. Inactive: `--ink-500`. Labels always visible. A centred **+** floating action opens "Add expense / Add income / Quick Check-in / Import statement".
- **Desktop sidebar:** logo, same items plus Ask Sheyi, Accounts, Imports, Chapters, Settings. Collapsible, keyboard operable, `aria-current="page"` on the active item.

### 5.13 Bottom sheet / dialog
Sheet on mobile (drag handle, close button, focus trapped, Escape and backdrop close, return focus to trigger). Dialog on desktop. Both: labelled by title, scroll inside the container, never nested.

### 5.14 Banners and toasts
Inline banners for persistent states (stale data, import failure, needs recalculation). Toasts for transient success only, 5 s minimum, pause on hover/focus, dismissible, announced via `aria-live="polite"`.

### 5.15 Empty states
Small illustration or icon tile, one sentence of purpose, one primary action. Example: "No spending recorded yet. Add your first expense or upload a statement."

### 5.16 Import review table
Sticky header, row checkboxes, inline category select, per-row flags (duplicate, ambiguous date, possible transfer), "Exclude" per row, bulk approve, counts summary ("42 to review · 3 duplicates · 1 excluded"). On mobile it becomes a stacked card list with the same controls.

---

## 6. Iconography
- **Lucide** icons (already available with shadcn/ui), 24 px, 1.75 px stroke, rounded caps.
- No emoji as icons. No filled/outline mixing except nav active state.
- Decorative icons `aria-hidden`; meaningful icons have text or `aria-label`.

---

## 7. Motion
- Durations: 120 ms (micro), 200 ms (sheets, cards), max 300 ms.
- Easing: standard ease-out for entering, ease-in for leaving.
- Respect `prefers-reduced-motion`: replace transitions with instant state changes and disable chart draw animations.
- No looping animations on financial figures.

---

## 8. Accessibility checklist (per component)
- Keyboard: Tab order follows visual order; all controls reachable; no keyboard traps except intentional focus traps in dialogs and sheets.
- Focus ring: 2 px `--brand-700` ring with 2 px white offset on light surfaces, white ring on dark surfaces. Never remove outlines.
- Names: every control has an accessible name; icon-only buttons get `aria-label`.
- Status: never colour alone (see 5.10).
- Forms: labels, descriptions, error association, preserved input on error.
- Live regions for async results (import progress, Ask Sheyi answers).
- Zoom: usable at 200% and with 320 px width, no horizontal scroll for core flows.
- Tables have headers and captions; charts have a table alternative.
- Target size 44 px.

---

## 9. Implementation (Tailwind + CSS variables)

```css
:root {
  --brand-600:#187C58; --brand-700:#0F6B4B; --brand-800:#0C5C48;
  --brand-900:#043C3C; --brand-hero:#0C4444; --brand-tagline:#246854;
  --ink-900:#08141F; --ink-700:#444C58; --ink-500:#5F6E76; --ink-300:#A8B0B8;
  --surface-page:#F2F1F1; --surface-card:#FDFDFD; --surface-raised:#FFFFFF;
  --tint-brand:#ECF4EC; --tint-brand-icon:#D4F5E1;
  --tile-green:#D4ECD8; --tile-lavender:#E4D8F8; --tile-blue:#D0E0F8; --tile-peach:#FCDCC8;
  --success-bg:#ECF4EC; --success-fg:#0F6B4B;
  --warning-bg:#FFF4D6; --warning-fg:#8A5A00;
  --danger-bg:#FEE4E2;  --danger-fg:#B42318;
  --info-bg:#D0E0F8;    --info-fg:#1E3A8A;
  --chart-1:#4F74C9; --chart-2:#D9573A; --chart-3:#B87F00; --chart-4:#2A8562;
  --chart-5:#7A5FD0; --chart-6:#2F8E86; --chart-other:#8A949B;
  --radius-sm:8px; --radius-md:14px; --radius-lg:20px;
}
```

```ts
// tailwind.config.ts (excerpt)
extend: {
  colors: {
    brand: { 600:'var(--brand-600)', 700:'var(--brand-700)', 800:'var(--brand-800)', 900:'var(--brand-900)', hero:'var(--brand-hero)' },
    ink:   { 900:'var(--ink-900)', 700:'var(--ink-700)', 500:'var(--ink-500)' },
    surface:{ page:'var(--surface-page)', card:'var(--surface-card)' },
  },
  borderRadius: { sm:'var(--radius-sm)', md:'var(--radius-md)', lg:'var(--radius-lg)' },
}
```

Components read tokens only. A lint rule flags raw hex values in component files.

---

## 10. Out of scope for MVP
- Dark mode (the graphic shows light only; revisit after launch)
- Custom illustrations for all 15 Chapter titles (icons first)
- Marketing site styling beyond reusing these tokens

---

## 11. Logo assets

Supplied by Richard as a transparent PNG (2075 × 758). Derived files live in `assets/brand/` (copy to `docs/assets/brand/` in the repo; Session 4 copies what the app needs into `apps/web/public/brand/`).

| File | Use |
| --- | --- |
| `sheyi-logo-full.png` | Original lockup (mark, wordmark, tagline) on light surfaces: landing page, sign-in, consent screen, README |
| `sheyi-logo-full-white.png` | Same lockup, one colour (white), on `--brand-hero` or `--brand-900` surfaces |
| `sheyi-wordmark.png` / `-white.png` | Wordmark without the tagline |
| `sheyi-mark.png` / `-white.png` | The leaf "S" alone: app header, small spaces, loading states |
| `sheyi-icon-512.png`, `apple-touch-icon.png`, `favicon-32.png` | Icons made from the mark |

Rules:
1. In-app headers use the **mark plus wordmark without the tagline**. The tagline appears only in the full lockup.
2. Minimum sizes: full lockup 160 px wide; mark 24 px tall; below 24 px use the favicon.
3. Clear space around the logo equals the height of the leaf's thinnest gap, never less than 12 px.
4. Never recolour, stretch, add effects, or place the colour logo on a coloured background. Use the white version on dark green.
5. Use `alt="Sheyi"` on the logo when it is the only brand text on the page, and `alt=""` when the name is already in adjacent text.
6. These are raster files. Use them at no more than their natural size; the full lockup is about 2000 px wide, enough for a 1000 px display at 2x. An SVG version is optional later and would let the logo scale without limits.

---

## 12. Open items
1. Confirm exact brand hex values and typeface (the logo colours in 1.1a are now the reference)
2. Run the ₦ glyph test on the chosen font
3. Optional: a vector (SVG) version of the logo
