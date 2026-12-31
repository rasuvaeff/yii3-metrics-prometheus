# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 2.3.2 — 2026-12-31

- **Fixed:** metrics are no longer lost when the Predis options have `exceptions => false`. The client then returned the `NOSCRIPT` error, it was taken for success, and the script was never loaded. The storage now always uses a client that throws; the option has no effect (#49).

## 2.3.1 — 2026-12-01

- `ext-filter` is now declared in `require` (`StorageFactory` uses `filter_var()`); Psalm 7.24 reports it as `MissingExtensionRequirement`. The extension is enabled by default in PHP builds. The Redis EVALSHA client's `sha1()` call is reported by Psalm 7.11+ as `WeakHash`; EVALSHA addresses scripts by SHA-1 by protocol, so `psalm.xml` lowers that issue to `info` for that one file, and `vimeo/psalm` is raised to `^7.11`, the first version that knows the issue name.
- `composer mutation` now runs Infection with `--with-uncovered`, so code the tests execute without naming it in `#[Covers]` is mutated and counted (overall MSI was 68% when measured this way, now 99% against `minMsi` 93). Added `PredisEvalShaClientTest` (fake Predis connection: EVALSHA/EVAL fallback, merged parameters and options), `PhpRedisEvalShaClientTest` (driven through `FakeRedis`, a never-connecting `\Redis` subclass; a minimal `\Redis` class is loaded from `tests/Stub/Redis.php` only when ext-redis is absent), `phpredis` and prefix cases in `StorageFactoryTest`, and `#[Covers]` for the EVALSHA clients and `EvalShaRedis`. `infection.json5` gained the template's signature-default ignore regex and disabled `PublicVisibility`/`ProtectedVisibility`. The `eval()`/`inc()`/`dec()` signatures of `AbstractEvalShaClient`, `PrometheusCounter` and `PrometheusGauge` now list one parameter per line (no behaviour change) so the ignore regex matches their defaults.

## 2.3.0 — 2026-09-25

- Add opt-in strict naming: `strictNaming: true` on `PrometheusMeterProvider`
  (params `strict_naming`) applies the core `RegistrationGuard` — suffix
  conventions, conflicting re-registration and series collisions throw at
  registration. One guard is shared across scoped meters (#32).
- Require `rasuvaeff/yii3-metrics` `^2.3`.

## 2.2.0 — 2026-09-25

- Add opt-in Redis/Predis `evalsha` storage mode: writes address the Lua
  scripts by SHA-1 (`EVALSHA`, computed locally — no `SCRIPT LOAD`, no
  client-side state) and fall back to plain `EVAL` after a Redis `NOSCRIPT`
  reply (cold script cache, restart, `SCRIPT FLUSH`). For phpredis the NOSCRIPT
  reply is detected through `getLastError()`, while a failing script on either
  path — `EVALSHA` or the fallback `EVAL` — surfaces as
  `RedisClientException` (a raw `\RedisException` is wrapped, instead of
  bypassing the error check through promphp's `eval()` delegation).
  Connection handling is delegated to promphp's own Redis clients.

## 2.1.0 — 2026-09-24

- Add `storage_options.prefix` for Redis and Predis storage.
- Return `503 metrics storage unavailable` when `/metrics` cannot read storage.

## 2.0.0 — 2026-08-29

- **BREAKING.** Requires `rasuvaeff/yii3-metrics` ^2.1 — the backend now applies
  the core's `Internal\Validation` (stable API as of core 2.1.0) to every
  instrument registration, so a bad metric name or bucket layout fails here
  exactly as it does in the core meters. Core 1.x stays served by this package's
  1.x line.
- **BREAKING.** A declared-but-missing label now throws
  `InvalidArgumentException` instead of silently recording an empty value —
  every such observation used to merge into one `label=""` series, the same
  class of corruption the undeclared case is rejected for. The typo'd-label
  message now names the missing declared label and the passed labels. The hot
  path no longer allocates `array_keys` + `array_diff` per recording (#17).
- Histograms registered without explicit buckets now use the core's
  `Buckets::PROMETHEUS_DEFAULTS` (11 bounds) instead of promphp's own default
  layout (14 bounds) — the same code no longer produces a different bucket
  schema in tests and in production (#17, rasuvaeff/yii3-metrics#24).
- `PrometheusRenderer` renders in promphp's silent mode: a sample whose labels
  no longer match its metric (possible with a Redis storage) becomes a comment
  instead of turning the whole `/metrics` scrape into a 500 (#17).
- `PrometheusMeterProvider::getMeter()` memoizes per instrumentation scope —
  `getMeter('lib-a')` and `getMeter('lib-b')` no longer return the same meter.
  State stays global per `(kind, name)`: both scopes record into the shared
  registry (#17).

## 1.1.0 — 2026-08-22

- **Behaviour change — the `in_memory`-under-php-fpm misconfiguration is no
  longer reported with `trigger_error()`.** `StorageFactory` takes an optional
  PSR-3 logger (new second constructor parameter, bound explicitly in
  `config/di.php`) and logs a warning, falling back to `error_log()` when the
  application has no logger. `yiisoft/error-handler` converts PHP warnings into
  `ErrorException`, so the previous `E_USER_WARNING` made the shipped default
  configuration (`storage = in_memory`, deployed on php-fpm) throw out of the DI
  factory and turn every request that touched metrics into a 500 — the opposite
  of the "visible warning" it was meant to be. `psr/log` moves to `require`.
- Reject non-finite recorded amounts, matching the core contract:
  `PrometheusCounter::inc()`, `PrometheusHistogram::observe()`,
  `PrometheusUpDownCounter::add()` and `PrometheusGauge::inc()`/`dec()` throw
  `InvalidArgumentException` on `NAN` and `±INF`; `PrometheusGauge::set()` still
  accepts `±INF` (promphp renders `+Inf`/`-Inf`) but rejects `NAN`, which promphp
  coerces to the invalid token `NAN` while raising a PHP warning. Neither promphp
  nor the old `$amount < 0` guard stopped `NAN` (every comparison with it is
  false), and a promphp storage adapter is shared and durable, so one poisoned
  recording broke the series until the storage was flushed.
- Document that the core's default `route` label is now the constant `(unset)`,
  and what `SanitizingRouteResolver` does and does not cover.
- Adopt `rasuvaeff/rector-named-literals` and split the CI mutation filter from
  the general one, so documentation and workflow edits stop paying for a full
  mutation run.

## 1.0.2 — 2026-07-25

- Document the exact Composer Dependency Analyser exclusion required when this
  package is consumed only through yiisoft/config metadata.

## 1.0.1 — 2026-07-25

- Reject trailing newlines in route-id sanitization: anchor `ID_PATTERN` and
  `UUID_PATTERN` in `SanitizingRouteResolver` with `\z` instead of `$` (PCRE `$`
  matches before a trailing `\n`). Hygiene only — PSR-7 rejects literal LF in
  URI path upstream, so the smuggling vector is not reachable through the
  standard request pipeline; the change keeps the patterns whole-subject.

## 1.0.0 — 2026-07-10

- `StorageFactory`: `apcng` (recommended APCu adapter) and `predis` (pure-PHP
  Redis client) storage adapters; `in_memory` under php-fpm now raises an
  `E_USER_WARNING` instead of silently exposing one worker's counters.
- Recording with an undeclared label name throws `InvalidArgumentException`
  (typo guard); missing declared labels still render as empty strings.
- Optional metric namespace (`PROMETHEUS_NAMESPACE` / params `namespace`)
  prefixing every metric name.
- `PrometheusUpDownCounter` — core `UpDownCounterInterface` rendered as a
  Prometheus gauge (`incBy` deltas into shared storage), aggregating correctly
  across php-fpm workers.

- Prometheus backend for `rasuvaeff/yii3-metrics` over
  `promphp/prometheus_client_php`.
- `PrometheusMeterProvider` / `PrometheusMeter` / `PrometheusCounter` /
  `PrometheusGauge` / `PrometheusHistogram` adapt the core facade; label values
  are positioned by declared name order.
- `PrometheusRenderer` and a PSR-15 `MetricsEndpoint` (`text/plain; version=0.0.4`,
  no `php_info`).
- `StorageFactory` selects `in_memory` / `apcu` / `redis` storage (multiprocess
  storage is mandatory for php-fpm).
- `SanitizingRouteResolver` (opt-in) collapses id-like path segments for the RED
  `route` label.
- `yiisoft/config` wiring binds only the core `MeterProviderInterface`.
- `StorageFactory` gains the `pdo` adapter (MySQL/PostgreSQL/SQLite via a `dsn`
  option) and now throws on an unknown adapter name instead of a silent
  `in_memory` fallback.
