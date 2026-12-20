---
name: website-to-tv
description: Convert, wrap, harden, and verify a website for Smart TV 10-foot viewing (Android TV, Google TV, Fire TV, Samsung Tizen, LG webOS). Use when wrapping a web app in a TV WebView/widget, adding D-pad spatial navigation or virtual cursor fallback, hardening popups and iframe policies, fixing fullscreen/Back-button handling, writing TV-safe CSS, or testing TV UX at 1920x1080 without physical hardware.
license: MIT
compatibility: "Agent Skills specification; works with Antigravity, Claude Code, Cursor, Codex, and compatible coding agents. Zero runtime dependencies."
metadata:
  version: "1.0.2"
---

# Website to TV

Turn an authorized website or web application into a reliable, remote-friendly **10-foot Smart TV experience** without losing video playback, security boundaries, or maintainable testing.

This skill uses progressive disclosure: keep this workflow handy and open the linked files in `references/` and `templates/` only for the step you are implementing.

## When to Use

- Wrapping a web app into an Android TV / Google TV / Fire TV WebView app (`.apk`/`.aab`).
- Packaging a web app for Samsung Tizen (`.wgt`) or LG webOS (`.ipk`).
- Designing or injecting 10-foot UI adjustments: overscan safe areas, high-contrast focus rings, D-pad 2D spatial navigation, and virtual cursor fallback.
- Blocking unsolicited popups, `window.open`, `target="_blank"`, and off-domain top-level redirects while preserving legitimate cross-origin video embed `<iframe>` players.
- Fixing fullscreen video transitions, Back-button navigation stacks, and hardware media-key forwarding.
- Testing a TV web wrapper reproducibly at `1920x1080` with keyboard-only controls before touching any real TV.

## When Not to Use

- **Roku** or **Apple tvOS** projects expecting a generic embedded browser/WebView wrapper — neither platform permits wrapping arbitrary websites via a public WebView. Build a native client (BrightScript/SceneGraph or SwiftUI/TVMLKit) consuming structured feeds/APIs instead.
- Sites you do not own or are not authorized to wrap or display.
- Requests to bypass, auto-solve, strip, or spoof CAPTCHAs, Turnstile, DRM, paywalls, or anti-bot protections.
- Simple desktop/mobile responsive CSS tweaks with no remote-control or TV-platform requirements.

## Platform Compatibility Matrix

Summary overview — read [references/platform-matrix.md](references/platform-matrix.md) for engine details, codec/DRM notes, packaging tools, and input quirks.

| Platform | Package | Web Engine / Wrapper Support | Input Model | Typical Distribution |
| --- | --- | --- | --- | --- |
| Android TV / Google TV | `.apk` / `.aab` | System Chromium WebView (supported) | D-pad + media keys + optional cursor | Google Play TV / `adb install` |
| Amazon Fire TV | `.apk` | Fire OS WebView (Chromium-based, older baseline) | D-pad + media keys + optional cursor | Amazon Appstore / `adb install` |
| Samsung Tizen | `.wgt` | Tizen Chromium Web Engine (supported) | D-pad + registered TV/media keys | Samsung Seller Office / `sdb` |
| LG webOS | `.ipk` | webOS WAM / Chromium (supported) | Magic Remote pointer + 5-way D-pad | LG Content Store / `ares-install` |
| Roku | `.zip` (native) | **None** (no arbitrary HTML/WebView) | D-pad + media keys | Roku Channel Store / Dev Installer |
| Apple tvOS | `.ipa` (native) | **None** (no public `WKWebView` API) | Siri Remote touch/D-pad + media keys | App Store / Xcode / TestFlight |

## End-to-End 7-Step Workflow

### Step 1: Platform & Feasibility Check

1. Confirm target TV platform(s), OS versions, DRM requirements, and codecs using [references/platform-matrix.md](references/platform-matrix.md).
2. Verify whether a web wrapper is viable on the target platform (stop and recommend a native client for Roku or tvOS).
3. Identify the authorized target origin(s), any required third-party embed/CDN origins for video `<iframe>` playback, and authentication/session requirements (cookies, OAuth, or manual one-time anti-bot checks).
4. Record the platform's exact Back-button, fullscreen, and media-key APIs before writing code.

### Step 2: Harden URL, Scheme, and Popup Policy

1. Allowlist only `http:` and `https:` schemes for navigation; block `intent:`, `market:`, `file:`, `content:`, `javascript:`, `tel:`, `mailto:`, and unknown custom schemes.
2. Parse and compare normalized hostnames (never substring checks like `url.includes(...)`).
3. Maintain separate rules for:
   - **Top-level navigations**: restrict to approved app origin(s); fail closed on unknown domains.
   - **Popups (`window.open`, `target="_blank"`)**: intercept in both JS and native WebView callbacks; route approved same-origin URLs in-frame and block unsolicited external popups.
   - **Subframes (`<iframe>`)**: allow legitimate cross-origin video embed players without enabling `allow-top-navigation` or runaway popups.
