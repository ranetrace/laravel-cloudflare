# Changelog

All notable changes to `laravel-cloudflare` will be documented in this file.

## v3.0.3 - 2026-12-22

Nothing to change on upgrade: the package's own code is as it was in v3.0.2. An application picks the new Boost text up on its next `boost:update`.

### Changed

- **The Boost guideline and setup skill describe only the current wiring.** They no longer mention what older docs recommended. Reading the list at boot is still named as the thing not to do, with the reason.
- **The setup skill's description names installing the package**, and the section in its body that repeated the description is gone.
- The test suite also runs on PHP 8.6.
- The bundled fallback list was checked against Cloudflare's live list on the release date. No range changed.

## v3.0.2 - 2026-09-02

### Changed

- **The setup skill's description names the symptoms it helps with**, such as a client IP that still shows a Cloudflare address. An agent chooses a skill by its description, and these were named only in the body.

## v3.0.1 - 2026-08-08

Release that takes the trusted proxy list off the boot path.

### Added

- **`TrustCloudflareProxies` middleware**, which reads the IP list while handling a request instead of while booting. Wire it with `$middleware->replace(TrustProxies::class, TrustCloudflareProxies::class)` in `bootstrap/app.php`.
- **`trust_proxies.additional` config**: the proxies the middleware trusts alongside Cloudflare's ranges (a local web server, a load balancer, an ingress). The middleware does not consult `trustProxies(at: ...)`.
- **`logging.unreachable_cache` and `logging.unreachable_cache_throttle` config**, for the warning below (default: on, throttled to once an hour through the durable store).

### Changed

- **A cache store that cannot be read is now a miss, not an exception.** `all()`, `ipv4()` and `ipv6()` catch a failing read and continue down `last_good` → static fallback → `[]`, warning once per throttle window. The layers behind the cache exist precisely so there is always a list to serve; a store that is down, unmigrated or not configured yet should reach them rather than take the caller down. `cacheInfo()` and `refresh()` are deliberately unchanged: reporting on the cache and writing to it are supposed to fail loudly. The cached value is also normalized to a list of strings on read, as every other source already was.
- **The documented wiring is no longer `app()->booted()` + `trustProxies(at: ...)`.** That recipe made a reachable cache store a condition of every boot, console included, and there is a boot without one in every checkout of an application: `composer install` runs `package:discover` before a `.env` exists, so `CACHE_STORE` falls back to `database` and every `php artisan` invocation dies on a database nobody has created yet. The old recipe still works wherever the cache is reachable at boot; replacing it removes the failure mode.

### Upgrading

Replace the `app()->booted()` block in `bootstrap/app.php` with:

```php
use Illuminate\Http\Middleware\TrustProxies;
use Ranetrace\LaravelCloudflare\Http\Middleware\TrustCloudflareProxies;

$middleware->replace(TrustProxies::class, TrustCloudflareProxies::class);
```

Extra proxies that were spread into the `trustProxies(at: ...)` array move to `trust_proxies.additional` in `config/laravel-cloudflare.php`.

## v3.0.0 - 2026-06-18

Hardening release that prevents the package from ever handing `trustProxies()` an empty list.

### Breaking changes

- **`last_good` now lives in a durable file store, not the cache.** Previously the last-known-good list was kept in the same cache store as `current` via `forever()`. A shared cache being flushed (e.g. another app running `cache:clear`, which is `FLUSHDB` on Redis and ignores key prefixes) wiped it, leaving every layer empty. `last_good` is now persisted as JSON under `storage/laravel-cloudflare/last_good.json` (configurable via `last_good.path` / `CLOUDFLARE_LAST_GOOD_PATH`), so it survives `cache:clear`/`FLUSHDB` and deploys when `storage/` is shared between releases.
- **Removed the `cache.keys.last_good` config block.** Last-good keys no longer live in the cache. Old cached `last_good` entries are harmless and will expire on their own; no migration is required.
- The lookup order is unchanged in spirit but now reads: `current` (cache) → `last_good` (durable store) → static fallback → `[]`.

### Added

- **Package-bundled static fallback** (`resources/cloudflare-ips.php`) used as a cold-start floor on a brand-new install before the first refresh. Resolution is published `config('laravel-cloudflare.fallback.{type}')` when non-empty, otherwise the bundled list — the published config now ships empty (`fallback.ipv4/ipv6 => []`) meaning "use the package defaults".
- **`cloudflare:bundle-fallback`** maintainer command that fetches the live endpoints and rewrites `resources/cloudflare-ips.php` (run from the package repo before tagging a release).
- **Log-on-use warning:** when the static fallback layer is actually served (current and last_good both empty), a throttled warning (default once/hour, throttled via the durable store) is emitted so a broken refresh pipeline becomes visible instead of silently serving stale data. Configurable via `logging.static_fallback` and `logging.static_fallback_throttle`.

### Changed

- `cloudflare:clear --last-good` now clears the durable store; `cloudflare:cache-info` reports durable `last_good` presence/count and its file location.
- A failed refresh (empty fetch) still aborts without touching `last_good`, so it can never blank the fallback.
