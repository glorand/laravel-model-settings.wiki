# Version-next plan for issue #131: unified model settings with pluggable stores

Source: [GitHub issue #131](https://github.com/glorand/laravel-model-settings/issues/131)

## Decision summary

Issue #131 has the right product goal, but the next major version should go further than moving the existing managers behind a factory. It should separate the settings API from storage completely:

```text
Eloquent model + HasSettings
            |
            v
ModelSettingsRepository
  - defaults
  - validation
  - dot-path operations
  - events
            |
            v
SettingsStoreContract
  - ColumnSettingsStore
  - TableSettingsStore
  - RedisSettingsStore
```

This is a breaking major release. Backward compatibility for the old driver-specific traits and model helper APIs is not required. The existing settings-operation methods will be kept as deprecated forwarding aliases to make method-name migration gradual.

Agreed driver names:

- `column`: settings stored in a column on the owning model's table.
- `table`: settings stored in a dedicated polymorphic table.
- `redis`: settings stored in Redis.

Do not call the dedicated-table driver `database`; both `column` and `table` are database-backed, so that name is too broad.

## Goals

- Use one `HasSettings` trait for every driver.
- Keep business behavior in one repository instead of duplicating it across drivers.
- Keep stores small: they read, write, and delete raw override arrays.
- Distinguish persisted overrides from effective settings merged with defaults.
- Resolve global and per-model driver configuration predictably.
- Support custom stores through Laravel's container.
- Fail early with specific exceptions for invalid configuration or model state.
- Define caching, events, encryption, and concurrency as composable capabilities.
- Test all stores against one shared behavioral contract.

## Non-goals

- Do not retain `HasSettingsField`, `HasSettingsTable`, or `HasSettingsRedis`.
- Do not retain driver-specific methods on Eloquent models such as `modelSettings()`, `cacheKey()`, or `getSettingsCacheKey()`.
- Do not migrate settings automatically when a model changes drivers.
- Do not support direct `$model->settings = [...]` assignment as part of the package API.
- Do not cache repository instances on Eloquent models without evidence that construction is expensive.

## Public architecture

### 1. `HasSettings` trait

`HasSettings` should only connect an Eloquent model to the settings repository. Its primary method remains:

```php
public function settings(): ModelSettingsContract;
```

The trait resolves `ModelSettingsFactory` from Laravel's container and asks it to create a repository for the model.

Models may override protected configuration hooks:

```php
use HasSettings;

protected function settingsDriver(): ?string
{
    return 'column';
}

protected function settingsOptions(): array
{
    return [
        'column' => 'preferences',
        'autosave' => false,
    ];
}
```

The default implementations return `null` and an empty array. The trait exposes resolved driver/options internally to the factory without requiring stores to inspect arbitrary model properties.

Remove `$invokeSettingsBy` and the trait's `__call()` override. Overriding Eloquent's magic dispatch introduces avoidable collisions; applications that want an alias can add a normal model method.

Do not register a generic Eloquent `saving` listener. Writes happen through the repository/store API. The column store writes an encoded value into the configured attribute and optionally saves the model.

Keep these model-level methods as deprecated aliases because they already exist:

- `getSettingsValue()` forwards to `settings()->stored()`.
- `getRules()` forwards to `getSettingsRules()`.

Remove the three old driver traits and their driver-specific helper methods entirely.

### 2. `ModelSettingsRepository`

Create a single concrete repository that owns all driver-independent behavior:

- Resolve defaults and validation rules from the model/configuration.
- Merge stored overrides with defaults.
- Implement dot-path reads and mutations.
- Validate candidate effective settings before persistence.
- Dispatch package events.
- Delegate raw persistence to a store.

The repository receives a `SettingsContext` and `SettingsStoreContract`. It must not contain `if ($driver === ...)` branches.

### 3. `SettingsContext`

Create a final context object with PHP 8.1-compatible readonly properties:

```php
final class SettingsContext
{
    public function __construct(
        public readonly Model $model,
        public readonly string $driver,
        public readonly array $options,
    ) {
    }
}
```

The context is created once per repository and passed to store operations. It prevents drivers from depending on public/protected model properties and gives future decorators one consistent source of model and driver metadata.

### 4. Store contract

Use a small storage-only contract:

```php
interface SettingsStoreContract
{
    public function read(SettingsContext $context): array;

    public function write(SettingsContext $context, array $overrides): void;

    public function delete(SettingsContext $context): void;
}
```

Do not declare a constructor in the interface. Store dependencies should be resolved by Laravel's container.

Store implementations return only persisted overrides. They do not merge defaults, validate values, interpret dot paths, or dispatch domain events.

### 5. Factory and store registry

Create `ModelSettingsFactory` as the composition root:

```php
public function for(Model $model): ModelSettingsContract;
```

It should:

1. Resolve the model driver override or configured default.
2. Merge configured driver options with model options.
3. Validate the driver definition.
4. Resolve the configured store through Laravel's container.
5. Build `SettingsContext`.
6. Apply configured decorators such as caching or encryption.
7. Return `ModelSettingsRepository`.

Add a small registry so applications/packages can register custom store factories programmatically in addition to configuration. Configuration remains the normal path; runtime extension is useful for integrations that need container-aware construction.

Repository construction is lightweight. Do not cache a repository on the model because cloned, serialized, queued, or reconfigured models could retain a repository bound to stale state. Stores may be container singletons only when they are stateless; the context remains per model.

## Configuration

Use Laravel-style `default` and `drivers` keys:

```php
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

Use `table` as the default because it requires no settings column on every participating model. Document the performance and lifecycle tradeoffs between `column`, `table`, and `redis` rather than presenting one as universally best.

Resolution order:

1. A non-null value returned by the model's `settingsDriver()` hook.
2. `model_settings.default`.

Option resolution order:

1. The selected driver's configured options.
2. Values returned by the model's `settingsOptions()` hook.

Reject unknown drivers, missing store classes, non-instantiable classes, non-contract implementations, and invalid option types. Never silently fall back to another driver after encountering malformed configuration.

## New settings API and semantics

### Stored overrides versus effective settings

Make the distinction explicit:

```php
$model->settings()->stored(); // persisted overrides only
$model->settings()->all();    // defaults merged with persisted overrides
```

All mutations start from `stored()`, not `all()`. This prevents defaults from being copied into storage as a side effect of changing one value.

Defaults are fallbacks:

- `forget('path')` removes the persisted override and reveals the default, if one exists.
- `clear()` removes all overrides and reveals all defaults.
- Defaults cannot be deleted through this API. Supporting explicit default suppression would require tombstones and is outside the first release.

Validate the candidate effective result (`defaults + proposed overrides`) before writing only the overrides. Apply the same rule to replace, merge, set, forget, and clear operations so validation behavior is consistent.

### Preferred methods

The new contract should expose:

```php
stored(): array
all(): array
get(?string $path = null, mixed $default = null): mixed
getMany(iterable $paths, mixed $default = null): array
has(string $path): bool
hasAny(): bool
hasOverrides(): bool
isEmpty(): bool
replace(array $overrides = []): self
merge(array $overrides): self
set(string $path, mixed $value): self
setMany(iterable $values): self
forget(string $path): self
forgetMany(iterable $paths): self
clear(): self
```

Semantics:

- `has`, `hasAny`, and `isEmpty` inspect effective settings returned by `all()`.
- `hasOverrides` inspects only persisted overrides.
- `replace` replaces all persisted overrides.
- `merge` recursively merges associative arrays; sequential/list arrays are replaced.
- `set` and `setMany` use dot paths and mutate only overrides.
- `forget` and `forgetMany` remove overrides.
- `clear` deletes the store entry when possible rather than storing an empty array.

### Deprecated forwarding methods

Keep the current operation methods, mark them with `@deprecated`, document replacements, and implement them only as forwarding calls:

| Deprecated method | Replacement |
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

Do not emit runtime deprecation notices by default; they are too noisy for application logs. Use docblocks, static-analysis metadata, README migration tables, and changelog entries. Plan removal for the following major version.

## Built-in stores

### Column store

`ColumnSettingsStore` should:

- Require a configured column name.
- Check that the column exists and throw a specific exception otherwise.
- Include connection, table, and column in any schema-cache key.
- Decode JSON/text values defensively; `null` and empty strings read as an empty array.
- Encode arrays explicitly before assigning the Eloquent attribute.
- Save the model when `autosave` is true; otherwise leave the encoded attribute dirty for the caller to save.
- Work for both JSON and text database columns.

Direct array assignment to the model attribute is intentionally unsupported. This removes the generic `saving` hook and avoids conflicts between a `settings` attribute and the `settings()` method.

An unsaved model may use the column store when `autosave` is false. When `autosave` is true, normal Eloquent insertion behavior applies.

### Table store

`TableSettingsStore` should:

- Persist one row per model using model type and model key.
- Use the owning model's connection unless the driver explicitly configures another connection.
- Read and write raw overrides only.
- Delete the row when overrides become empty.
- Use a database unique constraint on `(model_type, model_id)`.
- Use race-safe upsert or transaction behavior instead of relying only on `morphOne()`.
- Respect Eloquent morph maps when producing model types.
- Provide migration choices or documented configuration for integer, UUID, and ULID model keys.

Table and Redis stores require a persisted model key. Throw `SettingsModelNotPersistedException` instead of creating rows/keys containing `null`.

### Redis store

`RedisSettingsStore` should:

- Use the configured Redis connection consistently for reads, writes, and deletes.
- Namespace keys by prefix, model morph type, and model key.
- Support an optional TTL.
- Delete the Redis key for empty overrides instead of storing `[]`.
- Treat missing keys as empty overrides.
- Throw a storage exception for malformed JSON rather than silently losing corrupted data, unless a documented lenient mode is explicitly configured.

Changing Redis key format is acceptable in this major release, but the format must be documented and covered by tests.

## Unsaved models and exceptions

Introduce a small exception hierarchy:

- `ModelSettingsException` as the package base exception.
- `UnknownSettingsDriverException` for missing driver names.
- `InvalidSettingsDriverException` for invalid store definitions/classes.
- `SettingsModelNotPersistedException` when a store requires a model key.
- `SettingsStorageException` for malformed or failed storage operations.

Exceptions should include the model class, driver, and relevant configuration key without exposing settings values.

## Caching as a decorator

Do not embed cache behavior in `TableSettingsStore`. Create `CachedSettingsStore`, which wraps any `SettingsStoreContract`:

- Read through the configured Laravel cache store.
- Cache raw overrides, not default-merged values.
- Invalidate after writes and deletes.
- Include driver, connection, model morph type, model key, and a versioned namespace in cache keys.
- Support finite TTL or explicit forever caching.

The factory applies this decorator when cache configuration is enabled. Redis normally does not need the decorator, but the architecture does not prohibit it.

## Encryption and serialization

Keep JSON serialization consistent across stores and isolate it behind a codec abstraction if encryption is implemented:

```text
SettingsStore
    -> JsonSettingsCodec
    -> optional EncryptedSettingsCodec decorator
```

Encryption is optional for the initial release, but the store contract/context must not prevent adding it. Encryption configuration should be explicit per driver, and exceptions/events must never include plaintext settings unintentionally.

## Events

Dispatch events from `ModelSettingsRepository`, not from stores:

- `SettingsSaving` before persistence; listeners may inspect the model and proposed overrides.
- `SettingsSaved` after persistence, with previous and new overrides.
- `SettingsDeleted` when all overrides are removed.

Events should include model, driver, previous overrides, new overrides, and changed dot paths. Avoid logging values automatically because settings may contain sensitive data.

## Concurrency

Document the default concurrency policy explicitly. Plain `read` followed by `write` is last-write-wins and can lose concurrent changes.

Leave room for stores to provide atomic mutation through an optional contract:

```php
interface AtomicSettingsStoreContract extends SettingsStoreContract
{
    public function mutate(SettingsContext $context, Closure $callback): array;
}
```

The callback receives raw overrides and returns the validated raw overrides to persist. The repository uses atomic mutation when the store supports it and falls back to documented last-write-wins behavior otherwise.

Recommended built-in behavior:

- Table: transaction/row lock or database-specific atomic upsert guarded by the unique constraint.
- Redis: lock, transaction, or Lua implementation.
- Column: initially document last-write-wins; consider optimistic locking against the owning model in a later release.

## Implementation sequence

Keep each phase independently testable.

### Phase 1: Lock down semantics

- Record the current 87-test baseline for reference.
- Write tests for the new distinction between `stored()` and `all()`.
- Define merge behavior for associative and sequential arrays.
- Define validation behavior for replace, merge, set, forget, and clear.
- Define unsaved-model behavior per store.
- Decide and document malformed-storage behavior.

### Phase 2: Build the driver-independent core

- Create `ModelSettingsContract` and `ModelSettingsRepository`.
- Create `SettingsContext`.
- Create `SettingsStoreContract`.
- Build an in-memory test store.
- Implement defaults, validation, dot paths, preferred methods, and events against the in-memory store.
- Ensure repository tests contain no database or Redis dependencies.

### Phase 3: Add factory, registry, and trait

- Add strict `default`/`drivers` configuration.
- Implement `ModelSettingsFactory` and custom-store registry.
- Register services in `ModelSettingsServiceProvider`.
- Replace `HasSettings` with the small factory-backed trait.
- Add protected driver/options model hooks.
- Remove `__call()`, `$invokeSettingsBy`, abstract methods, and lifecycle listeners.
- Remove all three driver-specific traits.

### Phase 4: Implement built-in stores

- Implement `ColumnSettingsStore` with explicit JSON encoding and autosave behavior.
- Implement `TableSettingsStore` with connection handling, key-type support, unique constraints, and race-safe writes.
- Implement `RedisSettingsStore` with connection, prefix, TTL, strict decoding, and delete-on-empty behavior.
- Run the shared store compliance suite against every built-in store.

### Phase 5: Add deprecated API forwarders

- Add every deprecated operation method as a one-line forwarder to its preferred replacement.
- Keep `getSettingsValue()` and `getRules()` as deprecated model-level forwarders.
- Add deprecation docblocks and static-analysis coverage.
- Test forwarding behavior and return values explicitly.
- Do not recreate old driver-specific traits or helper methods.

### Phase 6: Add decorators and hardening

- Implement `CachedSettingsStore` and cache-key versioning.
- Add optional atomic mutation support to table and Redis stores.
- Add codec boundaries and optional encryption if included in the release scope.
- Verify events, sensitive-data handling, and exception messages.

### Phase 7: Documentation and release

- Rewrite README around one trait and the three agreed driver names.
- Document the preferred API first and deprecated aliases separately.
- Document `stored()` versus `all()` prominently.
- Add configuration examples and per-model override examples.
- Document unsaved-model and concurrency behavior.
- Document integer/UUID/ULID migration choices for the table store.
- Document cache, Redis TTL, encryption, and custom store registration.
- State clearly that changing drivers does not migrate existing data.
- Add a major-version upgrade guide and changelog entry.
- Run code style, static analysis if configured, and the full supported PHP/Laravel CI matrix.

## Shared compliance test suite

Every built-in and custom store test implementation should verify:

- Empty read.
- Replace and subsequent read.
- Delete and subsequent empty read.
- Nested associative arrays.
- Sequential arrays.
- `null`, booleans, numbers, and UTF-8 strings.
- Repeated writes.
- Empty override deletion.
- Malformed stored payload behavior.
- Connection/namespace isolation.
- Persisted and unsaved model behavior.
- Last-write-wins or atomic mutation behavior, as advertised.

Repository-level tests should verify, independently of stores:

- Defaults and persisted overrides remain separate.
- Effective deep merge behavior.
- All preferred methods.
- Every deprecated forwarding method.
- Validation of candidate effective settings.
- Default revelation after `forget` and `clear`.
- Events and changed-path calculation.
- Invalid driver definitions and custom store resolution.
- Repository/model clone and serialization safety.

## Acceptance criteria

- Models use only `HasSettings` regardless of driver.
- Driver names are `column`, `table`, and `redis` everywhere.
- `ModelSettingsRepository` contains all defaults, validation, and dot-path behavior.
- Built-in stores contain only raw storage concerns.
- `stored()` returns only overrides and `all()` returns defaults plus overrides.
- Mutating one setting never persists unrelated defaults.
- Preferred method names are documented and fully tested.
- Existing operation methods remain functional as deprecated forwarders.
- Old driver-specific traits and model helper methods are absent.
- Invalid configuration and unsaved-model use fail with actionable exceptions.
- Table storage enforces uniqueness and supports documented model key types.
- Cache behavior is implemented as a store decorator.
- Concurrency behavior is explicit and tested.
- The complete supported-version CI matrix passes.

## Later follow-up ideas

- A command/service to copy settings between drivers.
- Optimistic locking for the column store.
- Typed settings objects or model-specific schemas.
- More codecs beyond JSON/encryption.
- Remove deprecated operation aliases in the next major version.
