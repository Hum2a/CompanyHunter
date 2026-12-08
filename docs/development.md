# Development

## Setup

Use the install steps in the [README](../README.md). Short version:

```bash
cd server
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

cd ../client
npm install
cp .env.example .env
```

Put real keys only in the ignored `.env` files. The variables the code reads are listed in the README. Restart `npm start` after changing `REACT_APP_*` values.

## Day-to-day commands

Terminal A:

```bash
cd server
source venv/bin/activate
python app.py
```

Terminal B:

```bash
cd client
npm start
```

Frontend tests:

```bash
cd client
npm test
```

`App.test.js` is the Create React App smoke test. The server has no automated test suite. When you change a connector, call `/api/jobs` with a known location and confirm the connector’s startup line in the Flask log (`Adding Adzuna connector`, and the same pattern for Reed, Indeed, and Google Jobs).

## Conventions

- Flask routes and connector classes live next to the existing modules. Shared search behaviour belongs in `api_connectors/aggregator.py`.
- Do not print full API keys. `app.py` currently prints a short prefix of some credentials at startup; avoid adding further logging of secrets.
- The client is JavaScript, not TypeScript. Match the function-component style already used in `src/components/`.
- Default branch for pull requests is `master`.

## CORS and the API URL

`CORS(app)` allows browser calls from the dev server. The client builds request URLs from `REACT_APP_API_URL`, falling back to `http://localhost:5000` (`client/src/config/constants.js`). If the UI loads and searches fail, check that both processes are running and that the env value has no trailing path.

## Helpers you can run on their own

OpenStreetMap office search is imported as a module, not started by Flask. Read the notes at the top of `server/openStreetMapsAPI.py` before calling `process_areas`.

`wikiscrape.py` expects `mediawiki` to be installed separately:

```bash
pip install mediawiki
```
