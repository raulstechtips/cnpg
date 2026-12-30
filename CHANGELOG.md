# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- Dependency updates
  - Upgrade the `ghcr.io/cloudnative-pg/postgresql` image from `18.7-system-trixie` to `19.0-system-trixie`.

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.3.0` to `2.1.1`.

### Fixed

## [1.1.1] - 2026-12-29

### Changed

- [DEVSECOPS-31](https://raulstechtips.atlassian.net/browse/DEVSECOPS-31)
  - The default `barmanCloudBackup.serverName` now ends with the PostgreSQL major version, for example `myapp-cnpg-cluster-pg18`. A major upgrade starts a new backup folder. An existing cluster without a `serverName` also changes to the new folder, so create a `Backup` after this update.

## [1.1.0] - 2026-12-29

### Added

- [DEVSECOPS-253](https://raulstechtips.atlassian.net/browse/DEVSECOPS-253)
  - Add `backup.recovery`, which creates the cluster from a Longhorn backup.
  - Add `barmanCloudBackup.recovery`, which creates the cluster from a Barman backup. `targetTime` restores to a point in time.
  - Add `barmanCloudBackup` (off by default), which sends full backups and WAL files to S3 with the Barman Cloud plugin. It is independent of `backup`. The plugin must run in the namespace of the CNPG operator.

### Changed

- [DEVSECOPS-253](https://raulstechtips.atlassian.net/browse/DEVSECOPS-253)
  - The retention job of `backup` counts and deletes only volume snapshot backups. A Barman backup never replaces the newest Longhorn backup that the job keeps.

## [1.0.2] - 2026-12-28

### Changed

- Dependency updates
  - Upgrade the `alpine/k8s` image from `1.37.3` to `1.37.4`.
  - Upgrade the `ghcr.io/cloudnative-pg/pgbouncer` image from `1.26.1` to `1.26.2`.
  - Upgrade `jenkins-shared-library` from `1.1.0` to `1.3.0`.

### Fixed

- [DEVSECOPS-31](https://raulstechtips.atlassian.net/browse/DEVSECOPS-31)
  - Check the image name in the chart tests, but not its exact version. A version update no longer fails the tests.

## [1.0.1] - 2026-12-26

### Changed

- [DEVSECOPS-251](https://raulstechtips.atlassian.net/browse/DEVSECOPS-251)
  - Reduce the lifetime of the server certificate from 1 year to 90 days, so that it cannot live longer than the intermediate CA. The new values `tls.duration` and `tls.renewBefore` set the lifetime and the renewal time.

## [1.0.0] - 2026-12-17

### Added

- [DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)
    - Add `activeProfile` (default `prod`) and `networkPolicy`. With `prod`, the chart renders NetworkPolicies that deny all traffic to and from the Postgres pods, the poolers and the retention job, and allow only replication, the operator status port (8000), the `networkPolicy.clients` on 5432, DNS and the Kubernetes API server. Set `activeProfile: dev` to render no NetworkPolicy. `global.activeProfile`, when set by a parent chart, wins over `activeProfile`. `global.apiServerCidrs` (the control-plane subnet) wins over `networkPolicy.apiServer.cidrs`.

- [SWEALTH-329](https://raulstechtips.atlassian.net/browse/SWEALTH-329)
    - Add `fullnameOverride`, which replaces the Cluster name. An existing cluster sets it to its current name (for example `fullnameOverride: pg-prod`) before it upgrades.

- [DEVSECOPS-213](https://raulstechtips.atlassian.net/browse/DEVSECOPS-213)
    - Add `bootstrap.owner` (default `app`) for the initdb owner.

### Changed

- Hotfix: Upgrade `jenkins-shared-library` to 1.1.0

- [DEVSECOPS-242](https://raulstechtips.atlassian.net/browse/DEVSECOPS-242)
    - BREAKING: Update the PostgreSQL default from `17.4` to `18.7-system-trixie` and `appVersion` to `18.7`. Existing PostgreSQL 17 clusters must retain an explicit image override until a planned major upgrade; production pins are in cluster-config PR #105 ().
    - Set `security-gate-fail: false` so SecObserve findings warn without blocking delivery. Remove the Trivy exceptions so all detected CVEs remain visible; scanner and report-upload errors still fail the pipeline.

- [SWEALTH-329](https://raulstechtips.atlassian.net/browse/SWEALTH-329)
    - BREAKING: Name the Cluster `<release>-cnpg-cluster`, so its pods are `<release>-cnpg-cluster-N`. The services, Secrets, certificate and backups take their names from it. An existing cluster must set `fullnameOverride` before it upgrades, or the upgrade creates a new, empty cluster.

- [DEVSECOPS-213](https://raulstechtips.atlassian.net/browse/DEVSECOPS-213)
    - BREAKING: The bootstrap owner password no longer comes from Infisical. initdb has no secret, so CNPG generates the password in the Secret `<cluster name>-app`. The owner is `bootstrap.owner` (default `app`), not `<cluster name>-admin`. Remove `bootstrap.passwordSecret` from values files, or the render fails ([DEVSECOPS-213](https://raulstechtips.atlassian.net/browse/DEVSECOPS-213)).
    - The `infisical` connection is required only when `roles` is not empty.

- [DEVSECOPS-233](https://raulstechtips.atlassian.net/browse/DEVSECOPS-233)
    - The default `storage.storageClass` and `walStorage.storageClass` are now `longhorn-storage-class-cnpg`, not `longhorn-storage-class-local`. The StorageClass must exist on the cluster. A PVC cannot change its StorageClass: existing PVCs keep the old class, and only new PVCs get the new one. To keep the old class, set it in the values file.

### Fixed

- Hotfix: Fixed CHANGELOG format.

- [DEVSECOPS-242](https://raulstechtips.atlassian.net/browse/DEVSECOPS-242)
    - Update the PgBouncer image from `1.25.1` to `1.26.1` for upstream security fixes ([DEVSECOPS-242](https://raulstechtips.atlassian.net/browse/DEVSECOPS-242)).
    - Update the backup-retention image from `alpine/k8s:1.30.14` to `alpine/k8s:1.37.3` to address findings in the old image. The new kubectl version matches production Kubernetes 1.37; clusters outside the supported one-minor version range must override `backup.retentionJob.image`.

## [0.1.0] - 2026-11-08

[Unreleased]: https://github.com/raulstechtips/cnpg/compare/1.1.1...HEAD
[1.1.1]: https://github.com/raulstechtips/cnpg/compare/1.1.0...1.1.1
[1.1.0]: https://github.com/raulstechtips/cnpg/compare/1.0.2...1.1.0
[1.0.2]: https://github.com/raulstechtips/cnpg/compare/1.0.1...1.0.2
[1.0.1]: https://github.com/raulstechtips/cnpg/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/raulstechtips/cnpg/compare/0.1.0...1.0.0
[0.1.0]: https://github.com/raulstechtips/cnpg/releases/tag/0.1.0
