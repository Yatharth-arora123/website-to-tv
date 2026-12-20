# Smart TV Platform Matrix

Detailed comparison for deciding whether a website wrapper is feasible, which engine/runtime it runs on, and which packaging, media, and input quirks apply.

## Quick Comparison

| Dimension | Android TV / Google TV | Amazon Fire TV | Samsung Tizen | LG webOS | Roku | Apple tvOS |
| --- | --- | --- | --- | --- | --- | --- |
| **Arbitrary WebView / Web Wrapper** | Yes (`android.webkit.WebView`) | Yes (Fire OS WebView) | Yes (Tizen Web App / Chromium) | Yes (webOS WAM / Chromium) | **No** | **No** |
| **Package Format** | `.apk` / `.aab` | `.apk` | `.wgt` | `.ipk` | `.zip` (BrightScript) | `.ipa` (Xcode) |
| **Primary Stack** | Kotlin/Java + WebView | Kotlin/Java + WebView | HTML/JS/CSS + `config.xml` | HTML/JS/CSS + `appinfo.json` | BrightScript + SceneGraph | Swift/SwiftUI (or TVMLKit) |
| **Engine Freshness** | Modern evergreen Chromium (Play-updated on most Google TV devices) | Chromium-based; often trails Play WebView by several versions | Tied to TV firmware year (older models freeze on older Chromium) | Tied to TV firmware year (older models freeze on older Chromium) | No browser engine | No public `WKWebView` |
| **Primary DRM** | Widevine (L3 common in WebView; L1 hardware-dependent) | Widevine | PlayReady / Widevine | Widevine / PlayReady | PlayReady / Widevine | FairPlay Streaming |
| **Input Quirks** | Standard `KeyEvent` D-pad + media keys | Same base APIs; Home/Voice reserved | Must register TV/media keys via `tizen.tvinputdevice` | Magic Remote switches pointer vs 5-way D-pad dynamically | Remote mapped to BrightScript keys | Siri Remote swipe/click/D-pad |
| **Sideloading Tool** | `adb install` | `adb install` | `sdb install` / `tizen install` | `ares-install` | Web Developer Application Installer | Xcode / TestFlight |
| **Recommended Verdict** | **Best overall for web wrappers** | **Good** (test older JS/CSS features) | **Good** (pin compat matrix to TV year) | **Good** (design for pointer + D-pad) | **Build native SceneGraph app** | **Build native SwiftUI/UIKit app** |

## Platform Deep Dives

### 1. Android TV / Google TV

- **Engine**: System `android.webkit.WebView` (typically Chromium-based, updated via Play Store on certified Google TV devices; older AOSP boxes may freeze on older builds).
- **Manifest Requirements**:
  - Declare `<uses-feature android:name="android.software.leanback" android:required="true" />` (or `false` if targeting both mobile and TV).
  - Add `android.intent.category.LEANBACK_LAUNCHER` to the main launcher activity and provide a `320x180` TV banner drawable.
  - Set `android:screenOrientation="landscape"` and `android:configChanges="orientation|screenSize|keyboardHidden"` (or handle config changes properly in your architecture).
- **Essential WebView Settings**:
  - `javaScriptEnabled = true` and `domStorageEnabled = true` (only when required by the target app).
  - `mediaPlaybackRequiresUserGesture = false` (if starting player controls smoothly from remote OK/Play).
  - `useWideViewPort = true` and `loadWithOverviewMode = true` so `1920x1080` desktop layouts render cleanly instead of mobile widths.
  - `setSupportMultipleWindows(false)` or explicit `onCreateWindow` gate to control `target="_blank"` / `window.open`.
