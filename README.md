# DoYouWannaWork? — Local Prototype 2.5.0

India-first opportunity discovery and application tracking for internships and fresher / entry-level jobs.

## What's new in 2.5.0
- Targeted discovery for supply chain, logistics, warehouse, inventory, procurement, demand planning, operations, business / data analytics, BI, MIS and reporting.
- Internships plus fresher-friendly full-time roles; public India API searches use a 90-day posted-date window where supported.
- Fair first-page coverage across role families before extra pagination, fixed request budgets and documented request pacing.
- More public employer career feeds (16 seeded ATS boards), with India location / country-code normalization and partial-detail failure handling.
- Re-scoring of previously imported records, stronger title-led relevance scoring, and a 55% recommended-feed threshold.
- Refresh from sources now starts a remote source sync rather than only reloading the local database.
- Direct official links to AICTE, PM Internship Scheme, NATS, Apprenticeship India, NCS and selected state employment portals. These are manual destinations unless a permitted public data interface is established.

## Connected automatic sources

### Public no-key India search APIs
Youth4work, JobsForce India, Occupee, Interveiw and OneFresher.

### Public employer ATS feeds
Paytm, Dun & Bradstreet, Drivetrain, ShopBack, Certa, Sarvam AI, Bolna AI, CynLr, Cleo India, Forma.ai India, ShipBob, Acurus Solutions, Anaplan, Veeam Software, QAD and Weekday (aggregator source).

Optional Adzuna India and Jooble India connectors require the user's own API credentials.

LinkedIn, Indeed, Internshala, Unstop, Naukri, Foundit, Wellfound and LetsIntern remain manual destinations until appropriate partner/API access and permission to display listing data is available. AICTE's terms prohibit automated collection of other users' data; government portals without a verified public feed remain direct links.

## Run locally
Python 3.10+; no pip packages or Node.js build required.
1. Download and extract `DoYouWannaWork-local-v2.5.0.zip`.
2. Windows: double-click `start_windows.bat`.
3. Open the local URL printed in the terminal (normally `http://127.0.0.1:8765`).

The app syncs a targeted India internship set first, then starts the full collection. **Refresh from sources** initiates a remote sync. Scheduled refresh runs every three hours only while the local server is running.

The SQLite database and optional API keys stay in the local `data/` folder and are excluded from the distribution.

## Validation and limitations
45 automated tests pass. Python compilation, JavaScript syntax and isolated local HTTP smoke checks pass. The live public API endpoints and targeted search responses were also independently checked during development.

The user's local network must be able to reach provider endpoints for a live sync. No system can guarantee every listing on every site: coverage is limited to connected public APIs and configured public ATS boards, while portals without a verified permitted feed remain direct links.

The full runnable source tree is supplied in the downloadable ZIP bundle. This public GitHub repository contains project documentation and release notes, not the complete application source.
