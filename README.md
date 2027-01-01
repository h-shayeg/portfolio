# Hadi Shayeg

**[نسخهٔ فارسی](README.fa.md)** · [GitHub](https://github.com/h-shayeg) · [hadishayeg7275@gmail.com](mailto:hadishayeg7275@gmail.com)

I build web platforms, Telegram apps and desktop software with **Python** and **TypeScript**. Much of my work is for chemistry (spectrum analysis, lab notebooks, chemical stores, catalysis data), and other projects serve shops and companies. The apps have Persian interfaces with full right-to-left support, and several are bilingual.

## Projects at a glance

| Project | What it is | Main stack | Code |
| :--- | :--- | :--- | :--- |
| [Animated Chart Studio](#animated-chart-studio) | Animated charts and 12 spectrum and thermal analysis tools | React, TypeScript, FastAPI, PostgreSQL | [Open source](https://github.com/h-shayeg/animated-chart-studio-pro) |
| [ChemLab ELN](#chemlab-eln) | Electronic lab notebook inside Telegram | React, FastAPI, PostgreSQL, Redis, aiogram | [Open source](https://github.com/h-shayeg/chemlab) |
| [Bazarche](#bazarche-telegram-shop) | Complete shop inside a Telegram bot | Python, aiogram 3, PostgreSQL | [Open source](https://github.com/h-shayeg/telegram-shop-bot) |
| [TicketHub API](#tickethub-api) | Ticket booking API that never oversells | FastAPI, PostgreSQL | [Open source](https://github.com/h-shayeg/tickethub-api) |
| [ChemStock](#chemstock) | Windows app that runs a chemical store, with a 3D warehouse | Python, FastAPI, PostgreSQL, Svelte, Tauri | Private |
| [24 Daraje](#24-daraje) | Online shop for heating, cooling and plumbing | Next.js, NestJS, PostgreSQL | Private |
| [MetrionChem](#metrionchem) | Website of a sensor company, with 3D scenes | Next.js, three.js, Django, PostgreSQL | Private |
| [Shop Accounting](#shop-accounting) | Offline accounting app in daily use at a real store | Python, Django, SQLite | Private |
| [Cu-VRR](#cu-vrr) | Reproducibility study of copper catalysis data | Python, Streamlit, statistics | Private |
| [Catalyst data pipeline](#catalyst-data-pipeline) | Data infrastructure for computational catalyst screening | Python, PostgreSQL, Dagster | Private |

---

## Open source

### Animated Chart Studio

**React · TypeScript · Vite · Tailwind CSS · FastAPI · PostgreSQL · Docker · Caddy** · [Code](https://github.com/h-shayeg/animated-chart-studio-pro) · [Version 1](https://github.com/h-shayeg/animated-chart-studio)

A web studio that turns tables and instrument files into animated charts, and analyses materials-characterization data. English and Persian, light and dark.

- **12 analysis tools:** XRD, Raman, FTIR, UV-Vis, PL, XPS, EDS, XAS, NMR, mass spectrometry, TGA/DSC and TPD/TPR. They go from the raw file to an answer: the material, the band gap, the elements and their atomic percent, the couplings of a multiplet.
- **A full platform around them:** accounts with secure cookie sessions, saved projects, subscription plans, a card-transfer payment workflow, and an admin panel with an audit log.
- **Ready to operate:** deployment from GitHub Actions with rollback, nightly backups with restore, HTTPS with Caddy, rate limits and structured logs.
- **Engineering:** around 1,400 automated tests, and [decision records](https://github.com/h-shayeg/animated-chart-studio-pro/tree/main/docs/adr) that explain the methods and the architecture.

![Charts drawing themselves in Animated Chart Studio](screenshots/chart-studio/demo.gif)

| XRD: material identified, peaks indexed | UV-Vis: band gap from the Tauc plot |
| :---: | :---: |
| ![XRD analysis](screenshots/chart-studio/xrd.png) | ![UV-Vis analysis](screenshots/chart-studio/uvvis.png) |

| Raman: bands fitted, material matched | XPS: components and chemical states |
| :---: | :---: |
| ![Raman analysis](screenshots/chart-studio/raman.png) | ![XPS analysis](screenshots/chart-studio/xps.png) |

*The spectra are synthetic samples.*

### ChemLab ELN

**React · TypeScript · FastAPI · PostgreSQL · Redis · aiogram 3 · S3 storage · Docker** · [Code](https://github.com/h-shayeg/chemlab)

An electronic lab notebook that runs inside Telegram, as a Mini App plus a bot. Work is kept as workspace → project → sample → test run, and repeating an experiment creates a linked record, so the history is never overwritten.

- Forms for 21 test types, file upload from the app or by sending a file to the bot, and charts of XRD and FTIR files.
- QR labels for samples, search, an offline cache, and Word and PDF reports.
- Team workspaces with roles and single-use invite links, and an admin panel.
- Nearly 600 automated backend and frontend tests, run on every pull request.

*State: the code is complete and runs locally. It has no public server yet.*

![ChemLab: a project, a sample and the chart of an XRD file](screenshots/chemlab/app.png)

*Sample data; the interface is in Persian.*

### Bazarche, Telegram shop

**Python 3.13 · aiogram 3 · SQLAlchemy 2 (async) · PostgreSQL · Docker** · [Code](https://github.com/h-shayeg/telegram-shop-bot)

A complete shop inside Telegram, in Persian and English. Customers browse, fill a cart and order; the owner manages products, orders and sales from an admin panel in the same bot.

- Product rows are locked during checkout, so two customers can never buy the last item. A test runs exactly this race against PostgreSQL.
- Jalali dates, order notifications, and sales reports with a daily chart.

<table>
  <tr>
    <td width="36%"><img src="screenshots/bazarche/product.png" alt="A product page in the bot"></td>
    <td width="64%"><img src="screenshots/bazarche/sales-chart.png" alt="Daily sales chart with sample data"></td>
  </tr>
</table>

### TicketHub API

**FastAPI · PostgreSQL · SQLAlchemy 2 · Alembic · pytest · Docker** · [Code](https://github.com/h-shayeg/tickethub-api)

A REST API for booking event tickets, built around one hard guarantee: an event is never oversold.

- Checking stock and taking tickets happen in a single conditional `UPDATE`. A test sends 12 simultaneous requests for 5 tickets and expects exactly 5 bookings.
- Argon2 password hashes, short-lived JWTs, and business rules also enforced by database constraints.
- 101 automated tests on a real PostgreSQL database, and every design choice [written down](https://github.com/h-shayeg/tickethub-api/blob/main/docs/DECISIONS.md).

---

## Private and commercial work

The code of these projects is private.

### ChemStock

**Python · FastAPI · PostgreSQL · Svelte 5 · three.js · Tauri (Rust) · Windows installer**

A commercial Windows app that runs a chemical store: every bottle and where it stands, what must not stand together, who took what, and what is about to expire. It works without internet.

- **Safety:** every place a container is put is checked for incompatible neighbours, with hazard data from PubChem.
- **3D warehouse:** draw the shelves, walk through the hall, and be led to each bottle of an order.
- **Laboratories connected:** labs order from their own computers over an encrypted local connection, and the store picks and hands over.
- **Operations:** an unchangeable ledger, stocktaking, daily backups and signed updates.
- Nearly 1,000 automated tests across the server and the interface.

| A hall of the store in 3D | Collecting an order |
| :---: | :---: |
| ![A hall in 3D](screenshots/chemstock/walk-hall.jpg) | ![Collecting an order](screenshots/chemstock/walk-order.jpg) |

| Dashboard | Chemicals |
| :---: | :---: |
| ![Dashboard](screenshots/chemstock/guide-home.jpg) | ![Chemicals](screenshots/chemstock/guide-chemicals.jpg) |

*Sample data.*

### 24 Daraje

**Next.js 16 · React 19 · NestJS · Prisma · PostgreSQL · Redis · BullMQ · Docker · Caddy**

A complete Persian online shop for air conditioners, boilers, radiators and their parts, with its own admin panel.

- **For customers:** filters, product comparison, sizing calculators that suggest the right capacity, matching installation parts, a cart with discount codes, and price requests for projects.
- **For staff:** orders, bulk prices by percentage or Excel, staff roles, and card transfers matched with the bank's text messages.
- **Engineering:** a typed monorepo, more than 550 automated tests, numbered decision records, and one-command server setup, updates and backups.

*State: built and set up on a server, not open to customers yet.*

| Home page | Product page |
| :---: | :---: |
| ![Home page](screenshots/24daraje/home.jpg) | ![Product page](screenshots/24daraje/product.jpg) |

*Sample goods and prices.*

### MetrionChem

**Next.js (TypeScript) · three.js · Django REST Framework · PostgreSQL · Docker Compose · Caddy**

The website of a company that develops electrochemical gas and pH sensors, in Persian.

- **A home page that explains the science:** a 3D scene follows an oxygen molecule on a platinum electrode, and scrolling zooms out from single atoms to the finished sensor.
- **Product pages that respond:** change the gas or the temperature and watch a model of the sensor follow.
- **Behind it:** customer accounts, pre-orders, collaboration and sample-test requests, a technical blog, and an admin panel for the texts and products.
- **Care for quality:** server-rendered pages with no third-party requests, dependencies locked by hash, and vulnerability and secret scans with the tests on every pull request.

| Home page | Oxygen on the electrode |
| :---: | :---: |
| ![MetrionChem home page](screenshots/metrionchem/home.jpg) | ![Oxygen molecules reacting on platinum atoms](screenshots/metrionchem/electrode.jpg) |

| Product page | Live response (theoretical model) |
| :---: | :---: |
| ![Oxygen sensor page](screenshots/metrionchem/sensor.jpg) | ![Response of the sensor to a change of gas](screenshots/metrionchem/live-response.jpg) |

### Shop Accounting

**Python · Django · SQLite · Windows installer**

An offline Persian accounting and inventory app, in daily use at a real heating and plumbing supply store.

- Purchases, sales, stock, post-dated cheques, receivables and payables, and profit reports.
- Installs like any Windows program and needs no internet connection or server.

| Dashboard | Profit and sales report |
| :---: | :---: |
| ![Dashboard](screenshots/shop-accounting/dashboard.png) | ![Profit and sales report](screenshots/shop-accounting/report.png) |

*Sample data.*

---

## Research software

These two projects support ongoing research. Their code is private and no results are shown here.

### Cu-VRR

**Python · Pydantic · Streamlit · pdfplumber · pytest**

How much do published results on copper catalysts for CO₂ reduction differ from one laboratory to another? This project gathers the data to answer that.

- A pipeline finds papers through OpenAlex, screens them by PRISMA rules, and drafts data rows from their tables.
- A review app where a person checks every row against its source before it counts.
- Hypotheses and inclusion rules were written down before the analysis, which separates the variance between laboratories from the variance within them.

### Catalyst data pipeline

**Python · PostgreSQL · Dagster · LMDB · pytest**

Data infrastructure for the computational screening of alloy catalysts.

- Loads public materials and catalysis datasets into one PostgreSQL schema that records where every value came from.
- Cleaning with quarantine for bad records, entity resolution, and quality checks.
- Evaluation rules are written and committed before each run, so a result cannot shape its own test.

---

## What I work with

| Area | Tools |
| :--- | :--- |
| Backend | Python, FastAPI, Django, NestJS, SQLAlchemy, Prisma, Redis, aiogram |
| Frontend | TypeScript, React, Next.js, Svelte, Tailwind CSS, three.js |
| Desktop | Tauri, Windows installers |
| Data | PostgreSQL, SQLite, S3-compatible storage |
| Quality and delivery | pytest, Vitest, Docker, GitHub Actions, Caddy |
| Scientific software | Peak detection, baseline correction, band fitting, instrument file formats, literature data extraction |

## Contact

[hadishayeg7275@gmail.com](mailto:hadishayeg7275@gmail.com) · [github.com/h-shayeg](https://github.com/h-shayeg)
