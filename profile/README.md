# Elgibor Solution

Laravel packages for business apps: authentication and permissions, approval flows, accounting, inventory,
form and report builders, Indonesian bank payments (BNI, BRI, BCA), WhatsApp, email, delivery and logging.

- **Packages:** [catalog](https://github.com/elgiborsolution/.github/blob/main/CATALOG.md) (composer name, version, install command, docs and OpenAPI per package) and [compatibility](https://github.com/elgiborsolution/.github/blob/main/COMPATIBILITY.md) (PHP 8.3/8.4 × Laravel 12/13, constraints between packages, upgrade path from the previous majors)
- **Start a new app:** [laravel-starter](https://github.com/elgiborsolution/laravel-starter) (template with every package wired and tested)
- **Claude Code skills:** [claude-skills](https://github.com/elgiborsolution/claude-skills) — `/plugin marketplace add elgiborsolution/claude-skills`
- **Each package** ships `AGENTS.md`, `llms.txt`, `docs/openapi.json` (if it has routes) and test fakes for external services.

Standards: money as bcmath strings, permissions `Module.Resource.Action`, tenant via resolver, idempotent webhooks,
released migrations never edited. All packages are Apache-2.0.
