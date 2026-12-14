<!--
Copilot / AI agent instructions for the VeloLog repository.
Updated: 2026-12-14
Purpose: Give immediate, actionable guidance so an AI coding agent can be productive editing this static web project.
-->

# VeloLog — AI agent instructions

Summary
- VeloLog is a mobile-first, zero-build-step Progressive Web App (PWA) for stationary bike workout tracking and Circadian Sleep Coaching.
- The entrypoint is `index.html` at the repo root, paired with `manifest.json`, `.nojekyll`, and `CNAME` (`velolog.magrizzly.co.uk`) for GitHub Pages hosting.
- Static assets live under `public/`:
  - `public/js/app.js`: Workout logging, stats, recent workouts, settings modal, Supabase initialization/status detection, and offline-first `localStorage` sync queue.
  - `public/js/sleep.js`: Circadian Sleep Coaching module, Shift-and-Expand algorithm, daily cue checklist, clinical protocol modals, and sleep offline sync (also exports pure functions for Node testing).
  - `public/styles/site.css` and `public/styles/sleep.css`: Dark-theme, mobile-first styles.
  - `public/*.png`: Favicon, header logo, and PWA icons (`icon-192.png`, `icon-512.png`).

What you can safely change
- Update `index.html`, `public/js/*.js`, and `public/styles/*.css` directly. There is no build step, bundler, or `package.json`.
- If you modify database tables or RLS policies, keep `supabase_schema.sql` and `README.md` in sync.

Project conventions and patterns
- Zero-dependency vanilla HTML5, CSS3, and JavaScript. Avoid introducing a package manager or build system unless requested.
- Keep relative asset paths (`./public/...`, `./manifest.json`) working from the repo root for GitHub Pages.
- Preserve offline-first behavior: writes should persist locally in `localStorage` and queue for Supabase sync when offline or paused.
- Preserve dual browser + CommonJS/Node compatibility in `public/js/sleep.js` so `test/circadian-sleep.test.js` can import and test pure algorithm functions directly.

Developer workflows & testing
- Run the automated Circadian Sleep Coaching test suite with Node:
  ```powershell
  node test/circadian-sleep.test.js
  ```
- Preview locally with any static server from the repo root:
  ```powershell
  npx serve .
  # or
  python -m http.server 8000
  ```

Integration points & external dependencies
- **Supabase (PostgreSQL)**: Loaded via `@supabase/supabase-js` CDN in `index.html`. Credentials are configured in-app via the Settings modal (`localStorage`) or via `DEFAULT_SUPABASE_URL` / `DEFAULT_SUPABASE_ANON_KEY` in `public/js/app.js`.
- Schema is defined in `supabase_schema.sql` (`workouts`, `sleep_profiles`, `circadian_habit_logs`, `sleep_logs`) with anonymous RLS policies.

PR checklist
- Short summary of changes and motivation (files changed).
- Confirm `index.html` remains at repo root and newly-added links use `./public/...`.
- Run `node test/circadian-sleep.test.js` and ensure all tests pass when modifying sleep logic.
- Avoid adding `package.json` or build tooling without the owner's explicit approval.
