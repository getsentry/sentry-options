# Architecture

`sentry-options` is a file-based configuration and feature-flag platform for Sentry services. Options and feature flags are declared in a JSON **schema** (checked into the service's own repo), their **values** are set in `sentry-options-automator`, and a CLI compiles the two into a Kubernetes **ConfigMap** that is mounted into the pod and read at runtime by a Rust or Python client.

There is no database and no network call on the read path: values are validated against the schema, served from memory, and refreshed from disk on read. The schema ships inside the service image, so a pod can validate values and serve defaults even before any ConfigMap exists.

## System Overview

The system spans three repos and three stages:

```
Build time — service repo (e.g. seer)
  sentry-options/schemas/{ns}/schema.json ──COPY──▶ image (/etc/sentry-options/schemas)

CI / CD — sentry-options-automator
  option-values/{ns}/{target}/values.yaml
        │  sentry-options-cli write   (validate values vs schema, merge default + target)
        ▼
  ConfigMap  sentry-options-{ns}      ──applied once per region──▶ cluster

Runtime — Kubernetes pod
  envoy-injector mounts the ConfigMap at /etc/sentry-options/values/{ns}/values.json
        ▼
  sentry_options client  ── validate, serve defaults when missing, refresh on read ──▶ your code
```

## Components

| Component | Location | Role |
|-----------|----------|------|
| Schemas | service repo, `sentry-options/schemas/{ns}/schema.json` | Declare options & feature flags with types and defaults (source of truth) |
| Values | `sentry-options-automator`, `option-values/{ns}/{target}/values.yaml` | Per-target option values |
| `sentry-options-cli` | this repo | Validate schemas/values, merge targets, emit ConfigMaps / JSON |
| `sentry-options-validation` | this repo | Shared library: meta-schema validation, value validation, and the runtime value store the clients use |
| Clients | `clients/rust`, `clients/python` | `sentry-options` (Rust crate) and `sentry_options` (Python, PyO3 bindings over the Rust core) |
| `validate-schema` | `.github/workflows/` | Reusable workflow enforcing the evolution rules on PRs |
| `sentry-options-gen-stubs` | this repo | Pre-commit hook that generates typed Python stubs from schemas |
| `envoy-injector` | ops repo | Mutating admission webhook that mounts the ConfigMap into annotated pods |

## Schema Format

A schema is a JSON file at `sentry-options/schemas/{namespace}/schema.json`:

```json
{ "version": "1.0", "type": "object", "properties": { } }
```

- `version` — a `MAJOR.MINOR` string (meta-schema pattern `^[0-9]+\.[0-9]+$`); full three-part semver is rejected.
- `type` — always `"object"`.
- `properties` — map of option name → definition.

The meta-schema that enforces all of this is `sentry-options-validation/src/namespace-schema.json`.

### Option types

Each non-feature option requires `type`, `default`, and `description`.
Object and array-of-object options may also set `"allow_shape_change": true` to skip the [shape-change check](#schema-evolution--validation).

**Primitives** — `string`, `integer`, `number`, `boolean`:

```json
"inference.timeout": { "type": "integer", "default": 100, "description": "Inference timeout (s)" }
```

**Arrays** — homogeneous; require an `items` type:

```json
"allowed.ids": { "type": "array", "items": {"type": "integer"}, "default": [], "description": "Allowed IDs" }
```

**Objects** come in two forms:

- **Struct** — fixed named fields under `properties`. Fields are required unless marked `"optional": true`.

  ```json
  "db.config": {
    "type": "object",
    "properties": {
      "host": {"type": "string"},
      "port": {"type": "integer"},
      "label": {"type": "string", "optional": true}
    },
    "default": {"host": "localhost", "port": 8080},
    "description": "Database config"
  }
  ```

- **Dict (map)** — arbitrary string keys, a single value type, declared with `additionalProperties`:

  ```json
  "service.tags": { "type": "object", "additionalProperties": {"type": "string"}, "default": {}, "description": "String tags" }
  ```

**Nested value types** — the value type of an array's `items`, a map's `additionalProperties`, or a struct field is recursive: it can be a primitive, an array, a map, or a struct, nested arbitrarily. So a map of structs, a map of arrays, or an array of structs are all expressible:

```json
"endpoints": {
  "type": "array",
  "items": { "type": "object", "properties": { "url": {"type": "string"}, "weight": {"type": "integer"} } },
  "default": [],
  "description": "Weighted endpoints"
},
"org.tweaks": {
  "type": "object",
  "additionalProperties": { "type": "object", "additionalProperties": {"type": "integer"} },
  "default": {},
  "description": "Per-org integer tweaks: {orgId: {setting: int}}"
}
```

### Feature flags

A feature flag is an option whose name begins with `feature.` and whose definition is a reference to the built-in `Feature` schema:

```json
"feature.red-bar": { "$ref": "#/definitions/Feature" }
```

A namespace can instead declare every feature at once, accepting any `feature.`-prefixed key without naming it:

```json
"patternProperties": { "^feature\\.": { "$ref": "#/definitions/Feature" } }
```

Values are validated against `Feature` either way; the difference is only whether the schema also constrains the *set of names*. Use the pattern form when the names are owned elsewhere — e.g. a service that registers its flags in code — and enumerate otherwise, since enumerating means a values key naming a flag that doesn't exist is stripped as unknown instead of accepted.

The `Feature` definition (`sentry-options-validation/src/feature-schema-defs.json`) is spliced into the namespace schema when the schema is loaded, so feature values are validated against it. A `Feature` value:

```yaml
owner:
  team: "my-team"          # required (email optional)
created_at: "2026-01-01"   # required
enabled: true              # optional, defaults to true
segments:                  # required
  - name: "internal"
    rollout: 100           # optional, defaults to 100
    conditions:
      - { property: "organization_id", operator: "in", value: [123] }
metadata:                  # optional, any keys
  verbose_logging: true
```

`metadata` holds fields owned by the consuming service. It must be an object but its contents aren't validated, and evaluation ignores it. Unknown keys anywhere else in a `Feature` are rejected. Services read it from the raw value returned by `options(ns).get("feature.<name>")`.

Condition operators: `in`, `not_in`, `contains`, `not_contains`, `equals`, `not_equals`, `matches`, `not_matches`.

`in` and `not_in` also accept a list-valued context property, matching when the property and the condition value share any entry. This lets a context report several names for one entity — a plan family of `["business", "enterprise business"]` matches a condition listing only `business`.

### Validation internals

When a schema is loaded, `sentry-options-validation` compiles a JSON-Schema validator from it and injects two constraints (`inject_object_constraints`):

- `additionalProperties: false` is added to the top-level options object and to every struct, so unknown keys are rejected — **except** when the schema explicitly declares `additionalProperties` (the dict form), which is left open to arbitrary keys.
- For each struct, a `required` array is derived from the fields that are *not* marked `"optional": true`.

Both constraints are injected recursively, descending into `properties`, `additionalProperties`, and `items`, so a struct nested inside a map or array is validated as strictly as a top-level one.

`integer` rejects fractional values while `number` accepts both, and each option's `default` is validated against that option's own type at load time.

## Values & Targets

Values are YAML files under `option-values/{namespace}/{target}/`. Each requires an `options:` mapping and may include a `definitions:` mapping for reusable YAML anchors:

```yaml
definitions:
  internal_ids: &internal_ids [1, 2]
options:
  allowed.ids: *internal_ids
```

`definitions` is only an authoring aid. YAML aliases are expanded during parsing, and only `options` is validated, merged, and emitted to JSON or ConfigMaps. Other top-level keys are rejected.

Every namespace has a mandatory `default` target (the base) plus one directory per region target (`us`, `de`, `s4s2`, …). A target's values are merged on top of `default`, with target keys overriding. A namespace is only deployed to a region that has its own target directory — `default` alone deploys nowhere.

`sentry-options-cli write` compiles one namespace/target into output in one of two formats:

- `--output-format configmap` → a `ConfigMap` named `sentry-options-{namespace}` (the target is normally *not* in the name; each region's cluster gets its own copy). It carries a `generated_at` value plus optional `commit_sha` / `commit_timestamp` annotations. `--configmap-suffix {s}` appends `-{s}` for the rare case where two targets share a cluster (control-silo co-tenanted with us); the full name must be a valid DNS-1123 label, since the injector reuses it as a volume name.
- `--output-format json` → a file `sentry-options-{namespace}-{target}.json` shaped `{"options": {...}, "generated_at": "..."}`.

Generated ConfigMaps are capped just under 1 MiB; the CLI errors if a namespace exceeds it. The CD pipeline runs `write` once per namespace/target and applies per region — a namespace with no directory for a region is skipped for that region.

## Runtime Model

The client resolves its base directory as: the `SENTRY_OPTIONS_DIR` env var → `/etc/sentry-options` if it exists → `./sentry-options/`. Within it:

- schemas at `{dir}/schemas/{ns}/schema.json`
- values at `{dir}/values/{ns}/values.json` (shape `{"options": {...}, "generated_at": "..."}`)

A read — `options(ns).get(key)` — validates the loaded values against the schema and returns the value, or the schema **default** when the key is absent from the values file. Unknown keys in a values file are **stripped with a warning**, not errored; this tolerates the deploy-time race where a ConfigMap is updated before the new schema ships.

### Initialization

Options must be initialized once at startup, guarded by a global `OnceLock`. Rust uses a builder obtained from `Options::builder()`. Python folds the options into one function. In Rust, chain any subset of the `with_*` methods, then call `.init()`:

| Builder method | Behavior |
|----------------------|----------|
| _(no overrides)_ | Resolve the directory and load schemas from disk |
| `.with_directory(path)` | Load schemas and values from a specific base directory |
| `.with_schemas(&[(ns, json)])` | Use schemas embedded in the binary via `include_str!`. values still load from disk |
| `.with_additional_schemas(&[(ns, json)])` | Add in-memory schemas alongside the base above, for schemas only known at runtime. Errors on a namespace the base already has |
| `.with_callback(cb)` | Register a reload callback |
| `.with_refresh_threshold(t)` | Override the refresh-on-read staleness threshold (default 5 s); `None` disables refresh-on-read |

Call `.build()` instead of `.init()` to get a standalone `Options` instance without setting the global store. The free functions `options()` and `features()` read only the global store.

`init()` is a shorthand for `Options::builder().init()`; the standalone `init_with_schemas` / `init_with_propagation_callback` functions are deprecated in favor of the builder. Python: `init(on_propagation=None, refresh_threshold=5.0, additional_schemas=None)`, where `additional_schemas` is a `{ns: json}` mapping equivalent to `.with_additional_schemas()`.

The `init()` shorthand and Python's `init()` are idempotent — calling again is a no-op. The builder's `.init()` instead returns `OptionsError::AlreadyInitialized` when options are already initialized, so re-initializing with different settings is a loud error rather than a silent no-op.

### Refresh-on-read

There is no background thread. Values are refreshed lazily, on the reading thread:

- The current snapshot lives in an `ArcSwap`, so reads are lock-free.
- On a read, if the snapshot is older than a **staleness threshold** — 5 seconds by default, configurable via `with_refresh_threshold` in Rust and `refresh_threshold=` in Python — plus a small per-call jitter derived from the stack address (so threads don't all refresh on the same boundary), the reading thread re-stats and re-reads the files and publishes the new snapshot. Concurrent refreshers are harmless — last writer wins. On an I/O error the timestamp is still advanced to avoid hammering the disk.

End to end, a value change propagates as: ConfigMap update → ~1–2 min kubelet sync to the mounted file → ≤5 s until the next read picks it up. No pod restart is required.

### Manual refresh

`sentry_options::refresh()` in Rust (`sentry_options.refresh()` in Python) reloads the global store immediately. `Options::refresh()` does the same for a standalone store from `.build()`. A refresh ignores the staleness threshold and returns whether anything changed on disk. Files with an unchanged mtime are not re-read. On error the previous snapshot is retained.

Every refresh — lazy or manual — resets the staleness timer. Two consequences:

- **Preempting hot-path IO**: driving `refresh()` from your own timer more often than the threshold guarantees that reads never stat or parse files inline.
- **Manual-only mode**: passing `None` as the refresh threshold disables refresh-on-read entirely; values then only change when `refresh()` is called. In Rust, call `sentry_options::refresh()` for the global store, or `Options::refresh()` on an instance from `.build()`. Combined with the reload callback, this supports eagerly re-deserializing options into a typed struct off the hot path whenever `refresh()` reports a change.

### Propagation metric

When a refresh observes a newer `generated_at` than the previous snapshot, the propagation callback (`Options::builder().with_callback` in Rust, `on_propagation` in Python) fires with the namespace and the delay between generation and the values file's mtime — useful for measuring deploy lag.

## Feature Flag Evaluation

`features(ns).has(name, context)` returns a `bool`. The `name` omits the `feature.` prefix — `has` prepends it (so a `feature.red-bar` schema entry is checked as `has("red-bar", ...)`).

A `FeatureContext` carries arbitrary key→value data plus an optional set of `identity_fields`. Evaluation (`clients/rust/src/features.rs`):

- A feature's `segments` are tried in order; the **first** segment whose conditions all match (logical AND) decides the result via its rollout. If no segment matches, the feature is off. A feature with `enabled: false` is always off.
- Rollout: `rollout: 0` → off, `>= 100` → on, otherwise the context is in the rollout iff `id % 100 <= rollout`. The `<=` matches flagpole, so migrating a feature does not move orgs between buckets, even though it means a partial rollout covers one bucket more than its number suggests.
- The context `id` is a SHA-1 hash built from the identity fields: each identity field present in the data, sorted, joined as `key:value:...`. If no `identity_fields` are set, **all** data keys are used (so the id — and the rollout bucket — changes whenever any field differs).
- Features with a `created_at` date after `2026-10-05` include the feature name in the context id, so rollout rates for different features select different groups of organizations. Dates on or before the cutoff, and missing or invalid values, keep the identity-only id.

`identity_fields` therefore decide what a percentage rollout is bucketed by. Setting them to a stable entity such as `["organization_id"]` keeps a 50% rollout consistent per-org across requests and services; leaving them unset makes bucketing depend on the entire context. This mirrors flagpole's model — context fields are for *targeting*, identity fields are for stable *bucketing*.

## Option Rollouts

`NamespaceOptions::in_random_rollout` and `in_rollout_group` enable you to do simple percentage based rollouts on a `number` option. Percentage based rollouts are an alternative to feature flags and are well suited for contexts where you don't have enough context to use a feature flag.

The `in_rollout_group` method takes a `key` parameter that can be a string or number, which enables deterministic rollouts based on an identifier like an `id` or `slug`.

Both treat an unknown or non-numeric option as a rate of `0.0`, so they return `false` instead of an error.

## Schema Evolution & Validation

The `validate-schema` reusable workflow runs on schema PRs and enforces (`sentry-options-cli/src/schema_evolution.rs`):

| Change | Allowed |
|--------|---------|
| Add an option | ✅ |
| Add a namespace | ✅ |
| Remove an option | ✅ (warns if still referenced in automator values) |
| Remove a namespace | ❌ |
| Change an option's type | ❌ |
| Change an option's default | ❌ |
| Change an object / array-of-object shape | ❌ (`ShapeChanged`), unless the option sets `"allow_shape_change": true` |

New namespaces must be named `{repo}` (exact) or `{repo}-*` (prefixed with `{repo}-`).

Two paths feed validation: `validate-schema-changes` diffs a schema between a base and head SHA (the PR), while the shared schema-fetch library pulls each service's schema from the `url`/`path` declared in the automator's `repos.json` so values can be validated against it. The `fetch-schemas` CLI is a thin wrapper around that library, as is the explicit Python `sentry_options.fetch_schemas()` helper. Runtime initialization and reads remain file-based and do not fetch schemas.

## The Injector (ops)

In production the ConfigMap is mounted by `envoy-injector`, a `MutatingWebhookConfiguration` (ops repo, `k8s/services/envoy-injector/webhook.yaml`) that intercepts pod creation. A pod opts in with annotations:

```yaml
options.sentry.io/inject: 'true'
options.sentry.io/namespace: seer        # comma-separated for multiple namespaces
options.sentry.io/target: control-silo   # optional; source the sentry-options-{ns}-control-silo ConfigMap
```

When present, the webhook patches the pod to add a volume backed by the `sentry-options-{namespace}` ConfigMap (or `sentry-options-{namespace}-{target}` when `options.sentry.io/target` is set) and a volumeMount at `/etc/sentry-options/values/{namespace}/`. The `target` annotation changes only the sourced ConfigMap, not the mount path. Details worth knowing:

- The webhook only fires in Kubernetes namespaces labeled `sentry-envoy-injection: enabled` (the `default` namespace carries this label, which is where most services run).
- `failurePolicy: Fail` — if the injector is unreachable, pod creation in those namespaces fails rather than starting un-injected.
- It runs on pod `CREATE` only, so annotation changes take effect on the next deploy/restart, and the patch exists on the running pod rather than in the committed manifest.
