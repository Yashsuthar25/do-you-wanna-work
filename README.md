# DoYouWannaWork? — Phase 2.4.0

India-first, local-first internship and early-career opportunity desk.

## Latest local prototype
The Phase 2.4.0 runnable bundle is supplied separately with the project handoff. It opens directly on the internship directory, starts the first collection automatically, displays source-by-source sync progress, and refreshes the directory when the sync completes.

### Verified OneFresher integration
The public OneFresher API was live-checked on 2026-12-18. Its internship search endpoint returned valid JSON, pagination metadata and live records. The app now maps its actual schema correctly:
- Agency/client listings are labelled as confidential employers, not falsely attributed to OneFresher.
- Salary labels, posted dates, valid-through deadlines, nested experience and location are preserved.
- Remote / hybrid / on-site values are normalized for the directory filters.
- Short summaries are shown in the directory; full descriptions, responsibilities, qualifications, benefits and skills are fetched when a user opens a listing.
- The integration observes the provider's public API request limit and 24-hour cached Discovery freshness window.

See `docs/ONEFRESHER_LIVE_VERIFICATION.md` in the downloadable source bundle for the endpoint and observed response schema.

## Sources included
- Public India APIs requiring no key: Youth4work, JobsForce India, Occupee, Interveiw and OneFresher.
- Public company career boards: Greenhouse, Lever, Ashby and SmartRecruiters.
- Remote jobs: Jobicy APAC.
- Optional API-key integrations: Adzuna India and Jooble India.

LinkedIn, Indeed, Internshala, Unstop, Naukri, Foundit and AICTE remain direct source links until suitable API/partner access and content-display permission is approved. The application does not bypass access controls or scrape authenticated pages.

## Run locally
- Python 3.10+; no pip packages or Node.js build required.
- Download and extract `DoYouWannaWork-phase2-v2.4.0.zip`.
- Windows: double-click `start_windows.bat` or run `py -3 run.py`.
- macOS/Linux: run `python3 run.py`.
- Open the local URL printed in the terminal.

Your SQLite database and optional API credentials remain on your computer in `data/`; they are not included in the archive and must not be committed.

## Validation
The Phase 2.4.0 bundle contains 33 passing automated tests, including real-schema fixtures for OneFresher listing ingestion and on-demand detail formatting, pagination, rate pacing, deduplication, stale listing handling, tracker preservation and local API routes. Python compilation, JavaScript syntax and local HTTP startup/health checks pass.

Live external provider connectivity for the local executable must still be confirmed on the computer running the application; the OneFresher endpoint itself was independently reached and its live JSON response verified.

The complete runnable source tree is distributed in the Phase 2.4.0 ZIP handoff. This GitHub repository currently contains project documentation and release notes, not the full application tree.
