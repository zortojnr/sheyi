# Sheyi — Build Log

| Field | Value |
| --- | --- |
| Purpose | The memory of the project. Every session ends with an entry here, written to this file by the coding agent (`00_Claude_Rules.md` Rule 9) |
| Read by | Every session, before any code (Rule 3) |
| Merge conflicts | Keep every entry from both sides; remove only the conflict marker lines (Rule 14) |

A gap in this log is treated as if the session never happened.

---

## How to write an entry

1. Copy the template below, fill in every field, and add the entry **immediately above the `APPEND NEW ENTRIES ABOVE THIS LINE` marker at the bottom of the file**.
2. Use the next session number. Never renumber or edit an earlier entry. If something earlier was wrong, say so in the new entry.
3. Paste **real** command output in the proof section, not summaries. If something couldn't be verified, say so and say what Richard must check by hand.
4. Answer the four gate questions with specific reasoning, not "yes" or "none".
5. Update `08_Feature_Tracker.md` in the same commit.

### Entry template

```markdown
## Session N — <short title>

| Field | Value |
| --- | --- |
| Date | YYYY-MM-DD |
| Phase | <1–7 and name> |
| Features | F-xxx, F-xxx |
| Branch | feature/<name> |
| PR | <URL or "not yet opened"> |
| Status at end | In review / Blocked / Abandoned |

### What was built
<Plain description. What now works that didn't before.>

### Files changed
- `path/to/file` — <what and why>

### Migrations
- `<migration name>` — <what it changes> / "none"

### Gate answers (Rule 4)
1. **Secure?** <Who must not access this, and how it was checked>
2. **Efficient?** <Simpler approach considered; dependencies added: none or listed>
3. **Regressions?** <Specific existing code that could break, and how it was checked>
4. **Tests?** <Exact cases that prove it works and fails correctly>

### Proof (Rule 5)
```
<real terminal output: type-check, lint, test run, 401 on no auth, cross-user denial, etc.>
```
Manual or visual check: <what was clicked through and observed>

### Decisions made
- <decision> — ADR-xxx logged / "none"

### Flagged for Richard (not fixed, per Rule 1)
- <thing noticed but out of scope>

### Deviations from the docs
- <any, with reason> / "none"

### Richard must verify manually
- <anything that couldn't be verified here> / "nothing"

### Next session
<Suggested next feature and why>
```

---

## Entries

## Session 0 — Documentation baseline

| Field | Value |
| --- | --- |
| Date | 2026-11-28 |
| Phase | Pre-build (documentation) |
| Features | none (no code written) |
| Branch | n/a |
| PR | n/a |
| Status at end | Docs drafted; awaiting Richard's approval of open decisions |

### What was built
The Sheyi documentation set was drafted from `01_PRD.md` (v1.0, 30 Oct 2026). No application code exists yet.

| Document | State |
| --- | --- |
| `00_Claude_Rules.md` | Written (v1.0). 17 rules, in the TutorAfrika format |
| `CLAUDE.md` | Written. Points the coding agent at the rules file |
| `01_PRD.md` | Converted from the Word original. Content unchanged |
| `02_TRD.md` | Drafted. Stack marked PROPOSED |
| `03_Framework_v3.md` | Drafted. Thresholds and affordability rules marked PROPOSED |
| `04_AppFlow.md` | Drafted. 19 journeys |
| `05_UIUX_Brief.md` | Drafted from the brand graphic. 9 decisions pending |
| `DESIGN.md` | Drafted. Colours sampled from the graphic, to be confirmed |
| `06_Infrastructure_Guide.md` | Drafted. Approving it approves D-01 (the stack). Costs checked 28 Nov 2026 |
| `07_Build_Log.md` | This file |
| `08_Feature_Tracker.md` | Written. 50 features, 11 decisions |
| `architecture_decisions.md` | ADR-001 to ADR-017, all Proposed except ADR-014 |

Not yet written: `00_Claude_Code_Build_Script.md` (written session by session as features are built), `09_PreLaunch_Checklist.md`, `10_UIUX_Redesign_Build_Script.md`, `implementation_plan.md`, `security_audit.md`, `solo_workflow_safety_net.md`, `privacy-policy.md`, `terms-and-conditions.md`.

### Files changed
None in code. Documentation only.

