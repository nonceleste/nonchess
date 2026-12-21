# Changelog

## [1.2.0] - 2026-12-21
- **Onboarding & Locked Guides:** Added animated first-time onboarding (logo join + wordmark rise, bilingual EN/ID language selector, enterprise terms disclosures, and completion screen) plus locked non-disruptive `?` Spotlight Guides across every tab.
- **Notched Navigation & Play Layout:** Replaced the `History` tab with a centered symmetrical `+` (`New Profile`) button inside a deep concave notched bottom bar, moved `Game Review` directly into the `Play` top bar, aligned `Claim offer` (hidden on Test/Pro) with the clean `Usage` ring, and refined the `Options` dropdown menu.
- **Usage, Plans & Celebration Polish:** Added 3D tiltable/wobbling pass cards, `Usage` sheet with auto-cycling `Puzzle`/`Bot`/`Engine` quota rings, live key expiry countdown, auto-dash license key formatting (`NON-`/`NONT-`, supporting `[A-Z0-9]` promo keys), cinematic 3D confetti activation animation, and a morphing blob loader on `Updates`.
- **Updated Quotas & Reliability Fixes:** Updated shared weekly/5-hour quotas (`Free` `50`/`15`, `Test` `100`/`25`, `Pro` `500`/`50`, `Lifetime` Unlimited) with per-mode tracking and per-device promo quotas. Fixed first-position missing arrows (`licenseAllowed` re-trigger), `KEY_MIN_EPOCH` key-swap bug, `NON-T...` input formatting, `Plans` button states on higher tiers, Eval Bar / background Auto-Play license guards, and transient network retry.

## [1.1.0] - 2026-12-21
- **License & Quota System (ECDSA P-256):** Live integration with `api.nonchess.my.id` for `Free` (`25` games/week), `Test` (`NONT-`: `10`/5h, `75`/week), and `Pro` (`NON-`: `250`/week, no 5h cap) with Keystore-encrypted key storage, 1-day device swap cooldown, and `Game Review` always free offline.
- **Play Plans & Quota Ring UI:** Added solid flat `Free | Test | Pro` carousel sheet, 4-segment proportional quota ring with spring popover, live `limits[]` display, key activation/unbind dialogs, and smooth single-dialog `No -> Open Telegram` flow (`@nonchessbot?start=test` / `?start=pro`).
- **Accurate Guides & Animations:** Refined Spotlight Guide (`?`) shapes (`CIRCLE`, `PILL`, `ROUNDED_RECT`), removed pulsing tap dot, and kept `SWIPE_LEFT` demo strictly on swipeable rows.
- **Reliability & Engine Fixes:** Upgraded to Stockfish 19 Lite WASM (`1.76 MB`), improved pin-aware capture checks, threefold guard, Chess.com double-fire `mousedown` fix, increment detection, reversible-tail cache guard, and wake-lock/FGS cleanup.

## [1.0.0] - 2026-12-20
- **First Stable Release & Licensing:** Added `LICENSE` (*All Rights Reserved* for NonChess code/UI), `THIRD_PARTY_NOTICES.md` (Stockfish 18 Lite GPL-3.0, cburnett pieces, AndroidX/Compose), `PRIVACY.md`, friendly `README.md`, and `docs/screenshots/banner.png`.
- **Choice Model `v24` (901 Games, 17,259 Choice Sets):** Expanded dataset with 247 fresh deduplicated games (+3,965 choice sets, >2x endgame coverage, >4x `1800-2200` band). Lift over Rank-1 improved to `+2.24%`.
- **Bot GM Model `bot_gm_v3` (586 GM Games, 13,011 Sets):** Upgraded from 15 to 21 constrained features (trade when ahead, passed pawn push, centralizing, king shuffle, backtrack, promotion floor). CV logloss `0.8357 -> 0.8334`, match `0.6140 -> 0.6180` (`99.08%` est CAPS), plus per-TC empirical timing quantiles (`q15..q90`) with fixed `is_check` column (`n=522`), repetition/shuffle guards, own-piece check, and compute-time subtraction.
- **Timing Model `v14` & Budget Refresh:** Fixed Lichess `is_check` column bug in `eval_deltas`, calibrated per-time-control increment buffers (`BULLET=22x`, `BLITZ=18x`, `RAPID=12x`, overall KS `0.0215 -> 0.0212`), synced `sampleGameSpeedScale` to 1,459 real games, and refreshed `timing_budget.json` (`0 / 1,000` flags in 60-move budget simulations).
- **Reliability & Safety Fixes:** Added `isFinite()` guards against `NaN`/`Infinity` clocks (`ChessComActions`, `HumanTimingModel`), capped `BotPlayMemory.positionHistory` at 160 entries, stopped duplicate `recordSelfMove` on touch retries, guarded transient lag timeouts against blacklisting the only/best move, and checked final `pointerup` status in `BackgroundDomDispatcher`.

