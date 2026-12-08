# CompanyHunter

Search nearby jobs from several boards at once, then see them on a map.

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![React](https://img.shields.io/badge/react-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Flask](https://img.shields.io/badge/flask-2.0%2B-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)

CompanyHunter is a local full-stack job search app. A React client collects one or more UK locations, a radius, and optional category or job-type filters. A Flask API geocodes the search with Google Maps, asks whichever job boards you have credentials for, and returns listings with coordinates and company details.

There is no hosted demo. Run it on your machine with your own API keys.

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [API](#api)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

- Aggregates listings from Adzuna, Reed, Indeed, and Google Cloud Talent (Google Jobs). A source is used only when its credentials are set.
- Searches several locations in one go, with a radius in kilometres.
- Filters by job category and job type. Options come from `GET /api/categories` and `GET /api/job_types`.
- Shows results on a Google Map (`@react-google-maps/api`), centred on London by default.
- Looks up company address, phone, website, and a Maps link through the Places API when a listing does not already include them.
- Suggests UK place names from a local list while you type.
- Animated layout with Framer Motion, and a layout that works on narrower screens.

Work in progress, not wired into the web app:

- Saving a company calls `POST /api/save`, which acknowledges the request and does not store it.
- `server/openStreetMapsAPI.py` can look up offices near a UK postcode via OpenStreetMap. It is a standalone script.
- `server/wikiscrape.py` is a small Wikipedia category helper and needs the `mediawiki` package, which is not in `requirements.txt`.

## Tech stack

| Layer | What it uses |
| --- | --- |
| Frontend | React 19, React Router 7, Create React App (`react-scripts` 5), Framer Motion |
| Maps | `@react-google-maps/api`, Google Geocoding and Places on the server |
| Backend | Python 3.9+, Flask, Flask-CORS, `python-dotenv`, `requests`, `aiohttp` |
| Job boards | Adzuna, Reed, Indeed publisher API, Google API Python client (Cloud Talent) |

The example environment file lists database, Redis, JWT, and email settings. The running app does not read those variables.

## Getting started

### Prerequisites

- Node.js 18 or newer and npm
- Python 3.9 or newer
- A [Google Maps API key](https://console.cloud.google.com/google/maps-apis/credentials) with Geocoding, Places, and Maps JavaScript enabled
- At least one job-board credential. Adzuna is the usual starting point: [developer.adzuna.com](https://developer.adzuna.com/)

### Install

```bash
git clone https://github.com/Hum2a/CompanyHunter.git
cd CompanyHunter
```

Backend:

```bash
cd server
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

Frontend, from the repository root:

```bash
cd client
npm install
cp .env.example .env
```

### Environment variables

Copy the examples and replace the placeholders. Do not commit `.env` files.

**`server/.env`** (names the code actually reads):

```env
GOOGLE_MAPS_API_KEY=
ADZUNA_APP_ID=
ADZUNA_API_KEY=
REED_API_KEY=
INDEED_PUBLISHER_ID=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_PROJECT_ID=
```

`GOOGLE_MAPS_API_KEY` is required for a search to geocode. Job connectors are skipped when their keys are missing or still set to the example placeholders. Google Jobs also needs the OAuth client id, client secret, and project id.

**`client/.env`:**

```env
REACT_APP_GOOGLE_MAPS_API_KEY=
REACT_APP_API_URL=http://localhost:5000
```

Create React App only exposes variables that start with `REACT_APP_`. Restart `npm start` after you change them.

### Run

In one terminal:

```bash
cd server
source venv/bin/activate
python app.py
```

Flask listens on port 5000 with the debugger on.

In another:

```bash
cd client
npm start
```

Open [http://localhost:3000](http://localhost:3000). Enter a place (you can add more than one), set the radius, optionally pick filters, and search. Listings appear in the results list and on the map.

## Scripts

| Where | Command | What it does |
| --- | --- | --- |
| `client/` | `npm start` | Development server on port 3000 |
| `client/` | `npm test` | Jest via Create React App (watch mode) |
| `client/` | `npm run build` | Production bundle in `client/build` |
| `server/` | `python app.py` | Flask API on port 5000 |

There is no backend test runner in the repository.

## Project structure

```text
CompanyHunter/
├── client/                         # React app
│   ├── public/
│   └── src/
│       ├── components/             # Search, filters, map, results, layout
│       ├── config/                 # API URL and map defaults
│       ├── data/ukLocations.js     # Local place-name suggestions
│       ├── hooks/useJobSearch.js
│       └── pages/HomePage.js
├── server/
│   ├── api_connectors/             # Adzuna, Reed, Indeed, Google Jobs, aggregator
│   ├── app.py                      # Flask routes
│   ├── openStreetMapsAPI.py        # Standalone office search
│   ├── wikiscrape.py               # Standalone Wikipedia helper
│   ├── requirements.txt
│   └── .env.example
├── docs/                           # Architecture, development, deployment
├── FAQ.md
├── TODO.md
└── LICENSE
```

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/jobs` | `location` (required), `radius` (km, default 10), repeatable `category` and `job_type` |
| `GET` | `/api/categories` | Categories exposed by the enabled connectors |
| `GET` | `/api/job_types` | Job types exposed by the enabled connectors |
| `POST` | `/api/save` | Accepts JSON and returns success. Nothing is persisted |

`/api/jobs` responds with `total`, `results`, and the geocoded `coordinates`.

## Deployment

This repository has no deploy workflow or live site. A typical split is a static host for `npm run build` and a Python host for `app.py`.

Set `REACT_APP_API_URL` to the public API origin before you build the client. Point the Maps key’s HTTP referrer restrictions at the site you actually serve. See [docs/deployment.md](docs/deployment.md).

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Security reports go through [SECURITY.md](SECURITY.md).

## Licence

MIT. Copyright (c) 2026 Humza Butt. See [LICENSE](LICENSE).

## Contact

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a)

Questions about using the project: [SUPPORT.md](SUPPORT.md).
