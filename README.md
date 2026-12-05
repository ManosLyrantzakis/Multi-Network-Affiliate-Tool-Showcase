# 🔧 Multi-Network Affiliate Tool

An internal platform I built for the affiliate marketing agency I work for. It brings four
affiliate networks into **one data model and one dashboard**, and is used every day by a
team of **15 people**.

> 🔒 The source code is private (it belongs to the company). This page describes what the
> tool does and how it is built. I'm happy to give a live demo or walk through the code on request.

---

## The problem

The agency manages brands on **AWIN, Impact, CJ (Commission Junction) and Webgains**. Each
network has its own dashboard, its own data format and its own API (or none at all for some
data). The team had to log in to each network separately to check sales, partners and
performance.

## What the tool does

- **Collects the data automatically every night** from all four networks, using the official
  APIs and **Playwright** browser automation where an API doesn't exist.
- **Normalises everything into one schema** (statuses, currencies, UTC times) and stores it with
  an upsert, so pending transactions are updated when they get approved or declined, never duplicated.
- **One dashboard** for transactions, performance charts, publisher and partner breakdowns, and CSV export.
- **Affiliate Discovery:** finds new potential partners in the networks' marketplaces and scores
  their quality (profile completeness, website check, domain age, social presence).
- **Affiliate CRM:** recognises the same partner across different networks (domain matching plus
  fuzzy name matching with Levenshtein distance), with a human approving every match.
- **Alerts:** detects problems such as a sudden revenue drop or a failed nightly sync, and notifies
  the team in the app, by email or by webhook.

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | Vue 3 (Composition API), Vite, Pinia, Bootstrap 5, Chart.js |
| Backend | Node.js, Express (REST API) |
| Database | SQLite (`better-sqlite3`, WAL mode), automatic backups |
| Automation | `node-cron` scheduler, Playwright (Chromium) |
| Security | Credentials encrypted at rest (AES + HMAC), session login, `helmet`, rate limiting |

## Architecture

```
 AWIN API ─┐
 Impact API ┤                ┌──────────────┐     ┌──────────┐     ┌──────────────┐
 CJ GraphQL ┼─► fetchers ───►│ normalisation │────►│  SQLite  │────►│ Express API  │──► Vue dashboard
 Webgains ──┤                └──────────────┘     └──────────┘     └──────────────┘
 Playwright ┘  (data with no API: performance reports, marketplaces, partner profiles)

 node-cron: nightly Full Sync → transactions → publishers → discovery → partner profiles → alerts
```

## Some challenges I solved

- **Different APIs, one model:** REST, GraphQL with cursor paging, CSV reports and OAuth2 with
  token refresh, each with its own limits (date windows, page sizes, rate limits).
- **Data without an API:** Playwright scrapers with persistent browser sessions, including a
  network whose login requires 2FA.
- **Long nightly runs:** the sync only re-scrapes partner profiles that are older than 14 days,
  and retries API calls that time out instead of failing the whole step.
- **Running unattended:** a scheduled task wakes the machine, keeps it awake, starts the sync and
  waits for it to finish. A watchdog raises an alert if a nightly run is missed.

## Screenshots

*(coming soon)*

<!--
Add screenshots here, with client names and amounts blurred:
![Dashboard](screenshots/dashboard.png)
![Performance](screenshots/performance.png)
![Affiliate CRM](screenshots/crm.png)
-->

---

**Manos Lyrantzakis** — design, implementation and maintenance.