4. Redact query parameters, fragments, tokens, and cookies from any policy diagnostic logs.
5. Follow the full architecture and test matrix in [references/popup-and-iframe-policy.md](references/popup-and-iframe-policy.md).

### Step 3: Inject 10-Foot UI, D-Pad Navigation & Virtual Cursor

1. Start with [templates/tv-safe.css](templates/tv-safe.css) to apply overscan safe areas (`5%` inset / `48dp x 27dp` guideline), high-contrast focus rings (`>= 3px`, `>= 3:1` contrast), smooth scrolling, and hidden pointer-only chrome when idle.
2. Implement 2D spatial navigation using overlap-weighted directional scoring, visible/occluded filtering, and `scrollIntoView` handling as detailed in [references/spatial-navigation.md](references/spatial-navigation.md).
3. Handle modal and player focus traps cleanly: scope D-pad movement inside the active dialog/player, keep `Escape`/`Back` high priority, and restore focus to the opener on close.
4. Provide a toggleable **virtual cursor fallback** for unfocusable widgets, canvas controls, third-party embeds, or manual one-time anti-bot challenges (with cookie persistence).

### Step 4: Configure Media Playback, Fullscreen & Back-Button Rules

1. Wire native fullscreen transitions (e.g., Android `WebChromeClient.onShowCustomView` / `onHideCustomView`, or platform fullscreen APIs) with landscape lock, system-UI hiding, and keep-screen-on while playing.
2. Forward hardware media keys (`Play/Pause`, `Play`, `Pause`, `Rewind`, `FastForward`, `Stop`, `Next`, `Previous`) to `<video>` / Media Session API without double-firing if the page already handles them.
3. Enforce a deterministic Back-button stack:
   1. Exit fullscreen video if active.
   2. Dismiss active modal, menu, or overlay and restore focus.
   3. Disable virtual cursor mode if active (or per explicit user UX).
   4. Navigate web history (`canGoBack()` -> `goBack()`) if history stays on allowlisted origins.
   5. At app root, prompt or require double-press confirmation before exiting.

### Step 5: Run Isolated 1920x1080 Keyboard-Only Verification

1. Build a deterministic local mock site on `127.0.0.1` covering shelves/grids, modal dialogs, fullscreen playback, cross-origin embed `<iframe>` (second local port), trap popups/redirects, and bad schemes.
2. Run Playwright at `1920x1080` (`hasTouch: false`) using **keyboard-only** input (`Arrow*`, `Enter`, `Escape`, `Backspace`, media keys) and inspect screenshots with an overscan overlay.
3. Run unit tests for URL/scheme/popup policy, Back-button state machine, key-event mapping, and log redaction.
4. See [references/testing-without-tv.md](references/testing-without-tv.md) for the mock-site blueprint, Playwright skeleton, and unit test matrix.

### Step 6: Optional Emulator / Hardware Verification (Permission-Gated)

1. Verify in an emulator/simulator first when available (Android TV AVD, Tizen TV Emulator, webOS TV Simulator).
2. **Always obtain explicit user permission** before connecting to, installing on, or modifying any real TV or LAN device.
3. On real hardware, check IR/Bluetooth D-pad repeat rate, panel overscan modes, hardware codec/audio sync, DRM playback, cookie persistence across cold restart, and sleep/wake recovery.

### Step 7: Sideload, Package & Rollback Guide

1. Document the exact build/package artifact (`.apk`, `.wgt`, `.ipk`), target architecture/OS minimum, and signing requirements.
2. Document developer-mode enablement, install command with placeholders (`<TV_IP>`, `<PACKAGE_ID>`, `<ARTIFACT_PATH>`), and launch verification.
3. Always provide a one-command rollback/uninstall path (e.g., `adb uninstall <PACKAGE_ID>`, `sdb uninstall <APP_ID>`, `ares-install -r <APP_ID>`) and note how to clear app cookies/cache cleanly if a session breaks.

## Verification Checklist (Pass/Fail Gates)

