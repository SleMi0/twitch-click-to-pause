# Full Review Fixes Implementation Plan

> **For agentic workers:** Execute task-by-task with TDD. Steps use checkbox (`- [ ]`) syntax. Project rule: no git commits unless explicitly requested.

**Goal:** Fix all confirmed findings from the 2026-12-29 review (A-01..A-13, N-01..N-05, F-1..F-5) without adding runtime dependencies, permissions, network access, or build tooling.

**Architecture:** Stay single-file vanilla content script (`src/content.js`) plus `manifest.json`. Use per-video WeakMap token/state, shared DOM classification helpers, strict cross-frame message validation, fail-closed parent origin checks, and expanded mock-DOM regression tests.

**Tech Stack:** Vanilla JS, Chrome MV3 content script, Node built-in `node:test` + `node:vm` mock DOM.

**Spec:** `AUDIT_REPORT_2026-12-04.md`, independent review results in session 2026-12-29, `AGENTS.md`, `README.md`, `README.en.md`.

## Global Constraints

- No permissions added to `manifest.json`; no network, storage, remote code, analytics, npm deps, bundler.
- Keep `run_at: document_start`, `all_frames: true`, isolated world.
- Chrome MV3 target; ES2020+ vanilla JS, `const` preferred.
- All existing 56 tests must keep passing or be deliberately updated when old behavior was the bug.
- Keep `README.md` and `README.en.md` functionally in sync (RU/EN).
- Do not commit without request.

## Review Focus

- Multi-player: work on player B must not cancel pending/restore/fallback on player A.
- Cross-origin extension messages: reject malformed/untrusted/out-of-origin data before mutating state or DOM; fail closed.
- Real Twitch DOM is not available in tests: guard regression fixes for preview videos, plain-div controls, hidden buttons, ad overlays, and embeds.
- Slow double-click beyond `PENDING_TTL`, async player state updates, and retries must preserve user intent.
- Browser-only behavior (user activation propagation, fullscreen/theater, real ads/extensions) stays marked unverified in final report.

---

### Task 1: Shared visibility and interactive classification + video root guard

**Files:**
- Modify: `src/content.js` (`IGNORE_SELECTOR`, `isVisible`, `videoAtPoint`, `shouldIgnore`, `isLikelyInteractive`, `isVideoSurfaceOverlay`, `isVideoClickEvent`, `isExtensionBackgroundTarget`, `onDoubleClick`)
- Test: `tests/content.test.js`

**Interfaces:**
- `INTERACTIVE_ROLE_SELECTOR` shared list of ARIA control roles.
- `hasInteractiveHint(target)` true for `[onclick]` ancestor, tabindex >= 0, cursor pointer/grab/grabbing.
- `isVideoSurfaceTarget(target, video)` true for video/inside video or non-interactive target, with full-size play overlay exception.
- `isKnownPlayerEmbed()` true on `player.twitch.tv` or `/embed/` path.
- `isVisible(element)` rejects zero rect, display none, visibility hidden, effective opacity <= 0 (including ancestors); `videoAtPoint` also skips `pointer-events: none`.

- [x] **Step 1: Add failing tests**
  - `preview video outside player root is ignored on standard page` — click video without player root on `www.twitch.tv` → `paused=false`, propagation not stopped.
  - `preview video is accepted on player.twitch.tv embed` — same on `player.twitch.tv` → paused.
  - `plain div pointer control inside player does not toggle video` — div with `cursor:pointer`/`onclick` inside player → no toggle, click stopped? (not stopped).
  - `role=checkbox control over video does not toggle` — `<div role="checkbox">` inside player → no toggle.
  - `child of onclick control cancels pending click` — pending video A + pointerdown on span inside `div[onclick]` outside player → pending cleared.
  - `opacity 0 ad does not block clicks` and `hidden video is not toggled` — mock computed opacity 0 → click still toggles / no block.
  - `hidden scoped play button is skipped` — zero-rect scoped button → visible global button or media fallback used, hidden clickCount 0.
  - `responsive embed double click still swallows dblclick` optional.

- [x] **Step 2: Run tests, verify RED** with `node --test tests/content.test.js`.

