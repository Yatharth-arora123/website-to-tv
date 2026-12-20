# Contributing to `website-to-tv`

Thank you for helping make Smart TV web wrappers safer, more accessible, and easier to verify.

## What We Welcome

- Verified platform quirks (Android TV, Google TV, Fire TV, Samsung Tizen, LG webOS, Roku, Apple tvOS).
- Accessibility and 10-foot UI improvements (contrast, focus recovery, caption/subtitle ergonomics, reduced motion).
- Better spatial-navigation edge-case handling or cleaner zero-dependency CSS in `templates/tv-safe.css`.
- Deterministic TV-less testing recipes and unit test cases.
- Corrections to codec, DRM, packaging, or keycode tables backed by official documentation.

## Contribution Rules

1. **Keep `SKILL.md` concise**: Follow progressive disclosure — put high-level workflow and pass/fail gates in `SKILL.md`, and deep implementation details in `references/`.
2. **Stay generic and leak-free**: Never include private LAN IP addresses, personal local paths, credentials, tokens, or proprietary domain names. Use RFC 2606 / RFC 6761 example domains (e.g., `example.test`, `example.net`), loopback `127.0.0.1` for local mock tests, and placeholders (`<TV_IP>`, `<PACKAGE_ID>`).
3. **No bypass or piracy content**: Do not add techniques that bypass, auto-solve, or spoof CAPTCHAs, Turnstile, DRM, paywalls, or anti-bot protections.
4. **Honest platform guidance**: Clearly state platform limitations (such as lack of WebView on Roku and lack of public `WKWebView` on tvOS) instead of recommending unsupported workarounds.
5. **No unverified claims**: Only add badges, benchmark numbers, or compatibility statements that are accurate and reproducible.

## Pre-PR Checklist

Before opening a pull request, verify:

- [ ] `SKILL.md` YAML frontmatter parses cleanly (`name: website-to-tv`, `description`, `license: MIT`, `compatibility`, `metadata.version`).
- [ ] All relative markdown links resolve to existing files inside the repository.
- [ ] No hard-coded secrets, private IPs, or personal file paths exist in any file.
- [ ] `templates/tv-safe.css` stays zero-dependency (no external `@import`, fonts, or assets).
- [ ] Any code snippets handle malformed input safely and follow the scheme/popup/iframe separation policy.

## Licensing

By contributing, you agree that your contributions will be licensed under the repository's [MIT License](LICENSE).