| Gate | Requirement | Status |
| --- | --- | --- |
| Platform fit | Target platform supports web wrapper (or native path documented for Roku/tvOS). | Pass / Fail |
| Scheme safety | Only `http:` / `https:` navigations allowed; `intent:`, `file:`, `javascript:`, custom schemes blocked. | Pass / Fail |
| Popup & redirect safety | `window.open`, `target="_blank"`, and off-domain top-level redirects blocked without trapping user. | Pass / Fail |
| Embed preservation | Legitimate cross-origin video embed `<iframe>` loads and plays cleanly. | Pass / Fail |
| 10-foot visibility | Key UI stays inside `5%` overscan safe area; body text readable at 1080p; pointer-only chrome hidden when idle. | Pass / Fail |
| Focus visibility | Focus ring is `>= 3px`, `>= 3:1` contrast over light and dark surfaces, never lost or clipped. | Pass / Fail |
| Full keyboard/D-pad flow | Core journeys (browse, search, modal, play, pause, seek, exit) complete with zero mouse input. | Pass / Fail |
| Back-button stack | Fullscreen -> overlay -> cursor -> history -> exit confirmation works deterministically. | Pass / Fail |
| Media keys | Hardware Play/Pause/FF/RW keys control playback without double-triggering. | Pass / Fail |
| Anti-bot compliance | Zero CAPTCHA/Turnstile bypass code; manual cursor completion + cookie persistence works. | Pass / Fail |
| Secret/leak hygiene | No hard-coded credentials, private LAN IPs, local user paths, or unredacted URL logs. | Pass / Fail |
| Rollback ready | Uninstall/rollback command verified and documented alongside install steps. | Pass / Fail |

## Common Pitfalls & Anti-Patterns

- **Blanket cross-origin blocking**: Blocking all cross-origin requests breaks legitimate video embed `<iframe>` players, HLS/DASH segments, subtitles, and CDN scripts. Gate top-level navigations separately from subframes.
- **Substring hostname matching**: `url.contains("example.com")` matches `example.com.attacker.test`. Always parse with a URL/URI parser and match normalized hostnames or dot-bounded suffixes.
- **Mouse-only assumptions**: Hover-revealed play buttons, tiny `16px` close icons, and invisible scrollbars make TV navigation impossible. Always provide focus-visible states and an explicit cursor fallback.
- **Broken fullscreen Back stack**: Forgetting to exit fullscreen before calling `webView.goBack()` leaves audio playing behind a previous page or freezes the renderer.
- **Relying on `alert()`/`confirm()` popups**: Native browser modal dialogs often render poorly or steal focus on TV WebViews. Use styled HTML or native TV confirmation dialogs.
- **Forgetting WebView user-agent/viewport tuning**: Sending a mobile user agent or ignoring `useWideViewPort` causes cramped phone layouts on a 55-inch screen.
- **Ignoring overscan**: Placing corner close buttons or titles at `0px` clips them on older panels with HDMI scaling enabled.
- **Assuming Roku/tvOS support WebView**: Planning a WebView wrapper for Roku or tvOS wastes effort; validate platform feasibility in Step 1.

## Safety & Compliance Rules

1. **No CAPTCHA / anti-bot bypass**: Never bypass, solve, auto-click, wait out programmatically, proxy-strip, or spoof CAPTCHAs, Cloudflare Turnstile, or anti-bot verification gates. When a legitimate site presents a one-time challenge, let the user complete it manually via the virtual cursor and persist the resulting session cookie in the wrapper's standard cookie store.
2. **No hard-coded secrets or private LAN IPs**: Never embed API keys, tokens, credentials, local machine paths, or private LAN IP addresses in published wrappers, configs, or logs. Use runtime configuration and placeholders (`<TV_IP>`).
3. **No unsolicited external popups**: Fail closed on unknown external popups, redirects, and non-HTTP(S) intent schemes.
4. **Authorized targets only**: Only build wrappers for websites the user owns or is authorized to access/display, and respect site terms, DRM, and copyright protections.
5. **Permission-gated device testing**: Never scan a LAN, pair with, install onto, or modify a real TV without explicit user confirmation for that specific action and device.

## Bundled References & Templates

- [references/platform-matrix.md](references/platform-matrix.md) — Engine, codec/DRM, packaging, and input comparison across Android TV, Fire TV, Tizen, webOS, Roku, and tvOS.
- [references/spatial-navigation.md](references/spatial-navigation.md) — 2D spatial scoring algorithm, overscan safe areas, focus contrast, modal/player focus traps, virtual cursor fallback, and media-key forwarding.
- [references/popup-and-iframe-policy.md](references/popup-and-iframe-policy.md) — Popup, `target="_blank"`, scheme allowlisting, top-level redirect hardening, and cross-origin video embed `<iframe>` preservation.
- [references/testing-without-tv.md](references/testing-without-tv.md) — Deterministic local mock site, Playwright 1920x1080 keyboard-only suite, JVM/unit test matrix, and permission-gated real-TV checklist.
- [templates/tv-safe.css](templates/tv-safe.css) — Drop-in zero-dependency CSS for overscan safety, high-contrast focus rings, smooth scrolling, and TV-mode chrome hiding.
