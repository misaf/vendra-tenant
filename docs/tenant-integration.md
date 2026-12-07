# Tenant model and host integration

## Choosing the tenant model

Your tenant is any Eloquent model that implements
`Misaf\VendraTenant\Contracts\TenantContract`. Extending Spatie's base tenant is
the shortest route to the `IsTenant` half of the contract, and the
`IsTenantModel` concern supplies the rest from `name` and `slug` columns:

```php
use Misaf\VendraTenant\Concerns\IsTenantModel;
use Misaf\VendraTenant\Contracts\TenantContract;
use Spatie\Multitenancy\Models\Tenant as SpatieTenant;

final class Company extends SpatieTenant implements TenantContract
{
    use IsTenantModel;
}
```

A tenant that carries `locale` or `timezone` columns has them applied while it is
the current tenant — the concern reads them, and a tenant model without those
columns simply keeps the application's own configuration.

Point the engine at it in `config/vendra-tenant.php`:

```php
return [
    'model'       => App\Models\Company::class,
    'foreign_key' => 'company_id',
];
```

That is the whole wiring. Tenant-scoped models now stamp and scope themselves by
`company_id`, and `$document->tenant` resolves to a `Company`:

```php
use Misaf\VendraSupport\Tenancy\BelongsToTenant;

final class Document extends Model
{
    use BelongsToTenant;
}
```

```php
Schema::create('documents', function (Blueprint $table): void {
    $table->id();
    TenantSchema::addTenantColumn($table);   // emits `company_id`
    $table->string('title');
    TenantSchema::addTenantIndex($table);
});
```

Vendra's own wiring is the same two keys pointed at
`Misaf\VendraStore\Models\Store`. Vendra deliberately keeps `foreign_key` as the
neutral `tenant_id`, so every reusable domain package (`products`, `blog_posts`,
`roles`) works unchanged under any tenant model; only records describing the
Store itself carry `store_id`, and those belong to `misaf/vendra-store`.

The relation stays `tenant()` rather than gaining a business alias: an alias
would have to be registered into Eloquent's process-wide relation resolvers at
model-boot time, which makes a model's API depend on whichever configuration was
loaded when its class first booted. Domain code reads `$product->tenant`, and in
Vendra that *is* the Store.

## Resolving tenants from hosts

Host-to-tenant mapping is business knowledge — it needs a domains table this
package does not own — so the engine depends on a port and the application binds
the adapter:

```php
$this->app->bind(HostTenantFinder::class, CompanyDomainFinder::class);
```

Without a binding, `NullHostTenantFinder` resolves nothing. In Vendra,
`misaf/vendra-store` binds `StoreDomainFinder`.

`config/vendra-tenant.php` derives `central_host` from `APP_URL`. The registered
`GET /caddy/domain-check?domain=…` route authorizes only hosts the bound finder
recognises, and only accepts loopback requests; expose it to Caddy through the
local reverse proxy, not directly to the public internet.

## Enabling tenancy after domain migrations

If domain packages were migrated before this provider was installed, create the
tenant that should own the existing records and run:

```bash
php artisan vendra-tenant:enable {tenant-id-or-slug}
```

The command consumes the tenant table registry, adds the configured foreign key
and its index on the registered connections, assigns unscoped records to the
selected tenant, and can be rerun safely. Interactive confirmation is enabled by
default; use `--force` only for intentional non-interactive deployment.

Generate isolated route caches for every tenant with:

```bash
php artisan tenants:artisan route:cache
```

## Integration boundary

Configure the business model in the host. The engine binds Support’s
`TenantResolver` to `ConfiguredTenantResolver` so tenant-aware packages
can resolve the current tenant through the shared contract.
