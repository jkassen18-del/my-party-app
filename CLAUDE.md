# Claude Code — Where To Next

Read AGENTS.md first. It is the shared engineering contract and takes precedence for project workflow, safety and review.

Before changes:
- Read the WTN project brief and linked Notion context.
- Locate the related Linear issue and update it to In Progress before implementation.
- Inspect the existing tree and follow current patterns.
- Identify an implementer and a separate reviewer.

Implementation:
- Keep the stack React/Vite + Hono + Workers Static Assets + D1.
- Use the Apple design reference with WTN red accents; do not mix design systems.
- Keep staging and production databases isolated.
- Keep demo records in dev/staging-only seed scripts. Never seed production.
- Do not store precise user location or real personal data in tests.
- Add an ADR for architectural changes and a changelog note for user-facing work.

Delivery:
- Open a PR with a Linear issue reference.
- Run tests, typecheck, migration validation and production build.
- Ask a different agent/person to review and post the exact sign-off phrase.
- Keep Linear in In Review until independent approval; never self-approve or merge your own PR.
- Record actual evidence, risks and handover in Notion.
- Do not put temporary hostnames in README.md.
