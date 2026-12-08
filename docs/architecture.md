# Architecture

CompanyHunter is two processes that talk over HTTP during local development.

```text
Browser (React, :3000)
    |  GET /api/jobs, /api/categories, /api/job_types
    |  POST /api/save
    v
Flask (app.py, :5000)
    |  Geocoding + Places (Google Maps)
    |  JobAggregator
    +--> AdzunaConnector      (if ADZUNA_APP_ID and ADZUNA_API_KEY)
    +--> ReedConnector        (if REED_API_KEY is set and not the placeholder)
    +--> IndeedConnector      (if INDEED_PUBLISHER_ID is set and not the placeholder)
    +--> GoogleJobsConnector  (if client id, client secret, and project id are set)
```

## Client

`client/src/App.js` renders `Navigation`, which is a React Router tree with a single route, `/`, pointing at `HomePage`.

`HomePage` keeps the radius, selected filters, result list, and search areas. On submit it loops the chosen locations and calls `${REACT_APP_API_URL}/api/jobs`. Place suggestions come from `client/src/data/ukLocations.js`, not from a remote autocomplete API. The map uses `@react-google-maps/api` with `REACT_APP_GOOGLE_MAPS_API_KEY`. The default map centre is London (`51.5074`, `-0.1278`).

`useJobSearch` can POST to `/api/save`. The button path in the results UI uses that hook. The server does not store the payload.

## Server

`server/app.py` builds a `JobAggregator` at import time and registers a connector only when its credentials are present. `/api/categories` and `/api/job_types` return whatever those connectors expose.

`GET /api/jobs`:

1. Requires `location`. `radius` defaults to 10 (kilometres). `category` and `job_type` may be repeated.
2. Geocodes the location with the Google Geocoding API.
3. Runs `job_aggregator.search_jobs` on a new asyncio event loop.
4. Drops companies whose display name is in `COMPANY_BLACKLIST` (the list is empty).
5. Fills missing coordinates with the search centre and drops jobs farther than `radius`.
6. If company metadata is missing, queries Places `findplacefromtext` and Place Details for address, phone, website, and a Maps URL.

The response shape is `{ total, results, coordinates }`.

## Modules that are not in the request path

- `server/openStreetMapsAPI.py` queries Nominatim and OpenStreetMap for offices around a UK postcode. Nothing in `app.py` imports it.
- `server/wikiscrape.py` lists Wikipedia category members through the `mediawiki` library. That dependency is not installed by `requirements.txt`.

## What is not in the system

No database, cache, user accounts, or background worker is started by `app.py`. Extra keys in `server/.env.example` (Postgres, Redis, JWT, SMTP, Sentry) are unused by the current code.
