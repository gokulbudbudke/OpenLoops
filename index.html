<!DOCTYPE html>
<html lang="en">
<head>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Open Loops</title>
  <link rel="manifest" href="manifest.json" />
  <meta name="theme-color" content="#F7F7F5" />
  <link rel="icon" href="icon.svg" type="image/svg+xml" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #F7F7F5;
      --surface: #FFFFFF;
      --surface-subtle: #F4F4F5;
      --folder-bg: rgba(244, 244, 245, 0.92);
      --folder-hover: rgba(228, 228, 231, 0.85);
      --folder-border: #D4D4D8;
      --ink: #18181B;
      --muted: #52525B;
      --border: #E4E4E7;
      --input-bg: #FAFAFA;
      --input-border: #D4D4D8;
      --accent: #0F766E;
      --accent-hover: #115E59;
      --accent-soft: #CCFBF1;
      --accent-text: #115E59;
      --track: #E4E4E7;
      --track-mini: #D4D4D8;
      --dot-empty: #E4E4E7;
      --badge-bg: #18181B;
      --badge-ink: #FFFFFF;
      --danger: #B91C1C;
      --drop-bg: #F0FDFA;
      --toast-bg: #18181B;
      --toast-ink: #FFFFFF;
    }

    [data-theme="dark"] {
      --bg: #0E0F12;
      --surface: #181A1F;
      --surface-subtle: #22252C;
      --folder-bg: #1E2128;
      --folder-hover: #262A33;
      --folder-border: #323744;
      --ink: #F4F4F5;
      --muted: #A1A1AA;
      --border: #2C303A;
      --input-bg: #111317;
      --input-border: #343946;
      --accent: #14B8A6;
      --accent-hover: #0D9488;
      --accent-soft: rgba(20, 184, 166, 0.16);
      --accent-text: #5EEAD4;
      --track: #2D323E;
      --track-mini: #363C4A;
      --dot-empty: #323744;
      --badge-bg: #F4F4F5;
      --badge-ink: #111317;
      --danger: #EF4444;
      --drop-bg: #132826;
      --toast-bg: #F4F4F5;
      --toast-ink: #111317;
    }

    html, body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg);
      color: var(--ink);
      -webkit-tap-highlight-color: transparent;
      overscroll-behavior-y: contain;
      transition: background-color 200ms ease, color 200ms ease;
    }

    .compact-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
    }
    @media (min-width: 640px) {
      .compact-grid { gap: 14px; }
    }

    .surface-card { background-color: var(--surface); border-color: var(--border); color: var(--ink); }
    .surface-card:hover { background-color: var(--surface-subtle); }
    .surface-folder { background-color: var(--folder-bg); border-color: var(--folder-border); color: var(--ink); }
    .surface-folder:hover { background-color: var(--folder-hover); }
    .surface-panel { background-color: var(--surface); border-color: var(--border); color: var(--ink); }
    .surface-subtle { background-color: var(--surface-subtle); border-color: var(--border); color: var(--ink); }
    .surface-input { background-color: var(--input-bg); border-color: var(--input-border); color: var(--ink); }
    .surface-input::placeholder { color: var(--muted); }
    .text-primary { color: var(--ink); }
    .text-muted { color: var(--muted); }
    .text-accent { color: var(--accent-text); }
    .badge-solid { background-color: var(--badge-bg); color: var(--badge-ink); }
    .btn-ghost { background-color: var(--surface); border-color: var(--border); color: var(--ink); }
    .btn-ghost:hover { background-color: var(--surface-subtle); }
    .line-clamp-2 {
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .loop-progress-path {
      transition: stroke-dashoffset 450ms cubic-bezier(0.22, 1, 0.36, 1), stroke 250ms ease;
    }

    @keyframes loopClosePop {
      0% { transform: scale(1); opacity: 1; }
      45% { transform: scale(1.04); opacity: 1; }
      100% { transform: scale(0.88); opacity: 0; }
    }
    .loop-closing {
      animation: loopClosePop 420ms cubic-bezier(0.4, 0, 0.2, 1) forwards;
      pointer-events: none;
    }

    @keyframes micPulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(185, 28, 28, 0.35); }
      50% { box-shadow: 0 0 0 10px rgba(185, 28, 28, 0); }
    }
    .mic-listening {
      animation: micPulse 1.4s ease-in-out infinite;
      background-color: #B91C1C !important;
      color: #FFFFFF !important;
      border-color: #B91C1C !important;
    }

    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 12px;
      background: var(--track);
      border-radius: 9999px;
      outline: none;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 30px;
      height: 30px;
      border-radius: 50%;
      background: var(--accent);
      border: 3px solid var(--surface);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.28);
      cursor: pointer;
    }
    input[type="range"]::-moz-range-thumb {
      width: 30px;
      height: 30px;
      border-radius: 50%;
      background: var(--accent);
      border: 3px solid var(--surface);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.28);
      cursor: pointer;
    }

    body.is-dragging-loop {
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }
    .loop-card { touch-action: pan-y; }
    .drag-source-dimmed { opacity: 0.35; transform: scale(0.97); }
    .drag-ghost {
      position: fixed;
      z-index: 100;
      pointer-events: none;
      transform: translate(-50%, -50%) scale(1.04);
      box-shadow: 0 22px 45px rgba(0, 0, 0, 0.3), 0 8px 18px rgba(15, 118, 110, 0.2);
      border-color: var(--accent) !important;
      opacity: 0.96;
      will-change: left, top;
    }
    .drop-target-active {
      border-color: var(--accent) !important;
      box-shadow: 0 0 0 3px rgba(20, 184, 166, 0.35), 0 12px 24px rgba(15, 118, 110, 0.2) !important;
      transform: scale(1.03) !important;
      background-color: var(--drop-bg) !important;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <div id="app" class="w-full max-w-3xl mx-auto px-3 sm:px-6 pt-4 pb-24 flex-1 flex flex-col">
    <header class="mb-4">
      <div class="flex items-center justify-between gap-2 mb-3">
        <div class="min-w-0">
          <h1 class="text-xl sm:text-3xl font-extrabold tracking-tight text-primary">Open Loops</h1>
          <p id="statusSummary" class="text-xs sm:text-sm font-medium text-muted mt-0.5">Loading…</p>
        </div>

        <div class="flex items-center gap-2 shrink-0">
          <button id="btnSyncModal" type="button"
            class="btn-ghost min-h-[42px] px-3 py-2 rounded-2xl border-2 font-semibold text-xs sm:text-sm shadow-sm flex items-center gap-1.5 transition active:scale-[0.97]">
            <span id="syncDot" class="inline-block w-2.5 h-2.5 rounded-full bg-zinc-400"></span>
            <span id="syncBtnLabel">Sync</span>
          </button>

          <button id="btnThemeToggle" type="button" aria-label="Switch to dark mode"
            class="btn-ghost min-h-[42px] px-3 py-2 rounded-2xl border-2 font-semibold text-xs sm:text-sm shadow-sm flex items-center gap-1.5 transition active:scale-[0.97]">
            <svg id="themeIconSun" class="w-4 h-4 hidden" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <circle cx="12" cy="12" r="4"/>
              <path d="M12 2v2"/><path d="M12 20v2"/><path d="m4.93 4.93 1.41 1.41"/><path d="m17.66 17.66 1.41 1.41"/>
              <path d="M2 12h2"/><path d="M20 12h2"/><path d="m6.34 17.66-1.41 1.41"/><path d="m19.07 4.93-1.41 1.41"/>
            </svg>
            <svg id="themeIconMoon" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z"/>
            </svg>
            <span id="themeToggleLabel">Dark</span>
          </button>
        </div>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
        <button id="btnNewLoop" type="button"
          class="min-h-[44px] px-3 py-2 rounded-2xl bg-teal-700 hover:bg-teal-800 active:scale-[0.98] text-white font-semibold text-sm sm:text-base shadow-sm flex items-center justify-center gap-1.5 transition">
          <span class="text-lg leading-none font-bold">+</span>
          <span>New Loop</span>
        </button>

        <button id="btnNewFolder" type="button"
          class="btn-ghost min-h-[44px] px-3 py-2 rounded-2xl active:scale-[0.98] border-2 font-semibold text-sm sm:text-base shadow-sm flex items-center justify-center gap-1.5 transition">
          <span class="text-lg leading-none font-bold">+</span>
          <span>Folder</span>
        </button>

        <button id="btnMic" type="button"
          class="btn-ghost min-h-[44px] px-3 py-2 rounded-2xl active:scale-[0.98] border-2 font-semibold text-sm sm:text-base shadow-sm flex items-center justify-center gap-1.5 transition">
          <svg class="w-4 h-4 sm:w-5 sm:h-5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z"/>
            <path d="M19 10v2a7 7 0 0 1-14 0v-2"/>
            <line x1="12" y1="19" x2="12" y2="22"/>
          </svg>
          <span id="btnMicLabel">Mic</span>
        </button>

        <button id="btnArchive" type="button"
          class="btn-ghost min-h-[44px] px-3 py-2 rounded-2xl active:scale-[0.98] border-2 font-semibold text-sm sm:text-base shadow-sm flex items-center justify-center gap-1.5 transition">
          <span>Archive</span>
          <span id="archiveCountBadge" class="surface-subtle inline-flex items-center justify-center min-w-[22px] h-5 px-1.5 rounded-full text-xs font-bold border">0</span>
        </button>
      </div>
    </header>

    <main class="flex-1">
      <div id="homeGrid" class="compact-grid"></div>
      <div id="emptyState" class="surface-panel hidden text-center py-12 px-5 rounded-3xl border-2 border-dashed mt-3">
        <p class="text-lg font-bold text-primary">All loops are closed</p>
        <p class="text-sm text-muted mt-1.5">Tap <strong>+ New Loop</strong> or <strong>Mic</strong> whenever something opens up.</p>
      </div>
    </main>
  </div>

  <!-- Cloud Sync & Agents Modal -->
  <div id="syncModal" class="hidden fixed inset-0 z-50 flex items-end sm:items-center justify-center bg-black/55 p-0 sm:p-4">
    <div class="surface-panel w-full sm:max-w-lg rounded-t-3xl sm:rounded-3xl shadow-2xl border max-h-[90vh] overflow-y-auto p-5 sm:p-6">
      <div class="flex items-center justify-between gap-3 mb-4">
        <div>
          <h2 class="text-xl sm:text-2xl font-extrabold text-primary">Cloud Sync</h2>
          <p id="accountStatusText" class="text-xs sm:text-sm text-muted mt-0.5">Offline mode (localStorage only)</p>
        </div>
        <button id="btnCloseSyncModal" type="button"
          class="surface-subtle min-h-[40px] px-4 rounded-xl border font-semibold text-sm">
          Close
        </button>
      </div>

      <div id="authSignedOutBox" class="surface-subtle p-4 rounded-2xl border space-y-3">
        <label for="authEmailInput" class="block text-xs font-bold text-muted uppercase tracking-wide">Sign in or Create Account</label>
        <input id="authEmailInput" type="email" placeholder="you@example.com" autocomplete="email"
          class="surface-input w-full min-h-[46px] px-4 rounded-xl border-2 focus:border-teal-600 focus:outline-none text-sm font-medium" />
        <input id="authPasswordInput" type="password" placeholder="Password (min 6 chars)" autocomplete="current-password"
          class="surface-input w-full min-h-[46px] px-4 rounded-xl border-2 focus:border-teal-600 focus:outline-none text-sm font-medium" />
        <div class="grid grid-cols-2 gap-2">
          <button id="btnSignInPassword" type="button"
            class="min-h-[46px] px-4 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-bold text-sm">
            Sign In
          </button>
          <button id="btnSignUpPassword" type="button"
            class="btn-ghost min-h-[46px] px-4 rounded-xl border-2 font-bold text-sm">
            Create Account
          </button>
        </div>
        <p id="authFeedback" class="text-xs text-muted" aria-live="polite"></p>
      </div>

      <div id="authSignedInBox" class="hidden space-y-4">
        <div class="surface-subtle p-4 rounded-2xl border flex items-center justify-between gap-3">
          <div class="min-w-0">
            <p class="text-xs font-bold text-muted uppercase tracking-wide">Signed in as</p>
            <p id="signedInEmail" class="text-sm font-bold text-primary truncate"></p>
            <p id="lastSyncText" class="text-xs text-muted mt-0.5">Not synced yet</p>
          </div>
          <button id="btnSignOut" type="button"
            class="btn-ghost min-h-[40px] px-3 rounded-xl border-2 font-semibold text-xs shrink-0">
            Sign out
          </button>
        </div>

        <button id="btnSyncNow" type="button"
          class="w-full min-h-[48px] rounded-2xl bg-teal-700 hover:bg-teal-800 text-white font-bold text-sm sm:text-base shadow-sm transition">
          Sync Now (Push & Merge)
        </button>

        <!-- Show Agent API Toggle Switch (off by default) -->
        <div class="surface-subtle px-4 py-3 rounded-2xl border flex items-center justify-between gap-3">
          <label for="agentApiToggle" class="text-xs font-bold text-muted uppercase tracking-wide cursor-pointer">Show Agent API</label>
          <input id="agentApiToggle" type="checkbox" role="switch" aria-checked="false"
            class="w-5 h-5 accent-teal-700 cursor-pointer" />
        </div>

        <div id="agentApiPanel" class="hidden surface-subtle p-4 rounded-2xl border space-y-3">
          <div>
            <h3 class="text-sm font-extrabold text-primary">AI Agent Token (<code>ol_live_...</code>)</h3>
            <p class="text-xs text-muted mt-0.5">Scoped only to your loops & folders. Shown once—copy immediately.</p>
          </div>
          <div class="flex flex-col sm:flex-row gap-2">
            <input id="tokenLabelInput" type="text" maxlength="40" placeholder="Label (e.g., Calendar Agent)"
              class="surface-input flex-1 min-h-[44px] px-3.5 rounded-xl border-2 focus:border-teal-600 focus:outline-none text-sm font-medium" />
            <button id="btnMintToken" type="button"
              class="badge-solid min-h-[44px] px-4 rounded-xl font-bold text-sm shrink-0">
              Generate Key
            </button>
          </div>

          <div id="mintedTokenBox" class="hidden p-3 rounded-xl border-2 border-teal-600 space-y-2" style="background-color: var(--accent-soft);">
            <p class="text-xs font-bold text-accent">Copy this key now (won't be shown again):</p>
            <div class="flex items-center gap-2">
              <code id="mintedTokenValue" class="text-xs font-mono break-all flex-1 text-primary"></code>
              <button id="btnCopyToken" type="button"
                class="min-h-[36px] px-3 rounded-lg bg-teal-700 text-white font-bold text-xs shrink-0">
                Copy
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Expanded Folder Overlay -->
  <div id="folderOverlay" class="hidden fixed inset-0 z-40 overflow-y-auto" style="background-color: var(--bg);">
    <div class="w-full max-w-3xl mx-auto px-3 sm:px-6 pt-4 pb-24">
      <div class="flex items-center justify-between gap-2 mb-4">
        <button id="btnFolderBack" type="button"
          class="badge-solid min-h-[46px] px-4 py-2.5 rounded-2xl active:scale-[0.98] font-bold text-sm sm:text-base shadow-sm flex items-center gap-1.5 transition">
          <span aria-hidden="true">←</span>
          <span>Back</span>
        </button>

        <div class="flex items-center gap-2">
          <button id="btnRenameFolder" type="button"
            class="btn-ghost min-h-[44px] px-3.5 py-2 rounded-2xl border-2 font-semibold text-xs sm:text-sm">
            Rename
          </button>
          <button id="btnDeleteFolder" type="button"
            class="min-h-[44px] px-3.5 py-2 rounded-2xl border-2 border-red-400/50 text-red-600 dark:text-red-400 font-semibold text-xs sm:text-sm" style="background-color: var(--surface);">
            Delete
          </button>
        </div>
      </div>

      <div class="surface-panel flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4 p-4 rounded-3xl border shadow-sm">
        <div>
          <h2 id="folderOverlayTitle" class="text-xl sm:text-2xl font-extrabold text-primary">Folder</h2>
          <p id="folderOverlayCount" class="text-sm font-medium text-muted mt-0.5">0 loops</p>
        </div>
        <button id="btnAddLoopInFolder" type="button"
          class="min-h-[44px] px-4 py-2.5 rounded-2xl bg-teal-700 hover:bg-teal-800 active:scale-[0.98] text-white font-semibold text-sm sm:text-base shadow-sm flex items-center justify-center gap-1.5">
          <span class="text-lg leading-none font-bold">+</span>
          <span>Add loop here</span>
        </button>
      </div>

      <div id="folderLoopsGrid" class="compact-grid"></div>

      <div id="folderEmptyState" class="surface-panel hidden text-center py-12 px-5 rounded-3xl border-2 border-dashed mt-3">
        <p class="text-base font-bold text-primary">This folder is empty</p>
        <p class="text-sm text-muted mt-1">Tap <strong>+ Add loop here</strong> to create one inside.</p>
      </div>
    </div>
  </div>

  <!-- Loop Edit / Detail Modal -->
  <div id="loopModal" class="hidden fixed inset-0 z-50 flex items-end sm:items-center justify-center bg-black/55 p-0 sm:p-4">
    <div class="surface-panel w-full sm:max-w-lg rounded-t-3xl sm:rounded-3xl shadow-2xl border max-h-[92vh] overflow-y-auto p-5 sm:p-6">
      <div class="flex items-center justify-between gap-3 mb-3">
        <h2 id="loopModalHeading" class="text-xl sm:text-2xl font-extrabold text-primary">Edit Loop</h2>
        <button id="btnCloseLoopModal" type="button"
          class="surface-subtle min-h-[40px] px-4 rounded-xl border font-semibold text-sm">
          Cancel
        </button>
      </div>

      <div class="flex justify-center my-2">
        <div id="modalSvgPreview" class="w-52 h-24"></div>
      </div>

      <div class="mt-3">
        <label for="loopTitleInput" class="block text-xs font-bold text-muted mb-1.5 uppercase tracking-wide">Loop Title</label>
        <input id="loopTitleInput" type="text" maxlength="80" placeholder="e.g., Pay property tax"
          class="surface-input w-full min-h-[48px] px-4 rounded-2xl border-2 focus:border-teal-600 focus:outline-none text-base font-medium" />
      </div>

      <div class="mt-5">
        <div class="flex items-center justify-between mb-2">
          <label for="loopProgressSlider" class="text-xs font-bold text-muted uppercase tracking-wide">Progress</label>
          <span id="loopProgressLabel" class="text-2xl font-extrabold text-accent">0%</span>
        </div>
        <input id="loopProgressSlider" type="range" min="0" max="100" step="5" value="0" />
        <div class="grid grid-cols-5 gap-2 mt-3">
          <button type="button" data-prog="0" class="prog-preset surface-subtle min-h-[42px] rounded-xl border-2 font-bold text-xs sm:text-sm">0%</button>
          <button type="button" data-prog="25" class="prog-preset surface-subtle min-h-[42px] rounded-xl border-2 font-bold text-xs sm:text-sm">25%</button>
          <button type="button" data-prog="50" class="prog-preset surface-subtle min-h-[42px] rounded-xl border-2 font-bold text-xs sm:text-sm">50%</button>
          <button type="button" data-prog="75" class="prog-preset surface-subtle min-h-[42px] rounded-xl border-2 font-bold text-xs sm:text-sm">75%</button>
          <button type="button" data-prog="100" class="prog-preset surface-subtle min-h-[42px] rounded-xl border-2 border-teal-600 font-bold text-xs sm:text-sm text-accent" style="background-color: var(--accent-soft);">100%</button>
        </div>
      </div>

      <div class="mt-5">
        <span class="block text-xs font-bold text-muted mb-2 uppercase tracking-wide">Importance</span>
        <div id="importancePicker" class="grid grid-cols-5 gap-2"></div>
      </div>

      <div class="mt-5">
        <label for="loopFolderSelect" class="block text-xs font-bold text-muted mb-1.5 uppercase tracking-wide">Folder</label>
        <select id="loopFolderSelect"
          class="surface-input w-full min-h-[48px] px-4 rounded-2xl border-2 focus:border-teal-600 focus:outline-none text-sm font-medium"></select>
      </div>

      <div class="mt-6 flex flex-col gap-2.5">
        <button id="btnSaveLoop" type="button"
          class="w-full min-h-[50px] rounded-2xl bg-teal-700 hover:bg-teal-800 active:scale-[0.98] text-white font-bold text-base shadow-sm transition">
          Save Loop
        </button>

        <div id="existingLoopActions" class="grid grid-cols-2 gap-2.5">
          <button id="btnCloseArchiveLoop" type="button"
            class="badge-solid min-h-[46px] rounded-2xl font-bold text-sm transition">
            Close Loop (100%)
          </button>
          <button id="btnDeleteLoop" type="button"
            class="min-h-[46px] rounded-2xl border-2 border-red-400/50 text-red-600 font-bold text-sm transition" style="background-color: var(--surface);">
            Delete
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Folder Create / Rename Modal -->
  <div id="folderModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-black/55 p-4">
    <div class="surface-panel w-full max-w-md rounded-3xl shadow-2xl border p-6">
      <h2 id="folderModalHeading" class="text-xl sm:text-2xl font-extrabold text-primary mb-4">New Folder</h2>
      <label for="folderNameInput" class="block text-xs font-bold text-muted mb-1.5 uppercase tracking-wide">Folder Name</label>
      <input id="folderNameInput" type="text" maxlength="40" placeholder="e.g., Property Tax"
        class="surface-input w-full min-h-[48px] px-4 rounded-2xl border-2 focus:border-teal-600 focus:outline-none text-base font-medium" />
      <div class="grid grid-cols-2 gap-3 mt-5">
        <button id="btnCancelFolderModal" type="button"
          class="surface-subtle min-h-[46px] rounded-2xl border font-bold text-sm">
          Cancel
        </button>
        <button id="btnSaveFolderModal" type="button"
          class="min-h-[46px] rounded-2xl bg-teal-700 hover:bg-teal-800 text-white font-bold text-sm">
          Save Folder
        </button>
      </div>
    </div>
  </div>

  <!-- Archive & Backup Drawer -->
  <div id="archiveModal" class="hidden fixed inset-0 z-50 flex items-end sm:items-center justify-center bg-black/55 p-0 sm:p-4">
    <div class="surface-panel w-full sm:max-w-lg rounded-t-3xl sm:rounded-3xl shadow-2xl border max-h-[88vh] flex flex-col">
      <div class="flex items-center justify-between gap-3 p-5 border-b" style="border-color: var(--border);">
        <h2 class="text-xl sm:text-2xl font-extrabold text-primary">Archive & Backup</h2>
        <button id="btnCloseArchive" type="button"
          class="surface-subtle min-h-[40px] px-4 rounded-xl border font-semibold text-sm">
          Close
        </button>
      </div>

      <div class="surface-subtle p-4 border-b grid grid-cols-2 gap-3" style="border-color: var(--border);">
        <button id="btnExportJson" type="button"
          class="btn-ghost min-h-[44px] px-4 rounded-2xl border-2 font-semibold text-sm">
          Export JSON
        </button>
        <label class="btn-ghost min-h-[44px] px-4 rounded-2xl border-2 font-semibold text-sm flex items-center justify-center cursor-pointer">
          <span>Import JSON</span>
          <input id="importJsonInput" type="file" accept=".json,application/json" class="hidden" />
        </label>
      </div>

      <div id="archiveList" class="p-4 overflow-y-auto flex-1 space-y-2.5"></div>
    </div>
  </div>

  <!-- Toast -->
  <div id="toast" class="hidden fixed bottom-5 left-1/2 -translate-x-1/2 z-[60] w-[calc(100%-2rem)] max-w-md px-5 py-3.5 rounded-2xl shadow-xl flex items-center justify-between gap-4" style="background-color: var(--toast-bg); color: var(--toast-ink);">
    <span id="toastMessage" class="text-sm sm:text-base font-medium leading-snug"></span>
    <button id="toastUndoBtn" type="button" class="hidden shrink-0 min-h-[38px] px-4 rounded-xl bg-teal-400 text-zinc-950 font-bold text-sm hover:bg-teal-300">
      Undo
    </button>
  </div>

  <script>
    (function () {
      'use strict';

      const STORAGE_KEY = 'open_loops_v2';
      const DELETES_KEY = 'open_loops_pending_deletes_v1';
      const THEME_KEY = 'open_loops_theme';
      const LAST_SYNC_KEY = 'open_loops_last_sync';
      const AGENT_UI_KEY = 'ol_show_agent_api';
      const RACETRACK_PATH = 'M 110 14 L 58 14 A 34 34 0 0 0 58 82 L 162 82 A 34 34 0 0 0 162 14 Z';
      const RACETRACK_LENGTH = 422;
      const UUID_RE = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;

      const SUPABASE_URL = 'https://xiwluvtnwtblkeeexwqf.supabase.co';
      const SUPABASE_PUBLISHABLE_KEY = 'sb_publishable_zNeemj_szng8Vi_vuJ5ZBA_yqZ3VIw2';
      const API_BASE = `${SUPABASE_URL}/functions/v1/api`;

      const sb = (window.supabase && SUPABASE_PUBLISHABLE_KEY !== 'YOUR_PUBLISHABLE_OR_ANON_KEY')
        ? window.supabase.createClient(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY)
        : null;

      let currentUser = null;
      let isSyncing = false;

      const STATE = { loops: [], folders: [] };
      let pendingDeletes = { loops: [], folders: [] };

      let activeFolderId = null;
      let editingLoopId = null;
      let editingLoopImportance = 3;
      let folderModalMode = 'create';
      let lastClosedLoopSnapshot = null;
      let toastTimer = null;

      const IMPORTANCE_COLORS = {
        1: '#2563eb',
        2: '#0ea5e9',
        3: '#fbbf24',
        4: '#fb923c',
        5: '#ea580c'
      };

      function generateId() {
        if (window.crypto && typeof window.crypto.randomUUID === 'function') {
          return window.crypto.randomUUID();
        }
        return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, (c) => {
          const r = (Math.random() * 16) | 0;
          const v = c === 'x' ? r : (r & 0x3) | 0x8;
          return v.toString(16);
        });
      }

      function isUuid(val) {
        return typeof val === 'string' && UUID_RE.test(val);
      }

      function nowIso() {
        return new Date().toISOString();
      }

      function toMs(val) {
        const t = Date.parse(val || 0);
        return Number.isFinite(t) ? t : 0;
      }

      function escapeHtml(str) {
        return String(str || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      function showToast(message, undoCallback = null) {
        const toast = document.getElementById('toast');
        const msgEl = document.getElementById('toastMessage');
        const undoBtn = document.getElementById('toastUndoBtn');
        if (!toast || !msgEl || !undoBtn) return;

        msgEl.textContent = message;
        if (undoCallback) {
          undoBtn.classList.remove('hidden');
          undoBtn.onclick = () => {
            undoCallback();
            toast.classList.add('hidden');
          };
        } else {
          undoBtn.classList.add('hidden');
          undoBtn.onclick = null;
        }

        toast.classList.remove('hidden');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toast.classList.add('hidden');
        }, undoCallback ? 5000 : 3000);
      }

      function loadPendingDeletes() {
        try {
          const raw = localStorage.getItem(DELETES_KEY);
          const parsed = raw ? JSON.parse(raw) : {};
          pendingDeletes = {
            loops: Array.isArray(parsed.loops) ? parsed.loops.filter(isUuid) : [],
            folders: Array.isArray(parsed.folders) ? parsed.folders.filter(isUuid) : []
          };
        } catch {
          pendingDeletes = { loops: [], folders: [] };
        }
      }

      function savePendingDeletes() {
        try {
          localStorage.setItem(DELETES_KEY, JSON.stringify(pendingDeletes));
        } catch (err) {
          console.error('Failed to save pending deletes:', err);
        }
      }

      function queueDelete(type, id) {
        if (!isUuid(id)) return;
        const bucket = type === 'folders' ? pendingDeletes.folders : pendingDeletes.loops;
        if (!bucket.includes(id)) {
          bucket.push(id);
          savePendingDeletes();
        }
      }

      function clearQueuedDelete(type, id) {
        const bucket = type === 'folders' ? pendingDeletes.folders : pendingDeletes.loops;
        const idx = bucket.indexOf(id);
        if (idx !== -1) {
          bucket.splice(idx, 1);
          savePendingDeletes();
        }
      }

      function hasPendingDeletes() {
        return pendingDeletes.loops.length > 0 || pendingDeletes.folders.length > 0;
      }

      function syncAgentApiVisibility() {
        const toggle = document.getElementById('agentApiToggle');
        const panel = document.getElementById('agentApiPanel');
        const tokenBox = document.getElementById('mintedTokenBox');
        const tokenVal = document.getElementById('mintedTokenValue');
        if (!toggle || !panel) return;

        const enabled = localStorage.getItem(AGENT_UI_KEY) === '1';
        toggle.checked = enabled;
        toggle.setAttribute('aria-checked', String(enabled));
        panel.classList.toggle('hidden', !enabled);

        if (!enabled) {
          if (tokenBox) tokenBox.classList.add('hidden');
          if (tokenVal) tokenVal.textContent = '';
        }
      }

      function migrateLegacyIdsToUuid() {
        let changed = false;
        const folderIdMap = new Map();

        STATE.folders = STATE.folders.map((f) => {
          if (isUuid(f.id)) return f;
          changed = true;
          const newId = generateId();
          folderIdMap.set(f.id, newId);
          return { ...f, id: newId, updatedAt: nowIso() };
        });

        STATE.loops = STATE.loops.map((l) => {
          let next = l;
          if (!isUuid(next.id)) {
            changed = true;
            next = { ...next, id: generateId(), updatedAt: nowIso() };
          }
          if (next.folderId) {
            if (folderIdMap.has(next.folderId)) {
              changed = true;
              next = { ...next, folderId: folderIdMap.get(next.folderId), updatedAt: nowIso() };
            } else if (!isUuid(next.folderId)) {
              changed = true;
              next = { ...next, folderId: null, updatedAt: nowIso() };
            }
          }
          return next;
        });

        if (changed) saveState();
      }

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) {
            STATE.loops = [{
              id: generateId(),
              title: 'Start Something',
              importance: 4,
              progress: 0,
              archived: false,
              folderId: null,
              createdAt: nowIso(),
              updatedAt: nowIso()
            }];
            STATE.folders = [];
            saveState();
            return;
          }

          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed)) {
            STATE.loops = parsed.map((l) => ({
              id: l.id || generateId(),
              title: l.title || 'Untitled',
              importance: Math.min(5, Math.max(1, Number(l.importance) || 3)),
              progress: l.progress <= 1 && l.progress > 0 ? Math.round(l.progress * 100) : Math.min(100, Math.max(0, Number(l.progress) || 0)),
              archived: l.archived === true || l.status === 'archived',
              folderId: l.folderId || null,
              createdAt: l.createdAt || nowIso(),
              updatedAt: l.updatedAt || l.createdAt || nowIso()
            }));
            STATE.folders = [];
          } else if (parsed && typeof parsed === 'object') {
            STATE.loops = (Array.isArray(parsed.loops) ? parsed.loops : []).map((l) => ({
              ...l,
              updatedAt: l.updatedAt || l.createdAt || nowIso()
            }));
            STATE.folders = (Array.isArray(parsed.folders) ? parsed.folders : []).map((f) => ({
              ...f,
              updatedAt: f.updatedAt || f.createdAt || nowIso()
            }));
          }
        } catch (err) {
          console.error('Failed to load state:', err);
          STATE.loops = [];
          STATE.folders = [];
        }

        migrateLegacyIdsToUuid();
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify({
            version: 2,
            loops: STATE.loops,
            folders: STATE.folders
          }));
        } catch (err) {
          console.error('Failed to save state:', err);
          showToast('Storage full or unavailable.');
        }
      }

      function updateSyncUi() {
        const dot = document.getElementById('syncDot');
        const label = document.getElementById('syncBtnLabel');
        const accountStatus = document.getElementById('accountStatusText');
        const signedOutBox = document.getElementById('authSignedOutBox');
        const signedInBox = document.getElementById('authSignedInBox');
        const emailEl = document.getElementById('signedInEmail');
        const lastSyncEl = document.getElementById('lastSyncText');

        if (!sb) {
          dot.className = 'inline-block w-2.5 h-2.5 rounded-full bg-amber-500';
          label.textContent = 'Setup';
          accountStatus.textContent = 'Add your SUPABASE_PUBLISHABLE_KEY in index.html to enable sync.';
          signedOutBox.classList.remove('hidden');
          signedInBox.classList.add('hidden');
          return;
        }

        if (currentUser) {
          dot.className = isSyncing
            ? 'inline-block w-2.5 h-2.5 rounded-full bg-amber-400 animate-pulse'
            : hasPendingDeletes()
              ? 'inline-block w-2.5 h-2.5 rounded-full bg-amber-500'
              : 'inline-block w-2.5 h-2.5 rounded-full bg-teal-500';
          label.textContent = isSyncing ? 'Syncing' : hasPendingDeletes() ? 'Pending' : 'Synced';
          accountStatus.textContent = hasPendingDeletes()
            ? 'Deletions queued — tap Sync Now'
            : 'Cloud sync active';
          signedOutBox.classList.add('hidden');
          signedInBox.classList.remove('hidden');
          emailEl.textContent = currentUser.email || currentUser.id;
          const lastSync = localStorage.getItem(LAST_SYNC_KEY);
          lastSyncEl.textContent = lastSync ? `Last sync: ${new Date(lastSync).toLocaleTimeString()}` : 'Not synced yet';
          syncAgentApiVisibility();
        } else {
          dot.className = 'inline-block w-2.5 h-2.5 rounded-full bg-zinc-400';
          label.textContent = 'Sign in';
          accountStatus.textContent = 'Offline mode (localStorage only)';
          signedOutBox.classList.remove('hidden');
          signedInBox.classList.add('hidden');
        }
      }

      async function initAuth() {
        if (!sb) {
          updateSyncUi();
          return;
        }
        const { data } = await sb.auth.getSession();
        currentUser = data.session?.user ?? null;
        updateSyncUi();

        sb.auth.onAuthStateChange((_event, session) => {
          currentUser = session?.user ?? null;
          updateSyncUi();
          if (currentUser) syncWithCloud(true);
        });
      }

      async function handlePasswordAuth(mode) {
        const emailInput = document.getElementById('authEmailInput');
        const passwordInput = document.getElementById('authPasswordInput');
        const feedback = document.getElementById('authFeedback');
        const signInBtn = document.getElementById('btnSignInPassword');
        const signUpBtn = document.getElementById('btnSignUpPassword');

        const email = emailInput.value.trim();
        const password = passwordInput.value;

        if (!sb) {
          feedback.textContent = 'Set SUPABASE_PUBLISHABLE_KEY in index.html first.';
          return;
        }
        if (!email || !password) {
          feedback.textContent = 'Enter both email and password.';
          return;
        }

        signInBtn.disabled = true;
        signUpBtn.disabled = true;
        feedback.textContent = mode === 'signup' ? 'Creating account…' : 'Signing in…';

        try {
          const { data, error } = mode === 'signup'
            ? await sb.auth.signUp({ email, password })
            : await sb.auth.signInWithPassword({ email, password });

          if (error) {
            feedback.textContent = `Error: ${error.message}`;
            return;
          }
          if (!data.session) {
            feedback.textContent = 'Account created. Confirm your email if confirmation is enabled in Supabase.';
            return;
          }

          passwordInput.value = '';
          feedback.textContent = `Signed in as ${data.user.email}`;
          currentUser = data.user;
          updateSyncUi();
          showToast('Signed in');
        } finally {
          signInBtn.disabled = false;
          signUpBtn.disabled = false;
        }
      }

      async function signOut() {
        if (!sb) return;
        await sb.auth.signOut();
        currentUser = null;
        updateSyncUi();
        showToast('Signed out (local loops kept)');
      }

      function mergeByUpdatedAt(localItems, remoteItems, normalizer, deletedIds = []) {
        const deletedSet = new Set(deletedIds);
        const map = new Map();
        for (const item of localItems) {
          if (!deletedSet.has(item.id)) map.set(item.id, item);
        }
        for (const raw of remoteItems) {
          const remote = normalizer(raw);
          if (deletedSet.has(remote.id)) continue;
          const local = map.get(remote.id);
          if (!local || toMs(remote.updatedAt) >= toMs(local.updatedAt)) {
            map.set(remote.id, remote);
          }
        }
        return Array.from(map.values());
      }

      async function syncWithCloud(silent = false) {
        if (!sb || !currentUser || isSyncing) return;
        migrateLegacyIdsToUuid();
        isSyncing = true;
        updateSyncUi();

        try {
          const uid = currentUser.id;

          // 1. Propagate queued deletions first so deleted items do not resurrect on merge
          if (pendingDeletes.loops.length > 0) {
            const { error } = await sb
              .from('loops')
              .delete()
              .eq('user_id', uid)
              .in('id', pendingDeletes.loops);
            if (error) throw error;
            pendingDeletes.loops = [];
            savePendingDeletes();
          }

          if (pendingDeletes.folders.length > 0) {
            const { error } = await sb
              .from('folders')
              .delete()
              .eq('user_id', uid)
              .in('id', pendingDeletes.folders);
            if (error) throw error;
            pendingDeletes.folders = [];
            savePendingDeletes();
          }

          // 2. Pull cloud folders & loops
          const [foldersRes, loopsRes] = await Promise.all([
            sb.from('folders').select('*').eq('user_id', uid),
            sb.from('loops').select('*').eq('user_id', uid)
          ]);
          if (foldersRes.error) throw foldersRes.error;
          if (loopsRes.error) throw loopsRes.error;

          // 3. Merge local + cloud by updatedAt
          STATE.folders = mergeByUpdatedAt(STATE.folders, foldersRes.data || [], (r) => ({
            id: r.id,
            name: r.name,
            createdAt: r.created_at || nowIso(),
            updatedAt: r.updated_at || r.created_at || nowIso()
          }));

          STATE.loops = mergeByUpdatedAt(STATE.loops, loopsRes.data || [], (r) => ({
            id: r.id,
            title: r.title,
            importance: Math.min(5, Math.max(1, Number(r.importance) || 3)),
            progress: Math.min(100, Math.max(0, Number(r.progress) || 0)),
            folderId: r.folder_id || null,
            archived: Boolean(r.archived),
            createdAt: r.created_at || nowIso(),
            updatedAt: r.updated_at || r.created_at || nowIso()
          }));

          // 4. Push merged folders & loops up
          const folderRows = STATE.folders.map((f) => ({
            id: f.id,
            user_id: uid,
            name: f.name,
            created_at: f.createdAt || nowIso(),
            updated_at: f.updatedAt || nowIso()
          }));
          if (folderRows.length > 0) {
            const { error } = await sb.from('folders').upsert(folderRows, { onConflict: 'id' });
            if (error) throw error;
          }

          const loopRows = STATE.loops.map((l) => ({
            id: l.id,
            user_id: uid,
            title: l.title,
            importance: Math.min(5, Math.max(1, Number(l.importance) || 3)),
            progress: Math.min(100, Math.max(0, Number(l.progress) || 0)),
            folder_id: isUuid(l.folderId) ? l.folderId : null,
            archived: Boolean(l.archived),
            created_at: l.createdAt || nowIso(),
            updated_at: l.updatedAt || nowIso()
          }));
          if (loopRows.length > 0) {
            const { error } = await sb.from('loops').upsert(loopRows, { onConflict: 'id' });
            if (error) throw error;
          }

          saveState();
          localStorage.setItem(LAST_SYNC_KEY, nowIso());
          renderAll();
          if (!silent) showToast('Synced with cloud');
        } catch (err) {
          console.error('Sync failed:', err);
          if (!silent) showToast(`Sync error: ${err.message || 'Check connection'}`);
        } finally {
          isSyncing = false;
          updateSyncUi();
        }
      }

      async function mintAgentToken() {
        if (!sb || !currentUser) return;
        const { data } = await sb.auth.getSession();
        const accessToken = data.session?.access_token;
        if (!accessToken) {
          showToast('Session expired—sign in again');
          return;
        }

        const labelInput = document.getElementById('tokenLabelInput');
        const label = (labelInput.value || 'Agent').trim();
        const btn = document.getElementById('btnMintToken');
        btn.disabled = true;
        btn.textContent = 'Generating…';

        try {
          const res = await fetch(`${API_BASE}/tokens`, {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
              Authorization: `Bearer ${accessToken}`
            },
            body: JSON.stringify({ label })
          });
          const payload = await res.json();
          if (!res.ok) throw new Error(payload.error || 'Failed to generate key');

          document.getElementById('mintedTokenValue').textContent = payload.token;
          document.getElementById('mintedTokenBox').classList.remove('hidden');
          showToast('Agent token created');
        } catch (err) {
          showToast(err.message || 'Could not create token');
        } finally {
          btn.disabled = false;
          btn.textContent = 'Generate Key';
        }
      }

      function applyTheme(theme) {
        const isDark = theme === 'dark';
        if (isDark) document.documentElement.setAttribute('data-theme', 'dark');
        else document.documentElement.removeAttribute('data-theme');

        const metaTheme = document.querySelector('meta[name="theme-color"]');
        if (metaTheme) metaTheme.setAttribute('content', isDark ? '#0E0F12' : '#F7F7F5');

        const sun = document.getElementById('themeIconSun');
        const moon = document.getElementById('themeIconMoon');
        const label = document.getElementById('themeToggleLabel');
        const btn = document.getElementById('btnThemeToggle');
        if (sun && moon && label && btn) {
          sun.classList.toggle('hidden', !isDark);
          moon.classList.toggle('hidden', isDark);
          label.textContent = isDark ? 'Light' : 'Dark';
          btn.setAttribute('aria-label', isDark ? 'Switch to light mode' : 'Switch to dark mode');
        }
      }

      function initTheme() {
        let saved = null;
        try { saved = localStorage.getItem(THEME_KEY); } catch {}
        applyTheme(saved === 'dark' ? 'dark' : 'light');
      }

      function toggleTheme() {
        const isDark = document.documentElement.getAttribute('data-theme') === 'dark';
        const next = isDark ? 'light' : 'dark';
        applyTheme(next);
        try { localStorage.setItem(THEME_KEY, next); } catch {}
      }

      function buildEllipticalLoopSvg(progress, isMini = false) {
        const clamped = Math.min(100, Math.max(0, Number(progress) || 0));
        const offset = RACETRACK_LENGTH * (1 - clamped / 100);
        const strokeColor = clamped >= 100 ? '#14B8A6' : 'var(--accent)';
        const trackColor = isMini ? 'var(--track-mini)' : 'var(--track)';
        const strokeWidth = isMini ? 15 : 12;

        return `
          <svg viewBox="0 0 220 96" class="w-full h-auto block" aria-hidden="true">
            <path d="${RACETRACK_PATH}" fill="none" stroke="${trackColor}" stroke-width="${strokeWidth}" stroke-linecap="round" stroke-linejoin="round" />
            <path d="${RACETRACK_PATH}" fill="none" stroke="${strokeColor}" stroke-width="${strokeWidth}" stroke-linecap="round" stroke-linejoin="round"
              stroke-dasharray="${RACETRACK_LENGTH}" stroke-dashoffset="${offset}" class="loop-progress-path" />
            ${isMini ? '' : `<text x="110" y="56" text-anchor="middle" fill="var(--ink)" font-size="24" font-weight="800">${clamped}%</text>`}
          </svg>
        `;
      }

      function buildImportanceDots(level) {
        const safe = Math.min(5, Math.max(1, Number(level) || 1));
        let dots = '';
        for (let i = 1; i <= 5; i++) {
          const filled = i <= safe;
          const bgStyle = filled
            ? `background-color: ${IMPORTANCE_COLORS[i]};`
            : `background-color: var(--dot-empty);`;
          dots += `<span class="inline-block w-2.5 h-2.5 rounded-full" style="${bgStyle}"></span>`;
        }
        return `<div class="flex items-center gap-1" aria-label="Importance ${safe} of 5">${dots}</div>`;
      }

      function buildLoopCardHtml(loop) {
        return `
          <button type="button" data-loop-id="${escapeHtml(loop.id)}"
            class="loop-card surface-card w-full text-left active:scale-[0.985] rounded-2xl p-3 sm:p-4 border-2 shadow-sm hover:border-teal-600/60 transition flex flex-col gap-2 min-h-[126px] sm:min-h-[146px] justify-between">
            <div class="w-full max-w-[138px] sm:max-w-[168px] mx-auto">
              ${buildEllipticalLoopSvg(loop.progress, false)}
            </div>
            <div class="flex flex-col gap-1.5 min-w-0">
              <h3 class="text-sm sm:text-base font-bold text-primary leading-tight line-clamp-2">${escapeHtml(loop.title)}</h3>
              <div class="flex items-center justify-between gap-1">
                ${buildImportanceDots(loop.importance)}
                <span class="text-[11px] font-bold text-muted">${loop.progress}%</span>
              </div>
            </div>
          </button>
        `;
      }

      function buildFolderTileHtml(folder, openLoopsInFolder) {
        const count = openLoopsInFolder.length;
        const previewSlots = [0, 1, 2, 3].map((idx) => {
          const item = openLoopsInFolder[idx];
          if (!item) {
            return `<div class="rounded-lg border border-dashed flex items-center justify-center p-1" style="background-color: var(--surface-subtle); border-color: var(--folder-border);"></div>`;
          }
          return `<div class="surface-card rounded-lg border flex items-center justify-center p-1">${buildEllipticalLoopSvg(item.progress, true)}</div>`;
        }).join('');

        return `
          <button type="button" data-folder-id="${escapeHtml(folder.id)}"
            class="folder-tile surface-folder w-full text-left active:scale-[0.985] rounded-2xl p-3 sm:p-4 border-2 shadow-sm hover:border-teal-600/60 transition flex flex-col gap-2 min-h-[126px] sm:min-h-[146px] justify-between">
            <div class="grid grid-cols-2 gap-1.5 flex-1">
              ${previewSlots}
            </div>
            <div class="flex items-center justify-between gap-1.5 pt-0.5 min-w-0">
              <h3 class="text-sm sm:text-base font-extrabold text-primary truncate">${escapeHtml(folder.name)}</h3>
              <span class="badge-solid shrink-0 min-w-[22px] h-5 px-1.5 rounded-full text-[11px] font-bold flex items-center justify-center">${count}</span>
            </div>
          </button>
        `;
      }

      function renderAll() {
        const openLoops = STATE.loops.filter((l) => !l.archived);
        const archivedCount = STATE.loops.filter((l) => l.archived).length;
        const folderCount = STATE.folders.length;

        document.getElementById('statusSummary').textContent =
          `${openLoops.length} open ${openLoops.length === 1 ? 'loop' : 'loops'} · ${folderCount} ${folderCount === 1 ? 'folder' : 'folders'}`;
        document.getElementById('archiveCountBadge').textContent = String(archivedCount);

        const homeGrid = document.getElementById('homeGrid');
        const emptyState = document.getElementById('emptyState');

        const standaloneLoops = openLoops.filter((l) => !l.folderId || !STATE.folders.some((f) => f.id === l.folderId));
        const folderCardsHtml = STATE.folders.map((folder) => {
          const inFolder = openLoops.filter((l) => l.folderId === folder.id);
          return buildFolderTileHtml(folder, inFolder);
        }).join('');
        const standaloneHtml = standaloneLoops.map(buildLoopCardHtml).join('');

        homeGrid.innerHTML = folderCardsHtml + standaloneHtml;
        emptyState.classList.toggle('hidden', STATE.folders.length > 0 || standaloneLoops.length > 0);

        homeGrid.querySelectorAll('.folder-tile').forEach((btn) => {
          btn.addEventListener('click', () => openFolderOverlay(btn.dataset.folderId));
        });

        homeGrid.querySelectorAll('.loop-card').forEach((btn) => {
          bindLoopCardInteractions(btn, true);
        });

        if (activeFolderId) renderFolderOverlay();
        updateSyncUi();
      }

      function renderFolderOverlay() {
        const folder = STATE.folders.find((f) => f.id === activeFolderId);
        const overlay = document.getElementById('folderOverlay');
        if (!folder) {
          activeFolderId = null;
          overlay.classList.add('hidden');
          return;
        }

        const inFolder = STATE.loops.filter((l) => !l.archived && l.folderId === folder.id);
        document.getElementById('folderOverlayTitle').textContent = folder.name;
        document.getElementById('folderOverlayCount').textContent =
          `${inFolder.length} ${inFolder.length === 1 ? 'loop' : 'loops'}`;

        const grid = document.getElementById('folderLoopsGrid');
        const empty = document.getElementById('folderEmptyState');
        grid.innerHTML = inFolder.map(buildLoopCardHtml).join('');
        empty.classList.toggle('hidden', inFolder.length > 0);

        grid.querySelectorAll('.loop-card').forEach((btn) => {
          bindLoopCardInteractions(btn, false);
        });
      }

      function openFolderOverlay(folderId) {
        activeFolderId = folderId;
        document.getElementById('folderOverlay').classList.remove('hidden');
        renderFolderOverlay();
      }

      function closeFolderOverlay() {
        activeFolderId = null;
        document.getElementById('folderOverlay').classList.add('hidden');
      }

      let dragState = null;

      function bindLoopCardInteractions(cardEl, allowDrag) {
        const loopId = cardEl.dataset.loopId;
        if (!allowDrag) {
          cardEl.addEventListener('click', () => openLoopModal(loopId));
          return;
        }

        let startX = 0;
        let startY = 0;
        let longPressTimer = null;
        let didDrag = false;

        cardEl.addEventListener('pointerdown', (e) => {
          if (e.button !== 0 && e.pointerType === 'mouse') return;
          startX = e.clientX;
          startY = e.clientY;
          didDrag = false;

          if (e.pointerType === 'touch') {
            longPressTimer = setTimeout(() => {
              startDrag(cardEl, loopId, e.clientX, e.clientY);
              didDrag = true;
            }, 280);
          }
        });

        cardEl.addEventListener('pointermove', (e) => {
          if (dragState && dragState.loopId === loopId) {
            updateDrag(e.clientX, e.clientY);
            return;
          }
          const dist = Math.hypot(e.clientX - startX, e.clientY - startY);
          if (e.pointerType === 'touch' && dist > 10 && longPressTimer) {
            clearTimeout(longPressTimer);
            longPressTimer = null;
          } else if (e.pointerType === 'mouse' && e.buttons === 1 && dist > 8 && !dragState) {
            startDrag(cardEl, loopId, e.clientX, e.clientY);
            didDrag = true;
          }
        });

        const endHandler = () => {
          if (longPressTimer) {
            clearTimeout(longPressTimer);
            longPressTimer = null;
          }
          if (dragState && dragState.loopId === loopId) finishDrag();
        };

        cardEl.addEventListener('pointerup', endHandler);
        cardEl.addEventListener('pointercancel', endHandler);

        cardEl.addEventListener('click', (e) => {
          if (didDrag) {
            e.preventDefault();
            e.stopPropagation();
            didDrag = false;
            return;
          }
          openLoopModal(loopId);
        });
      }

      function startDrag(cardEl, loopId, clientX, clientY) {
        const rect = cardEl.getBoundingClientRect();
        const ghost = cardEl.cloneNode(true);
        ghost.classList.add('drag-ghost');
        ghost.style.width = `${rect.width}px`;
        ghost.style.left = `${clientX}px`;
        ghost.style.top = `${clientY}px`;
        document.body.appendChild(ghost);
        document.body.classList.add('is-dragging-loop');
        cardEl.classList.add('drag-source-dimmed');

        dragState = { loopId, sourceEl: cardEl, ghost, targetEl: null };
      }

      function updateDrag(clientX, clientY) {
        if (!dragState) return;
        dragState.ghost.style.left = `${clientX}px`;
        dragState.ghost.style.top = `${clientY}px`;

        const elUnder = document.elementFromPoint(clientX, clientY);
        const candidate = elUnder ? elUnder.closest('.loop-card, .folder-tile') : null;
        const validTarget = candidate && candidate !== dragState.sourceEl ? candidate : null;

        if (dragState.targetEl && dragState.targetEl !== validTarget) {
          dragState.targetEl.classList.remove('drop-target-active');
        }
        if (validTarget) validTarget.classList.add('drop-target-active');
        dragState.targetEl = validTarget;
      }

      function finishDrag() {
        if (!dragState) return;
        const { loopId, sourceEl, ghost, targetEl } = dragState;
        ghost.remove();
        sourceEl.classList.remove('drag-source-dimmed');
        document.body.classList.remove('is-dragging-loop');
        if (targetEl) targetEl.classList.remove('drop-target-active');
        dragState = null;

        if (!targetEl) return;

        const draggedLoop = STATE.loops.find((l) => l.id === loopId);
        if (!draggedLoop) return;

        if (targetEl.classList.contains('folder-tile')) {
          const folderId = targetEl.dataset.folderId;
          const folder = STATE.folders.find((f) => f.id === folderId);
          if (folder) {
            draggedLoop.folderId = folderId;
            draggedLoop.updatedAt = nowIso();
            saveState();
            renderAll();
            showToast(`Moved to "${folder.name}"`);
          }
        } else if (targetEl.classList.contains('loop-card')) {
          const otherLoopId = targetEl.dataset.loopId;
          const otherLoop = STATE.loops.find((l) => l.id === otherLoopId);
          if (otherLoop && otherLoop.id !== draggedLoop.id) {
            const ts = nowIso();
            const newFolder = { id: generateId(), name: 'New Folder', createdAt: ts, updatedAt: ts };
            STATE.folders.push(newFolder);
            otherLoop.folderId = newFolder.id;
            otherLoop.updatedAt = ts;
            draggedLoop.folderId = newFolder.id;
            draggedLoop.updatedAt = ts;
            saveState();
            renderAll();
            openFolderModal('rename', newFolder.id);
          }
        }
      }

      function renderImportancePicker() {
        const container = document.getElementById('importancePicker');
        let html = '';
        for (let i = 1; i <= 5; i++) {
          const active = i === editingLoopImportance;
          const color = IMPORTANCE_COLORS[i];
          const textColor = i === 3 ? '#18181B' : '#FFFFFF';
          const btnStyle = active
            ? `background-color: ${color}; border-color: ${color}; color: ${textColor};`
            : `background-color: var(--surface-subtle); border-color: ${color}; color: var(--ink);`;
          html += `
            <button type="button" data-imp="${i}" style="${btnStyle}"
              class="min-h-[46px] rounded-xl border-2 font-extrabold text-sm sm:text-base flex items-center justify-center gap-1.5 transition ${
                active ? 'shadow-sm scale-[1.03]' : 'hover:opacity-90'
              }">
              <span class="inline-block w-2.5 h-2.5 rounded-full shrink-0" style="background-color: ${active ? textColor : color};"></span>
              <span>${i}</span>
            </button>
          `;
        }
        container.innerHTML = html;
        container.querySelectorAll('button').forEach((btn) => {
          btn.addEventListener('click', () => {
            editingLoopImportance = Number(btn.dataset.imp);
            renderImportancePicker();
          });
        });
      }

      function populateFolderSelect(selectedFolderId) {
        const select = document.getElementById('loopFolderSelect');
        let html = `<option value="">None (Home screen)</option>`;
        STATE.folders.forEach((f) => {
          const sel = f.id === selectedFolderId ? 'selected' : '';
          html += `<option value="${escapeHtml(f.id)}" ${sel}>${escapeHtml(f.name)}</option>`;
        });
        select.innerHTML = html;
      }

      function openLoopModal(loopId = null, defaultFolderId = null) {
        editingLoopId = loopId;
        const loop = loopId ? STATE.loops.find((l) => l.id === loopId) : null;
        document.getElementById('loopModalHeading').textContent = loop ? 'Edit Loop' : 'New Loop';
        document.getElementById('loopTitleInput').value = loop ? loop.title : '';
        const progress = loop ? loop.progress : 0;
        document.getElementById('loopProgressSlider').value = progress;
        document.getElementById('loopProgressLabel').textContent = `${progress}%`;
        document.getElementById('modalSvgPreview').innerHTML = buildEllipticalLoopSvg(progress, false);

        editingLoopImportance = loop ? loop.importance : 3;
        renderImportancePicker();
        populateFolderSelect(loop ? loop.folderId : defaultFolderId);
        document.getElementById('existingLoopActions').classList.toggle('hidden', !loop);
        document.getElementById('loopModal').classList.remove('hidden');
      }

      function closeLoopModal() {
        editingLoopId = null;
        document.getElementById('loopModal').classList.add('hidden');
      }

      function saveLoopFromModal() {
        const title = document.getElementById('loopTitleInput').value.trim();
        if (!title) {
          showToast('Please enter a loop title');
          return;
        }
        const progress = Number(document.getElementById('loopProgressSlider').value) || 0;
        const folderId = document.getElementById('loopFolderSelect').value || null;
        const ts = nowIso();

        if (editingLoopId) {
          const loop = STATE.loops.find((l) => l.id === editingLoopId);
          if (!loop) return;
          loop.title = title;
          loop.importance = editingLoopImportance;
          loop.folderId = folderId;
          loop.updatedAt = ts;

          if (progress >= 100) {
            closeLoopModal();
            archiveLoopWithAnimation(loop);
            return;
          }
          loop.progress = progress;
          saveState();
          closeLoopModal();
          renderAll();
          showToast('Loop saved');
        } else {
          const newId = generateId();
          clearQueuedDelete('loops', newId);
          STATE.loops.unshift({
            id: newId,
            title,
            importance: editingLoopImportance,
            progress: Math.min(95, progress),
            archived: false,
            folderId,
            createdAt: ts,
            updatedAt: ts
          });
          saveState();
          closeLoopModal();
          renderAll();
          showToast('Loop added');
        }
      }

      function archiveLoopWithAnimation(loop) {
        const card = document.querySelector(`.loop-card[data-loop-id="${loop.id}"]`);
        if (card) card.classList.add('loop-closing');

        lastClosedLoopSnapshot = { id: loop.id, prevProgress: loop.progress };
        setTimeout(() => {
          loop.progress = 100;
          loop.archived = true;
          loop.updatedAt = nowIso();
          saveState();
          renderAll();
          showToast(`Closed "${loop.title}"`, () => {
            if (!lastClosedLoopSnapshot) return;
            const target = STATE.loops.find((l) => l.id === lastClosedLoopSnapshot.id);
            if (target) {
              target.archived = false;
              target.progress = Math.min(95, lastClosedLoopSnapshot.prevProgress);
              target.updatedAt = nowIso();
              saveState();
              renderAll();
            }
            lastClosedLoopSnapshot = null;
          });
        }, card ? 380 : 0);
      }

      let renamingFolderId = null;

      function openFolderModal(mode, folderId = null) {
        folderModalMode = mode;
        renamingFolderId = folderId || activeFolderId;
        const input = document.getElementById('folderNameInput');
        if (mode === 'rename') {
          const folder = STATE.folders.find((f) => f.id === renamingFolderId);
          document.getElementById('folderModalHeading').textContent = 'Rename Folder';
          input.value = folder ? folder.name : '';
        } else {
          document.getElementById('folderModalHeading').textContent = 'New Folder';
          input.value = '';
        }
        document.getElementById('folderModal').classList.remove('hidden');
        setTimeout(() => input.focus(), 60);
      }

      function closeFolderModal() {
        document.getElementById('folderModal').classList.add('hidden');
      }

      function saveFolderFromModal() {
        const name = document.getElementById('folderNameInput').value.trim();
        if (!name) {
          showToast('Please enter a folder name');
          return;
        }
        const ts = nowIso();
        if (folderModalMode === 'rename' && renamingFolderId) {
          const folder = STATE.folders.find((f) => f.id === renamingFolderId);
          if (folder) {
            folder.name = name;
            folder.updatedAt = ts;
          }
        } else {
          const newId = generateId();
          clearQueuedDelete('folders', newId);
          STATE.folders.push({ id: newId, name, createdAt: ts, updatedAt: ts });
        }
        saveState();
        closeFolderModal();
        renderAll();
      }

      function deleteActiveFolder() {
        if (!activeFolderId) return;
        const folder = STATE.folders.find((f) => f.id === activeFolderId);
        const ts = nowIso();
        STATE.loops.forEach((l) => {
          if (l.folderId === activeFolderId) {
            l.folderId = null;
            l.updatedAt = ts;
          }
        });
        STATE.folders = STATE.folders.filter((f) => f.id !== activeFolderId);
        queueDelete('folders', activeFolderId);
        saveState();
        closeFolderOverlay();
        renderAll();
        showToast(folder ? `Deleted "${folder.name}" (loops kept)` : 'Folder deleted');
      }

      function renderArchiveModal() {
        const list = document.getElementById('archiveList');
        const archived = STATE.loops.filter((l) => l.archived);

        if (archived.length === 0) {
          list.innerHTML = `<p class="text-center text-muted text-sm py-10">No closed loops yet.</p>`;
          return;
        }

        list.innerHTML = archived.map((loop) => `
          <div class="surface-subtle flex items-center justify-between gap-2.5 p-3.5 rounded-2xl border">
            <div class="min-w-0 flex-1">
              <p class="text-sm sm:text-base font-bold text-primary truncate">${escapeHtml(loop.title)}</p>
              <div class="mt-1">${buildImportanceDots(loop.importance)}</div>
            </div>
            <div class="flex items-center gap-1.5 shrink-0">
              <button type="button" data-restore-id="${escapeHtml(loop.id)}"
                class="min-h-[38px] px-3 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-semibold text-xs sm:text-sm">
                Restore
              </button>
              <button type="button" data-perm-delete-id="${escapeHtml(loop.id)}"
                class="min-h-[38px] px-2.5 rounded-xl border border-red-400/50 text-red-600 font-semibold text-xs sm:text-sm" style="background-color: var(--surface);">
                Delete
              </button>
            </div>
          </div>
        `).join('');

        list.querySelectorAll('[data-restore-id]').forEach((btn) => {
          btn.addEventListener('click', () => {
            const loop = STATE.loops.find((l) => l.id === btn.dataset.restoreId);
            if (!loop) return;
            loop.archived = false;
            loop.progress = Math.min(loop.progress, 90);
            loop.updatedAt = nowIso();
            saveState();
            renderArchiveModal();
            renderAll();
            showToast(`Restored "${loop.title}"`);
          });
        });

        list.querySelectorAll('[data-perm-delete-id]').forEach((btn) => {
          btn.addEventListener('click', () => {
            const targetId = btn.dataset.permDeleteId;
            STATE.loops = STATE.loops.filter((l) => l.id !== targetId);
            queueDelete('loops', targetId);
            saveState();
            renderArchiveModal();
            renderAll();
            showToast('Archived loop deleted');
          });
        });
      }

      function exportJson() {
        const blob = new Blob([JSON.stringify({ version: 2, loops: STATE.loops, folders: STATE.folders }, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'open-loops-backup.json';
        a.click();
        URL.revokeObjectURL(url);
      }

      function importJson(file) {
        const reader = new FileReader();
        reader.onload = () => {
          try {
            const data = JSON.parse(String(reader.result));
            const ts = nowIso();
            if (Array.isArray(data)) {
              STATE.loops = data.map((l) => ({ ...l, updatedAt: l.updatedAt || ts }));
              STATE.folders = [];
            } else if (data && Array.isArray(data.loops)) {
              STATE.loops = data.loops.map((l) => ({ ...l, updatedAt: l.updatedAt || ts }));
              STATE.folders = (Array.isArray(data.folders) ? data.folders : []).map((f) => ({ ...f, updatedAt: f.updatedAt || ts }));
            } else {
              showToast('Invalid JSON format');
              return;
            }
            migrateLegacyIdsToUuid();
            saveState();
            renderArchiveModal();
            renderAll();
            showToast('Backup imported');
          } catch {
            showToast('Could not read JSON file');
          }
        };
        reader.readAsText(file);
      }

      let recognition = null;
      let isListening = false;

      function toggleVoiceCapture() {
        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        const micBtn = document.getElementById('btnMic');
        const micLabel = document.getElementById('btnMicLabel');
        if (!SpeechRecognition) {
          showToast('Voice input not supported in this browser');
          return;
        }

        if (isListening && recognition) {
          recognition.stop();
          return;
        }

        try {
          recognition = new SpeechRecognition();
          recognition.lang = navigator.language || 'en-IN';
          recognition.interimResults = false;
          recognition.maxAlternatives = 1;

          recognition.onstart = () => {
            isListening = true;
            micBtn.classList.add('mic-listening');
            micLabel.textContent = 'Stop';
          };

          recognition.onresult = (e) => {
            const transcript = (e.results[0] && e.results[0][0] && e.results[0][0].transcript || '').trim();
            if (transcript) {
              const title = transcript.charAt(0).toUpperCase() + transcript.slice(1);
              const ts = nowIso();
              const newId = generateId();
              clearQueuedDelete('loops', newId);
              STATE.loops.unshift({
                id: newId,
                title: title.slice(0, 80),
                importance: 3,
                progress: 0,
                archived: false,
                folderId: activeFolderId || null,
                createdAt: ts,
                updatedAt: ts
              });
              saveState();
              renderAll();
              showToast(`Added "${title}"`);
            }
          };

          recognition.onerror = () => showToast('Voice capture failed');
          recognition.onend = () => {
            isListening = false;
            micBtn.classList.remove('mic-listening');
            micLabel.textContent = 'Mic';
          };

          recognition.start();
        } catch {
          isListening = false;
          micBtn.classList.remove('mic-listening');
          micLabel.textContent = 'Mic';
        }
      }

      function bindEvents() {
        document.getElementById('btnThemeToggle').addEventListener('click', toggleTheme);
        document.getElementById('btnNewLoop').addEventListener('click', () => openLoopModal(null, null));
        document.getElementById('btnNewFolder').addEventListener('click', () => openFolderModal('create'));
        document.getElementById('btnMic').addEventListener('click', toggleVoiceCapture);

        document.getElementById('btnSyncModal').addEventListener('click', () => {
          updateSyncUi();
          document.getElementById('syncModal').classList.remove('hidden');
        });
        document.getElementById('btnCloseSyncModal').addEventListener('click', () => {
          document.getElementById('syncModal').classList.add('hidden');
        });
        document.getElementById('btnSignInPassword').addEventListener('click', () => handlePasswordAuth('signin'));
        document.getElementById('btnSignUpPassword').addEventListener('click', () => handlePasswordAuth('signup'));
        document.getElementById('btnSignOut').addEventListener('click', signOut);
        document.getElementById('btnSyncNow').addEventListener('click', () => syncWithCloud(false));

        const agentApiToggle = document.getElementById('agentApiToggle');
        if (agentApiToggle) {
          agentApiToggle.addEventListener('change', () => {
            localStorage.setItem(AGENT_UI_KEY, agentApiToggle.checked ? '1' : '0');
            syncAgentApiVisibility();
          });
        }

        document.getElementById('btnMintToken').addEventListener('click', mintAgentToken);
        document.getElementById('btnCopyToken').addEventListener('click', async () => {
          const val = document.getElementById('mintedTokenValue').textContent || '';
          try {
            await navigator.clipboard.writeText(val);
            showToast('Agent key copied');
          } catch {
            showToast('Copy manually from the box');
          }
        });

        document.getElementById('btnArchive').addEventListener('click', () => {
          renderArchiveModal();
          document.getElementById('archiveModal').classList.remove('hidden');
        });
        document.getElementById('btnCloseArchive').addEventListener('click', () => {
          document.getElementById('archiveModal').classList.add('hidden');
        });

        document.getElementById('btnFolderBack').addEventListener('click', closeFolderOverlay);
        document.getElementById('btnRenameFolder').addEventListener('click', () => openFolderModal('rename', activeFolderId));
        document.getElementById('btnDeleteFolder').addEventListener('click', deleteActiveFolder);
        document.getElementById('btnAddLoopInFolder').addEventListener('click', () => openLoopModal(null, activeFolderId));

        document.getElementById('btnCloseLoopModal').addEventListener('click', closeLoopModal);
        document.getElementById('btnSaveLoop').addEventListener('click', saveLoopFromModal);
        document.getElementById('btnCloseArchiveLoop').addEventListener('click', () => {
          const loop = STATE.loops.find((l) => l.id === editingLoopId);
          closeLoopModal();
          if (loop) archiveLoopWithAnimation(loop);
        });
        document.getElementById('btnDeleteLoop').addEventListener('click', () => {
          if (!editingLoopId) return;
          const deletedId = editingLoopId;
          STATE.loops = STATE.loops.filter((l) => l.id !== deletedId);
          queueDelete('loops', deletedId);
          saveState();
          closeLoopModal();
          renderAll();
          showToast('Loop deleted');
        });

        const slider = document.getElementById('loopProgressSlider');
        const label = document.getElementById('loopProgressLabel');
        const preview = document.getElementById('modalSvgPreview');
        const syncSlider = (val) => {
          slider.value = val;
          label.textContent = `${val}%`;
          preview.innerHTML = buildEllipticalLoopSvg(val, false);
        };
        slider.addEventListener('input', () => syncSlider(Number(slider.value)));
        document.querySelectorAll('.prog-preset').forEach((btn) => {
          btn.addEventListener('click', () => syncSlider(Number(btn.dataset.prog)));
        });

        document.getElementById('btnCancelFolderModal').addEventListener('click', closeFolderModal);
        document.getElementById('btnSaveFolderModal').addEventListener('click', saveFolderFromModal);

        document.getElementById('btnExportJson').addEventListener('click', exportJson);
        document.getElementById('importJsonInput').addEventListener('change', (e) => {
          const file = e.target.files && e.target.files[0];
          if (file) importJson(file);
          e.target.value = '';
        });

        if ('serviceWorker' in navigator) {
          window.addEventListener('load', () => {
            navigator.serviceWorker.register('./sw.js').catch(() => {});
          });
        }
      }

      initTheme();
      loadPendingDeletes();
      loadState();
      bindEvents();
      syncAgentApiVisibility();
      renderAll();
      initAuth();
    })();
  </script>
</body>
</html>
