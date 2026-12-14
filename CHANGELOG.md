# Changelog

All notable changes to Where To Next are documented here.

## [Unreleased]
### Added
- React/Vite discovery experience with city, category and text search.
- Event detail dialog and temporary-session RSVP flow backed by D1.
- Hono Worker API with health, event discovery and RSVP endpoints.
- Apple-inspired design foundation with WTN red accents.
- Staging-only sample event data and initial relational schema.
- PR validation, numbered release creation and manual deployment workflows.

### Security
- Anonymous test RSVPs store a temporary browser-session identifier only; account registration and production identity verification are not implemented.
- Production API filters out demo events. Staging sample data is marked and isolated.
