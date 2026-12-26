# TPO Monitor

A Python automation project for checking college placement opportunities and sending updates to Telegram.

## How it works

- Reads placement listings and their details from the college placement portal using an authorized account.
- Formats the results and sends a summary to a configured Telegram chat.
- Uses GitHub Actions to run on a schedule or on demand.

## Project files

- [`automation.py`](automation.py) — placement monitoring and notification logic.
- [`requirements.txt`](requirements.txt) — Python dependencies.
- [`tpo.yml`](.github/workflows/tpo.yml) — scheduled workflow.

The monitor requires legitimate portal access and a Telegram bot configuration. Keep credentials in environment variables or repository secrets, and follow the portal's access rules.
