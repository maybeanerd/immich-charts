# Upgrade Guide

This document provides migration guides for upgrading between versions of the Immich Helm chart.

**Note:** This chart follows [Semantic Versioning](https://semver.org/). Breaking changes are released in major versions and documented below.

## Quick Reference

For the most current documentation and default values, refer to:

- [values.yaml](charts/immich/values.yaml) - Complete default values with inline documentation
- [Configuration Examples](charts/immich/examples/) - Working examples for common scenarios
- [README.md](README.md) - General configuration guide

The detailed migration guide below will help ensure you don't miss any changes when upgrading from specific versions.

---

## Version 1.0.1

- **PostgreSQL data directory permissions**: The bundled PostgreSQL pod now uses `fsGroupChangePolicy: OnRootMismatch` so kubelet does not recursively make the PostgreSQL data directory group-writable on pod starts. This prevents PostgreSQL from failing to start with `data directory ... has invalid permissions`.

If you already attempted the 1.0.0 upgrade and the PostgreSQL pod failed with that error, fix the existing volume once before upgrading to 1.0.1, for example from a temporary pod mounting the PVC as UID 1001:

```sh
chmod 700 /var/lib/postgresql/data
chmod g-s /var/lib/postgresql/data
```

## Version 1.0.0

This is the first stable release of the chart. It bumps Immich to v4 and includes potentially breaking changes. Most are handled internally by the chart, but you should only upgrade after reading the release notes and migration guide and understanding the changes:

- [Release notes](https://github.com/immich-app/immich/releases/tag/v4.0.0)
- [Migration guide](https://immich.app/blog/v4-migration)

Notable chart changes:

- **PostgreSQL 19**: The bundled PostgreSQL image now defaults to `19-vectorchord1.5.0-upgrade`, which upgrades existing PostgreSQL 14-18 clusters in place on startup. The chart also mounts the volume at `/var/lib/postgresql` and sets `postgresqlDataDir: /var/lib/postgresql/19/docker` to match the Immich image's upgrade layout; existing chart volumes are detected automatically. Back up your database before upgrading; the upgrade needs enough free space in the PVC for a second copy.
  - Once the upgrade has completed and Immich is running normally, it is recommended to switch `postgresql.image.tag` to the regular `19-vectorchord1.5.0` image (it uses the same data path and avoids the upgrade image's startup warning). Do not switch before the initial upgrade has completed.
  - After confirming the upgraded instance works, you can remove the archived old cluster at `/var/lib/postgresql/data.bak` inside the PostgreSQL container to reclaim space.
- **Server cache**: `/cache` is now mounted in the server container via `persistence.server-cache` (`emptyDir` by default). Set it to a `persistentVolumeClaim` if you want to keep the cache across pod restarts.
- **Layered system config**: keys set in `immich.configuration` now lock only those keys, and previously saved web UI settings apply to keys not set in the config file. Review your admin settings if you previously relied on defaults.
- **Machine learning v2 models**: the ML container now defaults to the v2 model revision and downloads the new models on first start.
- **Helmet enabled by default**: the server sends helmet headers unless disabled. Custom map style hosts or framing the web app may need helmet configuration; set `immich.helmet.enabled: false` to disable.
- **Common library v5**: the bundled `bjw-s` common library is updated to 5.4.0, which requires Kubernetes 1.31+ and Helm 3.18+. By default it creates an unprivileged ServiceAccount and disables `automountServiceAccountToken`; the `rawResources` manifest format changed; the ServiceMonitor `jobLabel` default is now `app.kubernetes.io/name`; and strings containing `{{` are globally template-evaluated unless excluded. This chart excludes `immich.configuration`, `postgresql`, and `valkey` via `global.templateEvaluation.excludePaths` by default. If you override advanced common-library values, review and update those overrides accordingly.
- **Image pinning**: the Immich server and machine-learning images are now pinned by digest, and the machine-learning image configuration lives under `immich.machineLearning.image` instead of sharing `image.tag`. If you overrode these internal image settings, update your overrides.

Internal environment variables have been adjusted for Immich v4. If you overrode any of them in your values, review and update those overrides accordingly.

## Version 0.14.0

This update bumps immich to v3. Although all breaking changes should™ be internal to this chart, if you have overriden values, or are relying on API compatability, check the changes to see if you need adjustments:

- [General Patchnotes
](https://github.com/immich-app/immich/releases/tag/v3.0.0)
- [In depth blogpost
](https://immich.app/blog/v3-migration)

One change of note is the removal of pgvectors support. If you have your own database setup, you might want to take a closer look at [the migration guide](https://docs.immich.app/install/upgrading/#migrating-to-vectorchord).

## Version 0.12.0

### Overview

Version 0.12.0 introduces valkey as a drop in replacement for redis. Immich has moved from redis to valkey for caching and session management, and we want to align the Helm chart with this change.

### Breaking Changes

The `redis` keyword is not available anymore. Instead you have to use `valkey` in your values file.

HINT: If you don't have `redis` in your `values.yaml` file, no action required.

**Old structure:**

```yaml
redis: {}
```

**New structure:**

```yaml
valkey: {}
```

## Version 0.11.0

### Overview

Version 0.11.0 introduces significant restructuring of the values schema to provide a cleaner, more intuitive configuration interface. The chart now manages internal complexity automatically while exposing only user-relevant settings at the top level.

### Breaking Changes

#### 1. New Top-Level Configuration Structure

The chart introduces a new `immich` section that consolidates all Immich-specific settings:

**Old structure:**

```yaml
controllers:
  server:
    enabled: true
    # ... complex controller configuration
  machine-learning:
    enabled: true
    # ... complex controller configuration
```

**New structure:**

```yaml
immich:
  machineLearning:
    enabled: true

  database:
    storageType: hdd

  monitoring:
    enabled: false

  redis: {}
```

**Action required:** Remove custom `controllers` configuration. The chart now manages controllers internally. If you need to customize controllers, use the common library's advanced features.

#### 2. Machine Learning Control

Machine Learning is now controlled via a top-level setting instead of controller configuration.

**Migration:**

```yaml
# OLD (no longer supported)
controllers:
  machine-learning:
    enabled: false

# NEW
immich:
  machineLearning:
    enabled: false
```

#### 3. Persistence Configuration Changes

**Storage sizes have changed:**

| Volume                   | Old Default | New Default | Notes                                     |
| ------------------------ | ----------- | ----------- | ----------------------------------------- |
| `library`                | 10Gi        | **100Gi**   | Increased for typical photo collections   |
| `external`               | 10Gi        | **10Gi**    | No change                                 |
| `machine-learning-cache` | 10Gi        | **10Gi**    | No change                                 |
| PostgreSQL               | 100Gi       | **20Gi**    | Reduced, as database is typically smaller |

**Access mode has changed:**

| Volume      | Old Default     | New Default         | Notes                                            |
| ----------- | --------------- | ------------------- | ------------------------------------------------ |
| All volumes | `ReadWriteMany` | **`ReadWriteOnce`** | Better compatibility with most storage providers |

**Action required:** Review your storage requirements and explicitly set sizes if needed:

```yaml
persistence:
  library:
    size: 100Gi # Now the default, but you may need more
    accessMode: ReadWriteOnce # Or ReadWriteMany if required

postgresql:
  primary:
    persistence:
      size: 20Gi # Adjust based on your database size
```

#### 4. PostgreSQL Configuration Restructure

**Password Configuration:**

The PostgreSQL password is now set at `postgresql.auth.password` instead of `postgresql.global.postgresql.auth.password`.

**Migration:**

```yaml
# OLD
postgresql:
  global:
    postgresql:
      auth:
        password: "your-password"

# NEW
postgresql:
  auth:
    password: "your-password"  # Or use existingSecret
    # existingSecret: immich-postgresql-secret
```

**Environment Variables:**

PostgreSQL environment variables are now managed via a ConfigMap.

**Migration:**

```yaml
# OLD
postgresql:
  primary:
    extraEnvVars:
      - name: DB_STORAGE_TYPE
        value: "HDD"
      - name: POSTGRES_DB
        value: immich

# NEW
immich:
  database:
    storageType: hdd # Controls DB_STORAGE_TYPE automatically
```

**Action required:**

- Move your password to `postgresql.auth.password`
- Set database storage type at `immich.database.storageType` (options: `hdd` or `ssd`)
- Remove custom `extraEnvVars` that are now managed automatically

#### 5. External Database/Redis Configuration

External database and Redis configuration is now centralized under the `immich` section.

**Migration:**

```yaml
# NEW: External database configuration
immich:
  database:
    host: "postgres.example.com"
    port: 5432
    username: "immich"
    name: "immich"
    password: "your-password"
    # Or use secret reference:
    # password:
    #   valueFrom:
    #     secretKeyRef:
    #       name: immich-db-secret
    #       key: password

# NEW: External Redis configuration
immich:
  redis:
    host: "redis.example.com"
    port: 6379

# Don't forget to disable bundled services:
postgresql:
  enabled: false

redis:
  enabled: false
```

### Typically Non-Breaking Changes

#### 1. PostgreSQL Superuser Disabled

The PostgreSQL superuser (`postgres`) is now disabled by default to prevent ArgoCD drift. All operations run as the `immich` user, which has sufficient privileges.

### Migration Checklist

- [ ] Review persistence sizes and adjust if needed
- [ ] Review persistence access modes (change from `ReadWriteMany` to `ReadWriteOnce` or vice versa)
- [ ] Move PostgreSQL password to `postgresql.auth.password`
- [ ] Move database storage type to `immich.database.storageType`
- [ ] Remove custom `controllers` configuration
- [ ] Update Machine Learning enable/disable to use `immich.machineLearning.enabled`
- [ ] If using external database/Redis, migrate configuration to `immich.database` / `immich.redis`

### Example Migration

**Before (0.10.x):**

```yaml
immich:
  configuration: {}

controllers:
  machine-learning:
    enabled: false

persistence:
  library:
    accessMode: ReadWriteMany

postgresql:
  enabled: true
  global:
    postgresql:
      auth:
        password: "my-secret-password"
  primary:
    extraEnvVars:
      - name: DB_STORAGE_TYPE
        value: "SSD"
    persistence:
      size: 100Gi
```

**After (0.11.x):**

```yaml
# image.tag is now managed internally, no need to set

immich:
  configuration: {}

  machineLearning:
    enabled: false

  database:
    storageType: ssd

persistence:
  library:
    size: 10Gi # To ensure the old default value is still applied
    accessMode: ReadWriteMany # To ensure your volumes access doesn't change

postgresql:
  enabled: true
  auth:
    password: "my-secret-password"
  primary:
    persistence:
      size: 100Gi # To ensure the old default value is still applied
```

---

## Need Help?

If you encounter issues during migration, open an issue on [GitHub](https://github.com/maybeanerd/immich-charts/issues).
