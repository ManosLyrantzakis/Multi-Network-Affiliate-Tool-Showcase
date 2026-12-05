# 🔧 Multi-Network Affiliate Tool

An internal platform I designed and built for the affiliate marketing agency I work for. It
brings four affiliate networks into **one data model and one dashboard**, runs a full data sync
**every night without supervision**, and is used every day by a team of **15 people**.

> 🔒 **The source code is private** (it belongs to the company). This page explains what the tool
> does, how it is built and the engineering decisions behind it.
> **Demo:** see [Demo](#demo) — I'm happy to show it live or walk through the code.

**Stack:** Vue 3 · Node.js / Express · SQLite · Playwright · node-cron

---

## Contents

1. [The problem](#the-problem)
2. [What the tool does](#what-the-tool-does)
3. [Architecture](#architecture)
4. [The nightly Full Sync](#the-nightly-full-sync)
5. [Network integrations](#network-integrations)
6. [Data model and normalisation](#data-model-and-normalisation)
7. [Affiliate CRM: matching the same partner across networks](#affiliate-crm-matching-the-same-partner-across-networks)
8. [Affiliate Discovery and prospect scoring](#affiliate-discovery-and-prospect-scoring)
9. [Alerts and monitoring](#alerts-and-monitoring)
10. [Reliability](#reliability)
11. [Security](#security)
12. [Challenges and what I learned](#challenges-and-what-i-learned)
13. [What I would improve next](#what-i-would-improve-next)
14. [Tech stack](#tech-stack)
15. [Demo](#demo)

---

## The problem

In affiliate marketing, a **merchant** (a brand that sells products) pays **affiliates**
(publishers: blogs, coupon sites, influencers, cashback sites) a commission for every sale they
bring. These relationships run through **affiliate networks**.

The agency manages brands on four networks: **AWIN, Impact, CJ (Commission Junction) and
Webgains**. Before this tool:

- the team logged in to **four different dashboards** to check sales, partners and performance;
- each network uses **different names, statuses, currencies and time zones** for the same things,
  so numbers could not be compared directly;
- finding **new partners** to invite was manual research, one profile at a time;
- the same partner often works with a brand on more than one network, with no single view of them.

## What the tool does

| Feature | Description |
|---------|-------------|
| **Unified transactions** | Every sale from every network in one table, with one set of statuses (`pending` / `approved` / `declined`), one time zone (UTC) and correct currencies. |
| **Performance dashboards** | Daily revenue, commission, clicks and conversions per brand, per network and per publisher, with charts and CSV export. |
| **Publisher information** | All partners of each brand, with their websites, countries, promotional types and contact details (from the networks' partner profiles). |
| **Affiliate Discovery** | Finds new potential partners in each network's marketplace and gives each one a quality score. |
| **Affiliate CRM** | One card per real-world partner, even when they appear on several networks under slightly different names. |
| **Alerts** | Warns the team about revenue drops and failed syncs, in the app, by email or by webhook. |
| **Nightly Full Sync** | All of the above is refreshed automatically every night. |

---

## Architecture

```
                         ┌─────────────────────────── Backend (Node.js / Express) ───────────────────────────┐
                         │                                                                                    │
  AWIN REST API ────────►│  fetchers/      one client per network: auth, paging, rate limits, retries        │
  Impact REST + CSV ────►│       │                                                                            │
  CJ GraphQL + REST ────►│       ▼                                                                            │
  Webgains OAuth2 API ──►│  normalisation/ network payload  →  one canonical transaction shape               │
                         │       │                                                                            │
  Network web UIs ──────►│  scrapers/      Playwright: data with no API (reports, marketplaces, profiles)     │
  (Playwright)           │       │                                                                            │
                         │       ▼                                                                            │
                         │  SQLite (WAL) ◄── services/  discovery · scoring · CRM matching · change detection │
                         │       │                      · notifications · backups                             │
                         │       ▼                                                                            │
                         │  REST API (JSON)  ◄── node-cron: nightly Full Sync + watchdog                      │
                         └───────┬────────────────────────────────────────────────────────────────────────────┘
                                 │  /api
                                 ▼
                         Vue 3 SPA (Pinia stores, Chart.js) — used by the team in the browser
```

**Design choices**

- **One fetcher per network, one shared output shape.** Each network's quirks (auth, paging,
  limits) stay inside its fetcher. Everything after normalisation is network-agnostic, so adding
  a fifth network means writing one fetcher and one mapping, not changing the dashboard.
- **API first, browser automation only when needed.** Playwright is slower and more fragile than
  an API, so it is used only for data the APIs do not expose.
- **SQLite** because the tool runs on one machine for one team: no database server to operate,
  a single file to back up, and more than fast enough for this data size. WAL mode lets the
  dashboard read while the nightly sync writes.

---

## The nightly Full Sync

A `node-cron` job runs every night and processes every brand in turn (brands can be excluded in
Settings):

| Step | What it does | Why |
|------|--------------|-----|
| 1. Transactions & performance | Re-fetches a **rolling 30-day window** from the network API and upserts it. | Sales stay `pending` for weeks before the brand approves or declines them. Re-fetching the recent window picks up those status changes. |
| 2. Publishers | Refreshes the list of partners working with the brand. | New partners join every week. |
| 3. Performance report (CJ) | Downloads CJ's performance report with Playwright. | CJ's API does not expose this report. |
| 4. Affiliate Discovery | Scans the network's marketplace for new prospects (up to 500 per brand). | Feeds the prospect list and scoring. |
| 5. Partner Profiles | Opens partner profile pages with Playwright and stores countries, websites, categories and contacts. | Rich partner data is only available in the web UI. |

**Making it finish in time.** Profile scraping is the slow part (up to a minute per profile). At
first the sync re-scraped up to 150 profiles per brand every night and could run for many hours.
Profile data rarely changes, so the sync now **skips profiles scraped in the last 14 days** and
only processes new or outdated ones.

**Failures do not stop the run.** Each step is wrapped separately: if one step fails for one
brand, it raises an alert and the sync continues with the next step and the next brand.

**Running unattended on a Windows PC.** The backend runs on an office PC that sleeps at night. A
Windows Scheduled Task wakes the PC, a PowerShell script keeps it awake (`SetThreadExecutionState`),
waits for the backend to be ready, starts the sync through the API and polls its status until it
finishes. A **watchdog** raises an alert if no sync has started on a given day.

---

## Network integrations

| Network | Access | Method | Things I had to handle |
|---------|--------|--------|------------------------|
| **AWIN** | Bearer token | REST API | Date ranges limited to 31 days → requests split into 31-day chunks; paging stops when a page returns fewer than 100 rows. |
| **Impact** | Account SID + auth token | REST API + CSV reports | Pages of 2,000 rows; 45-day windows. The web login uses **2FA**, so the Playwright browser profile is persisted and reused instead of logging in every night. |
| **CJ (Commission Junction)** | Personal access token | **GraphQL** (commissions) + REST (publisher lookup) + Playwright (performance report) | Cursor-based paging; 31-day limit; a client-side throttle keeps calls under **40 per minute**; publisher lookup runs per country with retries on timeout. |
| **Webgains** | OAuth2 password grant | REST API | Access tokens expire: on a `403` the client refreshes the token once and retries. Amounts arrive in minor units and must be converted per currency. |

---

## Data model and normalisation

Main tables (SQLite):

| Table | Holds |
|-------|-------|
| `merchants` | Brands and their (encrypted) network credentials and settings. |
| `transactions` | Every sale, normalised. Unique key: **(network, merchant_id, external_id)**. |
| `publishers` | Partners per network. |
| `performance_daily`, `performance_publisher_daily` | Daily metrics per brand and per brand + publisher. |
| partner profiles | Rich profile data scraped from each network (countries, websites, categories, contacts). |
| `affiliate_discovery` | Prospects found in the marketplaces, with their scores. |
| CRM tables | One record per real-world partner, linked to their identities on each network. |
| `change_events` | Alerts shown in the app. |

**Normalisation.** Each network has its own status names (for example "approved", "locked",
"confirmed", "reversed"). They are mapped to three canonical statuses: `pending`, `approved`,
`declined`. All timestamps are converted to **UTC**, and amounts are converted to major units with
their ISO currency code.

**Upsert instead of insert.** Writes use
`INSERT … ON CONFLICT(network, merchant_id, external_id) DO UPDATE`. Because the nightly sync
re-fetches the last 30 days, the same sale is seen many times: the upsert **updates** it (for
example `pending` → `approved`) and never creates duplicates.

---

## Affiliate CRM: matching the same partner across networks

The same partner can appear as "Skimlinks" on one network and "Skimlinks Ltd." on another. The
CRM links these identities in two passes:

1. **Domain match (score 0.95).** If two identities share the same website domain, they are very
   likely the same partner.
2. **Name similarity.** Names are cleaned (lowercase, legal suffixes and punctuation removed) and
   compared with **Levenshtein distance** (the number of single-character edits needed to turn one
   string into the other), turned into a similarity between 0 and 1. Pairs above **0.86** become
   suggestions. To avoid comparing every name with every other name, only names in the same
   first-letter bucket are compared.

**A person approves every match.** A wrong automatic merge would corrupt the data, so the tool
only *suggests* matches and the team confirms them.

---

## Affiliate Discovery and prospect scoring

Discovery scans each network's marketplace for partners that do not yet work with the brand.
Many marketplace profiles are low quality or fake, so each prospect gets a score:

| Check | Signal |
|-------|--------|
| Profile completeness | Description, categories, website, contact details filled in |
| Website check | The website actually responds |
| Domain age | Looked up through **RDAP**; very new domains are a warning sign |
| Social presence | Links to active social media accounts |

`score = points achieved / points possible`. **≥ 65** → likely a real partner, **< 30** → likely
fake. Checks run with limited concurrency (3 at a time) so the tool does not overload external sites.

---

## Alerts and monitoring

- **Revenue drop:** if a brand's revenue in the last 7 days is **≤ 20 %** of the previous 7 days
  (with a minimum baseline, so tiny numbers do not trigger it), an alert is created. The same alert
  is not repeated within 3 days.
- **Sync failures:** any failed Full Sync step creates an alert naming the brand and the step.
- **Missed run watchdog:** if the nightly sync did not start (after a 90-minute grace period),
  an alert is raised.
- **Delivery:** alerts bell in the app, and optionally **email** (SMTP via `nodemailer`) and a
  **webhook**.

---

## Reliability

- **Idempotent writes** (upsert), so any sync can safely be re-run.
- **Retries with backoff** on timeouts, `429` and `503` responses; token refresh on expired auth.
- **Client-side rate limiting** to stay inside each network's API limits.
- **Step isolation:** one failing brand or step never stops the rest of the nightly run.
- **SQLite WAL mode + busy timeout:** the dashboard reads while the sync writes.
- **Automatic backups** using SQLite's online backup API; the last 14 are kept.

---

## Security

- **Network credentials encrypted at rest:** API keys, secrets and web logins are stored
  encrypted in the database (key derived with PBKDF2, AES encryption plus an HMAC-SHA256 integrity
  check). A stolen database file does not reveal any credentials.
- Master secret and admin password live only in environment variables, never in the code or the repo.
- Session-based login, `helmet` security headers and API **rate limiting**.
- The tool follows each network's documentation and only accesses the brands' own accounts.

---

## Challenges and what I learned

- **Every API is different.** REST, GraphQL with cursors, CSV exports and OAuth2 each have their
  own limits and failure modes. Isolating them behind one interface kept the rest of the code simple.
- **Browser automation is fragile.** Pages change and logins expire. I learned to reuse persistent
  sessions, wait for real page state instead of fixed delays, and capture network responses when
  the page loads its data over XHR.
- **2FA logins.** One network requires 2FA, so the session is created once by hand and reused by
  the automation until it expires.
- **Long-running jobs.** Measuring each step showed that profile scraping dominated the nightly
  run; skipping recently scraped profiles cut that work to only new or outdated partners.

## What I would improve next

- More **automated tests**, especially for the normalisation mappings and the CRM matching.
- A **job queue** so long Playwright jobs run in separate workers instead of inside the API process.
- **PostgreSQL** and deployment to a server instead of an office PC, if more teams start using it.
- **Docker** for a one-command setup.

---

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | Vue 3 (Composition API), Vite, Pinia, Bootstrap 5, Chart.js / vue-chartjs |
| Backend | Node.js (ES modules), Express, REST JSON |
| Database | SQLite via `better-sqlite3` (WAL mode) |
| Automation | `node-cron`, Playwright (Chromium) |
| Notifications | `nodemailer` (SMTP), webhooks |
| Security | AES + HMAC credential encryption, `express-session`, `helmet`, `express-rate-limit` |
| Operations | Windows Scheduled Task + PowerShell wake script, optional `pm2` |

---

## Demo

The tool contains real client data, so the code and the live system are not public. If you'd
like to see it:

- 🎥 **Video walkthrough:** *(link coming soon)*, a short tour of the dashboard, discovery and CRM.
- 💻 **Live demo:** I can share my screen in a call and walk through the tool and the code.

## Screenshots

*(coming soon)*

<!--
Add screenshots here, with client names and amounts blurred:
![Dashboard](screenshots/dashboard.png)
![Performance](screenshots/performance.png)
![Affiliate Discovery](screenshots/discovery.png)
![Affiliate CRM](screenshots/crm.png)
-->

---

**Manos Lyrantzakis** — design, implementation and maintenance.
