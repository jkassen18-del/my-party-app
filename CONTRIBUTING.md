# Contributing

## Development
Use Node.js 22.12 or newer and Python 3.11 or newer.

1. Install dependencies with npm install.
2. Start the app with npm run dev.
3. Run checks with npm run check.
4. Build with npm run build.

The Cloudflare Vite plugin runs the Worker locally and exposes local D1 bindings. Use Wrangler local D1 migration commands for schema work.

## Branches and pull requests
- Create a branch for each Linear issue.
- Use Conventional Commit titles, e.g. feat(discovery): add city filters (OFF-36).
- Include the Linear issue, scope, test results, migration notes, safety review and Notion ADR/changelog links in each PR.
- Do not merge your own PR. Require independent review and explicit sign-off.

## Database safety
- Apply migrations to local D1 first.
- Demo event fixtures are only in db/seeds/dev.sql. Use them only with a local or staging database.
- Never run staging seed scripts against production.
- Keep credentials in local .dev.vars or GitHub Environment secrets; do not commit them.
