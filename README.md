<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/webwarden-banner-dark.png">
    <img src="assets/webwarden-banner-light.png" alt="WebWarden" width="520">
  </picture>
</p>

<p align="center"><b>Website security and bug scanner.</b><br>
Give it a URL and it returns a prioritized report of security problems and bugs,<br>
with plain-language explanations and copy-paste fixes.</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-Chromium-2EAD33?logo=playwright&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

> **This is a showcase repository.** The WebWarden source code is private. This page describes
> what it does and how it is built. Recruiters and reviewers can ask for read access:
> [dkezara.com](https://dkezara.com).

Built by **Dhananjana Keshara (D. Kezara)**, cybersecurity undergraduate at SLIIT.

---

## What it does

- **Scans a website** for security problems and bugs: security headers, HTTPS and TLS, cookies,
  exposed files and admin panels, CORS, vulnerable JavaScript libraries, WordPress and PHP
  versions, leaked API keys, email security (SPF, DMARC, DKIM), DNSSEC, look-alike domains and more.
- **Crawls the site in a real browser** to find broken links, JavaScript errors, failed resources,
  slow pages, SEO and accessibility basics, and privacy issues such as trackers that load before consent.
- **Explains every finding in plain language**, gives it a severity and a CWE, maps it to the
  OWASP Top 10 and ASVS, and offers a copy-paste fix.
- **Scores the site** and shows what changed since the last scan.
- **Reports** as PDF, HTML, JSON or CSV, with optional white-label branding and expiring share links.
- **Monitors** sites daily or weekly and alerts by email, Slack, Telegram or a signed webhook.
- **CI gate:** a GitHub Action fails a build when new high-severity issues appear.
- **CLI and web app:** an interactive command-line tool and a FastAPI web app with accounts,
  plans, teams and a separate private admin app.

## Built to be safe

A security scanner can itself be abused, so the rules are part of the code and enforced by tests.

| Rule | How |
|---|---|
| Only scan what you may scan | **Passive mode** sends normal browser-like requests. **Active mode** works only on domains whose ownership is verified by a DNS TXT record or a `.well-known` file, re-checked before every scan. |
| Detect, never exploit | Active checks send harmless markers (e.g. a single `'` to spot SQL errors, an inert marker for reflected XSS). No exploitation, data extraction, brute force or denial of service. |
| Every active request is logged | An audit log records each request sent in active mode. |
| No SSRF | Every connection is resolved, checked against private and internal ranges, and IP-pinned, including redirects and DNS rebinding. |
| Untrusted pages stay isolated | Chromium runs in its own container behind an egress proxy, with no network path to the database or Redis. |
| Secrets are never stored | Cookie values and discovered API keys are never saved; reports show only the kind of key and its first four characters. |

## Architecture

```mermaid
flowchart LR
    user([Browser]) -->|HTTPS| web
    subgraph egress["internet-facing"]
        web["web container<br/>FastAPI + scan worker<br/>+ monitor scheduler"]
        browser["browser container<br/>Chromium crawl + PDF<br/>egress proxy (SSRF guard)"]
    end
    web -->|"bearer token"| browser
    subgraph backend["internal only"]
        db[(PostgreSQL)]
        redis[(Redis<br/>rate limit)]
    end
    web --> db
    web --> redis
    web -->|"SSRF-guarded HTTP client"| target([Target website])
    browser -->|"via egress proxy"| target
```

Inside one scan: passive checks, one shared browser crawl, bug checks on the crawl, and active
checks only with a valid ownership proof. Then results are redacted, grouped, scored, given
fixes and rendered as a report.

## Testing

Measured on a lab with a deliberately weak site, a hardened site, OWASP Juice Shop and DVWA.

| Measure | Result |
|---|---|
| Automated tests | 1,000+ (unit, check, security, integration and web suites) |
| Planted issues found on the weak lab site | 46 / 46 |
| False positives on the hardened lab site | 0 |
| SSRF bypass attempts blocked | 25 / 25 |
| Static checks | `ruff`, `mypy --strict` and `pip-audit` clean, run in CI on every push |

## Tech stack

Python 3.12 · FastAPI · Typer (CLI) · httpx · Playwright / Chromium · SQLAlchemy + Alembic ·
PostgreSQL · Redis · Jinja2 · Docker Compose · GitHub Actions · pytest

## Ethics

Only scan websites you own or have written permission to test. Unauthorized security testing is
illegal in many countries, including under Sri Lanka's Computer Crime Act No. 24 of 2007.

---

© 2026 Dhananjana Keshara (D. Kezara). All rights reserved.
