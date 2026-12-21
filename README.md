# Open Loops

A minimal, offline-first Progressive Web App (PWA) for offloading and tracking open decisions, tasks, and lingering mental loops—with zero clutter, no due dates, and no nudges.

## Features

- **Visual Progress Loops:** Counter-clockwise elliptical SVG rings fill toward `100%` as you make progress. Closing a loop animates it shut and moves it to the Archive (with an Undo toast).
- **Phone-Style Folders & Drag-to-Group:** Keep standalone loops alongside folder tiles on the home screen. Each folder shows a 2×2 mini preview and count. Long-press (~0.3s) on mobile or drag on desktop to drop one loop onto another to create a folder, or drop it into an existing folder.
- **Cold-to-Warm Importance Dots:** Rate loops from 1–5 with clear color-coded dots ranging from cool blue (`1`) to deep orange (`5`).
- **Voice Capture:** Tap the **Mic** button to add a loop using the browser's Web Speech API (defaults to standalone so capture stays instant).
- **Senior-Friendly & Accessible:** High-contrast typography, roomy cards, clear labels, and straightforward tap targets—including a folder selector inside the Edit modal as an alternative to dragging.
- **Offline-First & Private:** All data is stored locally in your browser via `localStorage` (`open_loops_v2`). There is no backend, no account required, and nothing is sent to a server.
- **Portable Backups:** Export and import your loops and folders as validated JSON from the **Archive** drawer.

## Using & Installing

1. Open the GitHub Pages URL in Chrome (Android) or Safari (iOS).
2. Use **"Add to Home Screen"** / **"Install App"** to install it as a standalone PWA.
3. Anyone who visits the URL gets their own isolated, private copy of the app on their device.

## Project Structure

- `index.html` — Single-file app containing the UI, styles, SVG graphics, voice capture, drag-to-group logic, and `localStorage` persistence.
- `manifest.json` — PWA metadata (name, colors, display mode, start URL).
- `sw.js` — Service worker for offline caching (`cache-first` strategy).
- `icon.svg` — Scalable vector app icon.

## Updating & Cache Versioning

Because `sw.js` caches core assets for offline use, whenever you update `index.html`:

1. Bump `CACHE_NAME` on line 1 of `sw.js` (e.g., `open-loops-v3` → `open-loops-v4`).
2. Commit both changes to `main`.
3. Installed PWAs will automatically fetch the fresh cache on the next reopen/refresh without affecting saved `localStorage` data.

## Notes

- **Voice input** uses the Web Speech API, which may require an internet connection depending on your browser and installed language packs.
- **Rollbacks:** If you ever revert to an earlier release tag (e.g., `v1.0`), remember to bump `CACHE_NAME` *forward* in `sw.js` so installed phones refresh immediately.
