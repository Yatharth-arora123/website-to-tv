# Testing a TV Web Wrapper Without a Physical TV

You can catch ~85–90% of TV UX, focus, popup-security, and Back-button bugs deterministically with zero physical TV hardware by combining a local mock site, a `1920x1080` keyboard-only Playwright suite, and focused unit tests.

## 1. Deterministic Local Mock-Site Pattern

Do **not** run automated CI/regression tests against live third-party websites (they change markup, rate-limit, require logins, or serve varying media). Build a tiny local fixture server bound strictly to `127.0.0.1` on ephemeral ports:

- **Primary Origin Server** (`http://127.0.0.1:<PORT_A>`):
  - `index.html` — TV home page with sticky header, hero CTA, two horizontal card rows (6+ cards each), search input, and TV-safe CSS applied.
  - `modal.html` (or dialog trigger) — `[role="dialog"][aria-modal="true"]` with multiple buttons and close action.
  - `player.html` — HTML5 `<video>` (or deterministic mock canvas/video element) with Play/Pause, Rewind, Forward, Fullscreen button, and status indicator.
  - `traps.html` — buttons/links testing:
    - `target="_blank"` same-origin link
    - `target="_blank"` off-origin link
    - `window.open("http://127.0.0.1:<PORT_B>/popup")`
    - `intent://example/#Intent;end`
    - `javascript:void(0)`
    - `file:///nonexistent`
    - meta-refresh redirect to `PORT_B`
    - overscan visual-guide toggle (`5%` translucent border overlay for screenshot audits)
- **Secondary Origin Server** (`http://127.0.0.1:<PORT_B>`):
  - `embed.html` — simulates a **legitimate cross-origin video embed `<iframe>`** with playable mock controls.
  - `popup.html` — simulates an **unsolicited external site / popup target** (assert tests never navigate top-level here).
  - `framebust.html` — attempts `window.top.location = "http://127.0.0.1:<PORT_B>/popup"` (assert blocked).

## 2. Playwright 1920×1080 Keyboard-Only Suite

Configure Playwright to behave like a living-room television:

- `viewport: { width: 1920, height: 1080 }`
- `deviceScaleFactor: 1`
- `hasTouch: false`
- Never call `page.mouse.click(...)` or `locator.click()` inside TV navigation tests — drive everything through `page.keyboard.press(...)`.

### Reference Test Skeleton (TypeScript)

```ts
import { test, expect } from '@playwright/test';

test.use({
  viewport: { width: 1920, height: 1080 },
  deviceScaleFactor: 1,
  hasTouch: false,
});

test('core shelves and modal are navigable with keyboard only', async ({ page }) => {
  await page.goto('http://127.0.0.1:4173/index.html');

  // Initial focus lands on a visible interactive element with thick focus ring
  const focused = page.locator(':focus');
  await expect(focused).toBeVisible();
  const box = await focused.boundingBox();
  expect(box).not.toBeNull();
  // Verify inside 5% overscan safe area (96px horizontal, 54px vertical)
  expect(box!.x).toBeGreaterThanOrEqual(96);
  expect(box!.y).toBeGreaterThanOrEqual(54);
  expect(box!.x + box!.width).toBeLessThanOrEqual(1920 - 96);
  expect(box!.y + box!.height).toBeLessThanOrEqual(1080 - 54);

  // Navigate across a row and down to the next row
  const firstId = await focused.getAttribute('id');
  expect(firstId).toBeTruthy();
  await page.keyboard.press('ArrowRight');
  await expect(page.locator(':focus')).not.toHaveAttribute('id', firstId!);
  await page.keyboard.press('ArrowDown');
  await expect(page.locator(':focus')).toBeVisible();

  await page.screenshot({ path: 'test-results/tv-home-focused.png' });

  // Open modal via Enter, verify focus trapped inside, close with Escape
  await page.keyboard.press('Enter');
  const dialog = page.locator('[role="dialog"][aria-modal="true"]');
  await expect(dialog).toBeVisible();

  await page.keyboard.press('ArrowDown');
  const insideDialog = await page.evaluate(() => {
    const d = document.querySelector('[role="dialog"][aria-modal="true"]');
    return Boolean(d && d.contains(document.activeElement));
  });
  expect(insideDialog).toBe(true);

  await page.keyboard.press('Escape');
  await expect(dialog).toBeHidden();
});

test('blocks external popups and preserves cross-origin embed iframe', async ({ page, context }) => {
  await page.goto('http://127.0.0.1:4173/traps.html');
  const startOrigin = new URL(page.url()).origin;

  // Trigger popup / external link via keyboard
  await page.locator('#external-popup-btn').focus();
  await page.keyboard.press('Enter');
  await expect(page).toHaveURL((url) => url.origin === startOrigin);
  expect(context.pages()).toHaveLength(1);

  // Cross-origin embed iframe remains mounted and reachable
  const iframe = page.locator('iframe#video-embed');
  await expect(iframe).toBeVisible();
  const src = await iframe.getAttribute('src');
  expect(src).not.toBeNull();
  expect(new URL(src!).origin).toBe('http://127.0.0.1:4174');
  expect(new URL(src!).pathname).toBe('/embed.html');
});
```

