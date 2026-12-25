# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.
- Go: Move the k8s modules back to v0.37.4, as controller-runtime v0.25 and cluster-api v1.15 do not compile with v0.38.0.

### Changed

- Go: Update dependencies.

## [1.3.6] - 2026-05-22

### Fixed

- Extend `willUpgradeRollWorkers` to evaluate `KarpenterMachinePool` pools the same way as `AWSMachinePool`. Previously a populated Karpenter pool short-circuited the helper to `true`, so clusters mixing AWS and Karpenter pools (e.g. `peu01`) couldn't fire `Upgraded` even when the upgrade was a no-op for every pool's nodes. The helper now parses `spec.ec2NodeClass.amiSelectorTerms[].name` (same Flatcar lookup format as `AWSMachinePool.spec.awsLaunchTemplate.imageLookupFormat`) and applies the same kubelet + OS comparison. Any term with hard-set `id` or `alias`, or any unparseable term, falls back to conservative `true`. RBAC for `karpentermachinepools.infrastructure.cluster.x-k8s.io` is also added. Infrastructure CRD versions are now resolved through the client's REST mapper instead of being hard-coded, so a future bump (e.g. KarpenterMachinePool `v1alpha1` → `v1beta1`) won't silently break the helper.

## [1.3.5] - 2026-05-22

### Fixed

- Grant the controller's ServiceAccount RBAC to `get`/`list`/`watch` `awsmachinepools.infrastructure.cluster.x-k8s.io`. `willUpgradeRollWorkers` reads `AWSMachinePool.spec.awsLaunchTemplate.imageLookupFormat` (and `ami.id`) to decide whether worker nodes need to roll for the in-flight upgrade; without this permission the `Get` failed with a forbidden error and the helper fell back to the conservative `true`, defeating the no-op detection that v1.3.4 was meant to provide.

## [1.3.4] - 2026-05-22

### Fixed

- `willUpgradeRollWorkers` was returning conservative `true` even when worker pools were a true no-op: empty `KarpenterMachinePool`s triggered an unconditional non-AWS-infra early return, and the bootstrap-secret comparison always tripped because CAPI doesn't populate `Machine.Spec.Bootstrap.DataSecretName` on MachinePool-owned Machines. Non-AWS pools are now skipped when they have zero replicas (and only assumed-rolling when they actually have nodes), and the unreliable bootstrap-secret check is removed (in-flight rolls are already caught by the `clusterNotRollingOut` guard). The `giantswarm.io/upgrade-rolls-workers` annotation is now persisted only when the decision is `false`, so any previously-cached conservative `true` is recomputed on the next reconcile (self-healing).

## [1.3.3] - 2026-05-22

### Fixed

- Emit `Upgraded` for minor/major releases that don't actually roll workers (e.g. chart-only `aws-33.1.4 → aws-33.2.0`). At `Upgrading` time, compare each AWSMachinePool's launch-template `imageLookupFormat` (Flatcar + kubelet) and bootstrap-secret name against existing Machines/Nodes; store the decision in `giantswarm.io/upgrade-rolls-workers` and skip the worker creation-time gate at completion when `false`. Conservative fallback to `true` on any uncertainty.
- Keep `UpgradingWithNodeRoll` as the customer-facing event reason for any non-patch upgrade. The reason describes ALL nodes (control plane + workers) — CAPI begins minor/major upgrades by replacing a control-plane node, so promising "no node roll" would be wrong even when the worker pools are a no-op. The `giantswarm.io/upgrade-rolls-workers` annotation now only gates the worker completion check.

## [1.3.2] - 2026-05-15

### Fixed

- Prevent premature `Upgraded` event when two releases share the same Kubernetes version (e.g. OS image-only releases on Karpenter-managed pools). Worker node completion now additionally requires each node/Machine to have been (re)created after the upgrade start time, gated by a new `giantswarm.io/upgrade-start-time-source=emit` annotation so controller restarts can't permanently silence the event.