### Migrations
none

### Gate answers (Rule 4)
Not applicable. No code was written.

### Proof (Rule 5)
Cross-reference audit run on the documents: every file name referenced was checked against the files that exist. Missing references at the time: `04_AppFlow`, `06_Infrastructure_Guide`, `07_Build_Log`, `08_Feature_Tracker`, `00_Claude_Code_Build_Script`. Since then `04_AppFlow`, `06_Infrastructure_Guide`, `07_Build_Log`, and `08_Feature_Tracker` have been written.

### Decisions made
- **ADR-014:** Anthropic API will not be used (cost). Ask Sheyi uses templates by default, with an optional provider that only rephrases computed results, behind a number guard.

### Flagged for Richard (not fixed, per Rule 1)
- PRD §6.3 and §9 disagree on where debt repayment belongs (ADR-015 proposes a mapping).
- PRD §27 still lists auth, hosting, and the AI provider as undecided; the TRD and ADR-014 now propose answers. The PRD was left unedited.
- The brand graphic conflicts with the PRD in nine places (`05_UIUX_Brief.md` §4).
- Brand colours were sampled from a flattened image and must be confirmed against the original design file.

### Deviations from the docs
none

### Richard must verify manually
- Approve or change decisions D-01 to D-10 in `08_Feature_Tracker.md` §4.
- Supply SVG logo files and confirm the typeface.
- Test that the chosen font renders the ₦ sign.
- Supply real statements (CSV or PDF) from the banks you want supported first.

### Next session
Phase 1, Foundation, starting with F-101 (project scaffold) **after D-01 (stack approval)**. Per Rule 12, the coding agent first reports a phase plan for all eight Phase 1 features.

## Session 0.1 — Scope and hosting decision (portfolio, about 20 users, $0)

| Field | Value |
| --- | --- |
| Date | 2026-11-28 |
| Phase | Pre-build (documentation) |
| Features | none (no code written) |
| Branch | n/a |
| PR | n/a |
| Status at end | Docs updated; awaiting Richard's answers to D-02 to D-15 |

### What was built
Richard confirmed Sheyi is a **personal portfolio project** with about 20 invited testers plus a public synthetic-data demo, hosted for free, using "Variant 1" (thin worker on Render). The documentation was updated to match.

| Document | Change |
| --- | --- |
| `02_TRD.md` | v1.1. Stack now Vercel Hobby, Render free worker, Neon Free, R2, Auth.js Google-only. New sections for invite-only sign-in, demo mode, signed worker requests, jobs table, retention, free-tier limits, env vars, risks |
| `06_Infrastructure_Guide.md` | v2.0. Fully rewritten for the new stack, with setup steps, roles, backups, runbooks, and a 13-item done list |
| `architecture_decisions.md` | ADR-018 to ADR-025 added; ADR-001, 005, 006, 013 marked amended or superseded |
| `04_AppFlow.md` | J1 rewritten (invite-only), J2 consent step, J9 file deleted after parsing, J16 lazy generation, J17 in-app only, J18 export and deletion changes, J19 dropped, J20 demo mode added |
| `05_UIUX_Brief.md` | Landing and sign-in, consent screen, demo experience, and waking-up state added; admin screen dropped |
| `00_Claude_Rules.md` | v1.1. Rules 6, 7, 17 updated; Rule 18 (free-tier discipline) added |
| `08_Feature_Tracker.md` | F-109, F-710, F-711 added; F-703 dropped; features revised; decisions D-12 to D-15 added; 53 features, 1 dropped |

### Files changed
Documentation only.

### Migrations
none

### Gate answers (Rule 4)
Not applicable. No code was written.

### Proof (Rule 5)
Cross-checks run after editing: no remaining references to Railway, pg-boss, Resend, VAPID, or `job_runs` in the TRD (only a note that they were removed); feature rows counted (53, with one Dropped); decision IDs D-01 to D-15 present in the tracker. **Not verified:** Vercel Hobby's current function time limit, Neon and Render region lists, and whether Neon allows the three database roles. These are D-12, D-13, and D-14.

