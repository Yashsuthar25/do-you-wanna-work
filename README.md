# DoYouWannaWork? — Phase 2.3.0

India-first, local-first internship and early-career opportunity desk.

## Latest local prototype
The Phase 2.3.0 bundle is supplied separately with the project handoff. It opens directly on the internship directory, runs its first collection automatically, detects and displays that sync progress, and refreshes the directory when it completes.

The India internship collectors now:
- Fetch the newest-first internship catalogue and paginate up to 10 pages per provider.
- Run additional queries for supply chain, logistics, operations, analytics, MIS, procurement, finance, marketing and management internships.
- Respect documented public API request limits: approximately one request/second for Youth4work and one request/0.60 seconds for the other public India feeds.
- Merge cross-posts, preserve the employer career page as primary where available, and retain alternative source links.
- Fetch full descriptions on demand from providers that expose public detail endpoints.

## Sources included
- Public India APIs requiring no key: Youth4work, JobsForce India, Occupee, Interveiw and OneFresher.
- Public company career boards: Greenhouse, Lever, Ashby and SmartRecruiters.
- Remote jobs: Jobicy APAC.
- Optional API-key integrations: Adzuna India and Jooble India.

LinkedIn, Indeed, Internshala, Unstop, Naukri, Foundit and AICTE remain direct source links until suitable API/partner access and content-display permission is approved. The application does not bypass access controls or scrape authenticated pages.

## Run locally
- Python 3.10+; no pip packages or Node.js build required.
- Download and extract `DoYouWannaWork-phase2-v2.3.0.zip`.
- Windows: double-click `start_windows.bat` or run `py -3 run.py`.
- macOS/Linux: run `python3 run.py`.
- Open the local URL printed in the terminal.

Your SQLite database and optional API credentials remain on your computer in `data/`; they are not included in the archive and must not be committed.

## Validation
The bundle's offline automated suite contains 30 tests, including pagination, provider pacing, deduplication, stale listing handling, application tracking preservation and local API routes. Python compilation and JavaScript syntax checks pass. Live external provider connectivity must be checked from the computer running the local application.

The full runnable source tree is currently distributed in the Phase 2.3.0 ZIP handoff; this GitHub repository contains project documentation and release notes.
