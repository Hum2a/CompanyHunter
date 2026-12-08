# CompanyHunter client

React frontend for [CompanyHunter](../README.md). This package was created with Create React App.

## Scripts

From this directory:

| Command | Purpose |
| --- | --- |
| `npm start` | Dev server at [http://localhost:3000](http://localhost:3000) |
| `npm test` | Jest in watch mode |
| `npm run build` | Production bundle in `build/` |

Copy `.env.example` to `.env` before `npm start`. The app reads `REACT_APP_GOOGLE_MAPS_API_KEY` and `REACT_APP_API_URL` (default `http://localhost:5000`).

Setup, API routes, and the Flask server are documented in the repository [README](../README.md).