- **Fullscreen Video**: Implement `WebChromeClient.onShowCustomView` and `onHideCustomView` to attach the video surface to a fullscreen container, hide system bars, keep screen on, and unwind fullscreen on Back press.
- **Navigation & Media**: Intercept `dispatchKeyEvent` for D-pad, `KEYCODE_BACK`, media keys, and optional virtual-cursor toggle key.
- **Cookies & Persistence**: Standard `CookieManager.getInstance().setAcceptCookie(true)` and `flush()` on pause/stop so login sessions and manually completed one-time anti-bot challenges persist across restarts.
  - **Third-party cookies trade-off**: Leave `setAcceptThirdPartyCookies(webView, false)` by default to limit cross-site tracking and CSRF exposure. Enable `setAcceptThirdPartyCookies(webView, true)` *only* when an authorized cross-origin video embed or one-time anti-bot verification widget requires cross-site cookies to function.
- **Packaging & Rollback**:
  - Sideload: `adb connect <TV_IP>:5555 && adb install -r <ARTIFACT_PATH>` (user-authorized device only).
  - Rollback: `adb uninstall <PACKAGE_ID>`.
  - **Post-sideload hardening**: Disable ADB over TCP/IP (port `5555`, e.g., turn off Network Debugging / Wireless Debugging in Developer Options) and run `adb disconnect` once testing completes.

### 2. Amazon Fire TV

- **Engine**: Fire OS WebView (Chromium-based). Often lags several major Chromium versions behind Google TV; avoid relying solely on bleeding-edge CSS/JS features (e.g., check `:has()`, `popover`, or newer WebCodecs support before shipping).
- **Input & System Keys**: D-pad and media keys mirror Android `KeyEvent`. Never assume you can intercept the Home, Mic/Voice, or TV settings buttons.
- **Store Nuances**: Amazon Appstore has its own manifest/asset checks and excludes Google Play Services. Ensure fallback behavior does not crash when GMS is absent.
- **Media/DRM**: Test H.264/HEVC/HLS/DASH streams explicitly on target Fire OS hardware generation; software fallbacks can stutter on entry-level sticks.

### 3. Samsung Tizen

- **Engine**: Chromium-based Tizen Web Engine packaged as a signed `.wgt` widget archive.
- **Firmware Fragmentation**: Tizen TVs rarely upgrade major Chromium versions after release. Check the minimum TV model year you must support (e.g., Tizen 5.0–8.0) and transpile/polyfill accordingly.
- **Configuration (`config.xml`)**:
  - Declare `<tizen:application>`, required privileges (e.g., `http://tizen.org/privilege/internet`, `http://tizen.org/privilege/tv.inputdevice`), and `<access origin="..." subdomains="true"/>` allowlists explicitly instead of overly broad wildcards where practical.
  - Lock screen orientation and disable unwanted scrolling/bouncing.
- **Input Registration**: Non-directional remote keys (such as `MediaPlayPause`, `MediaPlay`, `MediaPause`, `MediaFastForward`, `MediaRewind`, `MediaStop`, color keys) are **not delivered to your page until registered** with `tizen.tvinputdevice.registerKey(...)`. The Return/Back key uses `keyCode === 10009`.
- **Packaging & Rollback**:
  - Enable Developer Mode on the TV with explicit user approval and configure the host IP.
  - Build/package with `tizen package -t wgt`, install via `sdb connect <TV_IP>` and `tizen install -n <ARTIFACT_PATH>`, uninstall via `tizen uninstall -p <PACKAGE_ID>`.
  - **Post-sideload hardening**: Disable Tizen Developer Mode and run `sdb disconnect` after testing completes so the TV does not remain open on the local network.

### 4. LG webOS

- **Engine**: webOS WAM (Web Application Manager), Chromium-based, packaged as an `.ipk` archive with `appinfo.json`.
- **Firmware Fragmentation**: Like Tizen, Chromium engine version is tied to the webOS release year. Verify ES syntax, CSS grid/clamp, and MSE/EME feature support for your minimum supported model year.
- **Magic Remote vs 5-Way D-Pad**:
  - LG Magic Remote switches seamlessly between free-air **pointer mode** and **5-way D-pad mode**.
  - Listen for `cursorStateChange` / mouse-vs-key transitions so your focus ring clears cleanly when the pointer moves and reappears cleanly when D-pad arrows are pressed.
