# Hadi Shayeg — Project Showcase

**[نسخه فارسی (Persian Version)](README.fa.md)**

A visual showcase of my private and commercial software projects (deployed apps, full-stack web platforms, and production tools), alongside links to my open-source repositories.

> **Note:** The source code of the three projects below is private (commercial or client-facing). To review my production code, automated test suites, and CI/CD pipelines, see the [Public Repositories](#public-open-source-repositories) section.

---

## 1. Animated Chart Studio (v2) — *Commercial SaaS Platform*

**Stack:** `React` · `TypeScript` · `Vite` · `Tailwind CSS` · `FastAPI` · `PostgreSQL` · `Docker` · `Nginx` · `Caddy`

A bilingual (Persian/English, RTL/LTR, light & dark themes) web platform for interactive animated charts and scientific spectroscopy analysis (XRD, Raman, FTIR).

- **Application features:** Interactive chart export (PNG/JPEG/SVG/WebM), automated peak detection, baseline removal (arPLS/SNIP/rubberband), material & functional-group matching.
- **Platform & operations:** Secure `HttpOnly` cookie sessions, saved user workspaces, subscription plans, card-transfer billing workflow, admin panel with audit logs, rate limiting, HTTPS with Caddy, automated GitHub Actions deployment, and nightly backups.

![Animated Chart Studio Demo](screenshots/chart-studio/demo.gif)

| Charts & Controls | XRD Analysis |
| :---: | :---: |
| ![Charts](screenshots/chart-studio/charts.png) | ![XRD](screenshots/chart-studio/xrd.png) |

| Raman Spectroscopy | FTIR Functional Groups |
| :---: | :---: |
| ![Raman](screenshots/chart-studio/raman.png) | ![FTIR](screenshots/chart-studio/ftir.png) |

---

## 2. MetrionChem — *Company Website, Catalog & Online Shop*

**Stack:** `Next.js (App Router, TypeScript)` · `Django` · `Django REST Framework` · `PostgreSQL` · `Docker Compose` · `Caddy`

A bilingual (Persian/English) corporate website featuring a product catalog, technical consultation workflow, online shop, blog, and admin-managed site settings.

- **Architecture:** Server-side rendered (SSR) Next.js frontend reading the Django API over the internal Docker network, self-hosted fonts/assets with zero external dependencies.
- **Security & CI/CD:** Hash-locked dependencies (`pip-compile --generate-hashes` and `package-lock.json` integrity checks), vulnerability audits (`pip-audit`, `npm audit`), secret scanning (`gitleaks`), linting (`ruff`, `Biome`), and automated PostgreSQL test runs on every PR.

<p align="center">
  <img src="screenshots/metrionchem/home.png" alt="MetrionChem Full Homepage" width="720">
</p>

---

## 3. Shop Accounting Application — *In-Production Local Web App*

**Stack:** `Python` · `SQLite` · `Offline Persian Web UI` · `Windows Installer`

An offline Persian accounting and inventory system currently in active daily use at a real HVAC/plumbing supply store.

- **Key capabilities:** Purchases, sales, inventory tracking, post-dated check management, receivables/payables tracking, and profit reporting.
- **Deployment:** Single-file local database (`%LOCALAPPDATA%`) with a standalone Windows installer—requires zero internet connection or external server.

*(Screenshots below use sample data.)*

| Main Dashboard | Profit & Sales Report |
| :---: | :---: |
| ![Dashboard](screenshots/shop-accounting/dashboard.png) | ![Profit & Sales Report](screenshots/shop-accounting/report.png) |

---

## Public Open-Source Repositories

Full source code, automated test suites, Docker setups, and CI pipelines are publicly available here:

| Repository | Stack | Highlights |
| :--- | :--- | :--- |
| **[ChemStock](https://github.com/h-shayeg/chemstock)** | FastAPI, SQLAlchemy 2, PostgreSQL, Docker | Lab inventory & hazard-compatibility API, Persian web UI, RBAC, Argon2, rate limiting, **650+ automated tests** on real PostgreSQL |
| **[TicketHub API](https://github.com/h-shayeg/tickethub-api)** | FastAPI, PostgreSQL, Alembic, pytest | Concurrency-safe ticket booking preventing overselling via atomic SQL row locks, **100+ tests** including race-condition tests |
| **[Bazarche Shop Bot](https://github.com/h-shayeg/telegram-shop-bot)** | Python 3.13, aiogram 3, Async SQLAlchemy, PostgreSQL | Bilingual (FA/EN) Telegram storefront with stock-locked checkout, admin panel, and Pillow daily sales charts |

---

## Contact

- **Email:** hadishayeg7275@gmail.com
- **GitHub:** [github.com/h-shayeg](https://github.com/h-shayeg)
