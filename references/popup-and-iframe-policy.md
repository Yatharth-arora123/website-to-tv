# Popup, Redirect & Iframe Hardening Policy

TV web wrappers have no tab bar, no address bar, and no desktop window manager. A single stray `window.open`, `target="_blank"`, or off-domain redirect can strand a remote-only user on an unusable page or hand control to an unknown external app. Conversely, blocking *all* cross-origin requests breaks legitimate video embed `<iframe>` players.

This guide separates **top-level navigation**, **popups**, **subframes (`<iframe>`)**, and **schemes** so security stays strict while playback keeps working.

## 1. Threat Model & Core Distinctions

| Request Type | Typical Source | Risk on TV | Recommended Policy |
| --- | --- | --- | --- |
| **Main-frame HTTP(S) on app origin** | Normal navigation, pagination, auth flow | Low | **Allow** |
| **Main-frame HTTP(S) off-domain** | Ad click, redirect chain, footer link | High (strands user, untrusted site) | **Block** (fail closed) unless explicitly allowlisted |
| **Popup (`window.open` / `target="_blank"`)** | New-tab links, promos, third-party overlays | High (no tab bar, steals focus) | **Intercept**; route same-origin in-frame, block external |
| **Cross-origin `<iframe>` embed** | Video player host, DRM/CDN player widget | Medium | **Allow** approved embed origins (or scoped subframe policy) |
| **Non-HTTP(S) scheme** (`intent:`, `market:`, `file:`, `content:`, `javascript:`, `tel:`, `mailto:`, custom schemes) | Malicious link, mobile app deep-link | Critical (escape/RCE/crash on TV) | **Always block** |
| **Subresource requests** (`.m3u8`, `.mpd`, `.ts`, `.m4s`, `.vtt`, JS/CSS/images) | Video CDN, subtitles, posters | Low | **Allow** over HTTP(S) (use TLS/HTTPS whenever supported) |

## 2. Scheme Allowlisting & Host Normalization

Never use substring checks like `url.includes("example.com")` — they are trivially defeated by `https://example.com.attacker.test` or `https://attacker.test/?next=example.com`.

### Canonical Parsing Rules

1. Parse with the platform's real URL parser (`new URL(raw)` in JS, `java.net.URI` / `android.net.Uri` in Kotlin/Java). Reject malformed URLs immediately.
2. Require lowercase scheme present in `allowedProtocols` (default **`['https:']`** in production; add `'http:'` explicitly only for local testing such as `127.0.0.1` or sites that genuinely lack TLS).
3. Reject URLs with embedded userinfo (`user:pass@host`) if not required.
4. Normalize host: lowercase, trim trailing dot (`.`), match punycode consistently.
5. Compare effective port explicitly (`443` for `https:`, `80` for `http:`). An allowlist entry without `port` matches only the protocol's default port, blocking unexpected same-host ports (e.g., `:8443`).
6. Match exact host (`host === allowed`) or dot-bounded subdomain (`host.endsWith("." + allowed)` when `includeSubdomains` is true). **Disallow** `includeSubdomains: true` for IPv4 and IPv6 literals — IP entries must match strictly.

### Clean Policy Helper (JS / Pseudocode)