- [x] **Step 3: Implement**
  - Expand shared ARIA role selector; use in bridge and `hasInteractiveHint`; keep `IGNORE_SELECTOR` semantic controls.
  - Use `hasInteractiveHint` (with `target.closest('[onclick]')`) in `isLikelyInteractive` and surface classification; preserve big-play overlay exception and content-gate exclusion.
  - Require player root in `videoAtPoint` except `isKnownPlayerEmbed()`.
  - Update `onDoubleClick` surface check to use `isVideoSurfaceTarget` and allow no-root embeds.
  - Extend `isVisible` with opacity walk (default missing opacity = visible); skip `pointer-events:none` videos in `videoAtPoint`.
  - `findPlayerButton` require `isVisible(scoped)` before returning scoped match.
  - Remove unconditional `img, svg` from `isExtensionBackgroundTarget` interactive list; keep interactive hints (`role`, `onclick` ancestor, cursor, tabindex, draggable) and keep `canvas`/`video` conservative.

- [x] **Step 4: Run tests GREEN.**

---

### Task 2: Per-video cancellation/state, slow double-click, collection identity

**Files:**
- Modify: `src/content.js` (`playbackRestoreToken`, `fullscreenToggleToken`, `clearPendingClick`, `applyPlaybackState`, `handleVideoClick`, `toggleFullscreen`, `pageIdentity`, `onPointerDown`, `onKeyDown`, wheel/fullscreen listeners, `onExtensionFrameClick` cancel branch)
- Test: `tests/content.test.js`

**Interfaces:**
- `playbackRestoreTokens: WeakMap<Element, object>`, `playbackRestoreEpoch`; `cancelPlaybackRestore(video?)` deletes one or increments epoch.
- `fullscreenToggleTokens: WeakMap<Element, object>`, `fullscreenToggleEpoch`; `cancelFullscreenFallback(video?)`.
- `recentSingleClicks: WeakMap<Element, {wasPaused, identity, at}>` with `DBLCLICK_REMEMBER_TTL = 5000`.
- `associatedVideoForEvent(event)`, `videosAtPoint(x,y)`.
- `pageIdentity()` includes `collection` query param.

- [x] **Step 1: Add failing tests**
  - `pending click on player A survives pointerdown on player B control` — A pauses after 400 ms.
  - `slow double click restore on A survives pointerdown on B` — restore retry still resumes A.
  - `fullscreen fallback on A survives double click on B` — A `requestFullscreenCalls === 1`.
  - `Space cancels pending fullscreen fallback` — queued fallback not executed after keydown.
  - `slow double click after PENDING_TTL restores playback` — first click at t=0, cleanup at 1200, detail=2 at t=1300 → fullscreen 1 and resumed.
  - `collection query change discards pending click` — `?collection=a` → `?collection=b` → no toggle.

- [x] **Step 2: Run tests RED.**

- [x] **Step 3: Implement per-video tokens + scoped cancel**
  - Replace globals with WeakMap tokens + epoch checks.
  - `handleVideoClick` cancels only its video's restore; double click handles recent state if pending gone.
  - Pointerdown: determine associated video/player; cancel only that video's pending/restore/fullscreen; outside players global fallback for interactive/background.
  - Keydown trusted: cancel all playback restores, fullscreen fallback, pending clicks.
  - Wheel trusted: cancel restore for associated video or global if outside.
  - fullscreenchange trusted: cancel all fullscreen fallbacks.
  - Extension cancel: only clear pending/restore/fullscreen for videos overlapping source frame rect or same player root; ignore if none.

- [x] **Step 4: Run tests GREEN.**

---

### Task 3: Extension message hardening, ad suppression, forwarded double-click

**Files:**
- Modify: `src/content.js` (origin/host helpers, `isExtensionOrigin`, `isExtensionFrame`, `parentTargetOrigin`, post helpers, `isDuplicateForwardedClick`, `onExtensionFrameClick`, nested relay, `onClick`, `onExtensionFrameClick`, `resolveForwardedTarget`, `hasUserActivation`, rate limiter, `onSyntheticExtensionDoubleClick` marker)
- Test: `tests/content.test.js`

