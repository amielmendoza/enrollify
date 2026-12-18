# Enrollify Buyer Demo Tour — Design

**Date:** 2026-12-03
**Owner:** Product (for sales to prospective school buyers)

## Intent & why

Create a buyer-facing "video" that shows the full value of the Enrollify
multi-tenant K-12 enrollment system to prospective schools purchasing it.
Because a narrated MP4 can't be rendered directly here, the deliverable is
an **interactive, auto-playing product tour**: a single polished HTML page
built from **real screenshots of the running application**, with captions
that frame each feature as a buyer benefit. It plays in any browser and can
be screen-recorded into an MP4 if a literal video file is needed later.

## Goals

- Show the *actual running product*, not mockups — authenticity sells.
- Cover the comprehensive feature set across all five roles.
- Lead with a benefit-oriented narrative a non-technical buyer follows.
- Be self-running (auto-advance) with manual controls (play/pause, prev/next, jump).
- Be a single shareable artifact that also records cleanly to video.

## Non-goals

- Voiceover audio / background music (no audio tooling here).
- A downloadable .mp4 produced by me (buyer can screen-record the tour).
- Editing production data or changing app behavior — capture only.

## Anti-goals (would make this a failure)

- Screens that look empty or broken (bad demo data on screen).
- A recreation that a buyer could mistake for the real thing but isn't.
- A flat screenshot dump with no story or benefit framing.

## Constraints

- App must run locally: SQL Server (running), `dotnet run` API (auto-migrates +
  seeds), `ng serve` frontend. Capture via a browser.
- Screenshots become published asset files alongside the HTML artifact.
- Seeded logins (verified in `ApplicationDbContextSeed.cs`):
  - Admin `admin@mshs.edu.ph` / `Admin123!`
  - Registrar `registrar@mshs.edu.ph` / `Registrar123!`
  - Parent `pedro.delacruz@example.com` / `Parent123!` (multi-child: Juan + Jose)
  - Student `maria.garcia@mshs.edu.ph` / `Student123!`
  - SuperAdmin `super@enrollify.app` / `SuperAdmin123!`
  - 2nd school `qcshs` (admin `admin@qcshs.edu.ph` / `Admin123!`) for multi-tenant

## Approaches considered

- **A — Real-app capture tour (CHOSEN).** Run the app, capture real screens of
  every feature, assemble into an auto-playing HTML tour. Most convincing for
  buyers; costs the time to run the app and walk every screen. App is ready
  (SQL up, seed automatic), so feasible.
- **B — Recreated screens.** Rebuild each screen in HTML from design tokens.
  Faster, fully controllable, but a recreation — rejected: undercuts "this is
  the real system," the whole point of a sales asset.
- **C — Hybrid.** Real for headline flows, recreated elsewhere. Rejected: mixed
  fidelity looks inconsistent and still carries B's authenticity risk.

## Tour narrative (capture sequence)

Ordered as a buyer story, grouped into chapters:

1. **The front door (public, no login)**
   - Public school directory (`/tenants`)
   - Branded per-school apply landing (`/mshs/apply`)
   - Online application wizard — the multi-step parent-facing flow
   - Anonymous application-status lookup (`/mshs/status`)
2. **Running the office (Admin / Registrar)**
   - Dashboard (KPIs / overview)
   - Admissions pipeline (review incoming applications)
   - Students module (list → student detail)
   - Enrollment wizard + enrollment detail showing the
     Draft→Submitted→Assessed→Approved→Paid→Enrolled workflow
   - Cashiering / payments, then printables: COR, assessment slip, official
     receipt, SOA
3. **Compliance & reporting**
   - Enrollment register, collections journal
   - DepEd reports: LIS worklist, quick count, SF1 register (+ a print view)
4. **Families (Parent & Student portals)**
   - Parent multi-child dashboard → child enrollment / payments / profile
   - Student self-service: my-enrollment, my-payments, my-profile
5. **One platform, many schools (SuperAdmin)**
   - SuperAdmin tenant management across `mshs` + `qcshs`
   - Settings / configurable workflow (the per-tenant flexibility story)

Exact screen count flexes with what the seed data shows well; thin screens are
dropped rather than shown empty.

## The tour artifact (what the buyer sees)

- Single HTML Artifact, full-bleed screenshot per slide + a caption panel:
  chapter label, feature name, one benefit line.
- Title slide (product name + tagline) and closing slide (value recap + CTA).
- Auto-advance (~5–6s/slide) with: play/pause, prev/next, slide dots / chapter
  jump, keyboard arrows, progress bar. Starts paused-friendly and loops.
- Chrome styled with the app's "Enrollment Folder" brand tokens so the frame
  matches the product. Works light/dark, responsive, records cleanly to MP4.

## Builder's remaining latitude (my calls, flagged)

- Capture viewport: 1440×900 desktop (clean, record-friendly). *My call.*
- Which browser to drive (built-in pane vs Chrome): whichever reliably captures
  localhost. *My call.*
- Final per-slide benefit copy: drafted by me from feature intent. *My call.*
- Screenshots stored as artifact asset files; originals kept in scratchpad. *My call.*
- If a seeded screen looks thin, I add a touch of demo data via the UI (not DB
  surgery) or drop that slide. *My call.*