```js
function isIpLiteral(host) {
  const bare = host.replace(/^\[|\]$/g, '');
  if (!bare) return false;
  if (bare.includes(':')) return true; // IPv6 literal
  return /^\d{1,3}(?:\.\d{1,3}){3}$/.test(bare); // IPv4 literal
}

function defaultPortForProtocol(protocol) {
  if (protocol === 'https:') return '443';
  if (protocol === 'http:') return '80';
  return '';
}

function isAllowedOrigin(rawUrl, allowlist, options = {}) {
  if (typeof rawUrl !== 'string') {
    return false;
  }

  const trimmed = rawUrl.trim();
  if (!trimmed) {
    return false;
  }

  // Reject malformed explicit schemes (e.g., "ht!tp://[broken") that URL() with a base
  // would otherwise silently treat as a relative path.
  if (/^[^/?#]+:\/\//.test(trimmed) && !/^https?:\/\//i.test(trimmed)) {
    return false;
  }

  let parsed;
  try {
    parsed = new URL(trimmed, window.location.href);
  } catch {
    return false;
  }

  const defaultProtocols = (options.allowedProtocols || ['https:'])
    .map((p) => String(p).toLowerCase());
  const protocol = parsed.protocol.toLowerCase();

  // Reject embedded credentials (e.g., https://user:pass@host)
  if (parsed.username || parsed.password) {
    return false;
  }

  const host = parsed.hostname.toLowerCase().replace(/\.$/, '');
  const bareHost = host.replace(/^\[|\]$/g, '');
  if (!bareHost) {
    return false;
  }

  const effectivePort = parsed.port || defaultPortForProtocol(protocol);
  if (!effectivePort) {
    return false;
  }

  return allowlist.some(({
    domain,
    port,
    includeSubdomains = false,
    allowedProtocols = defaultProtocols
  }) => {
    if (typeof domain !== 'string') return false;
    const target = domain.toLowerCase().trim().replace(/\.$/, '');
    const bareTarget = target.replace(/^\[|\]$/g, '');
    if (!bareTarget) return false;

    const normalizedProtocols = allowedProtocols.map((p) => String(p).toLowerCase());
    if (!normalizedProtocols.includes(protocol)) return false;

    const expectedPort = port !== undefined && port !== null
      ? String(port)
      : defaultPortForProtocol(protocol);
    if (!expectedPort || effectivePort !== expectedPort) return false;

    if (bareHost === bareTarget) return true;

    // Disallow wildcard subdomain matching for IPv4/IPv6 literals
    if (isIpLiteral(bareTarget) || isIpLiteral(bareHost)) return false;

    return Boolean(includeSubdomains && bareHost.endsWith('.' + bareTarget));
  });
}
```

## 3. Two-Layer Defense: Native + Injected JS

Rely on **native WebView callbacks as the security boundary**, with injected JavaScript providing early UX smoothing.

### Layer A: Native WebView (Authoritative — Android TV Example)

```kotlin
class TvWebViewClient(
    private val policy: NavigationPolicy,
    private val onBlocked: (reason: String, host: String, isMainFrame: Boolean) -> Unit
) : WebViewClient() {

    override fun shouldOverrideUrlLoading(
        view: WebView,
        request: WebResourceRequest
    ): Boolean {
        val decision = policy.evaluate(
            rawUrl = request.url?.toString(),
            isMainFrame = request.isForMainFrame,
            hasGesture = request.hasGesture()
        )
        return when (decision) {
            NavigationDecision.Allow -> false
            is NavigationDecision.Block -> {
                onBlocked(decision.reason, decision.safeHost, request.isForMainFrame)
                true // consumed & blocked
            }
        }
    }
}
```

> **Important**: `shouldOverrideUrlLoading(WebView, WebResourceRequest)` requires **Android API 24+ (`Build.VERSION_CODES.N`)**. For projects supporting API < 24, raise `minSdk` to 24+ (recommended for modern Android TV) or route the deprecated String overload through the same `policy.evaluate(...)` helper. Also, `shouldOverrideUrlLoading` does **not** fire for the initial `webView.loadUrl(...)` call — validate the start URL against `policy` before calling `loadUrl()`.
>
> **Initial `<iframe src>` & non-GET caveat**: `shouldOverrideUrlLoading` does **not** reliably intercept initial HTML `<iframe src="...">` loads or non-GET subresource requests (e.g., `POST` form/fetch payloads). You can inspect subframe loads via `shouldInterceptRequest`, but note the trade-offs: it runs on a background thread, cannot inspect full `POST` request bodies, and returning synthetic responses can break streaming/DRM/cookie semantics if overused. Prefer combining Layer A with `sandbox` attributes (omitting `allow-top-navigation` and `allow-popups`) and a Content Security Policy `frame-src` when you control the HTML.

Also harden `WebChromeClient` for `target="_blank"` and `window.open`:

- Option 1 (strictest): `settings.setSupportMultipleWindows(false)` and `settings.javaScriptCanOpenWindowsAutomatically = false`, combined with `shouldOverrideUrlLoading` + JS `window.open` interception.
- Option 2 (explicit inspection with timeout cleanup): `settings.setSupportMultipleWindows(true)` and implement `onCreateWindow`: inspect the target URL via a temporary throwaway `WebView` whose `WebViewClient.shouldOverrideUrlLoading` routes *only* approved same-origin URLs into the main `WebView`. **Always destroy** the temporary `WebView` immediately after inspection — and guard it with a timeout so an abandoned popup never leaks memory on low-RAM TVs:

```kotlin
override fun onCreateWindow(
    view: WebView,
    isDialog: Boolean,
    isUserGesture: Boolean,
    resultMsg: Message
): Boolean {
    val transport = resultMsg.obj as? WebView.WebViewTransport ?: return false
    val handler = Handler(Looper.getMainLooper())
    var destroyed = false
    val temp = WebView(view.context)

    fun cleanup() {
        if (destroyed) return
        destroyed = true
        handler.removeCallbacksAndMessages(null)
        temp.stopLoading()
        temp.webViewClient = WebViewClient()
        temp.destroy()
    }

    temp.settings.javaScriptEnabled = false
    temp.webViewClient = object : WebViewClient() {
        override fun shouldOverrideUrlLoading(v: WebView, req: WebResourceRequest): Boolean {
            if (policy.evaluate(req.url?.toString(), isMainFrame = true, hasGesture = req.hasGesture()) is NavigationDecision.Allow) {
                view.loadUrl(req.url.toString())
            } else {
                onBlocked("popup_blocked", req.url?.host.orEmpty(), true)
            }
            cleanup()
            return true
        }
    }

    // Safety net: destroy temp WebView even if no navigation callback fires
    handler.postDelayed({ cleanup() }, 5_000L)

    transport.webView = temp
    resultMsg.sendToTarget()
    return true
}
```

Disable unnecessary file/content access, enforce Safe Browsing, and disable remote debugging in release builds:

```kotlin
settings.allowFileAccess = false
settings.allowContentAccess = false
settings.allowFileAccessFromFileURLs = false       // explicit for minSdk < 30
settings.allowUniversalAccessFromFileURLs = false  // explicit for minSdk < 30
settings.mixedContentMode = WebSettings.MIXED_CONTENT_NEVER_ALLOW // use COMPATIBILITY_MODE only if explicitly required
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    settings.safeBrowsingEnabled = true // API 26+
}
// Gate debugging strictly to debug builds (false in release)
WebView.setWebContentsDebuggingEnabled(false) // e.g., BuildConfig.DEBUG
```

### Layer B: Injected JavaScript (UX Smoothing)

