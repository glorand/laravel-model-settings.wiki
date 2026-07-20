# Migrating from version 8 to version 9

Version 9 replaces the driver-specific model traits and settings managers with one `HasSettings` trait and pluggable settings stores. This is a breaking release. Review the changes below before changing your Composer constraint.

Version 9 does not automatically move settings between columns, the `model_settings` table, and Redis. Back up your settings data before upgrading and keep each model on its existing storage driver unless you migrate its data yourself.

## Upgrade overview

1. Back up the database and Redis keys that contain model settings.
2. Replace your published `config/model_settings.php` with the version 9 structure.
3. Replace `HasSettingsField`, `HasSettingsTable`, and `HasSettingsRedis` with `HasSettings`.
4. Select the equivalent driver globally or on each model.
5. Replace removed model helpers and the `$invokeSettingsBy` alias.
6. Move to the preferred version 9 operation names.
7. Verify the table key type, column settings behavior, and Redis key migration for your application.
8. Update the package and test the upgrade in a non-production environment.

```bash
composer require glorand/laravel-model-settings:^9.0 --with-all-dependencies
```

## Replace the configuration file

The version 8 flat configuration keys are replaced by a default driver and named driver definitions. Existing published configuration files are not rewritten by Composer.

| Version 8 | Version 9 |
|---|---|
| `settings_field_name` | `drivers.column.column` |
| `settings_persistent` | `drivers.column.autosave` |
| `settings_table_name` | `drivers.table.table` |
| `settings_table_use_cache` | `cache.enabled` |
| `settings_table_cache_prefix` | `cache.prefix` |

Use the configuration shipped with version 9 as the source of truth. Its structure is:

```php
<?php

use Glorand\Model\Settings\Stores\ColumnSettingsStore;
use Glorand\Model\Settings\Stores\RedisSettingsStore;
use Glorand\Model\Settings\Stores\TableSettingsStore;

return [
    'default' => env('MODEL_SETTINGS_DRIVER', 'table'),

    'drivers' => [
        'column' => [
            'store' => ColumnSettingsStore::class,
            'column' => env('MODEL_SETTINGS_COLUMN', 'settings'),
            'autosave' => true,
        ],

        'table' => [
            'store' => TableSettingsStore::class,
            'table' => env('MODEL_SETTINGS_TABLE', 'model_settings'),
            'connection' => null,
        ],

        'redis' => [
            'store' => RedisSettingsStore::class,
            'connection' => 'default',
            'prefix' => 'model-settings:',
            'ttl' => null,
        ],
    ],

    'cache' => [
        'enabled' => false,
        'store' => null,
        'ttl' => null,
        'prefix' => 'model-settings-cache:',
    ],
];
```

The default driver in version 9 is `table`. If version 8 models use different storage mechanisms, configure the driver on each model instead of relying on the global default.

Environment variable names have also changed. Replace the old variables where applicable:

```dotenv
MODEL_SETTINGS_DRIVER=table
MODEL_SETTINGS_COLUMN=settings
MODEL_SETTINGS_TABLE=model_settings
```

Caching is now a store decorator and can be used with any driver. It is disabled by default. This differs from version 8, where table settings caching defaulted to enabled. Review your cache requirements before enabling it.

Cache entries contain raw overrides and use a versioned key containing the driver, connection, model morph type, and model key. Writes and deletes invalidate the cache after storage succeeds. A `null` cache TTL stores entries forever; a positive integer is interpreted as seconds. Unsaved column models bypass the shared cache.

## Use the single model trait

All models now use `Glorand\Model\Settings\Traits\HasSettings`. Select a driver with the protected `settingsDriver()` hook and override driver options with `settingsOptions()`.

### Column storage

Replace:

```php
use Glorand\Model\Settings\Traits\HasSettingsField;

class User extends Model
{
    use HasSettingsField;

    public $settingsFieldName = 'preferences';
}
```

with:

```php
use Glorand\Model\Settings\Traits\HasSettings;

class User extends Model
{
    use HasSettings;

    protected function settingsDriver(): ?string
    {
        return 'column';
    }

    protected function settingsOptions(): array
    {
        return [
            'column' => 'preferences',
            'autosave' => true,
        ];
    }
}
```

The column driver explicitly JSON-encodes settings and supports JSON and text columns. Direct assignment such as `$user->settings = [...]` is not part of the package API. Always mutate settings through `$user->settings()`.

If `autosave` is `false`, setting changes leave the encoded column dirty and your application must call `$user->save()`. An unsaved model can use the column driver when `autosave` is `false`; with `autosave` enabled, normal Eloquent insertion behavior applies.

### Dedicated table storage

Replace `HasSettingsTable` with `HasSettings` and select the `table` driver:

```php
use Glorand\Model\Settings\Traits\HasSettings;

class User extends Model
{
    use HasSettings;

    protected function settingsDriver(): ?string
    {
        return 'table';
    }
}
```

If `table` is your configured default, the hook can be omitted. The table driver requires a persisted model, stores one row per model, and requires a unique constraint on `(model_type, model_id)`.

Review the type of `model_id` in your settings table. It must match the keys used by your models. Keep an integer-compatible column for integer keys, or migrate it to the appropriate UUID or ULID-compatible type before using those models.

Existing version 8 table data can remain in place when the table name, model morph type, model key, and settings column are compatible. Test this against a copy of production data before deployment.

### Redis storage

Replace `HasSettingsRedis` with `HasSettings` and select the `redis` driver:

```php
use Glorand\Model\Settings\Traits\HasSettings;

class User extends Model
{
    use HasSettings;

    protected function settingsDriver(): ?string
    {
        return 'redis';
    }
}
```

The Redis driver requires a persisted model. Version 9 keys use the exact format `{prefix}{morph-type}:{model-key}`; with the default prefix, an unmapped `App\\Models\\User` with key `42` is stored at `model-settings:App\\Models\\User:42`. Morph-map aliases replace the full class name when configured. This format differs from version 8's `r-k-{table}:{key}` format, so existing Redis settings must be copied to the new keys before the old keys are removed. Missing keys are treated as empty settings, while malformed JSON causes a storage exception.

## Defaults and persisted overrides

Version 9 makes a strict distinction between persisted overrides and effective settings:

```php
$user->settings()->stored(); // only values persisted by the store
$user->settings()->all();    // defaults merged with persisted overrides
```

Mutations only persist overrides; they do not copy unrelated defaults into storage. Consequently:

- `forget('notifications.email')` removes the override and reveals its default, if present.
- `clear()` removes all overrides and reveals all defaults.
- Defaults cannot be deleted or suppressed through the settings API.
- Validation is performed against the effective result: defaults merged with the proposed overrides.

If application code used `all()` to inspect exactly what was stored, change it to `stored()`. `getSettingsValue()` remains available as a deprecated alias and now forwards to `settings()->stored()`.

Model defaults and Laravel validation rules remain part of the driver-independent settings behavior. Keep model-specific defaults and rules on the model and prefer the non-deprecated `getSettingsRules()` method when accessing rules. If you defined defaults under `defaultSettings` in the version 8 configuration file, copy those definitions into the corresponding defaults configuration in the version 9 file rather than discarding them when replacing the old flat configuration.

## Update operation method names

The version 8 methods in the left column continue to work in version 9 as deprecated forwarding aliases. Move to the preferred names now; the aliases are planned for removal in the next major version.

| Version 8 method | Preferred version 9 method |
|---|---|
| `empty()` | `isEmpty()` |
| `exist()` | `hasAny()` |
| `apply($settings)` | `replace($settings)` |
| `getMultiple($paths, $default)` | `getMany($paths, $default)` |
| `setMultiple($values)` | `setMany($values)` |
| `update($path, $value)` | `set($path, $value)` |
| `delete($path)` | `forget($path)` |
| `delete()` | `clear()` |
| `deleteMultiple($paths)` | `forgetMany($paths)` |