### Decisions made
- **ADR-018 and ADR-019 accepted** (owner decisions): portfolio scope with demo plus invite-only beta; Vercel plus Render free plus Neon plus R2.
- **ADR-020 to ADR-025 proposed:** on-demand jobs table instead of pg-boss; Google-only sign-in with invite list; disposable demo sandboxes; delete statement files right after parsing; signed worker requests; pooled connections with transaction-scoped RLS settings.

### Flagged for Richard (not fixed, per Rule 1)
- **Deviations from the PRD:** the operational admin view is dropped for the MVP; reminders are in-app only (no email or push); the PRD's "legal review before public release" is replaced by "quick legal advice before inviting testers". PRD §27 still lists auth, hosting, and AI provider as undecided. The PRD itself was left unedited.
- Statement import is CSV first; PDF for one bank only if Richard supplies real statements (D-04).
- Vercel Hobby is non-commercial. Adding payments or ads would require Vercel Pro.
- Free tiers can suspend: Neon stops compute when its monthly limit is hit; Render's worker sleeps after 15 idle minutes.
- Still unresolved from Session 0: D-02 (debt repayment mapping), D-03 (nine UI decisions), D-06 (title thresholds), D-07 and D-08 (typeface and SVG logo).

### Deviations from the docs
Two ADRs (001 and 005) were changed from Proposed to Accepted-and-amended or Superseded, as a result of the owner's decision.

### Richard must verify manually
- Create the accounts listed in `06_Infrastructure_Guide.md` §3 and turn on two-factor.
- Confirm Neon lets you create `sheyi_app` (NOBYPASSRLS) and `sheyi_backup` (BYPASSRLS) (D-14).
- Confirm the Vercel Hobby function time limit (D-12) and the regions (D-13).
- Get quick legal advice before inviting the first tester (D-15).

### Next session
Phase 1, Foundation. Per Rule 12, the coding agent first reports a plan for all nine Phase 1 features (F-101 to F-109), then starts F-101 (monorepo scaffold). **F-102 must pass the pooled-connection isolation test (ADR-025) before anything else builds on the database.**

## Session 0.2 — Defaults accepted; build script started

| Field | Value |
| --- | --- |
| Date | 2026-11-28 |
| Phase | Pre-build (documentation) |
| Features | none (no code written) |
| Branch | n/a |
| PR | n/a |
| Status at end | Ready for Session 1 once Richard has created the GitHub repo |

### What was built
Richard replied "accept defaults" to the open decisions. They were recorded, and the living build script was started.

| Item | Change |
| --- | --- |
| `00_Claude_Code_Build_Script.md` | Created (v0.1). Session mechanics, the session starter prompt, the Phase 1 plan for Rule 12, and full instructions for Session 1 (F-101 scaffold and CI) and Session 2 (F-102 database, RLS wrapper, pooled-connection isolation test) |
| `08_Feature_Tracker.md` | D-02, D-03, D-04, D-05, D-06, D-07, D-10 marked Accepted; F-101 and F-102 marked Planned |
| `architecture_decisions.md` | ADR-015 and ADR-017 Accepted; ADR-026 added (database-generated UUIDs) |
| `02_TRD.md` | Id wording updated to `gen_random_uuid()`; decisions 4, 5, 6 marked Accepted |
| `03_Framework_v3.md` | The "PROPOSED" rules are now the rules to implement (debt repayment mapping, tithe as an expense category, affordability rules, Chapter title thresholds) |
| `05_UIUX_Brief.md` | The nine section 4 recommendations marked Accepted |
| `04_AppFlow.md` | Section 7 retitled as accepted flow defaults |

### Files changed
Documentation only.

### Migrations
none

### Gate answers (Rule 4)
Not applicable. No code was written.

### Proof (Rule 5)
Tracker checked after edits: only F-101 and F-102 are Planned; 50 features Not started, 1 Dropped, 53 in total.

### Decisions made
- **How "accept defaults" was applied:** to every item marked PROPOSED in the Framework and to D-02 to D-07 and D-10. **ADR-016 (account liquidity class) and ADR-020 to ADR-025 stay Proposed** until the session that proves each one (ADR-025 in Session 2; ADR-020 and ADR-024 in Session 6; ADR-016 in F-203).
- **ADR-026:** ids are `uuid` with `gen_random_uuid()` instead of UUID v7, to avoid a new dependency (Rule 6).