```js
(() => {
  // Prefer injecting the wrapper's configured origin allowlist explicitly rather than
  // reading window.location.hostname (which is empty on about:blank or error pages).
  const APP_ALLOWLIST = [
    { domain: 'app.example.test', includeSubdomains: false, allowedProtocols: ['https:'] }
  ];

  function getBaseTarget() {
    return (document.querySelector('base[target]')?.getAttribute('target') || '').trim().toLowerCase();
  }

  function opensNewWindowTarget(target) {
    const t = (target || '').trim().toLowerCase();
    if (!t || t === '_self' || t === '_parent' || t === '_top') return false;
    if (t === '_blank' || t === '_new') return true;
    // Arbitrary named target opens a new window if no matching frame/iframe exists
    const frames = document.querySelectorAll('iframe[name], frame[name]');
    return !Array.from(frames).some((f) => (f.getAttribute('name') || '').toLowerCase() === t);
  }

  function getHttpProtocol(rawUrl) {
    try {
      return new URL(rawUrl, window.location.href).protocol.toLowerCase();
    } catch {
      return 'invalid:';
    }
  }

  // Intercept links targeting a new window (including <base target> and arbitrary named targets)
  document.addEventListener('click', (event) => {
    const originEl = event.target instanceof Element ? event.target : event.target?.parentElement;
    const anchor = originEl?.closest?.('a[href]');
    if (!anchor) return;

    const effectiveTarget = anchor.getAttribute('target') || getBaseTarget();
    const rawHref = anchor.getAttribute('href') || '';

    if (opensNewWindowTarget(effectiveTarget)) {
      event.preventDefault();
      event.stopPropagation();
      if (isAllowedOrigin(rawHref, APP_ALLOWLIST)) {
        window.location.assign(new URL(rawHref, window.location.href).href);
      } else {
        showBlockedBanner('External popup blocked');
      }
      return;
    }

    // Normal off-domain non-popup HTTP(S) links intentionally fall through to Layer A
    // (native shouldOverrideUrlLoading), which is the authoritative navigation boundary.
    if (!isAllowedOrigin(rawHref, APP_ALLOWLIST)) {
      const parsedProtocol = getHttpProtocol(rawHref);
      if (parsedProtocol !== 'http:' && parsedProtocol !== 'https:') {
        event.preventDefault();
        event.stopPropagation();
        showBlockedBanner('Unsupported link scheme blocked');
      }
    }
  }, true);

  // Intercept <form target="_blank"> (or formtarget / <base target>) submissions
  document.addEventListener('submit', (event) => {
    const form = event.target instanceof HTMLFormElement ? event.target : null;
    if (!form) return;

    const submitter = event.submitter instanceof Element ? event.submitter : null;
    const effectiveTarget =
      submitter?.getAttribute('formtarget') ||
      form.getAttribute('target') ||
      getBaseTarget();
    const rawAction =
      submitter?.getAttribute('formaction') ||
      form.getAttribute('action') ||
      window.location.href;

    if (opensNewWindowTarget(effectiveTarget)) {
      if (!isAllowedOrigin(rawAction, APP_ALLOWLIST)) {
        event.preventDefault();
        event.stopPropagation();
        showBlockedBanner('External form popup blocked');
        return;
      }
      // Keep approved same-origin form submission in the current frame
      if (submitter?.hasAttribute('formtarget')) {
        submitter.setAttribute('formtarget', '_self');
      } else {
        form.setAttribute('target', '_self');
      }
    } else if (!isAllowedOrigin(rawAction, APP_ALLOWLIST)) {
      const parsedProtocol = getHttpProtocol(rawAction);
      if (parsedProtocol !== 'http:' && parsedProtocol !== 'https:') {
        event.preventDefault();
        event.stopPropagation();
        showBlockedBanner('Unsupported form scheme blocked');
      }
    }
  }, true);

  // Override window.open
  window.open = function (url) {
    if (typeof url === 'string' && isAllowedOrigin(url, APP_ALLOWLIST)) {
      window.location.assign(new URL(url, window.location.href).href);
      return window;
    }
    showBlockedBanner('External popup blocked');
    return null; // fail closed
  };
})();
```

> **DOM XSS reminder**: Always render `showBlockedBanner(message)` using `element.textContent = message` — **never** `innerHTML` or template-interpolated HTML strings.
>
> **Note**: Injected JS is a convenience layer for smooth UX (no flicker, clear TV banner). Never treat injected JS alone as a security boundary — always enforce scheme and main-frame allowlists natively.

## 4. Preserving Legitimate Cross-Origin Video Embed `<iframe>` Players

Video sites commonly host the player UI or DRM engine inside a cross-origin `<iframe>` (for example, `https://player.cdn-example.test/embed/123`).

### Rules That Keep Embeds Working

1. **Check `isForMainFrame()`**: Only apply strict primary-app-origin matching to **top-level (`isMainFrame == true`)** navigations.
2. **Allow HTTP(S) subframes on approved embed origins** (preferred) — or allow HTTP(S) subframes while blocking:
   - Non-HTTP(S) schemes inside subframes (`intent:`, `javascript:`, `file:`, `market:`).
   - Popup creation (`window.open` / `target="_blank"`) triggered from inside an iframe.
   - Frame-busting top-level redirects (`top.location = ...` lands in `shouldOverrideUrlLoading` with `isMainFrame == true` and gets blocked if off-domain!).
