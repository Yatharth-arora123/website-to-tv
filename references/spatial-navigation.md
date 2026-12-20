# Spatial Navigation, Focus & Remote Input

Practical engineering guide for making a web interface genuinely usable from 10 feet away with only a TV remote (D-pad, OK, Back, and media keys) plus an optional virtual cursor fallback.

## 1. 10-Foot UI & Overscan Safe Areas

Many televisions enable overscan/zoom modes by default, cropping the outer edges of the HDMI signal.

- **Safe Inset Target**: Reserve **5% horizontal and vertical** margin around essential chrome, navigation bars, titles, and corner actions:
  - At `1920x1080`: `96px` left/right, `54px` top/bottom.
  - Android TV Leanback equivalent: **`48dp` horizontal × `27dp` vertical** (at `xhdpi` / 1080p, `1dp = 2px`).
- **Minimum Readability at 1080p**:
  - Body text: `>= 20px` (prefer `22px–24px`).
  - Secondary metadata/captions: `>= 16px`–`18px` with strong luminance contrast (`>= 4.5:1`).
  - Headings: `>= 32px`.
- **Minimum Focusable Target Size**: `>= 48px × 48px` hit area on 1080p so focus highlights read cleanly across the room.
- **Background Media / Scroll Bleed**: Full-bleed artwork or posters may extend into the overscan zone, but text labels, focus rings, badges, and interactive controls must stay inside the safe area.

See [../templates/tv-safe.css](../templates/tv-safe.css) for a drop-in CSS baseline.

## 2. Focus-Ring Contrast Requirements

A subtle `1px` grey browser outline vanishes on a living-room television.

- **Thickness**: At least **`3px`** solid outline (use `3px–4px` on `1920x1080`).
- **Contrast**: At least **`3:1`** against *both* dark and light adjacent surfaces (WCAG 2.2 non-text contrast).
- **Double-Ring Pattern**: Pair a bright inner ring (e.g., `#FFFFFF` or `#FFD43B`) with a dark outer halo (`0 0 0 6px rgba(0, 0, 0, 0.85)`) so the focus indicator stays unmistakable over bright posters *and* dark backgrounds.
- **Offset**: Use `outline-offset: 2px`–`4px` so the ring does not obscure button borders or text.
- **Explicit State Attribute**: Apply both `:focus-visible` and a script-managed attribute like `[data-tv-focused="true"]` because some TV WebViews suppress `:focus-visible` when focus is set programmatically via `.focus()`.

## 3. 2D Spatial Navigation Scoring Algorithm

Standard `Tab` order breaks down quickly on multi-row shelves, asymmetric grids, and hero banners. Use directional 2D geometric scoring instead.

### Candidate Filtering

Collect potentially focusable elements:
```js
const FOCUSABLE_SELECTOR = [
  'a[href]',
  'button:not([disabled])',
  'input:not([disabled]):not([type="hidden"])',
  'select:not([disabled])',
  'textarea:not([disabled])',
  '[role="button"]',
  '[role="link"]',
  '[role="tab"]',
  '[role="menuitem"]',
  '[tabindex]:not([tabindex="-1"])',
  'video[controls]'
].join(',');
```

