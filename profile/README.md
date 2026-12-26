# Elgibor Solution

Laravel packages for business apps: authentication and permissions, approval flows, accounting, inventory,
form and report builders, Indonesian bank payments (BNI, BRI, BCA), WhatsApp, email, delivery and logging.

- **Start a new app:** [laravel-starter](https://github.com/elgiborsolution/laravel-starter) (template with every package wired and tested)
- **Claude Code skills:** [claude-skills](https://github.com/elgiborsolution/claude-skills) — `/plugin marketplace add elgiborsolution/claude-skills`
- **Each package** ships `AGENTS.md`, `llms.txt`, `docs/openapi.json` (if it has routes) and test fakes for external services.

Standards: money as bcmath strings, permissions `Module.Resource.Action`, tenant via resolver, idempotent webhooks,
released migrations never edited. All packages are Apache-2.0.