3. **Never add overly destructive `sandbox` flags**:
   - If you control/sandbox an `<iframe>`, a legitimate HTML5/HLS video player typically needs `allow-scripts allow-same-origin allow-presentation`.
   - Avoid `allow-popups`, `allow-popups-to-escape-sandbox`, and `allow-top-navigation` unless strictly required by a known trusted player.
   - Preserve `allow="fullscreen; autoplay; encrypted-media; picture-in-picture"` so fullscreen and DRM APIs continue to function.
4. **Do not strip required player headers** like `Referer` or `Origin` indiscriminately if the legitimate player requires standard browser same-site/origin validation — follow normal browser semantics.

## 5. Redirect Chains & Loop Protection

- **Server redirects (`301`/`302`/`307`/`308`)**: Re-evaluate the target URL against the main-frame policy on every redirect hop.
- **Meta-refresh & JS redirects**: Caught by `shouldOverrideUrlLoading` (or native navigation listener) as main-frame navigations.
- **Loop Cap**: Track consecutive redirects or rapid same-target reloads within a short window (e.g., `> 5` redirects in `3s`). Stop the loop and display an error screen with **Retry** and **Home** focusable buttons rather than freezing the TV renderer.

## 6. Anti-Bot / CAPTCHA Handling & Cookie Persistence

- Some authorized websites protect login or catalog endpoints with one-time anti-bot verification gates (such as CAPTCHAs or Cloudflare Turnstile).
- **Mandatory Policy**:
  - **Never** bypass, auto-solve, script-click, strip scripts for, or spoof fingerprints/headers to evade anti-bot checks.
  - Enable standard persistent cookies and DOM storage so that **after a human user completes a one-time challenge manually via the virtual cursor**, subsequent visits stay signed in normally.
  - If an anti-bot challenge redirects briefly through a verification subdomain on the same registered domain (e.g., `challenges.example.com` or standard provider iframe inside the page), ensure your subframe policy does not silently kill the verification widget's `<iframe>`.

## 7. Diagnostics & Safe Logging

Never log full URLs containing tokens, session IDs, OAuth codes, or cookies.

Log only structured, redacted events:
```json
{
  "event": "navigation_blocked",
  "reason": "off_domain_top_level",
  "scheme": "https",
  "host": "untrusted-example.test",
  "isMainFrame": true
}
```

Strip: query strings (`?token=...`), fragments (`#access_token=...`), userinfo, and cookie headers.

## 8. Policy Test Cases Matrix

| Case | Input | `isMainFrame` | Expected Result |
| --- | --- | --- | --- |
| Primary origin link | `https://app.example.test/watch/42` | `true` | Allow |
| Same-origin `target="_blank"` | `https://app.example.test/details/7` | `true` (via interceptor) | Open in-frame |
| Same-host different port | `https://app.example.test:8443/admin` | `true` | Block (unless port allowlisted) |
| HTTPS→HTTP downgrade | `http://app.example.test/login` | `true` | Block (default `https:` only) |
| Embedded credentials | `https://app.example.test@evil.net/` / `https://user:pass@app.example.test/` | any | Block |
| IP literal subdomain flag | `127.0.0.1` entry with `includeSubdomains: true` | `true` | Exact match only (no wildcard) |
| Form popup | `<form action="https://evil.net" target="_blank">` | `true` (via submit listener) | Block |
| Off-domain top-level link | `https://other.example.net/promo` | `true` | Block + keep current page |
| Substring spoof attempt | `https://app.example.test.evil.net/` | `true` | Block |
| Query spoof attempt | `https://evil.net/?ref=app.example.test` | `true` | Block |
| Approved embed iframe | `https://player.example.net/embed/1` | `false` | Allow |
| Popup from iframe | `window.open("https://ad.example.net")` | `true` / popup | Block |
| Frame-busting redirect | `top.location = "https://ad.example.net"` | `true` | Block |
| Intent deep link | `intent://scan/#Intent;scheme=app;end` | any | Block |
| JavaScript scheme | `javascript:alert(1)` | any | Block |
| File scheme | `file:///etc/hosts` | any | Block |
| Malformed URI | `ht!tp://[broken` | any | Block (no crash) |
| Redirect loop | `6` hops in `2s` | `true` | Halt + show Retry/Home UI |
