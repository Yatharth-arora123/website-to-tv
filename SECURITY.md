# Security Policy

## Supported Versions

Only the latest release on the default branch receives security and policy-hardening updates.

| Version | Supported |
| --- | --- |
| `1.0.x` | Yes |

## Scope

This repository contains documentation, policy templates, and a zero-dependency CSS baseline (`templates/tv-safe.css`) for building authorized Smart TV web wrappers.

**In scope:**
- Flaws in the recommended URL/scheme/origin allowlisting logic, popup interception snippets, or Android WebView hardening guidance (`references/popup-and-iframe-policy.md`).
- DOM XSS or unsafe API recommendations in any documentation or template.
- Accidental leakage of secrets, private network addresses, or local workstation paths in the repository.

**Out of scope:**
- Vulnerabilities in third-party websites, media players, or TV firmware that users choose to wrap or target.
- Requests for bypassing CAPTCHAs, anti-bot verification, DRM, or paywalls (explicitly disallowed by this skill).

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report issues privately through one of these channels:

1. **GitHub Security Advisories** (preferred): Open a private advisory draft via [Security → Advisories](https://github.com/Yatharth-arora123/website-to-tv/security/advisories/new).
2. **Private maintainer contact**: Use a private GitHub contact channel listed on [@Yatharth-arora123](https://github.com/Yatharth-arora123) if advisories are unavailable.

Include:
- The affected file and line/snippet.
- A minimal proof of concept or test input (for example, a malformed URL or bypass input against `isAllowedOrigin`).
- The expected vs. actual behavior and suggested remediation, if known.

We aim to acknowledge reports within **5 business days** and publish a fix or advisory once validated.
