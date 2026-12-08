# Changelog

All notable changes to CompanyHunter are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Dates are the days the work landed on `master`. The app has not been tagged with a release version; the client `package.json` version is `0.1.0`.

## [Unreleased]

### Added

- MIT licence (Copyright (c) 2026 Humza Butt).
- Contributor guide, security policy, support guide, issue and pull request templates, code owners, and EditorConfig.
- Architecture, development, and deployment notes in `docs/`.

### Changed

- README and related docs rewritten to match the Flask routes, environment variables the code reads, and features that are still stubs.

## [0.1.0] - 2025-04-09

### Added

- Wikipedia category helper in `server/wikiscrape.py`, including notes on loading a full page (9 April 2025).
- Location autofill in the search form, backed by a local UK place list (9 April 2025).
- Example environment files for the client and the server (9 April 2025).
- Project docs: contributing guide, code of conduct, security notes, FAQ, privacy, terms, changelog, and TODO (8–9 April 2025).
- OpenStreetMap office search that accepts postcode and radius pairs and returns office records (3 April 2025).
- React client and Flask API: job search across Adzuna, Reed, Indeed, and Google Jobs, category and job-type filters, map results, and Framer Motion layout (17–20 March 2025).
- Google Jobs connector switched to OAuth client credentials and a project id (17 March 2025).
- Create React App client, Flask server, and initial repository layout (17 March 2025).

### Changed

- Home screen split into layout, sections, and a router. The app shell renders navigation and the home route (9 April 2025).
- HTML metadata and the web app manifest branded for CompanyHunter (20 March and 9 April 2025).
- Filter options fetch categories and job types with clearer error handling (9 April 2025).
- Job filtering and map components adjusted for clearer results and a wider layout (17–20 March 2025).

[Unreleased]: https://github.com/Hum2a/CompanyHunter/compare/master...HEAD
[0.1.0]: https://github.com/Hum2a/CompanyHunter/commits/master
