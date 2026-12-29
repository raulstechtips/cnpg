# cnpg

Helm chart `cnpg-cluster`: one CloudNativePG (CNPG) Postgres cluster with tuned defaults.

## Purpose

One Helm release makes one CNPG `Cluster` and everything that belongs to it:

- The `Cluster`, with Postgres parameters calculated from the pod limits, the WAL volume size and the disk type.
- One `Database` object per entry in `databases`.
- The bootstrap database and owner (`initdb`). CNPG generates the owner password and writes the Secret `<cluster name>-app` (`username`, `password`, `host`, `port`, `dbname`, `uri`, `jdbc-uri`, `pgpass`). This needs no Infisical, so an app such as Infisical can run on its own cluster.
- One `InfisicalStaticSecret` per role. It writes a `kubernetes.io/basic-auth` Secret with `username` = the role name and the password from Infisical. The target uses `creationPolicy: Orphan`: the Secret has no owner, so deleting the `InfisicalStaticSecret` never deletes it.
- A cert-manager `Certificate` for the `-rw`, `-ro` and `-r` services, from the internal CA. Its Secret gets the `cnpg.io/reload` label (through `secretTemplate`), so CNPG reloads Postgres when cert-manager renews the certificate.
- Backups to Longhorn, to S3 with Barman Cloud, or both. See [Backups](#backups).
- Optional PgBouncer `Pooler` objects.

The chart has no upstream dependency. It is published to GHCR (`oci://ghcr.io/raulstechtips/charts/cnpg-cluster`), and not to Harbor, because the Harbor database runs on `pg-prod`.

## Use it from Argo CD

The Cluster name is `<release>-cnpg-cluster` (pods `<release>-cnpg-cluster-N`), or `fullnameOverride` when set. The namespace is the release namespace. Set both in the Application:

```yaml
spec:
  sources:
    - repoURL: ghcr.io/raulstechtips/charts
      chart: cnpg-cluster
      targetRevision: <chart version>
      helm:
        releaseName: myapp            # Cluster myapp-cnpg-cluster
        valueFiles:
          - $values/apps/dev/cnpg-prod.yaml
  destination:
    namespace: prod                   # the Cluster namespace
```

If `releaseName` is missing, Argo CD uses the Application name, and the chart makes a new, empty cluster with that name. The Argo diff then shows a complete new Cluster. Do not sync it.

A cluster created before the `-cnpg-cluster` suffix keeps its name with `fullnameOverride` (for example `fullnameOverride: pg-prod`). Without it, an upgrade renames the Cluster, which means a new, empty cluster.

A minimal values file only needs the chart defaults: database `app`, owner `app`, password in the Secret `<cluster name>-app`. A values file with an extra role:

```yaml
roles:
  - name: pg-myapp
    passwordSecret:
      secretPath: /myapp/postgres
      reflectTo: [myapp]
databases:
  - name: myapp
    owner: pg-myapp
```

## Before first install

These must already exist. The chart reads them, but never creates them:

- Only when `roles` is not empty: the `InfisicalAuth` in `infisical.authRef` (default `infisical-prod-universal-auth` in `default`), and in Infisical one password per role at its `secretPath`.
- The cert-manager issuer in `tls.issuerRef` and the CA Secret in `tls.caSecret`, in the release namespace.
- The VolumeSnapshotClass in `backup.volumeSnapshotClass`, when `backup` is enabled.
- Only for `barmanCloudBackup`: the Barman Cloud plugin (chart `cnpg-controller`), the bucket, and the S3 key in Infisical at `s3.secretPath` or in the Secret `s3.existingSecret`. The key names are `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.

## Backups

There are two independent backup types. **One of them is enough.** Both can run together, for example during a change from one to the other.

| | `backup` (Longhorn) | `barmanCloudBackup` (S3) |
| --- | --- | --- |
| Default | on | off |
| Uploads | Changed disk blocks, at each scheduled backup | A full copy at each scheduled backup, and each WAL file when it is full or after 5 minutes with changes |
| Restores to | The time of a backup | Any time in the retention window |
| Data you can lose | Up to the time between two backups | About 5 minutes |
| Restore needs | The `Backup` and `VolumeSnapshot` objects | The bucket, the folder name and the S3 key |
| Retention | The CronJob of this chart | The plugin |

With `barmanCloudBackup`, Postgres keeps WAL files on the WAL volume while S3 is not available. A full WAL volume stops the database. Choose a size that holds the WAL files of the longest S3 outage that you accept: a busy database can need more than the default of 10Gi, a small one less. The volume can grow later, but it cannot shrink.
Postgres also uploads its last WAL file when it stops. While S3 is not available, an instance can take up to 30 minutes to stop (the CNPG default `stopDelay`).

### Change from Longhorn to Barman

1. Set `barmanCloudBackup.enabled: true` and `backup.enabled: false`. The instances restart one at a time. The first automatic backup fails, because it starts before the instances have the plugin. When all instances have restarted, create a `Backup` with `method: plugin` by hand. WAL files alone cannot restore a database.
2. Argo CD does not prune. Delete the `ScheduledBackup` `<cluster name>-scheduled-backup` by hand, or it fails at each run.
3. Keep the Longhorn backups until the Barman backups cover your retention and one restore worked. Then delete them and the `CronJob` `<cluster name>-backup-retention`.

### PostgreSQL major upgrade

The default folder name contains the PostgreSQL major version. An upgrade from 18 to 19 starts the folder `<cluster name>-pg19`, and the backups of 18 stay in `<cluster name>-pg18`.

1. If `serverName` is set, change it together with `image`.
2. After the upgrade, create a `Backup` now. The new folder has no full backup before the next scheduled one.
3. Delete the old folder by hand when you do not need it. The retention works only on the current folder.

### Restore

CNPG restores only into a new `Cluster`. It reads the `recovery` values when it creates the `Cluster`, and ignores them after that.

| Value | Meaning |
| --- | --- |
| `barmanCloudBackup.recovery.serverName` | The folder in the bucket to **read** from. It is the `serverName` of the old cluster (default: `<cluster name>-pg<major version>`, or the Cluster name before chart 1.2.0). |
| `barmanCloudBackup.serverName` | The folder that the restored cluster **writes** to. It must be new, for example `<cluster name>-v2`. |
| `barmanCloudBackup.recovery.targetTime` | Restore to this time. Include the time zone. The restore fails when the database has no change after this time, so leave it empty for the latest data. |
| `backup.recovery.backupName` | The Longhorn `Backup` object to restore from. |

1. Turn off auto-sync of the Argo CD app **in git** (`automated` in `cluster-config`), and wait until Argo CD applied it. The `git-controller` app reverts a change in the UI.
2. Stop the app, so that nothing writes to the database.
3. Check that a completed backup exists from before the target time.
4. Set the `recovery` values in git. Do not do this before step 1: the old cluster would start to write to the new folder, and the restore needs an empty one.
5. Delete only the `Cluster` in Argo CD, not the app. Then sync. The old volumes stay when their StorageClass has the reclaim policy `Retain`.
6. Start the app again, and check the data. The owner password in `<cluster name>-app` is new, so the app pods must restart.
7. With `barmanCloudBackup`, create a `Backup` now. The new folder has no full backup before the next scheduled one.
8. Set `recovery.enabled: false`, and turn auto-sync on again. Keep the new `serverName`.

The PostgreSQL major version must be the same as in the backup.

## Calculated parameters

The chart calculates these parameters. A value in `postgresql.parameters` always wins.

| Parameter | Formula | Default result |
| --- | --- | --- |
| `max_connections` | fixed | 100 |
| `shared_buffers` | 25% of `resources.limits.memory` | 256MB |
| `effective_cache_size` | 75% of the memory limit | 768MB |
| `maintenance_work_mem` | memory limit / 16, min 64MB, max 1GB | 64MB |
| `work_mem` | (memory limit - shared_buffers) / (max_connections x 3), min 4MB | 4MB |
| `max_wal_size` | 25% of the WAL budget | 2560MB |
| `min_wal_size` | 25% of `max_wal_size` | 640MB |
| `max_slot_wal_keep_size` | 50% of the WAL budget | 5120MB |
| `wal_keep_size` | 10% of the WAL budget | 1024MB |
| `random_page_cost` | `hdd` 4, `ssd` 1.1 | 4 |
| `effective_io_concurrency` | `hdd` 2, `ssd` 200 | 2 |
| `maintenance_io_concurrency` | `hdd` 10, `ssd` 100 | 10 |
| `max_parallel_workers` | `resources.limits.cpu`, rounded up | 2 |
| `max_parallel_workers_per_gather` | max(1, cores / 2) | 1 |
| `max_parallel_maintenance_workers` | max(1, cores / 2) | 1 |
| `checkpoint_timeout`, `wal_compression`, `jit`, `huge_pages` | fixed | 15min, lz4, off, off |

The WAL budget is `walStorage.size`. Without a WAL volume, it is 25% of `storage.size`.
All other parameters (autovacuum, logging, timeouts) stay at the Postgres defaults.

## Values reference

| Key | Default | Meaning |
| --- | --- | --- |
| `image` | `ghcr.io/cloudnative-pg/postgresql:18.7-system-trixie` | Postgres image. |
| `instances` | `3` | Primary plus replicas. |
| `affinity.podAntiAffinityType` | `required` | One instance per node. |
| `primaryUpdateStrategy` / `primaryUpdateMethod` | `unsupervised` / `switchover` | Rolling updates end with a switchover. |
| `fullnameOverride` | `""` | Replaces the Cluster name `<release>-cnpg-cluster`. |
| `enableSuperuserAccess` | `false` | `true` makes `<cluster name>-superuser`. |
| `resources` | requests `10m`/`256Mi`, limits `2`/`1Gi` | Both limits are required. |
| `storage.size` / `.storageClass` / `.diskType` | `10Gi` / `longhorn-storage-class-cnpg` / `hdd` | `diskType` is `hdd` or `ssd`. |
| `walStorage.enabled` / `.storageClass` / `.size` | `true` / `longhorn-storage-class-cnpg` / `10Gi` | Separate WAL volume. |
| `postgresql.parameters` | `{}` | Any parameter. Wins over the calculated value. |
| `infisical.*` | shared prod connection | `authRef`, `projectSlug`, `environmentSlug`, `refreshInterval`. Used for `roles` and for the S3 key of `barmanCloudBackup`. |
| `bootstrap.database` / `.owner` | `app` / `app` | initdb database and owner. CNPG generates the owner password in `<cluster name>-app`. |
| `roles[]` | `[]` | `name`, `comment`, `ensure`, `login` (true), `superuser` (false), `createdb` (false), `createrole` (false), `inherit` (true), `connectionLimit` (-1), `inRoles`, `replication`, `bypassrls`, `validUntil`, `passwordSecret`. |
| `roles[].passwordSecret` | | `secretPath` (required), `passwordKey` (`password`), `name` (`<role>-credentials`), `environmentSlug`, `reflectTo` (namespaces for reflector copies). |
| `databases[]` | `[]` | `name`, `owner` (must be in `roles`), `ensure`, `databaseReclaimPolicy` (`retain`), `allowConnections` (true), plus the other CNPG Database fields. |
| `tls.enabled` | `true` | `false` uses the CNPG self-signed CA. |
| `tls.duration`, `tls.renewBefore` | `2160h`, `720h` | Lifetime of the server certificate, and how long before its end cert-manager renews it. Keep the lifetime shorter than 120 days, or the certificate can live longer than the intermediate CA. |
| `backup.enabled` / `.schedule` / `.retention` | `true` / daily 00:00 / `14d` | The retention job never deletes the newest completed Backup. |
| `backup.recovery.enabled` / `.backupName` | `false` / `""` | Create the cluster from a Longhorn backup. |
| `barmanCloudBackup.enabled` / `.schedule` / `.retention` | `false` / daily 00:00 / `14d` | Full backups and WAL files to S3. |
| `barmanCloudBackup.compression` | `gzip` | `bzip2`, `gzip`, `lz4`, `snappy` or `zstd`. |
| `barmanCloudBackup.serverName` | `<cluster name>-pg<major version>` | Folder in the bucket. The major version comes from the tag of `image`. |
| `barmanCloudBackup.s3.endpoint` / `.bucket` | Backblaze B2 / `raulstechtips-cnpg-backups-prod` | Where the backups go. |
| `barmanCloudBackup.s3.secretPath` / `.existingSecret` | `/minio/users/raulstechtips-cnpg-backups/rw` / `""` | S3 key from Infisical, or from a Secret in the release namespace. |
| `barmanCloudBackup.resources` | requests `10m`/`128Mi`, limit `512Mi` | The sidecar in each instance. |
| `barmanCloudBackup.recovery.enabled` / `.serverName` / `.targetTime` | `false` / `""` / `""` | Create the cluster from a Barman backup. |
| `poolers[]` | `[]` | `name`, `type` (`rw`), `instances` (2), `poolMode` (`session`), `parameters`, `resources`. |
| `activeProfile` | `prod` | `prod` renders the NetworkPolicies. `dev` renders none. `global.activeProfile` wins when set. |
| `networkPolicy.clients[]` | `[]` | Label selectors of the pods in the release namespace that connect on 5432. Empty: no client can connect. |
| `networkPolicy.operator.namespace` / `.podLabels` | `cnpg-system` / `app.kubernetes.io/name: cloudnative-pg` | The operator pods that read the status port 8000. |
| `networkPolicy.apiServer.port` / `.cidrs` | `6443` / `[]` | Control-plane subnet of the Kubernetes API servers. The policy sees the node IPs, not the Service IP. `global.apiServerCidrs` wins when set. Both empty: any address on the port. |

## Safety rules

- The default PostgreSQL major version is 18. Existing PostgreSQL 17 clusters must keep an explicit `image` override until a planned major upgrade. When this chart is a dependency, set `cnpg-cluster.image` in the parent values.
- Removing a role from `roles` does not drop it. Set `ensure: absent`.
- Databases use `databaseReclaimPolicy: retain`. Deleting a `Database` object keeps the data. Set `ensure: absent` to drop a database.
- The render fails when a database owner is not in `roles`, when a role exists and the `infisical` connection is missing, when a limit is missing, or when the poolers' `instances x max_db_connections` reaches `max_connections`.
- `values.schema.json` rejects unknown keys, so a typo fails the render.

## Development

```sh
helm lint --strict charts -f charts/ci/all-on-values.yaml
helm unittest charts
```

CI (Jenkins shared library) runs lint, the unit tests, kubeconform, Trivy and Opengrep, then publishes the chart to GHCR.
