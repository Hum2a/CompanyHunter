# Contributing to CompanyHunter

Thanks for helping improve CompanyHunter. The project is maintained by [Humza Butt](https://github.com/Hum2a).

## Code of Conduct

Participation is covered by the [Contributor Covenant](CODE_OF_CONDUCT.md).

## Getting started

1. Fork [Hum2a/CompanyHunter](https://github.com/Hum2a/CompanyHunter) and clone your fork.
2. Follow the setup in the [README](README.md): a Python virtualenv in `server/`, `npm install` in `client/`, and `.env` files copied from the examples. Use your own API keys.
3. Branch from `master`:

   ```bash
   git checkout -b feature/short-description
   ```

Keep `upstream` pointed at `https://github.com/Hum2a/CompanyHunter.git` and rebase onto `upstream/master` before you open a pull request. The default branch is `master`.

## What to change

- Job-board behaviour lives in `server/api_connectors/`. `server/app.py` geocodes the query, runs the aggregator, and fills in Places details.
- The search page is `client/src/pages/HomePage.js`. Shared defaults are in `client/src/config/constants.js`.
- `openStreetMapsAPI.py` and `wikiscrape.py` are standalone helpers. Say so in the pull request if you connect them to the Flask app.
- `POST /api/save` does not persist anything. A change that claims to save companies needs a real store, described in the pull request, and no secrets in the diff.

Do not commit `.env` files, key files, or credential JSON.

## Pull requests

Use the pull request template. Describe what a reviewer can try locally, and note which API keys that path needs.

- Match the surrounding style. Python follows the existing modules (type hints where the file already uses them). The React code uses function components.
- Prefer a short commit message that says what changed, for example `Add Reed distance fallback when the API omits coordinates`.
- Run `npm test` in `client/` when you touch the frontend. There is no pytest suite for the server; describe how you exercised the API instead.
- Update [CHANGELOG.md](CHANGELOG.md) under `Unreleased` for user-visible changes, and the README if setup or routes changed.

## Documentation

Guides live in [docs/](docs/). Product questions belong in [FAQ.md](FAQ.md). Longer-term ideas stay in [TODO.md](TODO.md).

## Help

Open a [GitHub issue](https://github.com/Hum2a/CompanyHunter/issues) or see [SUPPORT.md](SUPPORT.md).
