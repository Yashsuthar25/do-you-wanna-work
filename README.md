# DoYouWannaWork? — Local Prototype

A local-first, India-focused internship and early-career opportunity desk.

## Run locally
- Python 3.10+
- No pip packages or Node.js installation required.
- Download and extract the runnable `DoYouWannaWork-local-v1.zip` bundle provided with the project handoff.
- Windows: double-click `start_windows.bat` or run `py -3 run.py`.
- macOS/Linux: run `python3 run.py`.
- Open http://127.0.0.1:8765 if it does not open automatically.

Your database is stored locally at `data/do_you_wanna_work.db`. The database is excluded from this repository. Do not commit local records, credentials, or personal application notes.

## Included workflows
Dashboard, India-first source searches (LinkedIn, Indeed India, Internshala, Unstop, AICTE, Naukri, Foundit, Wellfound, LetsIntern and employer career pages), opportunity creation/editing, pipeline stages, follow-ups, preferences, CSV import/export and local SQLite persistence.

## Source integration note
The source cards open targeted searches; v1 does not scrape job boards or claim privileged data feeds. LinkedIn job APIs are partner-restricted and Indeed integrations require partner access. Add direct automated ingestion only through permitted APIs/feeds.

## Tests
Run `python -m unittest discover -s tests -v` from the extracted project folder.

The runnable source bundle is provided separately with the project handoff. This repository is the project code home; the first local prototype archive is distributed as a separate download.