## [1.3.1] - 2026-05-08

### Fixed

- Emit `Upgraded` event for patch upgrades that don't roll the control plane. The CP node version check required at least one CP Machine created after `upgrade-start-time`, which never happens for `UpgradingWithoutNodeRoll` upgrades, so the event was never fired and downstream consumers (e.g. Slack `completionEmoji`) could not mark the upgrade complete.

## [1.3.0] - 2026-03-17

### Added

- Add `giantswarm.io/target-version` annotation to upgrade Kubernetes Events, allowing downstream consumers to group events by upgrade target.

## [1.2.7] - 2026-02-11

### Changed

- Remove `.podSecurityContext.runAsNonRoot` from `values.yaml` as the deployment is already setting this (and causes duplicate key error during deployment as Flux `HelmRelease`).

## [1.2.6] - 2026-02-10

### Fixed

- Fix CP version check: require that at least one CP Machine was created after the upgrade started before considering the control plane upgraded. Previously, the check passed when KCP hadn't started rolling yet because all old machines matched their own spec versions.

## [1.2.5] - 2026-02-10

### Fixed

- Fix CP version check to compare each Machine's own `Spec.Version` against its node's kubelet version instead of deriving a single expected version from the newest Machine, which failed when KCP hadn't created the new Machine yet.

## [1.2.4] - 2026-02-10

### Fixed

- Add workload cluster node version checks for Control Plane. The `UpgradedControlPlane` event could fire prematurely because CAPI's `controlPlaneUpToDate` condition lags behind actual node state. Now verifies kubelet versions on CP nodes before emitting the event.

## [1.2.3] - 2026-02-10

### Fixed

- Add workload cluster node version checks for MachineDeployments. Previously only CAPI conditions were used, which lag behind actual node upgrades, causing upgrade events to fire prematurely.

### Changed

- Migrate to App Build Suite (ABS) for Helm chart building.

## [1.2.2] - 2026-01-30

### Changed

- Build with up-to-date pipelines.

## [1.2.1] - 2026-01-22

### Fixed

- Fallback to `karpenter.sh/nodepool` label when checking MachinePool node versions if no nodes are found with the `giantswarm.io/machine-pool` label.
- Consider MachinePools with 0 nodes as ready for upgrade completion. This fixes upgrades getting stuck when Karpenter NodePools have no provisioned nodes (e.g., scale-to-zero, no workloads scheduled).
- Add pagination support when listing nodes for MachinePool version checks. Previously only the first 100 nodes were checked; now all nodes are retrieved using continue tokens.

## [1.2.0] - 2026-01-22

### Fixed

- Fixed patch upgrades never emitting completion event. The controller was waiting for the 30-second minimum duration but never re-reconciled because all CAPI conditions were already satisfied. Now requeues after the remaining time when only waiting for minimum duration.

### Changed

- Skip `UpgradedControlPlane` event for patch upgrades since control plane machines don't roll. Patch upgrades now emit only the start event (`UpgradingWithoutNodeRoll`) and completion event (`Upgraded`), providing a cleaner notification flow for customers.

### Added

- Store upgrade type (`patch`, `minor`, `major`) in cluster annotation `giantswarm.io/upgrade-type` for tracking during upgrade lifecycle.

## [1.1.0] - 2026-01-21

### Fixed

- Fixed missing notification when upgrade target changes mid-upgrade. Previously, if the release version label was changed while an upgrade was already in progress (e.g., changing target from 32.2.0 to 33.1.3 while upgrading from 31.0.0), no notification would be sent. Now emits a new "Upgrading" event with "(upgrade target updated)" in the message, and resets tracking so control plane completion is re-sent for the new target.

### Changed

- Changed upgrade event types to indicate whether nodes will be replaced based on semver comparison:
  - `UpgradingWithNodeRoll` for minor/major upgrades (nodes will be replaced)
  - `UpgradingWithoutNodeRoll` for patch upgrades (nodes unlikely to be replaced)