- **Back Key**: webOS maps Back to `keyCode === 461` (`GoBack`). Exit the app at root via `webOS.platformBack()` (or `window.close()` fallback in older environments), not just `history.back()`.
- **Packaging & Rollback**:
  - Package with `ares-package <APP_DIR>`, install with `ares-install -d <DEVICE_NAME> <ARTIFACT_PATH>`, remove with `ares-install -d <DEVICE_NAME> -r <APP_ID>`.

### 5. Roku (No WebView Wrapper)

- **Reality Check**: Roku OS provides **no WebView, Chromium, or general HTML/CSS/JS rendering engine**. You cannot wrap or sideload an arbitrary website on Roku.
- **Viable Path**: Build a native **BrightScript + SceneGraph** channel consuming JSON/RSS/MRSS APIs and direct HLS/DASH stream URLs.
- **Packaging**: `.zip` archive uploaded through the Roku Developer Application Installer (Developer Mode enabled on the device) or published through the Roku Channel Store.
- **Recommendation**: Flag this immediately in Step 1 if a user requests "wrap my website for Roku."

### 6. Apple tvOS (No Public WebView)

- **Reality Check**: tvOS intentionally omits `WKWebView` / `UIWebView` from its public SDK. Apps attempting to use private WebKit APIs are rejected by App Store Review.
- **Viable Path**: Build a native **SwiftUI / UIKit** app (AVPlayer + AVKit for media, FairPlay Streaming for DRM) consuming structured backend APIs, or rely on AirPlay casting from iOS/macOS when appropriate.
- **Packaging**: `.ipa` built and signed via Xcode and distributed via TestFlight or App Store.

## Codec & DRM Compatibility Summary

Always confirm actual hardware decoding on your lowest target device tier — software decoding degrades quickly at 1080p/4K on TV SoCs.

| Media Feature | Android TV WebView | Fire TV | Tizen | webOS | Roku (Native) | tvOS (Native) |
| --- | --- | --- | --- | --- | --- | --- |
| H.264 / AVC | Broad | Broad | Broad | Broad | Broad | Broad |
| H.265 / HEVC | Hardware-dependent | Hardware-dependent | Model-year dependent | Model-year dependent | 4K models | Broad |
| VP9 | Common on newer models | Varies | Model-year dependent | Model-year dependent | Limited | Limited |
| AV1 | Newer chipsets only | Newer sticks/TVs only | Recent TV years only | Recent TV years only | Newer 4K models | Hardware-dependent |
| AAC audio | Broad | Broad | Broad | Broad | Broad | Broad |
| Opus audio | Broad (Chromium) | Good | Model-year dependent | Model-year dependent | Limited | Limited |
| HLS (`.m3u8`) | Via MSE/hls.js (native varies) | Via MSE/hls.js | Native / MSE | Native / MSE | Native | Native (preferred) |
| DASH (`.mpd`) | Via MSE/dash.js/Shaka | Via MSE | Native / MSE | Native / MSE | Native | Limited (use HLS) |
| Widevine | Yes (L3 typical in WebView) | Yes | Select years | Yes | Yes | No |
| PlayReady | Rare | Rare | Yes | Yes | Yes | No |
| FairPlay | No | No | No | No | No | Yes |

> **Practical rule**: Prefer **HLS + H.264 + AAC** as the universal compatibility baseline when you control the video pipeline, adding HEVC/AV1 or DASH/DRM variants only after verifying target hardware support.

## Platform Selection Checklist

- Need the fastest, highest-compatibility web wrapper? Start with **Android TV / Google TV**.
- Also shipping to living-room sticks in North America/Europe? Add **Fire TV** testing on an older Chromium baseline.
- Targeting smart TV app stores natively? Add **Tizen** and **webOS** using shared web code + thin platform adapters for Back, media keys, and pointer toggling.
- Asked to support **Roku** or **Apple tvOS**? Stop proposing a WebView wrapper and scope a native API-driven client instead.
