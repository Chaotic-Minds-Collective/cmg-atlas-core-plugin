# Core Plugin Registry

Initial metadata and lifecycle foundation for the Chaotic Gaming plugin ecosystem.

## Included
- Manifest validation for stable IDs, semantic versions, supported game targets, dependencies, capabilities, permissions and compatibility metadata.
- In-memory registry with lifecycle transitions and dependency checks.
- Automated tests using Node's built-in test runner.

## Lifecycle safety
This package tracks metadata and state only. It does not dynamically import, execute, install, upgrade or remove plugin code. Those operations require a separate signed-artifact/deployment system and scoped authorization.

## Development
- Node.js 20.9+
- `npm test`
- `npm run check`

## Current limitations
- This package is an in-memory helper for manifest validation and lifecycle transitions. It performs no database access by design; the Core API persists registry state (`migrations/010_plugin_persistence.sql`, documented in `docs/api/plugins.md`).
- Dependency version-range resolution is not implemented yet.
- Signature verification, artifact scanning and deployment orchestration are not implemented.
