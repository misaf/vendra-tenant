# Vendra Tenant

A generic multi-tenancy engine for Laravel applications, built on Spatie Laravel
Multitenancy.

## Features

- A configurable tenant model, resolved from `vendra-tenant.model`
- A configurable tenant foreign key, so scoping never assumes `tenant_id`
- Establishing, switching and restoring the current tenant context
- Running a callback inside one tenant, or once inside every tenant
- Application and mail configuration switch tasks
- Per-tenant route caches
- A host-resolution port (`Contracts\HostTenantFinder`) the application implements
- Loopback-only Caddy on-demand TLS domain authorization
- A retrofit command for tables migrated before tenancy was enabled

## Requirements

PHP 8.4+ and Laravel 13.
See [`composer.json`](composer.json) for dependency constraints.

## Installation

```bash
composer require misaf/vendra-tenant
php artisan vendor:publish --tag=vendra-tenant-config
```

## Usage

Set `vendra-tenant.model` to an Eloquent model implementing
`Misaf\VendraTenant\Contracts\TenantContract`, and set the foreign key before
running tenant-dependent migrations. Domain models can use
`Misaf\VendraSupport\Tenancy\BelongsToTenant` for scoping and ownership.
The guide shows a complete example and the retrofit for existing tables.

## Further reading

[Tenant models, host resolution, and retrofitting existing tables](docs/tenant-integration.md)

## Development checks

From the Vendra monorepo root, run `php artisan test --parallel --compact --testsuite=vendra-tenant`.

## License

MIT. See [LICENSE](LICENSE).
