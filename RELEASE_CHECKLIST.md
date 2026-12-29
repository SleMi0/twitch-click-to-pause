# Release Checklist - Twitch Click to Pause

**Prepared release:** `v1.1.3` (`twitch-click-to-pause-v1.1.3.zip`)
**Release commit:** `d528dcdb7d33cf4e088710ded8970badb858c1c5` (`chore: release v1.1.3`)
**Tag:** `v1.1.3` (annotated, local; not pushed yet)
**Asset:** `twitch-click-to-pause-v1.1.3.zip`, 26946 bytes
**SHA256:** `9B14727944C88B949B4C30B145E601E592368471FB9DF6E2D8DBF94F34D38003`
**Release URL (after publishing):** https://github.com/SleMi0/twitch-click-to-pause/releases/tag/v1.1.3
**Status:** prepared locally; publication is pending real-browser smoke, push of `main`/tag, and GitHub Release creation.

## 1. Preconditions (v1.1.3)

- [x] All intended code fixes committed/reviewed (independent review; final review Important/Minor findings fixed with RED->GREEN tests).
- [x] `node --check src/content.js` passes.
- [x] `manifest.json` parses and is valid MV3; `"version"` is `1.1.3`.
- [x] `node --test tests/content.test.js` passes (**95/95**).
- [x] Security review: no permissions, host permissions, network requests, storage, remote code, analytics, or telemetry added.
- [x] ZIP contains only distribution files; every extracted entry SHA256 matches the working tree (manifest, source, icons, READMEs, LICENSE).
- [x] ZIP SHA256 and size recorded above.
- [ ] Real Chrome/Twitch smoke for v1.1.3 (Live/VOD/Clip, SPA, extension overlay, fullscreen, ads) — **NOT RUN**; required before publishing per section 5. Real browser behavior of `navigator.userActivation` propagation from extension iframes is also unverified.
- [ ] Real ad insertion — **BLOCKED** (not observed); release notes must not claim ad support.
- [ ] Extracted v1.1.3 ZIP loaded unpacked in a real browser — **NOT RUN** for this release prep.

## 2. Version decision

- [x] Patch release: `1.1.2` -> `1.1.3` (bug fixes and hardening; no new permissions or manifest structure changes).
- [x] Updated `manifest.json` `"version"` to `1.1.3`.
- [x] Updated `README.md` / `README.en.md` release example to `v1.1.3`.
- [x] Moved `CHANGELOG.md` `Unreleased` section to `[1.1.3] - 2026-12-29`; test count 95.
- [x] Kept `manifest_version: 3`; no permissions added.

## 3. ZIP contents

Included:

```text
manifest.json
src/content.js
icons/icon16.png
icons/icon32.png
icons/icon48.png
icons/icon128.png
README.md
README.en.md
LICENSE
```

Excluded: `tests/`, `AGENTS.md`, audit/report/plan documents, `FIX_PROGRESS.md`, `TECHNICAL_IMPROVEMENTS.md`, `BROWSER_TEST_REPORT.md`, `MANUAL_TEST_CHECKLIST.md`, `RELEASE_CHECKLIST.md`, `CHANGELOG.md`, `opencode.json`, `.github/`, `.zip`, logs, screenshots, profiles, temp artifacts.

- [x] ZIP has no extra files; `manifest.json` is at the archive root.
- [x] Every entry SHA256 matches the working tree at release commit `d528dcd`.
- [ ] ZIP size and SHA256 re-verified after downloading from GitHub Release (pending publication).

## 4. Publish steps (pending)

- [ ] Push `main` and tag `v1.1.3`:
  ```bash
  git push origin main
  git push origin v1.1.3
  ```
- [ ] Create GitHub Release `v1.1.3` with asset `twitch-click-to-pause-v1.1.3.zip` and notes from `CHANGELOG.md` `[1.1.3]`.
- [ ] Download the attached asset, verify SHA256 `9B14727944C88B949B4C30B145E601E592368471FB9DF6E2D8DBF94F34D38003` and size `26946`.
- [ ] Record publication verification and keep previous release for rollback.
- [ ] Do not claim ads/real-browser coverage in release notes; list known limitations below.

## 5. Do not publish if

- Real Chrome/Twitch smoke is incomplete. **Currently triggered:** v1.1.3 browser smoke has not been run; complete it before pressing Publish.
- Ads were not tested and the release notes claim ad support. **Not triggered:** ads remain best-effort/BLOCKED and notes do not claim ad support.
- `tests/` or audit/doc artifacts are included in the ZIP. **Not triggered:** ZIP contains only the nine distribution files listed above.
- Version/permissions/manifest were changed without review. **Not triggered:** version is the only manifest metadata change; no permissions.
- Release notes claim native `dblclick` during ads or real extension activation propagation was verified. **Not triggered** if notes/limitations from CHANGELOG/README are used.

## 6. Known limitations to announce

- Ads: detection is best-effort/BLOCKED; real ad insertion not tested; native `dblclick` during ads is not intercepted.
- Extension overlays require transient user activation and an allowed HTTPS parent; real Chrome activation propagation from extension frames was not re-verified for v1.1.3.
- `about:blank`/`srcdoc` extension frames, mobile/touch, real modal/multi-player, scaled iframe rotation/skew are manual/unverified.
- Same-URL stream swap, live reconnect timing, and fullscreen/theater behavior depend on Twitch/browser and remain manual checks.

## Previous release (v1.1.2)

- Asset: `twitch-click-to-pause-v1.1.2.zip`, 23476 bytes, SHA256 `3AE2FE06A0C8DCBC5B9870BBE11812C3CD8F2236DEFBEFAB1C1F29C071DD0AA4`, release commit `89e3762e9cb0ef3be49ab3591d5eb0809b49168c`.
- Tag `v1.1.2` points to `89e3762`; published at https://github.com/SleMi0/twitch-click-to-pause/releases/tag/v1.1.2.
- Verification details: `BROWSER_TEST_REPORT.md` sections 1-12; 56 tests at that release.

## Earlier release (v1.1.1)

- Asset: `twitch-click-to-pause-v1.1.1.zip`, 22486 bytes, SHA256 `FD1F318B9EF7767E96DC43093036329C3D2DC97096B2B61B734EB538E5513247`, release commit `1e3ddecd031eb46c67fad617ab410b9d3808ea0a`.
- Verification details: `BROWSER_TEST_REPORT.md` sections 1-11.
