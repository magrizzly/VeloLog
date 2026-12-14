# AGENTS.md — AI Agent Handover Guide (VeloLog)

This file provides a concise technical handover for any AI agent working on **VeloLog**, a mobile-first stationary bike workout tracker and Circadian Sleep Coaching Progressive Web App (PWA).

---

## 1. Current Repository State
- **Branch**: `main` (PR #1 `feature/circadian-sleep-coaching` has been merged; old feature branches pruned).
- **Hosting**: GitHub Pages serving from `main` (`/ (root)`) with custom domain `velolog.magrizzly.co.uk` (`CNAME`) and `.nojekyll`.
- **Tests**: `node test/circadian-sleep.test.js` passes (`20/20` tests).

---

## 2. Architecture & Key Files
Zero-build-step static site (vanilla HTML5, CSS3, ES6+ JavaScript) backed by Supabase PostgreSQL via CDN (`@supabase/supabase-js` v2).

| File | Responsibility |
| :--- | :--- |
| `index.html` | Single-page app shell, bottom tab bar (Record, Stats, Recent, Sleep), modals, and CDN script tags. |
| `manifest.json` | PWA manifest (`standalone`, portrait, maskable icons). |
| `public/js/app.js` | Workout form, stats & averages, recent workouts list, Settings modal, Supabase client/status/paused detection, and offline `localStorage` queue/sync. |
| `public/js/sleep.js` | Circadian Sleep Coaching tab, Shift-and-Expand algorithm, daily cue checklist, clinical protocol modals, and sleep offline sync. Exports pure functions for Node tests. |
| `public/styles/site.css` | Core dark-theme, mobile-first styles and safe-area insets. |
| `public/styles/sleep.css` | Circadian Sleep Coaching UI and modal `.open` styles. |
| `supabase_schema.sql` | PostgreSQL schema (`workouts`, `sleep_profiles`, `circadian_habit_logs`, `sleep_logs`), indexes, and anonymous RLS policies. |
| `test/circadian-sleep.test.js` | Standalone Node test suite for time math, cue windows, consolidation rules, and the rolling 3-day shift engine. |
| `.github/copilot-instructions.md` | Repo conventions and PR checklist. |

---

## 3. Critical Invariants & Gotchas
1. **No Build Tooling**: Do not introduce `package.json`, bundlers, or npm dependencies unless explicitly requested by the owner.
2. **GitHub Pages Paths**: Keep all asset references relative (`./public/...`, `./manifest.json`) and preserve `.nojekyll` and `CNAME`.
3. **Dual Environment in `public/js/sleep.js`**: `sleep.js` runs in the browser via `<script>` and in Node via `require('../public/js/sleep.js')` in `test/circadian-sleep.test.js`. Keep pure algorithm exports intact and guarded for both environments.
4. **Offline-First Persistence**: Writes to workouts, sleep logs, sleep profiles, and circadian habits must persist to `localStorage` and queue/sync gracefully when Supabase is unconfigured, offline, or paused.
5. **UI Modals**: Sleep modals rely on the `.open` CSS class to toggle visibility.
6. **Schema Sync**: Any changes to Supabase tables or columns must be reflected in both `supabase_schema.sql` and `README.md`.

---

## 4. Verification Commands
Run from the repository root:

```powershell
# Run Circadian Sleep Coaching unit tests (Node)
node test/circadian-sleep.test.js

# Serve locally for manual/browser verification
npx serve .
# or
python -m http.server 8000
```
