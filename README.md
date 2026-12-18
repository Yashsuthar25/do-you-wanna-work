# DoYouWannaWork? — Phase 2.2.1

India-first, local-first internship and early-career opportunity desk.

## Phase 2.2.1
The downloadable local application bundle now includes five no-key India API connectors: Youth4work, JobsForce India, Occupee, Interveiw and OneFresher. It also includes public Greenhouse, Lever, Ashby and SmartRecruiters career-feed adapters, Jobicy, and optional Adzuna India / Jooble connectors (credentials required).

The latest version adds source-by-source sync diagnostics, fresher/Indian remote role handling, on-demand full descriptions, cross-source deduplication, and stale-listing retirement while preserving personal tracker records.

## Run locally
- Python 3.10+; no pip packages or Node.js build required.
- Download and extract the Phase 2.2.1 bundle from the project handoff.
- Windows: double-click `start_windows.bat` or run `py -3 run.py`.
- macOS/Linux: run `python3 run.py`.
- Open the local URL printed in the terminal.

The database and optional API credentials remain on the user's computer in `data/`; never commit these files.

## Source policy
Direct automated LinkedIn, Indeed, Internshala, Unstop, Naukri, Foundit and AICTE ingestion requires suitable approved API/partner access or written permission. The app does not scrape authenticated pages or bypass restrictions. API retrieval access and permission to republish job descriptions are separate permissions.

## Local validation
The bundle includes automated tests:
`python -m unittest discover -s tests -v`
`python -m py_compile app/*.py app/ingestion/*.py run.py`
`node --check static/app.js`

The public GitHub repository is currently the project documentation home; the complete runnable source tree is distributed in the Phase 2.2.1 local ZIP bundle.
