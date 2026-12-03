# Changelog

## 1.1.2 — 2026-12-04

- Added an accessible Settings gear button to the toolbar popup, opening Settings directly.
- Reworked the popup into a compact 560px layout with side-by-side mode/filename fields, preview-header Copy Text, and visible download actions/footer. Text scrolling stays within the preview; long titles and warnings keep their full values and tooltips.
- Workspace shortcuts now reuse the existing dashboard through the extension-context API, focus its window and select the requested section without reloading or losing queue state. No additional permissions are required.
- Added browser checks for direct Settings access, dashboard reuse and layout at 560px/480px in dark and light themes.

## 1.1.1 — 2026-12-04

- Chapter Number Only now converts standard Chinese numerals into digits, including simplified/traditional and financial forms: `第二百二十三章阴魂不散` becomes `223.txt`.
- Chapter numbers take priority over preceding volume numbers. Existing Arabic digits, zero padding, filename prefixes/suffixes and the other filename formats are preserved.
- Added 25 conversion/fallback tests and a live browser check of `/read/75519`, verifying the saved disk filename and unchanged detected heading.

## 1.1.0 — 2026-12-04

- Added adaptive per-origin pacing, one active page per website, shared server cooldowns and periodic rests for large queues.
- Transient retries now use a 30-second base wait, exponential backoff and server-provided Retry-After deadlines. Repeated failed recovery attempts trigger a clear safety pause instead of cascading through hundreds of URLs.
- Persisted cooldowns and pause reasons across recovery; Resume applies newly saved settings without erasing wait deadlines or retry budgets.
- Bulk retry preserves successful downloads and skips permanent HTTP errors while allowing explicit retry after restrictions are reviewed.
- Added cooldown countdowns and attempt details. Timer updates no longer rebuild the entire queue table every second.
- Added deterministic 1,000-row outage tests and a real-browser HTTP 500/Retry-After/recovery test. Build scripts now derive the ZIP version from the manifest.

## 1.0.0 — 2026-12-03

- Filename compatibility fix: persist each pending filename and suggest it at Chrome's filename-determination event; detect UUID filenames on disk and expose a retryable naming error. Recovery also checks earlier UUID-named transfers. Added real filesystem regression tests with a conflicting extension, native Chrome naming, Chinese/Khmer and duplicate names. Main browser tests now use native download behavior and assert actual disk filenames.

- Installation fix: defer HTTP listeners until optional website access is granted, scope them to granted origins, and unregister when access is revoked. This prevents Chrome's missing-host-permissions warning without requesting access to all websites.

- Initial Manifest V3 extension with a compact popup and a dedicated batch workspace.
- Verified yue-dux adapter, semantic extraction, bundled Mozilla Readability, visible text fallback and restriction/error handling.
- Unicode-safe smart filenames, prefixes/suffixes, seven naming formats and duplicate protection.
- Recoverable queue with controlled inactive tabs, delay/concurrency/timeouts/retries, pause/resume/stop and origin permissions.
- UTF-8 TXT, local ZIP and ordered combined TXT exports, with Chrome completion tracking.
- IndexedDB text storage, local searchable history, settings and dark/light themes.
- Automated core/extraction/queue tests and real Chromium integration tests.