### Visual Screenshot Audit Checklist

Review captured `1920x1080` PNGs (ideally with an optional `5%` overscan guide overlay toggled on):
- [ ] All headings, corner controls, and active focus rings stay inside `[96, 54]` to `[1824, 1026]`.
- [ ] Focus ring is clearly visible on both bright and dark card imagery (`>= 3px`, `>= 3:1` contrast).
- [ ] Focused cards scrolled via `scrollIntoView` are not hidden under a sticky header.
- [ ] Pointer-only / hover-only controls and distracting scrollbars are hidden in idle TV mode.
- [ ] Modal backdrop clearly dims background content and renders legible close/action buttons.

## 3. Unit Test Matrix

Write fast, zero-emulator unit tests (JVM/JUnit for Android TV; Vitest/Jest/Node test runner for Tizen/webOS JS adapters) covering:

### URL, Scheme & Popup Policy
- Allows exact primary origin (`https://app.example.test/page`).
- Allows configured subdomain only when `includeSubdomains = true`.
- Rejects suffix spoofing (`https://app.example.test.evil.net/`).
- Rejects query spoofing (`https://evil.net/?next=app.example.test`).
- Rejects same-host, different-port URLs when port is not explicitly allowlisted (e.g., `https://app.example.test:8443/` vs default `443`).
- Rejects HTTPS→HTTP downgrade (`http://app.example.test/` when `allowedProtocols` defaults to `['https:']`).
- Rejects embedded credentials (`https://app.example.test@evil.net/`, `https://user:pass@app.example.test/`).
- Disallows `includeSubdomains: true` on IPv4/IPv6 literal allowlist entries (exact match only).
- Rejects uppercase/mixed-case scheme tricks (`JaVaScRiPt:alert(1)`, `INTENT://...`).
- Blocks `file://`, `content://`, `market://`, `tel:`, `mailto:`, `data:` top-level.
- Allows cross-origin HTTP(S) subframe (`isMainFrame = false`) for approved video embeds.
- Blocks top-level redirect off-domain even when initiated from inside an iframe.
- Handles `null`, empty string, whitespace, and malformed URIs without throwing.
- Caps rapid redirect loops and transitions to an error state.

### Back-Button State Machine
- Fullscreen active -> exits fullscreen (does *not* call `goBack()`).
- Modal/overlay open -> closes modal and restores prior focus.
- Virtual cursor active -> exits cursor mode (when configured as Back action).
- Web history available on allowlisted origin -> calls `goBack()`.
- At app root -> prompts confirmation or waits for second Back press within timeout.

### Remote Key Mapping
- Maps D-pad Up/Down/Left/Right and `DPAD_CENTER`/`Enter`.
- **Stacked login/search form traversal**: pressing `ArrowDown` from a wide `<input type="password">` reaches a narrower left-aligned checkbox and Submit button without skipping straight to a wider Cancel/footer link.
- Maps `Play/Pause`, `Play`, `Pause`, `Rewind`, `FastForward`, `Stop`.
- Skips fallback when the page already handled the event (`defaultPrevented`).
- Debounces rapid Play/Pause repeats while allowing smooth seek stepping.

### Safe Logging
- Strips query parameters, fragments, userinfo, and cookie headers before emitting policy logs.

## 4. Emulator / Simulator Testing

When emulators are available in your environment:
- **Android TV AVD**: Create a `1080p` TV system image with Google TV/Android TV API level matching your minimum target; test `adb install -r` and hardware Back/D-pad key injections via `adb shell input keyevent`.
- **Samsung Tizen TV Emulator**: Test `tizen.tvinputdevice.registerKey(...)` behavior and `keyCode 10009` Return key.
- **LG webOS TV Simulator**: Test Magic Remote cursor-to-D-pad switching and `keyCode 461` Back key.

> Keep SDKs, AVD images, and test caches on a drive with ample free space (and follow your workstation's storage policy).

## 5. Permission-Gated Real-TV Checklist

**Stop and ask the user for explicit permission** before connecting to, pairing with, installing on, or modifying any real TV or LAN device.

Once approved by the user, validate the items emulators cannot faithfully replicate:
- [ ] Physical remote IR/Bluetooth latency and key-repeat speed across long carousels.
- [ ] Real HDMI overscan / Picture Size modes (verify corners remain unclipped on "16:9", "Just Scan", and "Zoom" settings).
- [ ] Hardware video decoding & A/V sync across 720p/1080p/4K streams (H.264, HEVC, AV1 where applicable).
- [ ] DRM playback (Widevine / PlayReady) if the authorized service requires it.
- [ ] Audio output path (TV speakers, HDMI ARC/eARC, optical soundbar volume/mute handling).
- [ ] Manual one-time login or anti-bot challenge completion via virtual cursor + **cookie persistence across cold app restart**.
- [ ] Standby/wake recovery and HDMI input switching (no stuck black screen or stale audio).
- [ ] Clean uninstall/rollback command leaves no broken background services or orphaned data.
