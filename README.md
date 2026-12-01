# Cubbes Wrapped

A story-style "Wrapped" recap of a student's study activity on Cubbes.

- `index.html` — the live page. Reads `email`, `date_from`, `date_to` from the URL and fetches `/api/wrapped`. With no `email` (or with `?demo=1`) it shows demo data.
- `preview.html` — the same page with hard-coded sample student data, for design review without the API.

Example: `index.html?email=student@example.com&date_from=2026-01-01`
