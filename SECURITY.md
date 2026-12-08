# Security policy

## Supported versions

CompanyHunter is a single-maintainer project published from `master`. Security fixes land on that branch. There are no older packaged releases to patch.

| Version | Supported |
| --- | --- |
| `master` | Yes |

## Reporting a vulnerability

Please do not open a public issue for a security report.

Use [GitHub private vulnerability reporting](https://github.com/Hum2a/CompanyHunter/security/advisories/new) on this repository, or contact [Humza Butt](https://github.com/Hum2a) directly with:

- what is affected (endpoint, script, or dependency)
- how to reproduce it
- the impact you expect

You should hear back within a few days. There is no paid bug-bounty programme.

## How the app handles secrets

The API reads job-board and Google credentials from environment variables (`server/.env`, loaded with `python-dotenv`). The React app reads `REACT_APP_GOOGLE_MAPS_API_KEY` and `REACT_APP_API_URL`. Those values are embedded in the client bundle, so a Maps key used in the browser needs HTTP-referrer restrictions.

`.env` files are gitignored. Example files contain placeholders only.

The current server does not implement accounts, password hashing, JWT sessions, rate limits, or encryption at rest. `POST /api/save` does not write the body anywhere. Do not send personal data you need kept private.

`python app.py` starts Flask with the debugger enabled. Do not expose that process on the public internet. Use a production WSGI server and turn debug mode off. See [docs/deployment.md](docs/deployment.md).
