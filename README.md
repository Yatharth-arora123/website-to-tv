# website-to-tv

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Format: Agent Skill](https://img.shields.io/badge/Format-Agent%20Skill-green.svg)
![Dependencies: None](https://img.shields.io/badge/Dependencies-None-lightgrey.svg)

An open-source, MIT-licensed **Agent Skill** that guides AI coding agents through converting, hardening, styling, and testing an authorized website for **10-foot Smart TV viewing**.

## The Problem

Opening a desktop or mobile website on a Smart TV almost always breaks down in predictable ways:

- **No mouse or hover state**: tiny close buttons, hover-revealed controls, and erratic `Tab` order leave remote users stuck.
- **Overscan clipping**: edge-hugging headers and corner icons get cropped on TV HDMI modes.
- **Popup & redirect traps**: a single `window.open`, `target="_blank"`, or off-domain redirect strands the user with no tab bar or address bar.
- **Broken embeds & Back buttons**: blanket cross-origin blocking breaks video `<iframe>` players, and calling `goBack()` during fullscreen leaves audio playing behind the previous page.
- **Unverifiable builds**: testing only on physical TVs slows iteration and risks surprising network devices.

`website-to-tv` packages the platform reality checks, 2D spatial navigation patterns, popup/iframe hardening policy, drop-in TV CSS, and TV-less `1920x1080` verification workflow into a single zero-dependency skill.

## What It Covers

- **Platform Feasibility Matrix** — Honest side-by-side comparison of Android TV / Google TV, Amazon Fire TV, Samsung Tizen (`.wgt`), LG webOS (`.ipk`), Roku (no WebView), and Apple tvOS (no public `WKWebView`), including codec/DRM and input quirks.
- **End-to-End 7-Step Workflow** — Platform check → URL/popup policy → 10-foot UI & D-pad/cursor injection → media/fullscreen/Back stack → `1920x1080` keyboard-only tests → permission-gated emulator/hardware checks → sideload & rollback guide.
- **2D Spatial Navigation & Remote Input** — Overlap-weighted directional scoring, `5%` (`48dp × 27dp`) overscan safe areas, `>= 3px` dual-ring focus contrast, modal focus-trap escape, virtual cursor fallback, and hardware media-key forwarding.
- **Popup, Scheme & Iframe Hardening** — Allowlist `http:`/`https:` schemes, block `intent:`/`file:`/`javascript:` and off-domain top-level redirects, intercept `window.open` / `target="_blank"`, and keep legitimate cross-origin video embed `<iframe>` players working.
- **Deterministic TV-Less Testing** — Local dual-origin mock-site pattern, Playwright `1920x1080` keyboard-only test skeleton, unit test matrix, and a permission-gated physical TV checklist.
- **Drop-In `tv-safe.css`** — Zero-dependency CSS for overscan safety, high-contrast focus rings, smooth scrolling, idle chrome hiding, fullscreen video, and virtual cursor reticle.

## Folder Structure

```text
website-to-tv/
├── .github/
│   └── workflows/
│       └── ci.yml                        # Frontmatter, links, CSS & hygiene checks
├── SKILL.md                              # Main skill workflow, checklist & guardrails
├── references/
│   ├── platform-matrix.md                # Platform, codec, DRM & packaging comparison
│   ├── spatial-navigation.md             # D-pad scoring, focus rings, cursor & media keys
│   ├── popup-and-iframe-policy.md        # Scheme, popup, redirect & embed iframe rules
│   └── testing-without-tv.md             # Mock site, Playwright 1080p & unit test matrix
├── templates/
│   └── tv-safe.css                       # Drop-in zero-dependency 10-foot CSS baseline
├── CHANGELOG.md                          # Version history & hardening notes
├── CODE_OF_CONDUCT.md                    # Community conduct standards
├── CONTRIBUTING.md                       # Contribution guide & pre-PR checklist
├── LICENSE                               # MIT License
├── README.md
├── SECURITY.md                           # Responsible disclosure policy
└── .gitignore
```

## Installation

Install either as a **standalone repository** (`git clone`) or by copying the `website-to-tv/` **subdirectory** if you are vendoring it from a larger repo or archive:

- **Standalone repo**: clone directly into your agent's skills directory (examples below).
- **Subdirectory / monorepo**: copy only the `website-to-tv/` folder (keeping `SKILL.md`, `references/`, and `templates/` together) into your agent's skills directory — do **not** nest `website-to-tv/website-to-tv/`.

### Antigravity

Place the folder in your project or global Antigravity skills directory (for example, `.agents/skills/website-to-tv/` in your workspace or your configured global skills root).

### Claude Code

```bash
git clone https://github.com/Yatharth-arora123/website-to-tv.git ~/.claude/skills/website-to-tv
```

Or per project:

```bash
git clone https://github.com/Yatharth-arora123/website-to-tv.git .claude/skills/website-to-tv
```

### Cursor

Copy the folder into your project's skills/rules directory (for example, `.cursor/skills/website-to-tv/`) or reference `SKILL.md` directly in your workspace instructions.

### Codex

```bash
git clone https://github.com/Yatharth-arora123/website-to-tv.git ~/.codex/skills/website-to-tv
```

### Manual Usage

Download or copy `website-to-tv/` anywhere and ask your agent to read `SKILL.md` before designing or auditing your TV web wrapper.

## Example Prompt

> Use the `website-to-tv` skill to wrap my web app at `https://app.example.test` for Android TV. Keep legitimate video embed iframes working, block external popups and non-HTTP schemes, add D-pad spatial navigation with a virtual cursor fallback, and verify everything at `1920x1080` with keyboard-only Playwright tests before touching any real TV.

## Safety & Anti-Bot Policy

- **No CAPTCHA / anti-bot bypass**: This skill explicitly forbids bypassing, auto-solving, stripping, or spoofing CAPTCHAs, Turnstile, or anti-bot checks. When an authorized site presents a one-time verification gate, the wrapper supports **manual completion via the virtual cursor with standard cookie persistence**.
- **Authorized sites only**: Only wrap websites you own or are authorized to display, and respect DRM, copyright, and terms of service.
- **No hard-coded secrets or private LAN IPs**: Use placeholders (`<TV_IP>`, `<PACKAGE_ID>`) and redact query strings/tokens in logs.
- **Permission-gated device actions**: Agents must ask for explicit confirmation before connecting to, installing on, or modifying any physical TV or LAN device.

## Contributing, Security & History

- **Contributing**: See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines and pre-PR checks.
- **Code of Conduct**: See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community expectations.
- **Security**: Report vulnerabilities privately via [SECURITY.md](SECURITY.md).
- **Changelog**: See [CHANGELOG.md](CHANGELOG.md) for release and hardening history.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Contributors.
