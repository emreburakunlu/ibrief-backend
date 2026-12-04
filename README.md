# iBrief backend

Generates `brief.json`, the shared half of the iBrief morning brief, and publishes it on GitHub Pages. The iOS app downloads this file and combines it with data that stays on the phone. The app lives in [iBrief](https://github.com/emreburakunlu/iBrief).

## What it publishes

- Ranked, de-duplicated RSS headlines in four groups: finance, global politics, Turkey politics and Turkey daily.
- Snapshots for gold, stock indices and crypto, plus the USD/TRY rate.
- A 45-day macro calendar (FOMC, CPI, jobs) and market and public holidays.

Each block is built on its own. If a source fails, that block gets `status["<block>"] = "failed"` and an empty value, and the build continues. If every news block fails, the build exits with an error so the last good deploy stays online.

## Privacy

The output is the same for everyone. The backend never receives holdings, watchlists or any other personal data. `static/privacy.html` is published next to `brief.json`.

## Getting started

Requirements: Python 3.13.

```
python3.13 -m venv .venv
.venv/bin/pip install -r requirements.txt -r requirements-dev.txt
.venv/bin/python -m pytest -q
.venv/bin/python -m ibrief_backend.build
```

The tests run offline against fixtures. The build writes `site/brief.json`. `brief.sample.json` is a saved real output, used as a fixture by the app.

## Project structure

```
ibrief_backend/   build entry point, feeds, news ranking, markets, calendar
data/             macro.json and holidays.json (updated by hand a few times a year)
static/           privacy.html
tests/            offline tests and fixtures
.github/workflows build.yml (build and deploy), keepalive.yml
```

## Data sources

All are free and need no key.

- News: RSS feeds listed in `ibrief_backend/feeds.py`. Only headline, source, link, time and the short feed summary are used. Articles are not scraped.
- Markets: Yahoo chart endpoint, gold-api.com (gold fallback), CoinGecko (crypto), Frankfurter/ECB (USD/TRY, with a Yahoo fallback).
- Macro and holidays: `data/macro.json` (federalreserve.gov, bls.gov) and `data/holidays.json` (NYSE, nager.date). The 2027 FOMC and Bayram dates are tentative.

Feed content belongs to its publishers. Headlines, short summaries and links are republished for personal use.

## Deployment

`build.yml` runs three times a day (03:00, 10:00 and 16:00 UTC) and on manual dispatch. It runs the tests, builds the site and deploys `site/` to GitHub Pages. GitHub may start scheduled runs late. In the repository settings, set Pages source to "GitHub Actions".

## Scheduled builds and the keepalive commit

GitHub disables scheduled workflows in a repository after 60 days without activity. Scheduled runs do not count as activity, so a repository that only builds on a schedule would stop building.

`keepalive.yml` prevents this. On the 1st of each month it checks the age of the last commit. If it is older than 30 days, it adds one empty commit authored by `github-actions[bot]`. These commits change no files and do not trigger a build. Most months there is no commit at all.

## Status

Working and deployed. The main remaining task is keeping `data/macro.json` and `data/holidays.json` up to date.
