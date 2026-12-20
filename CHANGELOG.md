# Changelog

All notable changes to `website-to-tv` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.2] - 2026-12-20

### Fixed
- **`references/spatial-navigation.md`**: Kept `0.25 * |centerOffset|` for horizontal overlap (preserving same-row preference) and switched overlapping vertical candidates (`up`/`down`) to lexicographic `(dMain, |centerOffset|)` ordering so narrow stacked form controls (e.g., a `48px` checkbox under a `720px` input) are never skipped in either direction while aligned grid cards still win ties.
- **`references/testing-without-tv.md`**: Added stacked login/search form traversal case to the remote key mapping test matrix.

## [1.0.1] - 2026-12-20

### Security
- **`references/popup-and-iframe-policy.md`**:
  - Hardened `isAllowedOrigin(rawUrl, allowlist, options)` to default `allowedProtocols` to `['https:']`, compare effective ports explicitly (`443` / `80` or configured `port`), and disallow `includeSubdomains: true` for IPv4/IPv6 literals.
  - Updated Layer B click interceptor to handle non-`Element` event targets, inspect `<base target>` and arbitrary named window targets, intercept `<form target="_blank">` / `formtarget` submissions, and explicitly require `textContent` (never `innerHTML`) in `showBlockedBanner(...)`.
  - Expanded Android WebView hardening guidance: documented API 24+ requirement for `shouldOverrideUrlLoading(WebView, WebResourceRequest)`, initial HTML `<iframe src>` / non-GET caveats with `shouldInterceptRequest` trade-offs, `onCreateWindow` Option 2 timeout cleanup (`temp.destroy()`), `allowFileAccessFromFileURLs = false`, `allowUniversalAccessFromFileURLs = false`, `safeBrowsingEnabled = true` (API 26+), and `WebView.setWebContentsDebuggingEnabled(false)` for release builds.
  - Added policy test cases for same-host different-port blocking, HTTPS-to-HTTP downgrade blocking, embedded credentials, IP literal subdomain restriction, and form popups.
- **`references/platform-matrix.md`**:
  - Added post-sideload hardening reminders to disable ADB over TCP/IP (port `5555`) and Tizen Developer Mode after testing.
  - Documented `setAcceptThirdPartyCookies(webView, true)` trade-offs for cross-origin video embeds and one-time anti-bot widgets.
- **`references/testing-without-tv.md`**:
  - Strengthened Playwright popup test with `expect(context.pages()).toHaveLength(1)`.
  - Replaced substring iframe check with exact origin (`new URL(src!).origin`) and pathname assertions.
  - Added unit test matrix entries for different-port blocking, HTTPS-to-HTTP downgrades, embedded credentials, and IP literal subdomain restriction.

### Fixed & Changed
- **`templates/tv-safe.css`**:
  - Split `:focus-visible` into separate rule blocks from `.tv-focused` / `[data-tv-focused="true"]` (base, accent, and `.tv-card` rules) so Chromium `< 86` never drops focus rings.
  - Added static fallback declarations before `clamp()` (via `@supports`), `max()`, and `inset` for older Chromium engines (`< 79` / `< 87`) on Tizen and webOS TVs.
  - Removed permanent `will-change: transform` from `.tv-card` to save TV GPU memory.
  - Included `.tv-card`, `.tv-auto-hide`, and `.tv-virtual-cursor` in `@media (prefers-reduced-motion: reduce)` while keeping the virtual cursor's centering `transform` intact.
- **`references/spatial-navigation.md`**:
  - Cached ancestor `getComputedStyle()` lookups in a per-keypress `Map` inside `findNextFocusable` (plus standard `checkVisibility?.()` fast-path check) to reduce style/layout thrashing on low-end TV SoCs.
  - Filtered `[aria-disabled="true"]` and `fieldset[disabled]` descendants (respecting the first `<legend>` child) out of focusable candidates.

### Added
- `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`, and `.github/workflows/ci.yml` for open-source maintenance and automated hygiene checks.
- Clarified standalone-repo vs. subdirectory installation and linked governance docs in `README.md`.

## [1.0.0] - 2026-12-20

### Added
- Initial public release of the `website-to-tv` Agent Skill (`SKILL.md`).
- Reference guides: `platform-matrix.md`, `spatial-navigation.md`, `popup-and-iframe-policy.md`, and `testing-without-tv.md`.
- Zero-dependency 10-foot stylesheet baseline (`templates/tv-safe.css`).
- `README.md`, `CONTRIBUTING.md`, `LICENSE` (MIT), and `.gitignore`.
