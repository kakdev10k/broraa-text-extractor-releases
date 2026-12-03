# Changelog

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