`set()` is already a preferred method and remains available. `clear()` also remains the preferred way to remove every persisted override.

There are several additional version 9 methods:

```php
$settings->hasOverrides(); // whether persisted overrides exist
$settings->merge($values); // recursively merge associative arrays
$settings->replace($values); // replace every persisted override
```

`merge()` recursively merges associative arrays but replaces sequential/list arrays. Use `replace()` when the supplied array should become the complete set of persisted overrides.

## Replace removed model APIs

The following version 8 APIs are removed:

- `modelSettings()`
- `cacheKey()`
- `getSettingsCacheKey()`
- `getSettingsFieldName()`
- `isPersistSettings()`
- `setPersistSettings()`
- `$settingsFieldName`
- `$persistSettings`
- `$invokeSettingsBy` and the trait's magic `__call()` alias

Use `settingsDriver()` and `settingsOptions()` for model-specific storage configuration. Application code should not depend on store keys or the table relationship; read and write through `settings()` instead.

If you used `$invokeSettingsBy`, add an ordinary method to the model:

```php
public function configurations(): \Glorand\Model\Settings\Contracts\ModelSettingsContract
{
    return $this->settings();
}
```

`getRules()` remains as a deprecated forwarding alias to `getSettingsRules()`. Prefer `getSettingsRules()` in application code.

## Changing drivers requires a data migration

Changing `settingsDriver()` or `MODEL_SETTINGS_DRIVER` changes where the package looks for settings; it does not copy existing values. A safe driver migration should:

1. Read and preserve the raw persisted overrides from the old driver.
2. Write those overrides to the new driver.
3. Verify the effective result, including defaults and validation rules.
4. Switch the model to the new driver.
5. Retain the old data until the deployment has been verified and rollback is no longer needed.

Use raw overrides, not effective settings, during this migration so model defaults are not accidentally persisted.

## Errors and unsaved models

Version 9 validates driver configuration strictly. Unknown drivers, missing or invalid store classes, invalid option types, malformed storage payloads, and unsupported model state now throw specific package exceptions instead of silently selecting another driver or discarding data.

The `table` and `redis` drivers require a persisted model key and throw `SettingsModelNotPersistedException` for an unsaved model. Save the model before accessing settings through either driver.

## Concurrency

The table and Redis stores implement atomic mutation. Table mutations create/find and lock the unique settings row inside a transaction. Redis mutations use optimistic `WATCH` and transaction retries. The column driver remains last-write-wins, and custom stores use last-write-wins unless they implement `AtomicSettingsStoreContract`. Applications that frequently update column settings concurrently should serialize those writes or add their own locking strategy.

## Encryption

Version 9 isolates serialization behind `SettingsCodecContract` and uses strict JSON by default. It does not ship a first-party encryption option or recognize an encryption configuration key. Applications that need encrypted settings can bind a decorated codec or provide a custom store. Ensure custom exceptions and logging never expose plaintext settings.

## Upgrade checklist

- [ ] Back up settings stored in model columns, the settings table, and Redis.
- [ ] Replace the version 8 configuration keys and environment variables.
- [ ] Replace every driver-specific trait with `HasSettings`.
- [ ] Preserve each model's current driver using `settingsDriver()` or the global default.
- [ ] Move per-model field names and persistence behavior to `settingsOptions()`.
- [ ] Replace `$invokeSettingsBy` with a normal model method.
- [ ] Remove calls to driver-specific model helpers.
- [ ] Replace deprecated settings operation names.
- [ ] Audit code that needs `stored()` rather than effective `all()` values.
- [ ] Confirm the table schema supports the model key types in use.
- [ ] Migrate Redis keys if Redis settings must be preserved.
- [ ] Save models before using the table or Redis drivers.
- [ ] Test defaults, validation, caching, events, and concurrent writes in a non-production environment.