- Updated copyright year to 2026.

## [1.0.7] - 2026-01-20

### Fixed

- Fixed duplicate "Control plane upgrade completed" events being sent at the same time as upgrade completion. The `EmittedEventsAnnotation` was being deleted when the upgrade completed, allowing concurrent reconciles to re-send the control plane event.
- Added atomic claim-and-emit pattern for event emission to prevent race conditions where multiple concurrent reconciles could send the same event before either updates the annotation.

## [1.0.6] - 2026-01-17

### Fixed

- **Critical**: Fixed externally-managed MachinePools (Cluster Autoscaler, Karpenter, etc.) being skipped entirely from workload cluster node version checks. Previously, MachinePools with `cluster.x-k8s.io/replicas-managed-by: external-autoscaler` annotation were completely skipped, causing premature upgrade completion events. Now performs workload cluster node version verification for ALL MachinePools (including externally-managed ones), while skipping only the unreliable CAPI status checks for externally-managed pools.

## [1.0.5] - 2026-01-17

### Fixed

- **Critical**: Fixed fallback when workload cluster connection fails for MachinePools. Previously, if the controller couldn't connect to the workload cluster to verify node versions, it would fall back to trusting `upToDateReplicas` which has the same problem as CAPI conditions. Now marks the MachinePool as not ready when workload cluster is inaccessible.
- **Critical**: Fixed empty node list returning "all nodes ready". If no nodes are found with the MachinePool label selector (due to label mismatch, RBAC issues, or nodes not yet provisioned), the controller now conservatively marks the MachinePool as not ready instead of incorrectly reporting success.
- Added extensive logging for workload cluster node version checks to help diagnose issues.

## [1.0.4] - 2026-01-17

### Fixed

- **Critical**: Fixed premature upgrade completion events for MachinePools. CAPI conditions (`WorkerMachinesUpToDate`) can report `True` based on ASG/Launch Template state while actual nodes in the workload cluster are still being replaced. Now ALWAYS verifies actual workload cluster node versions instead of trusting CAPI conditions.

## [1.0.3] - 2026-01-17

### Fixed

- Fixed new cluster creation triggering false "Upgrading" events with empty "from version". Now only sends upgrade events when there is a valid previous version.
- Fixed duplicate completion events being sent by concurrent reconciles. Now tracks "Upgraded" event in annotations to prevent race conditions.
- Fixed potential duplicate "Upgrading" events from concurrent reconciles by refetching cluster state before sending event.

## [1.0.2] - 2026-01-16

### Fixed

- Fixed race condition where upgrade completion events were sent immediately after upgrade started, before CAPI had time to update conditions. Added minimum upgrade duration check (30 seconds) and new `giantswarm.io/upgrade-start-time` annotation to track actual upgrade start time.
- Handle missing `giantswarm.io/upgrade-start-time` annotation for existing upgrades (started before this fix was deployed or after controller restart) by falling back to `lastKnownTransitionTime` or setting it to current time.

## [1.0.1] - 2026-01-16

### Fixed

- Fixed MachinePools always being reported as "not ready" in CAPI v1beta2 because `Available`/`Ready` conditions are no longer in `status.conditions` (moved to `status.deprecated.v1beta1.conditions`). Now uses `status.phase` for MachinePool readiness checks.
- Fixed clusters getting stuck in "upgrading" state forever because `timeProgressed` check required the `AvailableCondition.lastTransitionTime` to change, but clusters often stay Available throughout upgrades. Replaced with `RollingOut: False` condition check.
- Fixed upgrade completion detection by using Cluster-level v1beta2 conditions (`WorkerMachinesReady`, `WorkerMachinesUpToDate`) as primary source instead of checking individual MachinePool conditions.
- Skip Karpenter-managed MachinePools (annotation: `cluster.x-k8s.io/replicas-managed-by: external-autoscaler`) in individual resource checks since they are externally managed; rely on Cluster-level conditions for these pools.

