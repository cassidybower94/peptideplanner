# 🧬 Peptide Planner · Cass & Mike

Personal peptide protocol dashboard. Single-file web app — no build step, no dependencies.

## What it does
- Daily dose schedule for Cassidy and Mike with exact tick counts
- Tap to check off doses — tracks completion with localStorage
- 7-day completion graph + timestamped log history
- Weekly view, full protocol table, Sunday prep checklist, ANLV reorder pricing

## Stack
- Pure HTML/CSS/JS — one file (`index.html`)
- Deployed on Vercel, auto-deploys on push to main

## Updating the protocol
All dose data lives at the top of the `<script>` block in `index.html`.

| What changed | Where to edit |
|---|---|
| Dose amount or tick count | `WEEKDAY`, `ALT`, `SAT_C/M`, `SUN_C/M` arrays |
| Add/remove a peptide | Same arrays above + `PROTO` table at bottom |
| Cycle dates (Pinealon, MOTS-c, MT2) | `PIN_START`, `PIN_END`, `MOTS_START`, `MT2_LOAD_DAYS` constants |
| Sunday prep notes | `initSunday()` function |
| Reorder pricing | `initPricing()` function |

## Protocol dates
Dates are no longer typed into the page. Change them in the app under **Settings -> Reconfigure Protocol**
(start date, MT2 / Pinealon / MOTS-c days, and an optional Retatrutide titration restart) and every screen follows.
The default start date is in `getProtocolConfig()` in `index.html`.

## Keeping the database awake
The app syncs through a free Supabase project, and free projects pause themselves after about a week of no activity.
`.github/workflows/keepalive.yml` makes one harmless request to it every day so it never pauses. It can also be run
by hand from the repo's **Actions** tab (Keep Supabase awake -> Run workflow).
If the job ever fails, GitHub emails you: the project is paused, so open the Supabase dashboard and click **Restore project**.
Note: GitHub switches off scheduled jobs in a *public* repo after 60 days with no commits. Any push turns it back on.
