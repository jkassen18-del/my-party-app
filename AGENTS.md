# Where To Next — Agent Instructions

## Project purpose
South African events and nightlife discovery. The first release focuses on event discovery, safe event details and planning. Architecture decisions and handovers live in Notion; execution and approvals live in Linear; code and tests live here.

## Stack
- React, TypeScript and Vite for the web/PWA.
- Hono Worker API and Cloudflare Workers Static Assets.
- Cloudflare D1 with versioned SQL migrations.
- Staging and production use separate Worker scripts and D1 databases.

## Required workflow
1. Read this file, CLAUDE.md, relevant docs and linked Notion context before editing.
2. Every feature references a Linear issue with acceptance criteria. Update status and post a plan before coding.
3. Use a short-lived feature branch and open a PR to main. Never push directly to main, merge your own PR or self-approve.
4. A different reviewer must inspect the diff and test evidence, then post exactly AGENT SIGN-OFF: APPROVED or AGENT SIGN-OFF: CHANGES REQUESTED. Keep the issue In Review until sign-off exists.
5. Update CHANGELOG.md, ADRs, safety notes and Notion before merge. After merge, update release notes and Linear. Do not claim a write until verified.
6. Run and report exact checks. Distinguish passed, failed, blocked and not run.

## Product and privacy rules
- South Africa launch defaults: ZAR, en-ZA and Africa/Johannesburg.
- Do not expose a user's live or precise location. Discovery currently uses a city selector only.
- Do not put real user data, credentials or personal information in fixtures or tests.
- Demo records belong only in db/seeds/ and must have is_demo=1; never seed production.
- Do not use client-side checks as authorization. Validate every mutation in the Worker API.
- POPIA, age gating, moderation, organizer verification and payment controls remain launch gates.
- Do not implement in-app payments in the discovery MVP.

## UI rules
- Use the Apple reference in enterprise-design-systems/Apple with WTN red accents. Do not mix brand systems.
- Favor system typography, calm surfaces, native-like controls, clear hierarchy and accessible focus.
- Mobile-first; verify 320px width, no horizontal overflow, reduced motion, keyboard access and WCAG AA contrast.

## Database changes
- Add immutable migrations; never edit a migration already applied to a shared environment.
- Use parameterized SQL, explicit columns, foreign keys and query-supporting indexes.
- Destructive SQL needs explicit approval and a rollback plan.
- Apply migrations before deploying dependent code. Keep migrations backward-compatible.

## CI/CD and releases
- PR: validate title, install, typecheck, migrations, test and build. PR jobs receive no deploy secrets.
- Merge to main: repeat validation, then create the next sequential Release#N.
- A release is not deployed automatically. Use Review Deployment to choose staging, production or both and optionally add a comment.
- Deploy the exact release tag. Staging and production use separate GitHub Environments and D1 bindings.
- Production Environment must require an independent reviewer. Never bypass approval.
- Never expose secrets in logs or browser bundles.

## Documentation
- Do not list temporary deployment hostnames in README.md.
- Keep architecture decisions in docs/adr/, user-facing changes in CHANGELOG.md and safety notes in docs/safety-register.md.
