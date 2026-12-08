# Deployment

CompanyHunter does not ship a Dockerfile, a platform config, or a live URL. These notes are for someone hosting the two processes themselves.

## Build the client

The Maps key and API origin are compiled into the static files.

```bash
cd client
# REACT_APP_GOOGLE_MAPS_API_KEY=...
# REACT_APP_API_URL=https://your-api-host.example
npm run build
```

Serve the `client/build` directory as a static site. Restrict the Maps JavaScript API key to that site’s HTTP referrers.

## Run the API

`python app.py` enables the Flask debugger and is only for local development. In production, run `app:app` with a WSGI server, with `debug` left off, and with the environment variables from the README set in the host’s secret store.

```bash
cd server
pip install -r requirements.txt
# example only; pick a process manager you already use
gunicorn --bind 0.0.0.0:5000 app:app
```

`gunicorn` is not listed in `requirements.txt`. Add it in the environment where you deploy, or use another WSGI server.

The Geocoding and Places calls use `GOOGLE_MAPS_API_KEY` on the server. That key should allow those APIs from the server’s address, which is separate from the browser key restriction.

Flask-CORS is enabled for every origin (`CORS(app)`). If you put the API on the public internet, tighten that to the site that serves the client before you rely on it.

## Data

Nothing in the current app needs a database. `POST /api/save` returns success without writing the body. Do not point the unused `DB_*` example variables at a real database and expect the app to use them.

## Checks after deploy

- `GET /api/categories` returns JSON.
- `GET /api/jobs?location=London&radius=5` returns `results` when at least one job-board key is valid. A geocoding error means the server Maps key is missing or not allowed to call Geocoding.
- The site on the static host can load the map and shows listings. If the map is blank, the browser key or referrer restriction is the first place to look.
