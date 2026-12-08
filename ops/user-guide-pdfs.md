# User guide PDFs — admin and receptionist, parent, student

**Date:** 2026-11-22 · **Updated:** 2026-11-29 · **Environment:** local demo stack only

Three step-by-step PDF guides for the people who use JTrax, built from real
screenshots with numbered markers. They follow the SP2 report's walkthrough
section by section, and a script regenerates them when the screens change.

## What this covers

The guides live in `JTrax/user-guides/` at the workspace root. **That folder is
not in any git repo**, like `jtrax-screenshots/`, so it is only backed up along
with the workspace.

| PDF | Report section | Pages |
|---|---|---|
| `JTrax - Admin and Receptionist Console Guide.pdf` | 5.8 | 34 (A4 landscape) |
| `JTrax - Parent Portal Guide.pdf` | 5.9 | 10 (A4 portrait, phone screens) |
| `JTrax - Student Portal Guide.pdf` | 5.10 | 9 (A4 portrait, phone screens) |

Each page is one task: a screenshot with orange numbered markers, the same
numbers as plain-language steps, and an optional "Good to know" tip. Pages are
grouped under the report's subsection names, such as 5.8.4 "Creating a class
session and checking students in". That way a reader of the report and a user
of the guide meet the same words.

**Why they match the report.** On 2026-11-29 the user asked for the guides to
be "the same" as `Report/JTrax_SP2_Report.pdf`. They were restructured to follow
Sections 5.8–5.10 and now cover its figures. Two were left out, and are only
described in text:

- Figure 5–11: the payment email.
- Figures 5–29, 5–30 and 5–41: imported Chess-Results standings. A real import
  would put real children's names in the guide.

## Steps

1. Start the three servers from `.claude/launch.json`:
   - `backend-guides`: on a deleted `/tmp/jtrax-guides.db`, with the seed and
     the fictional roster.
   - `web`: on port 3000.
   - `admin-guides`: on port 3002. It sets `NEXT_PUBLIC_PORTAL_URL`, so the
     tournament page shows its link and QR code instead of a "not configured"
     warning.
2. In `user-guides/`, run `node tools/setup-data.mjs`. Do it between 06:30 and
   21:45 Bangkok time.
3. Run `pnpm run capture`, then `pnpm run build`. Page previews land in
   `build/preview/` for checking.

## Gotchas

- **The admin capture does real work, and runs first.** It registers Nara
  Jones under Sandy and records her payment. It checks Kevin and Nara in, moves
  Leo Adams to Intermediate Class, and starts a Penny-versus-Uri game. The
  parent and student guides then show the results. So always capture all three
  on a fresh database. Retaking one admin page only works while its starting
  point still exists.
- **The demo class must be running during the capture.** `setup-data`
  schedules it to start 30 minutes before "now" and run for 2 hours. It also
  checks Daniel Wong in at the class's start, so his check-out is a real early
  departure (Figure 5–19).
- **A course change converts credits using priced packages, not
  `price_per_credit`.** Without a package in both courses, the dialog says "the
  credits move across as they stand" and shows no From/To/Worth lines.
  `setup-data` adds packages for Weekend Class and Intermediate Class.
- **The receptionist's Find a Student box only appears for the Receptionist
  role.** `setup-data` creates `desk@jca.ac.th`.
- **Demo tournament sign-ups belong to a family other than Sandy's.** Otherwise
  her screens show "Register another child". Public entries are saved
  `Approved` ([[every-entry-is-accepted]]), and `source` must be `Staff` or
  `Public`.
- **The LINE conversation is written straight into the local database.** LINE's
  webhook cannot reach a local backend.
- **Gaps between the report and the app:**
  - Announcements go to all parents, chosen classes or chosen parents, not to a
    tournament's participants as the report's 5.8.8 says.
  - The Add Teacher form has no class assignment, although Figure 5–7's caption
    mentions one.
  - The guides follow the app; the report needs those two corrections.
- **Long phone screenshots hide the floating bottom menu.** Admin pages always
  use normal screenshots, because a full-page capture of the console draws the
  side menu across the screen.

## Secrets

None. Demo accounts use the seed's `DevPassword` in
`jtrax-backend/internal/db/seed.go`. `JTRAX_ROSTER_PASSWORD` is set to the same
value in `backend-guides`. The portal address lives only in the local launch
config, never in this vault.

Related: [[every-entry-is-accepted]] · [[public-tournament-registration]] ·
[[a-child-signs-in-with-an-id]] · [[changing-a-childs-course]]

Tags: #ops #docs #guides