## [1.0.0] - 2026-01-16

### Changed

- Switched to using `Available` condition for Cluster status checks instead of deprecated `Ready` condition, aligning with CAPI v1beta2.
- Updated worker node readiness checks to use v1beta2 `Available` condition with fallback to v1beta1 `Ready` condition for backward compatibility.
- Simplified MachineDeployment version checking by leveraging v1beta2 `MachinesUpToDate` condition instead of manually traversing Machine ownership chains.
- **Kept workload cluster node version checking as primary verification method for MachinePools** (including Karpenter-managed nodes), as v1beta1 MachinePools lack `upToDateReplicas` field and Karpenter provisions nodes independently. Falls back to v1beta2 `upToDateReplicas` status field only when workload cluster is inaccessible AND field is available.

### Fixed

- Fixed upgrade event detection with v1beta2 to send "Upgrading" events when release version changes, regardless of `RollingOutCondition` state. The `RollingOutCondition` may not be set immediately or consistently by all infrastructure/control plane providers during version upgrades.
- Fixed `last-known-cluster-upgrade-version` annotation not being updated when upgrade completes, which would cause incorrect version comparison on subsequent upgrades.
- Fixed control plane upgrade event firing too early by adding check for `ControlPlaneMachinesUpToDateCondition`. Event now waits for all control plane machines to be upgraded and up-to-date.
- Fixed worker node readiness check using deprecated v1beta1 `Ready` condition instead of v1beta2 `Available` condition for MachineDeployments and MachinePools, causing false "not ready" detection.
- Fixed MachinePool version checking to be conservative when workload cluster is inaccessible and `upToDateReplicas` field is not available (v1beta1), preventing false "ready" reports during upgrades.

## [0.8.0] - 2025-11-20

### Added

- Add duration time when cluster upgrade is finished.

## [0.7.0] - 2025-07-19

### Added

- Intermediate upgrade progress event `UpgradedControlPlane` when control plane upgrade completes during cluster upgrades.
- Event deduplication using `giantswarm.io/emitted-upgrade-events` annotation to prevent repeated notifications.

### Fixed

- Fixed version comparison logic that was comparing incompatible version formats (release version "31.0.0" vs Kubernetes version "v1.31.9"). Now correctly compares release version labels to determine if MachineDeployments and MachinePools match the cluster version.
- Fixed upgrade state being lost when timestamp annotation was missing. Now properly preserves upgrade state and sets timestamp when upgrade begins.
- Fixed race condition where control plane and final upgrade events could fire simultaneously on controller restart.

## [0.6.0] - 2025-07-18

### Added

- Enhanced MachinePool version checking by connecting to workload clusters to inspect individual node versions.
- Direct node version validation for MachinePools using `giantswarm.io/machine-pool` labels and workload cluster connectivity.
- Improved MachineDeployment version checking with individual Machine resource validation through ownership chain traversal.
- Graceful fallback to basic status checking when workload cluster access fails.
- Vertical Pod Autoscaler (VPA) support for automatic resource scaling based on cluster count and workload (enabled by default).
- Memory usage optimizations for handling multiple clusters simultaneously.

### Fixed

- Corrected version matching logic for pinned MachinePools and MachineDeployments that have explicit `spec.template.spec.version` set to allow control plane upgrades while keeping worker nodes at specific versions.

## [0.5.3] - 2025-07-18

### Fixed

- Fixed MachinePools rollout completion check to verify replica counts match exactly and all referenced nodes are running the expected Kubernetes version.
- Improved upgrade completion logic to ignore nodes in SchedulingDisabled state that are being drained and terminated.
- Added support for staged upgrades where MachinePools may be intentionally pinned to older versions than the cluster target version.

## [0.5.2] - 2025-07-15

### Fixed

- Ensured cluster upgrade completion is only reported when all worker nodes are fully updated and ready.