## [0.0.7.1-beta] - 2026-12-14
- **Human-Like Timing v2 (52,800-Move Multi-Source Model)**: Trained on 26,400 Chess.com (`0.1s` precision) + 26,400 Lichess moves (7,520 with Stockfish `[%eval]`), adding empirical opponent think-time pacing (`oppThinkSec`), `Elo x Phase` interactions, real `[%eval]` sharp-swing / decided-position / mate transfer weights, and Stockfish compute-time subtraction (`computeElapsedMs`) so total pacing never double-delays (`Overall KS = 0.0475`, Blitz `R2` `0.151 -> 0.234`).
- **Strict Per-Profile Domain Guard**: Restricts URL bar input and main-frame WebView links to `*.chess.com` for Chess.com profiles and `*.lichess.org` for Lichess profiles, immediately blocking external/spoofed domains with the `4 [Logo] 4` error shield.
- **In-Game Edge-Swipe & Exit Guard**: Protects against accidental Android edge-swipe Back gestures and top-bar close taps during active matches via a flat confirmation dialog (`Lanjut Main` vs `Kembali` / `Keluar`), plus a 2-second double-swipe guard when exiting a session outside a match.

## [0.0.7-beta] - 2026-12-14
- **Human-Like Timing Engine (Data-Driven v1)**: Trained per-time-control (`Bullet`, `Blitz`, `Rapid`) log-linear + empirical residual-quantile timing models on 26,400 real Chess.com human moves across 4 Elo bands (`<1000`, `1000-1400`, `1400-1800`, `1800+`; held-out KS `0.0484`) and exported as pure Kotlin (`HumanTimingModel`, 0 MB extra RAM).
- **Live Game Telemetry & Adaptive Pacing**: Reads player clock (`myClockSec`), account rating (`myRating`), move ply (`plyCount`), recapture square (`lastMoveTo`), and Stockfish MultiPV sharpness (`|cp1 - cp2|` / mate) to pace arrow reveal naturally — fast on recaptures/opening, thoughtful in complex middlegames, and instant (`< 260ms`) under time scramble (`<= 10s`).
- **Clean Board & Locked Blinking Eye**: Keeps the board completely clean while pacing, animates the bottom-bar Eye icon with a subtle pulse, and locks Eye toggles during the pacing window to prevent click collisions.
- **Per-Profile Controls**: Added `Human-Like Timing` section in Profile Settings with `Human-Like Delay` toggle and `Auto` (account rating) vs `Custom` (`600-2400`) Elo selector.

## [0.0.6.4-beta] - 2026-12-14
- **Top Handle Clearance & Board Spacing**: Increased top safe padding on Chess.com board (`44px`), puzzles (`36px`), tournaments (`34px`), and browse pages (`30px`) with matching skeleton offsets so the opponent header never overlaps the top menu handle bar.

## [0.0.6.3-beta] - 2026-12-14
- **One-Tap Eye Assist Toggle**: Added a quick Eye (`Visibility` / `VisibilityOff`) pill on `PlayBottomBar` beside Settings & Menu so you can instantly switch between pure manual play (hides arrows + eval bar and pauses Stockfish) and assisted play with a single thumb tap.
- **Cleaner Top Control Bar**: Removed the 2 redundant top-bar icons (`Layers` overlay toggle & `Memory` engine toggle) so profile names no longer truncate, and updated the Spotlight Guide and loading skeletons (`BOARD`, `LIVE_GAME`, `PUZZLE`) to match.

