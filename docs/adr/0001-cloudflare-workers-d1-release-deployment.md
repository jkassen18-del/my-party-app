# ADR 0001 — Cloudflare Workers, D1 and release promotion

- **Date:** 2026-12-14
- **Status:** Proposed (pending independent review)
- **Linear:** OFF-36

## Context
The WTN repository was an empty Express/Socket.IO placeholder. The project brief calls for a React/Vite app, an edge API, D1 persistence and a release promotion gate. The owner requested temporary Cloudflare production and staging hostnames, without adding them to README.

## Decision
- Use React + TypeScript + Vite for the responsive web/PWA UI.
- Use Hono on Cloudflare Workers and Workers Static Assets for the same-origin API and SPA.
- Maintain separate wtn-staging and wtn-production D1 databases with matching Worker environments.
- Version schema changes in db/migrations/. Demo content lives only in db/seeds/dev.sql and is marked is_demo=1.
- Use the Apple reference system's SF/system typography, light grouped backgrounds, rounded native-like controls and motion, adapted to WTN's red accent (#FF3B30 in light mode; #FF453A in dark mode).
- PRs validate build/tests. A successful merge to main produces the next sequential Release#N. A release contains a link to a manual Review Deployment workflow. The selected release tag can be deployed to staging, production or both; production uses a protected GitHub Environment.
- The deployment workflow reports the custom Worker hostname in the GitHub Actions summary.

## Consequences
- Staging and production data are isolated. Deploy jobs apply the environment's migrations before publishing the Worker.
- The review/deploy workflow is explicit and does not deploy on merge. The production reviewer gate must be configured in GitHub settings.
- Both empty D1 test databases were created on 2026-12-14. Cloudflare reported both in APAC. These are test resources only; the location is not South Africa and must be reviewed against POPIA/data-residency requirements before real user or location data is stored.
- The app currently implements discovery and anonymous test RSVPs only. Authentication, age verification, organizer roles, verified events, ticketing, social graph, payments, moderation and full POPIA operational controls remain future work.
- Temporary hostnames are configured in deployment manifests and workflows, not in README.
