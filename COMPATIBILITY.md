# Compatibility

State at the coordinated release of 2026-12-26, updated for the module generator releases of 2026-12-28. Package list, versions and install commands:
[CATALOG.md](CATALOG.md).

## PHP and Laravel

Every package (and laravel-support) requires `php ^8.3` and `illuminate/* ^12.0|^13.0` (laravel-accounting and
laravel-authentication: `laravel/framework ^12.0|^13.0`; laravel-authentication also `laravel/passport ^12.0|^13.0`).
Each package's CI runs the four cells below, plus PHPStan level 5, README and money lints and (for packages with
routes) `openapi:check` in the PHP 8.4 / Laravel 13 cell.

| | Laravel 12 (Testbench 10) | Laravel 13 (Testbench 11) |
|---|---|---|
| PHP 8.3 | supported, tested | supported, tested |
| PHP 8.4 | supported, tested | supported, tested |

Not supported: PHP 8.2 and Laravel 10/11. Composer keeps such apps on the previous releases (the last ones before
2026-12-26). [laravel-starter](https://github.com/elgiborsolution/laravel-starter) runs all packages together on Laravel 12 with PHP 8.3 and 8.4
against SQLite, MySQL 8.4 and PostgreSQL 16.

## Constraints between packages

| Package | Needs | Kind |
|---|---|---|
| every package | `elgibor-solution/laravel-support` ^1.1 | `require` (installed automatically) |
| laravel-inventory 4.4 | `elgibor-solution/laravel-accounting` ^4.0 for the accounting bridge (`inventory.accounting.enabled`) | `suggest`: not enforced by composer; use accounting ^4 |
| laravel-inventory 4.4 | `e-solution/laravel-approval-flow` ^2.0 for the approval bridge (needs `approval-flow.default_status_field = approval_status`) | `suggest`: not enforced by composer; use approval-flow ^2 |
| laravel-authentication v3 | `elgibor-solution/laravel-2fa` ^2.3 as the default second factor (auto-detected; or bind your own provider) | `suggest` |
| laravel-report-builder 3 | `elgibor-solution/laravel-form-builder` ^3.0 for the dynamic DataSource bridge (`sources/dynamic`, `sources/connect`) | `suggest` |
| every package | `dedoc/scramble` >= 0.13 if the app installs Scramble | `conflict` `<0.13` in laravel-support |
| laravel-module-kit 1.0 (dev) | in the app: `elgibor-solution/laravel-support` ^1.3 and `elgibor-solution/laravel-authentication` ^3.2; `e-solution/laravel-approval-flow` ^2.1 (with `default_status_field = approval_status`) for `workflow`, `elgibor-solution/laravel-attachments` ^1.0 for `attachments`, `laravel-whatsapp-meta` / `laravel-email` ^3.1 for those notification channels | `suggest`; `esol:make-module` refuses a spec whose packages are missing and names them |
| `@elgiborsolution/ui` 0.5.0 schematic | the same module spec version 1 as laravel-module-kit 1.0; the generated pages call the generated API and approval-flow 2.1's timeline | — |

These combinations are tested together in laravel-starter (inventory ↔ accounting and approval bridges, login
with 2FA, report-builder with form-builder). `e-solution/laravel-approval-flow` keeps its historical vendor name.

Mixing majors is not supported: upgrade all packages of an app to the versions in [CATALOG.md](CATALOG.md)
together. They share one envelope switch (`ELGIBOR_RESPONSE_ENVELOPE`) and one tenancy block
(`config('elgibor.tenancy')`, Gate `elgibor.tenant-access`), so a package left on its previous major keeps its old
behaviour while the others use the new one.

## Upgrade path from the previous majors

| Package | From | To | Guide |
|---|---|---|---|
| `elgibor-solution/laravel-support` | 1.0 | 1.1.0 | minor, compatible: nothing to change ([CHANGELOG](https://github.com/elgiborsolution/laravel-support/blob/main/CHANGELOG.md)) |
| `elgibor-solution/laravel-support` | 1.1 / 1.2 | 1.3.0 | minor, compatible: `php artisan migrate` (`elgibor_sequences` in 1.2, `elgibor_lifecycle_history` in 1.3) |
| `elgibor-solution/laravel-authentication` | 2.x | v3.0.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-auth/blob/main/UPGRADE.md#from-2x-to-30) |
| `elgibor-solution/laravel-authentication` | v3.0 / v3.1 | v3.2.0 | minor: `php artisan migrate` (`menu_items` in 3.1, `user_provisions` / `user_activations` in 3.2), `authentication:sync-permissions`; login refuses users with a pending activation; `POST api/activate` and `api/activate/resend` are new public, rate-limited routes ([UPGRADE.md, From 3.1 to 3.2](https://github.com/elgiborsolution/laravel-auth/blob/main/UPGRADE.md#from-31-to-32)) |
| `elgibor-solution/laravel-2fa` | 2.2 | 2.3.0 | minor: [UPGRADE.md, From 2.2 to 2.3](https://github.com/elgiborsolution/laravel-2fa/blob/main/UPGRADE.md#from-22-to-23) |
| `elgibor-solution/laravel-accounting` | 3.x | 4.0.0 | major: [UPGRADE.md, From 3.x to 4.0](https://github.com/elgiborsolution/laravel-accounting/blob/main/UPGRADE.md#from-3x-to-40) |
| `elgibor-solution/laravel-inventory` | 4.3 | 4.4.0 | minor: [UPGRADE.md, From 4.3 to 4.4](https://github.com/elgiborsolution/laravel-inventory/blob/main/UPGRADE.md#from-43-to-44) |
| `e-solution/laravel-approval-flow` | 1.x | 2.0.0 | major: [UPGRADE.md, From 1.x to 2.0](https://github.com/elgiborsolution/laravel-approval-flow/blob/main/UPGRADE.md#from-1x-to-20) |
| `e-solution/laravel-approval-flow` | 2.0 | 2.1.0 | minor with behaviour changes (approvers of another tenant get no task, stale actions 409): [UPGRADE.md, From 2.0 to 2.1](https://github.com/elgiborsolution/laravel-approval-flow/blob/main/UPGRADE.md#from-20-to-21) |
| `elgibor-solution/laravel-form-builder` | 2.x | 3.0.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-form-builder/blob/main/UPGRADE.md#from-2x-to-30) |
| `elgibor-solution/laravel-form-builder` | 3.0.0 | 3.0.1 | security patch: API configs with a `permission` now require it at runtime; grant it first. [UPGRADE.md, From 3.0.0 to 3.0.1](https://github.com/elgiborsolution/laravel-form-builder/blob/main/UPGRADE.md#from-300-to-301) |
| `elgibor-solution/laravel-report-builder` | 2.x | 3.1.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-report-builder/blob/main/UPGRADE.md#from-2x-to-30); 3.0→3.1: run `php artisan migrate` (string tenant ids) |
| `elgibor-solution/laravel-database-encryption` | 2.x | 3.0.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-database-encryption/blob/main/UPGRADE.md#from-2x-to-30) |
| `elgibor-solution/laravel-payment-bni` | 2.x | 3.0.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-payment-bni/blob/main/UPGRADE.md#from-2x-to-30) |
| `elgibor-solution/laravel-payment-bri` | 3.x | 4.1.0 | major: [UPGRADE.md, From 3.x to 4.0](https://github.com/elgiborsolution/laravel-payment-bri/blob/main/UPGRADE.md#from-3x-to-40); 4.0→4.1: optional `php artisan bri:scrub-secrets` |
| `elgibor-solution/laravel-payment-bca` | 2.3 | 2.4.0 | minor: [UPGRADE.md, From 2.3 to 2.4](https://github.com/elgiborsolution/laravel-payment-bca/blob/main/UPGRADE.md#from-23-to-24) |
| `elgibor-solution/laravel-whatsapp-meta` | 2.x | 3.0.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-whatsapp/blob/main/UPGRADE.md#from-2x-to-30) |
| `elgibor-solution/laravel-chatwoot` | 2.x | 3.0.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-chatwoot/blob/main/UPGRADE.md#from-2x-to-30) |
| `elgibor-solution/laravel-botpress` | 2.x | 3.0.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-botpress/blob/main/UPGRADE.md#from-2x-to-30) |
| `elgibor-solution/laravel-delivery-gosend` | 2.x | 3.0.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-delivery-gosend/blob/main/UPGRADE.md#from-2x-to-30) |
| `elgibor-solution/laravel-email` | 2.x | 3.0.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-email/blob/main/UPGRADE.md#from-2x-to-30) |
| `elgibor-solution/laravel-loki-logging` | 2.x | 3.0.0 | major: [UPGRADE.md, From 2.x to 3.0](https://github.com/elgiborsolution/laravel-loki-logging/blob/master/UPGRADE.md#from-2x-to-30) |

Each `UPGRADE.md` also has the sections for older majors; apply them in order. Typical steps for an app:

1. Raise PHP to 8.3+ and Laravel to 12 or 13 first.
2. Bump all constraints together (versions in [CATALOG.md](CATALOG.md)), `composer update -W`.
3. Run `php artisan about`. Removed or renamed config keys and env vars throw `LegacyConfigException` everywhere
   (HTTP, queue workers, scheduled commands, `route:cache`, `config:cache`, `migrate`) and the message lists each one
   with its fix; maintenance commands (`about`, `list`, `config:clear`, `vendor:publish`, ...) and the package's own
   `<pkg>:install` only warn, so you can fix them. Common ones: config files renamed (`config/l3.php` →
   `config/loki.php`, `config/laravelDatabaseEncryption.php` → `config/database-encryption.php`,
   `config/laravel_email.php` → `config/esolution_email.php`), published configs whose `routes` array has no
   `prefix`, and the env vars `ACCOUNTING_TENANCY_REQUIRE_GATE`, `ADVANCED_REPORTS_API_ROUTES`,
   `BRI_SNAP_PRIVATE_KEY_PATH`, `WHATSAPP_TENANT_ATTRIBUTE`. Run `config:clear` before `config:cache` when deploying.
4. Tenancy: replace the Gates `accounting-tenant-access` and `datasources.select-tenant` (and per-package tenant
   attribute keys) with one `Gate::define('elgibor.tenant-access', fn ($user, string $tenantId) => ...)` or the
   default rule (user attribute `ELGIBOR_TENANT_USER_ATTRIBUTE`, default `tenant_id`). Background jobs name their
   tenant with `TenantResolver::runAs()`.
5. Events: bank paid events implement `ElgiborSolution\Support\Payments\PaymentReceived` (BNI `BniBillingPaid`,
   BRI `BrivaPaymentPaid` / `QrisPaymentPaid`); listen once to the interface and key journals on
   `idempotencyKey()`. Removed: BRI `BrivaPaymentNotified`, `BrivaPaymentTenantNotified`,
   `QrisPaymentTenantNotified`; BNI `BniPaymentReceived` is now `BniVaNotificationReceived`. approval-flow and
   WhatsApp string events are now classes; string and wildcard listeners stop firing.
6. Commands: `elgibor-auth:install` is now `authentication:install`; every package has `<pkg>:install`.
7. Responses do not change unless you set `ELGIBOR_RESPONSE_ENVELOPE=true` (then package API routes answer
   `{status, message, data, errors}`; update clients and tests together).
8. `php artisan migrate`, `php artisan authentication:sync-permissions`, run your tests.