## [0.0.6.2-beta] - 2026-12-14
- **Learn / Lessons Click Freeze Fix**: Fixed invisible `0x0` `<dialog open>` inside `.base-sidebar` (`#first-time-modal`) making the entire `/lessons/all-lessons` page `inert` and unclickable. Added `:not(:has(dialog[open]))` guard on `.base-sidebar` plus automatic `dismissTrappedDialogs()` recovery so all lesson cards, filters, and search inputs respond immediately.
- **Tournaments Clean Full-Bleed Layout**: Added `document_start` `TOURNEY_PAGE` styling hiding `#board-layout-main`, `#board-layout-player-top` (`Lawan 10:00`), `#board-layout-player-bottom`, `#board-layout-chessboard`, and `.new-game-index-component` on `/play/online/tournaments`, restored `.full-page-modal-modal` header visibility, pinned the tournaments sheet full-bleed (`fixed inset: 0`), and raised Tournaments/Bots hydration timeout failsafe to `10.5s`.
- **Faster Matchmaking & Page Load**: Stopped Stockfish 18 WASM from analyzing the static `/play/online` lobby preview board while loading or searching for an opponent (deferred warm-start `1.2s` after page ready), elevated main WebView renderer priority (`RENDERER_PRIORITY_IMPORTANT`), and replaced post-load `document.body.innerText` blank check with zero-reflow `textContent`.
- **Play Protect Heuristic Reduction**: Enabled `-dontobfuscate` in ProGuard while preserving full R8 code & resource shrinking.

## [0.0.6.1-beta] - 2026-12-14
- **Zero-Flash Loading & Theme Consistency**: Removed Chess.com's 56px ghost navbar `padding-top`, injected early theme CSS variables (`--globalBackground`, `--color-bg-primary`) on `html`, pinned our stylesheet at the end of `<head>` against dynamic Vue styles, switched skeleton entry to instant (`0ms`), and hid overlays (`EngineOverlay`, `PlayBottomBar`) until the page is ready.
- **Pixel-Aligned Contextual Skeletons**: Split `BOARD` lobby (`/play/online` with `Start Game` CTA) and `LIVE_GAME` (`/game/*`, `/analysis` with action pills and playback bar), aligned board size & vertical offsets to real Chess.com mobile geometry, fixed route mapping (`/puzzles`, `/tournaments`, `/setup/ai`, `/lessons/<slug>`), and moved `ShimmerBox` to draw-phase (`drawBehind`) for zero recompositions during page loads.
- **Faster Loads & Less Lag**: Eliminated 10x synthetic `window.resize` + 16x IPC per load by batching DOM attributes, removed `document.body.innerText` reflows, added a one-shot `readyMo` (with 7s cap) + `pageshow` BFCache recovery, moved `CookieManager.flush()` to background `Dispatchers.IO`, debounced `lastUrl` persistence, fixed premature skeleton dismissal on Tournaments/Bots, guarded `pathMatches` to pre-commit only so live SPA transitions never drop FEN updates, and blocked slow `id5` tracker hosts (`eu-1-id5-sync.com`, `id5-tech.io`, `id5.io`).
- **Lichess Parity**: Added `earlyStyleScript`, real `contentReady`/`path` readiness signals, passive scroll listeners, and scoped board observer to `LichessSource`.

