# DoYouWannaWork? — Phase 2.4.1

India-first, local-first internship and early-career opportunity desk.

## Latest local prototype
The Phase 2.4.1 runnable bundle is supplied separately with the project handoff. It opens directly on the internship directory, performs a fast first-page OneFresher import (up to 20 internships), then automatically chains the broader multi-source scan. A manual Quick India sync and Sync all sources action are also available.

### OneFresher API
The public OneFresher API was independently live-verified on 2026-12-18. Its internship endpoint returned valid JSON with pagination metadata and live listing records (2,212 total matching internships reported at the time of verification). The local and hosted-preview integrations map its actual response schema: title, confidential agency/client disclosure, city/state/country, work mode, INR stipend label, summary, publication date, validity date, and fresher experience. The full description, responsibilities, qualifications, benefits and skills are fetched on demand. Agency roles are never attributed to a named employer.

The hosted Floot preview has also been connected to this verified endpoint. It fetched 20 real records successfully (HTTP 200 from the app's endpoint; provider total then reported 2,212). This hosted preview is separate from the local SQLite app.

### Local collection sources
- Public India APIs requiring no key: Youth4work, JobsForce India, Occupee, Interveiw and OneFresher.
- Public company career boards: Greenhouse, Lever, Ashby and SmartRecruiters.
- Remote jobs: Jobicy APAC.
- Optional API-key integrations: Adzuna India and Jooble India.

LinkedIn, Indeed, Internshala, Unstop, Naukri, Foundit and AICTE remain direct source links until suitable API/partner access and content-display permission is approved. The app does not scrape authenticated pages or bypass access controls.

## Run locally
- Python 3.10+; no pip packages or Node.js build required.
- Download and extract `DoYouWannaWork-phase2-v2.4.1.zip`.
- Windows: double-click `start_windows.bat` or run `py -3 run.py`.
- macOS/Linux: run `python3 run.py`.
- Open the local URL printed in the terminal.

The first launch fetches the first OneFresher page and then chains into the full crawl. Keep the local app running while sync is in progress. A local machine must have outbound internet access to the provider endpoints. If a provider is blocked or unreachable, the Source Check Results panel reports its failure.

Your SQLite database and optional API credentials remain on your computer in `data/`; they are not included in the archive and must not be committed.

## Validation
The bundle contains 36 passing offline automated tests, including the exact OneFresher response fixture, pagination, request pacing, quick-first-page bootstrap, preservation of partial results, deduplication, stale listing handling, tracker preservation and local API routes. Python compilation, JavaScript syntax, isolated HTTP startup/health checks and ZIP integrity also pass.

Live OneFresher provider data was independently verified in the hosted preview; the local package's first sync still needs to be run on the user's computer because the development container blocks outbound DNS. A successful hosted-preview fetch is not the same as a successful local SQLite import.

The complete runnable source tree is distributed in the Phase 2.4.1 ZIP handoff. This GitHub repository currently contains project documentation and release notes, not the full application tree.
