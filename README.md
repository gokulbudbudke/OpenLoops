# OpenLoops

A minimal, offline-first Progressive Web App (PWA) for tracking open loops—decisions, tasks, and lingering mental items—with optional Supabase cloud sync and zero nudges or due dates.

## What You Can Do

- **Visual Progress Loops:** Counter-clockwise elliptical SVG rings fill toward completion; closing a loop animates it into the **Archive** with an **Undo** toast.
- **Folders & Drag-to-Group:** Mix phone-style folder tiles (with 2×2 mini previews) and standalone loops on a compact 2-column grid. Long-press on touch or drag on desktop to group loops or move them into folders.
- **Importance & Theme:** Rate loops 1–5 with cold-to-warm dots and switch between light and dark modes.
- **Voice Capture:** Add loops quickly via the browser's Web Speech API (**Mic**).
- **Local-First & Portable:** Reads and writes `localStorage` (`open_loops_v2`) first so daily use stays instant offline, with **Export JSON** / **Import JSON** in the Archive drawer.
- **Optional Cloud Sync:** Sign in with email/password via Supabase Auth and use **Sync Now (Push & Merge)** to sync `loops` and `folders` across devices. Deletions are queued locally (`open_loops_pending_deletes_v1`) and propagated on sync so removed items don't resurrect.
- **Agent API (Optional):** Per-user `ol_live_...` token generation for `/functions/v1/api` is hidden by default (`ol_show_agent_api`) for everyday users.

## Repository Layout

- `index.html` — Self-contained PWA UI, SVG loops, drag-to-group, `localStorage` persistence, and Supabase Auth/sync client.
- `manifest.json` — PWA metadata and install configuration.
- `sw.js` — Service worker for offline caching.
- `icon.svg` — Scalable app icon.
- `supabase/functions/api/index.ts` — Optional reference/deployment location for the Supabase Edge Function (hosted in Supabase with `PROJECT_URL` and `SERVICE_ROLE_KEY` secrets).

## Hosting & Updates (GitHub Pages)

1. Serve the root files over HTTPS via GitHub Pages and install from Chrome/Safari (**Add to Home Screen** / **Install app**).
2. Configure Supabase **Authentication → URL Configuration** (`Site URL` and `Redirect URLs`) to match your GitHub Pages URL.
3. Whenever you update `index.html`, bump `CACHE_NAME` in `sw.js` and commit so installed PWAs pick up the new build.