**Interfaces:**
- `isExtensionOrigin(origin)` and `isExtensionFrame(element)` require `https:`, host `ext-twitch.tv`/subdomain, port empty/443.
- `isTwitchHost(hostname)` apex/subdomain check; `isAllowedParentOrigin(origin)` only https Twitch or extension host, no non-default port.
- `parentTargetOrigin()` returns concrete allowed origin from `ancestorOrigins[0]`, else `document.referrer` origin if allowed, else `null`; post helpers no-op on null.
- `FORWARDED_ID_PATTERN`, max 128 chars; `isValidForwardedId(id)`; `allowForwardedMessage(source)` WeakMap rate window (20/sec/source); `hasUserActivation()` true if API unavailable, else `navigator.userActivation.isActive`.
- `onClick`: for ad-covered video surface, stop propagation/immediate propagation without playback toggle; controls/links/CTAs untouched.
- `onExtensionFrameClick`: reject `event.isTrusted === false`, invalid origin/frame, no activation, rate limit; validate cancel geometry overlap; validate detail/id/point/video before dedup; require prior matching pending click for forwarded `detail===2`; set `lastForwardedDoubleClickTime` from actual `handleVideoClick()` result.
- Nested relay: same schema/id/detail/point validation, activation, rate limit before forwarding.

- [x] **Step 1: Add/update failing tests**
  - Update harness `fireWinMessage` to `isTrusted: true`; update ancestor origin tests for fail-closed null/no message and Twitch referrer fallback; update bridge tests to set allowed parent origins; update `extension bridge uses ancestor origin when available` expectation.
  - Tests: `http extension origin rejected`; `non-default port extension origin rejected`; `non-Twitch parent receives no message`; `opaque ancestor origin receives no message`; `referrer fallback posts to Twitch origin`.
  - `oversized id rejected before dedup`; `missing id rejected`; `invalid detail with huge id not stored`; `forwarded detail=2 without prior click rejected`; `extension message flood rate limited`; `user activation inactive rejects forwarded click`; `synthetic MessageEvent rejected`.
  - `ad click on video is swallowed without toggling`; `ad CTA button click is not swallowed`; `forwarded detail=1 + detail=1 suppresses synthetic dblclick`.
  - `cancel from frame not overlapping video does not clear player A pending` and `cancel from overlapping frame clears matching player only`.

- [x] **Step 2: Run tests RED.**

- [x] **Step 3: Implement validation/origin/ad/marker/rate limit/activation.**
  - Use shared `isExtensionHost` plus scheme/port validation.
  - Validate message before dedup; dedup only valid click payloads; require valid id for click; cancel no id but validate frame overlap.
  - Apply `hasUserActivation()` to forwarded click/cancel (tests mock `navigator` when needed; absent navigator in harness allows).
  - Ad suppression in `onClick` using `isVideoSurfaceTarget`.
  - Marker set from `handleVideoClick` result.
  - Update `isDuplicateForwardedClick` to bounded map (keep 100) with valid id only.

- [x] **Step 4: Run tests GREEN.**

---

### Task 4: Docs, test-quality, CI

**Files:**
- Modify: `tests/content.test.js` ad test (real assertions), `tests/README.md` coverage, `README.md`, `README.en.md`, `CHANGELOG.md`, `BROWSER_TEST_REPORT.md`, `FIX_PROGRESS.md`, `TECHNICAL_IMPROVEMENTS.md`
- Create: `.github/workflows/checks.yml`

- [x] **Step 1:** Replace no-assert ad test with real assertions (no toggle + propagation stopped).
- [x] **Step 2:** Update test counts/limitations in docs; RU/EN parity; note real browser verification gaps remain.
- [x] **Step 3:** Add minimal GitHub Actions workflow: `node --check src/content.js`, manifest JSON parse, `node --test tests/content.test.js`.
- [x] **Step 4:** Run `node --check`, manifest parse, full test suite, `git diff --check`.

---

### Task 5: Independent review + verification gate

- [x] Dispatch fresh code/security review subagent on final diff/worktree.
- [x] Address Critical/Important findings; rerun all checks.
- [x] Final report: changed files, checks with actual output, regressions verified/unverified, limits, skills used, Context7 usage.

## Self-Review

- Spec coverage: all 13 A-findings, 5 N-findings, 5 F-findings mapped to Tasks 1–3/4.
- Interfaces consistent: shared helper names defined once; WeakMap tokens per video; parent origin fail-closed.
- Review focus: tests cover multi-player, malformed messages, ad surface, preview/hidden controls, slow double click.
- No commits planned per project rule.
