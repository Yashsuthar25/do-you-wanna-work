# DoYouWannaWork? — Phase 2

India-first, local-first internship and early-career opportunity desk.

## Phase 2 capabilities
- Unified opportunity feed, role/domain/location/work-mode filters and match scoring.
- Public job-board/career APIs: Greenhouse, Lever, Ashby, SmartRecruiters and Jobicy v2 APAC.
- Optional Adzuna India and Jooble India API connectors (bring your own credentials).
- Modular source adapters designed so new providers can be added without redesigning the feed.
- Cross-source deduplication: employer career pages are preferred as the primary listing and other active source links are retained.
- Complete-snapshot stale-listing retirement for supported ATS feeds while preserving saved/application tracking information.
- Local SQLite persistence, shortlisting, application stages, follow-ups, CSV import/export and preferences.

## Run locally
- Python 3.10+
- Extract the Phase 2 bundle supplied with the project handoff.
- Windows: double-click `start_windows.bat` or run `py -3 run.py`.
- macOS/Linux: run `python3 run.py`.
- Open http://127.0.0.1:8765.

No pip packages or Node.js build are required. The local server binds to 127.0.0.1. The database and API credentials stay in the local `data/` folder and must not be committed.

## Source limitations
LinkedIn, Indeed, Internshala, Unstop, Naukri, Foundit and AICTE remain direct links until approved API/partner access or written content-display permission is obtained. The app does not scrape authenticated pages, bypass access controls or invent listings. API retrieval access and permission to republish descriptions are separate permissions.

See the bundled `README.md`, `docs/SOURCES.md` and `docs/ARCHITECTURE.md` for run instructions, currently enabled adapters and extension guidance. The downloadable local source bundle is distributed separately in the project handoff; this GitHub repository currently contains project documentation rather than the full application tree.