Filter out candidates that are:
- Zero-sized (`rect.width < 4 || rect.height < 4`).
- Disabled (`[aria-disabled="true"]` or inside a `fieldset[disabled]`, except controls inside that fieldset's first `<legend>`).
- Hidden (`visibility: hidden`, `display: none`, `opacity: 0`, `aria-hidden="true"`).
- Inert (`element.closest('[inert]')`).
- Outside an active modal/dialog when a modal focus trap is open.
- Covered at their center point by a higher-layer overlay (`document.elementFromPoint(cx, cy)` check, skipped carefully when the element itself or a descendant/ancestor owns the hit point).

### Overlap-Weighted Directional Score

For direction `dir ∈ {up, down, left, right}`, source rect `S`, and candidate rect `C`:

1. **Half-plane filter**: Reject `C` unless its edge/center lies strictly in direction `dir` relative to `S`:
   - `right`: `C.centerX > S.centerX` and `C.left >= S.left + 1`
   - `left`: `C.centerX < S.centerX` and `C.right <= S.right - 1`
   - `down`: `C.centerY > S.centerY` and `C.top >= S.top + 1`
   - `up`: `C.centerY < S.centerY` and `C.bottom <= S.bottom - 1`
2. **Primary & Secondary Axis Distance**:
   - Primary (`dMain`): gap along the movement axis (clamped `>= 0` when edges slightly overlap).
   - Secondary (`dCross`):
     - For **horizontal** movement (`left`/`right`), when rectangles overlap vertically, keep a `0.25 * |centerOffset|` tie-breaker so same-row controls beat diagonally closer neighbors in another row.
     - For **vertical** movement (`up`/`down`), when rectangles overlap horizontally, **compare primary-axis gap (`dMain`) first**, using `|centerOffset|` only to break ties at equal `dMain` (e.g., two cards in the same row). This guarantees stacked form controls (even a narrow `48px` checkbox under a `720px` input) are never skipped in either direction (`Down` or `Up`).
     - When rectangles do **not** overlap on the perpendicular axis, use the perpendicular gap between nearest edges.
3. **Scoring Formula** (lower is better):

   ```text
   Horizontal or non-overlapping:
     overlapBonus = (perpendicularOverlap > 0) ? 0.5 : 1.0
     score = (dMain + 2.5 * dCross) * overlapBonus

   Vertical with horizontal overlap (up / down):
     primary   = dMain          // nearest row/control ALWAYS wins
     secondary = |centerOffset| // aligned grid card wins ties
   ```

   Why split horizontal vs. vertical overlapping rules?
   - Moving **Right** along a carousel prefers the next card in the **same row** even if a slightly offset card below overlaps vertically by a few pixels.
   - Moving **Down** or **Up** in a form always visits the control **immediately adjacent** (even if narrower/left-aligned under a `720px`+ input), while still picking the aligned grid card when multiple cards share the same row.

### Reference Implementation (Zero Dependencies)

```js
function findNextFocusable(current, dir, root = document) {
  if (!current) return null;
  const s = current.getBoundingClientRect();
  const scx = s.left + s.width / 2;
  const scy = s.top + s.height / 2;
  const styleCache = new Map();
  const candidates = Array.from(root.querySelectorAll(FOCUSABLE_SELECTOR))
    .filter((el) => el !== current && isFocusableVisible(el, styleCache));

  let best = null;
  let bestTier = Infinity;      // 0 = vertical overlap, 1 = other
  let bestPrimary = Infinity;   // dMain for tier 0; weighted score for tier 1
  let bestSecondary = Infinity; // |centerOffset| tie-breaker

  for (const el of candidates) {
    const c = el.getBoundingClientRect();
    const ccx = c.left + c.width / 2;
    const ccy = c.top + c.height / 2;

    if (dir === 'right' && !(ccx > scx && c.left >= s.left + 1)) continue;
    if (dir === 'left' && !(ccx < scx && c.right <= s.right - 1)) continue;
    if (dir === 'down' && !(ccy > scy && c.top >= s.top + 1)) continue;
    if (dir === 'up' && !(ccy < scy && c.bottom <= s.bottom - 1)) continue;

    let dMain = 0;
    let dCross = 0;
    let overlap = 0;
    let tier = 1;
    let primary = Infinity;
    let secondary = 0;

    if (dir === 'right' || dir === 'left') {
      dMain = dir === 'right'
        ? Math.max(0, c.left - s.right)
        : Math.max(0, s.left - c.right);
      overlap = Math.max(0, Math.min(s.bottom, c.bottom) - Math.max(s.top, c.top));
      dCross = overlap > 0
        ? Math.abs(ccy - scy) * 0.25
        : Math.min(Math.abs(c.top - s.bottom), Math.abs(s.top - c.bottom));
      const weight = overlap > 0 ? 0.5 : 1.0;
      primary = (dMain + 2.5 * dCross) * weight;
      secondary = Math.abs(ccy - scy);
    } else {
      dMain = dir === 'down'
        ? Math.max(0, c.top - s.bottom)
        : Math.max(0, s.top - c.bottom);
      overlap = Math.max(0, Math.min(s.right, c.right) - Math.max(s.left, c.left));
      if (overlap > 0) {
        // Overlapping vertical candidates beat non-overlapping; nearest dMain wins
        // regardless of input width, with |centerOffset| breaking same-row ties.
        tier = 0;
        primary = dMain;
        secondary = Math.abs(ccx - scx);
      } else {
        dCross = Math.min(Math.abs(c.left - s.right), Math.abs(s.left - c.right));
        primary = dMain + 2.5 * dCross;
        secondary = Math.abs(ccx - scx);
      }
    }

    if (
      tier < bestTier ||
      (tier === bestTier && primary < bestPrimary) ||
      (tier === bestTier && primary === bestPrimary && secondary < bestSecondary)
    ) {
      bestTier = tier;
      bestPrimary = primary;
      bestSecondary = secondary;
      best = el;
    }
  }

  return best;
}

function isInsideDisabledFieldset(el) {
  const fieldset = el.closest('fieldset[disabled]');
  if (!fieldset) return false;
  // Per HTML spec, descendants of the fieldset's first child <legend> remain enabled
  const firstLegend = fieldset.querySelector(':scope > legend');
  return !(firstLegend && firstLegend.contains(el));
}

function getCachedStyle(node, styleCache) {
  if (!styleCache) return window.getComputedStyle(node);
  if (!styleCache.has(node)) {
    styleCache.set(node, window.getComputedStyle(node));
  }
  return styleCache.get(node);
}

function isFocusableVisible(el, styleCache = new Map()) {
  if (!el || el.closest('[aria-hidden="true"], [inert], [aria-disabled="true"]')) return false;
  if (isInsideDisabledFieldset(el)) return false;

  // Modern fast path on Chromium 105+ — quickly skip hidden subtrees; cached walk below handles
  // opacity/visibility uniformly on engines that only recognize legacy option aliases.
  if (typeof el.checkVisibility === 'function' &&
      !el.checkVisibility({ opacityProperty: true, visibilityProperty: true })) {
    return false;
  }

  // Cached ancestor walk avoids repeated getComputedStyle() thrashing on low-end TV SoCs
  // and keeps older Tizen/webOS Chromium engines accurate.
  let node = el;
  while (node && node.nodeType === 1) {
    const style = getCachedStyle(node, styleCache);
    if (style.display === 'none' || style.visibility === 'hidden' || parseFloat(style.opacity) === 0) {
      return false;
    }
    node = node.parentElement;
  }

  const r = el.getBoundingClientRect();
  if (r.width < 4 || r.height < 4) return false;

  // Occlusion check when the element center lies inside the visible viewport
  const cx = r.left + r.width / 2;
  const cy = r.top + r.height / 2;
  if (cx >= 0 && cy >= 0 && cx <= window.innerWidth && cy <= window.innerHeight) {
    const topEl = document.elementFromPoint(cx, cy);
    if (topEl && topEl !== el && !el.contains(topEl)) {
      return false;
    }
  }

  return true;
}
```

### Edge Cases to Handle

- **Scroll into view**: After focusing the winner, call `winner.scrollIntoView({ block: 'nearest', inline: 'nearest', behavior: 'smooth' })` paired with CSS `scroll-padding` equal to sticky header height + overscan inset.
- **Sticky headers & footers**: Ensure `document.elementFromPoint` ignores focus moves that would land behind a fixed header bar.
- **Text inputs**: When an `<input>` or `<textarea>` is actively editing, allow Left/Right arrows to move the text caret (or let Enter open/close the IME keyboard explicitly before trapping arrows).
- **Horizontal carousels**: If no candidate matches inside the viewport edge, check slightly off-screen horizontally clipped siblings inside the same scroll row (`overflow-x: auto`) before giving up.
- **Nested focusables inside cards**: Avoid nesting interactive buttons/links inside a focusable card container, which causes D-pad double-stops and ambiguous `Enter` actions. Either make the entire card one focusable control or keep secondary actions as explicit sibling buttons.
- **Cross-origin `<iframe>` boundaries**: Parent JS cannot query focusables inside a cross-origin iframe. Offer a clean switch into virtual cursor mode (or pass focus directly to the `<iframe>` container so its own remote/keyboard listener can respond).

## 4. Modal & Player Focus-Trap Escape

Unbounded spatial navigation lets focus wander *behind* open modals or player overlays, trapping the user.

1. **Detect the Active Scope**: Check in order:
   - `document.fullscreenElement` (or webkit equivalent).
   - Visible `dialog[open]` or `[role="dialog"][aria-modal="true"]`.
   - Known active player overlay / drawer root.
2. **Save & Restore Focus**: Before entering a modal/overlay scope, push `document.activeElement` onto a small focus stack. When the modal closes, pop and refocus the trigger (falling back to the nearest visible focusable element if the trigger was removed).
3. **Guarantee Escape Priority**: Pressing `Back` / `Escape` must *always* dismiss the active scope immediately:
   - Fullscreen video -> exit fullscreen first.
   - Modal/dialog/menu -> close modal and restore focus.
   - Virtual cursor mode -> turn off cursor mode (optional per app UX).
   - Page history -> `history.back()` only while on allowlisted origins.
   - App root -> show explicit exit confirmation or require double-press within ~2 seconds.
4. **Prevent Dead Traps**: If a modal contains zero focusable buttons (e.g., an info toast), ensure `Enter` or `Back` dismisses it reliably.

## 5. Virtual Cursor Fallback

Some web surfaces resist pure spatial navigation: `<canvas>` controls, complex third-party player UIs inside cross-origin `<iframe>` elements, drag sliders, or **one-time manual anti-bot verification challenges (CAPTCHA / Turnstile)**.

### Recommended Design

- **Explicit Toggle**: Toggle via a dedicated remote key (e.g., Menu or long-press Select/Play) with a brief on-screen toast (`Cursor Mode: ON` / `Cursor Mode: OFF`).
- **Clear Visual Reticle**: High-contrast floating cursor (`position: fixed; pointer-events: none; z-index: 2147483647`), e.g., white outline with dark drop shadow.
- **Acceleration Ramp**: Start movement at `~8px` per D-pad step and accelerate smoothly up to `~28px` while held so moving across `1920x1080` feels responsive without overshooting small targets.
- **Edge Auto-Scroll**: When the cursor dwells within `60px` of the top or bottom safe margin, scroll the underlying container (`window.scrollBy` or nearest scrollable parent).
- **Click Dispatch**: On `OK` / `Enter`, dispatch synthetic pointer/mouse events (`pointerdown`, `mousedown`, `mouseup`, `click`) at `(x, y)` or inject native `MotionEvent` (recommended on Android TV WebView so cross-origin `<iframe>` elements receive real touch/click coordinates!).
- **Compliance Note**: Virtual cursor mode exists so the **human user** can manually operate unfocusable UI or complete a one-time CAPTCHA/Turnstile check. Persist the resulting session cookie normally; **never automate or spoof challenge completion**.

## 6. Media-Key Forwarding

Forward hardware remote media keys cleanly to HTML5 `<video>` / Media Session API without double-triggering pages that already listen for them.

| Action | Android TV `KeyEvent` | Tizen (`registerKey`) | webOS `keyCode` | Standard JS / DOM Fallback |
| --- | --- | --- | --- | --- |
| Play / Pause | `KEYCODE_MEDIA_PLAY_PAUSE` (85) | `MediaPlayPause` (10252) | `415` / `19` (separate) | Toggle `video.paused ? video.play() : video.pause()` |
| Play | `KEYCODE_MEDIA_PLAY` (126) | `MediaPlay` (415) | `415` | `video.play()` |
| Pause | `KEYCODE_MEDIA_PAUSE` (127) | `MediaPause` (19) | `19` | `video.pause()` |
| Fast Forward | `KEYCODE_MEDIA_FAST_FORWARD` (90) | `MediaFastForward` (417) | `417` | `video.currentTime += 10` |
| Rewind | `KEYCODE_MEDIA_REWIND` (89) | `MediaRewind` (412) | `412` | `video.currentTime -= 10` |
| Stop | `KEYCODE_MEDIA_STOP` (86) | `MediaStop` (413) | `413` | `video.pause(); video.currentTime = 0` |
| Next | `KEYCODE_MEDIA_NEXT` (87) | `MediaTrackNext` (10233) | — | Media Session `nexttrack` handler |
| Previous | `KEYCODE_MEDIA_PREVIOUS` (88) | `MediaTrackPrevious` (10232) | — | Media Session `previoustrack` handler |

### Guardrails

- **Respect `event.defaultPrevented`**: Dispatch a keyboard event to the page first; run the `<video>` fallback only if the page did not already handle the action.
- **Select the active video**: Prefer `document.fullscreenElement` (if `<video>`), then the largest visible playing `<video>`, then the first visible `<video>`.
- **Debounce repeats**: Ignore repeat bursts under `150ms` for Play/Pause toggles; allow continuous repeat for Seek (`±10s` step with visual seek indicator).
- **Show HUD feedback**: Briefly display a non-blocking icon/timestamp overlay when media keys trigger so users know the remote registered.