## [0.5.1] - 2025-07-08

### Fixed

- RBAC permissions for `MachinePools` and `MachineDeployments`.

## [0.5.0] - 2025-07-03

### Added

- Support for both `MachineDeployments` and `MachinePools` worker node tracking.
- Added logging for upgrade progress monitoring.

### Fixed

- Annotation update conflicts causing "object has been modified" errors.
- Premature "Upgraded" events when only control plane was ready - now waits for all worker nodes.

## [0.4.0] - 2025-06-24

### Changed 

- Disable logger development mode to avoid panicking, use zap as logger.
- Go: Update dependencies.
- Fix linting issues.

## [0.3.0] - 2024-08-21

### Added 

- Set new annotations `giantswarm.io/cluster-upgrading` on Cluster CR.

### Fixed

- Ignore updating ready condition timestamps like `ClusterReconcilerNormalFailed` which would send Upgrade events.

## [0.2.0] - 2024-08-16

### Added

- Set new annotations `giantswarm.io/last-known-cluster-upgrade-timestamp` and `giantswarm.io/last-known-cluster-upgrade-version` on Cluster CR.

## [0.1.6] - 2024-08-14

### Fixed

- Events RBAC.

## [0.1.5] - 2024-08-13

### Fixed

- Transition timestamp.

## [0.1.4] - 2024-08-13

### Fixed

- PSP RBAC.

## [0.1.3] - 2024-08-13

### Fixed

- Added `events.k8s.io` as apiGroup in RBAC.

## [0.1.2] - 2024-08-13

## [0.1.1] - 2024-08-13

## [0.1.0] - 2024-08-13

[Unreleased]: https://github.com/giantswarm/cluster-api-events/compare/v1.3.6...HEAD
[1.3.6]: https://github.com/giantswarm/cluster-api-events/compare/v1.3.5...v1.3.6
[1.3.5]: https://github.com/giantswarm/cluster-api-events/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/giantswarm/cluster-api-events/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/giantswarm/cluster-api-events/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/giantswarm/cluster-api-events/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/giantswarm/cluster-api-events/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/giantswarm/cluster-api-events/compare/v1.2.7...v1.3.0
[1.2.7]: https://github.com/giantswarm/cluster-api-events/compare/v1.2.6...v1.2.7
[1.2.6]: https://github.com/giantswarm/cluster-api-events/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/giantswarm/cluster-api-events/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/giantswarm/cluster-api-events/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/giantswarm/cluster-api-events/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/giantswarm/cluster-api-events/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/giantswarm/cluster-api-events/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/giantswarm/cluster-api-events/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/giantswarm/cluster-api-events/compare/v1.0.7...v1.1.0
[1.0.7]: https://github.com/giantswarm/cluster-api-events/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/giantswarm/cluster-api-events/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/giantswarm/cluster-api-events/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/giantswarm/cluster-api-events/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/giantswarm/cluster-api-events/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/giantswarm/cluster-api-events/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/giantswarm/cluster-api-events/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/giantswarm/cluster-api-events/compare/v0.8.0...v1.0.0
[0.8.0]: https://github.com/giantswarm/cluster-api-events/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/giantswarm/cluster-api-events/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/giantswarm/cluster-api-events/compare/v0.5.3...v0.6.0
[0.5.3]: https://github.com/giantswarm/cluster-api-events/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/giantswarm/cluster-api-events/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/giantswarm/cluster-api-events/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/giantswarm/cluster-api-events/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/cluster-api-events/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/giantswarm/cluster-api-events/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/cluster-api-events/compare/v0.1.6...v0.2.0
[0.1.6]: https://github.com/giantswarm/cluster-api-events/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/giantswarm/cluster-api-events/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/giantswarm/cluster-api-events/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/giantswarm/cluster-api-events/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/giantswarm/cluster-api-events/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/giantswarm/cluster-api-events/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/cluster-api-events/releases/tag/v0.1.0