## [0.0.6-beta] - 2026-12-14
- **Play Bots & Live Tournaments Fix**: Fixed Android WebView `LayoutParams(MATCH_PARENT)` inside Compose `AndroidView` so `vh`/`100%` containers render at full height instead of collapsing to `0px`. Both Play Bots (`/play/computer`) and Live Tournaments (`/play/online/tournaments`) now render completely in Smoked Bronze, including dark bot speech bubbles, themed tournament tabs/filters/`Join` CTAs, and hidden onboarding popovers.
- **Hamburger Menu 3x3 & Navigation**: Replaced redundant `Play` shortcut with `Bots` after `Learn`, routed `Home` to `chess.com/` (works cleanly for both logged-in and guest profiles), and routed `Tourney` to Live Tournaments (`/play/online/tournaments`).
- **Accurate Context-Aware Loading & Zero-FOUC**: Injected early Smoked Bronze styles and navbar hiding at `document_start` via `WebViewCompat.addDocumentStartJavaScript` with a `MutationObserver(document)` bootstrap, paired with real DOM-ready detection (`contentReady`) and 7 page-matched shimmer skeletons (`Board` 8x8 grid, `Bots`, `Tournaments`, `Home`, `Learn`, `Auth`, `Feed`) powered by a shared single-wave shimmer transition.
- **Scroll Smoothness & Faster Load**: Blocked heavy Chess.com third-party ad/video/telemetry hosts (`aditude.io`, `vidazoo.com`, `cookielaw.org`, `sentry.io`, etc.), lazy-started Stockfish WASM until an active board is present, disabled mobile pinch/double-tap delay in mobile mode, and paused observer DOM passes during active touch scrolling.
- **Temp Mail Improvements & Safe Clear All**: Switching domain chips (`pokemail.net` / `sharklasers.com`) now updates the active alias in-place, filters Guerrilla Mail system welcome spam, fixes dark status bar icons on `ModalBottomSheet`, and adds a protected `Clear All` action with confirmation `AlertDialog` that preserves active emails currently in use.

## [0.0.5-beta] - 2026-12-13
- **Hamburger Navigation & Per-Mode Adaptation**: Clean bare SVG hamburger menu opening a 3x3 shortcut grid (`Home`, `Play`, `Puzzles`, `Learn`, `Tourney`, `Watch`, `Community`, `Settings`, `Sign Up`), per-mode controls for Play & Puzzles (`Hint`/`Retry`/`Next`), and clean full-bleed Smoked Bronze styling on Browse pages (`Home`, `Lessons`, `Tournaments`, `Watch`, `Community`, `Settings`) with no duplicate headers or floating bars.
- **Wrong-Link & 404 Shield**: Auto-recovery for broken/typo Chess.com routes (`/learn`, `/lessons`, `/puzzles`, `/leson`, etc.) plus minimalist NonChess `4 [Logo] 4` error shield with `Kembali ke Home`, `Muat Ulang`, and `Desktop` fallback.
- **Android-First Microinteractions & Consistent Guides**:
  - Hold-to-confirm (`Draw` / `Resign`) with haptic feedback, smooth swipe actions with calm peek-hint animations on both `Play` profiles and `History` sessions, animated counters in Statistics, WebView shimmer skeleton, smooth theme switching, input shake feedback, and animated empty states.
  - Consistent Spotlight Guides (`?`) across `Play`, `Profile Settings`, `Updates`, `History`, and `Sources`.
- **Console & Tournament Fixes**: Fixed Chess.com Console clipping inside the sidebar drawer, fixed `Tournaments` click navigation, and hid Eval Bar on Chess Puzzles intro modals.
- **Workflow & Modular Codebase**: Added GitHub Actions CI (`ci.yml`), PowerShell scripts (`audit.ps1`, `dev.ps1`, `release.ps1`), architecture & feature guides (`docs/`), `.agents/workflows/`, and modularized oversized Kotlin files (`< 650` lines each).

## [0.0.4-beta] - 2026-12-13
- Consistent Lobby & Live Game bottom controls (`Start Game` full-width at bottom, NonChess-themed playback bar, quick `Draw`/`Resign`/`Abort`/`Flip`, duplicate Menu controls hidden).
- Eval Bar aligned from bottom for user advantage (White or Black), higher contrast, and hidden while Menu drawer is open.
- Single-border full-width Game Over modals and centered VS intro overlay.
- Scoped Name Censor so Chat input and buttons stay clear.
- TempMail domain fix, AdBlocker onboarding fix, hardware WebView acceleration.

## [0.0.3.1-beta] - 2026-12-12
- Profile cookie persistence flush across lifecycle & profile switches.
- DOM-anchored SVG board arrows with zero-flicker diffing and My Turn Only mode.
- Mihon-style Board Focus Mode & NonChess 2-tone retheme.

## [0.0.2-beta] - 2026-12-11
- Isolated multi-profile WebView containers, Stockfish 18 Lite WASM runner, in-app GitHub Releases updater.