### Flagged for Richard (not fixed, per Rule 1)
- **Still open:** D-08 (SVG logo), D-09 (AI provider, stays `none`), D-11 (parked), D-12 (Vercel Hobby function time limit), D-13 (regions), D-14 (Neon role creation), D-15 (legal advice before the first tester).
- D-07 is accepted only subject to the ₦ glyph test in Session 4.
- D-04: PDF import is unscheduled. Only CSV will be built.

### Deviations from the docs
none

### Richard must verify manually
- Create the GitHub repo, protect `main`, copy the docs into `/docs`, and put `CLAUDE.md` at the repo root.
- Create the Neon project before Session 2 and keep the pooled and direct connection strings private.

### Next session
Session 1 (F-101 scaffold and CI). The coding agent first reports the Phase 1 plan (Rule 12) and the four gate answers (Rule 4), then builds.

## Session 0.3 — Logo received

| Field | Value |
| --- | --- |
| Date | 2026-11-28 |
| Phase | Pre-build (documentation and assets) |
| Features | none (no code written) |
| Status at end | D-08 resolved for the MVP |

### What was built
Richard supplied the Sheyi logo as a transparent PNG and said the remaining open decisions can be handled later.
- Derived assets in `assets/brand/`: full lockup (colour and white), wordmark (colour and white), mark (colour and white), `sheyi-icon-512.png`, `apple-touch-icon.png`, `favicon-32.png`. Checked visually on light and dark backgrounds.
- `DESIGN.md`: new §1.1a with the official logo colours (`#0C904C`, `#045438`, `#003C30`, `#0C844C`) and contrast notes, and §11 logo asset rules.
- `05_UIUX_Brief.md`, `08_Feature_Tracker.md` (D-08), and `00_Claude_Code_Build_Script.md` (Session 4 preconditions) updated.

### Flagged for Richard (not fixed, per Rule 1)
- The logo tagline green (`#0C844C`) is 4.2:1 on the page background, so it must not be used as small text outside the logo.
- The UI palette in `DESIGN.md` §1.1 was sampled from the marketing graphic and differs slightly from the logo greens. Session 4 decides whether to align them.
- Raster logo only. An SVG is optional later.

### Still open, deferred by Richard to later
D-09 (AI provider, stays `none`), D-11 (parked), D-12 (Vercel Hobby function time limit), D-13 (regions), D-14 (Neon role creation, tested in Session 2), D-15 (legal advice, needed before the first tester is invited).

### Next session
Session 1 (F-101) when Richard is ready.

## Session 0.4 — Build tool switched to Codex

| Field | Value |
| --- | --- |
| Date | 2026-11-28 |
| Phase | Pre-build (documentation) |
| Features | none (no code written) |
| Status at end | Docs are tool-neutral; Codex setup notes added |

### What was built
Richard decided to build with Codex (OpenAI) for now instead of Claude Code.
- `AGENTS.md` created at the repo root (about 2.4 KB). Codex reads this file; it summarises the non-negotiables and points to `docs/00_Claude_Rules.md`. It is short on purpose because Codex truncates combined instruction files at its size limit (32 KiB by default).
- The docs now say "the coding agent" instead of "Claude Code". File names are unchanged (`00_Claude_Rules.md`, `00_Claude_Code_Build_Script.md`) to avoid breaking references.
- `00_Claude_Rules.md` v1.2: Rule 13 rewritten so a UI design skill is used only if one is installed and the tool can load it; otherwise `DESIGN.md` and the UI brief govern.
- `00_Claude_Code_Build_Script.md` v0.2: new starter prompt and section 2.1 with Codex running notes (instruction check, fresh session per build session, cautious approvals, what the sandbox may block, running blocked commands yourself and pasting real output, secrets).
- `CLAUDE.md` kept, so switching tools later needs no doc changes.

### Flagged for Richard (not fixed, per Rule 1)
- **Not verified:** how Codex's sandbox handles package installs, pushes, the GitHub CLI, and Docker. Session 2 needs Docker (Testcontainers and PgBouncer), so expect to run some commands in your own terminal and paste the output.
- The Codex size limit for instruction files was checked; behaviour of other settings was not.

### Next session
Session 1 (F-101), run in Codex with the starter prompt in the build script.

<!-- APPEND NEW ENTRIES ABOVE THIS LINE -->
