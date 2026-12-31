# Alert Reference

A catalog of alert rule definitions in this repository for quick reference.

**Last reviewed:** 2026-12-31

This reflects the current repository configuration, not necessarily the live cluster; changes take effect after they are committed and synced by Argo CD. The Helm inventory comes from `prometheus-rules.yaml` (chart version 90.0.0); enabled/disabled status comes from `apps/infrastructure/kube-prometheus-stack/values.yaml`. User-defined rules are read only from the resources in `apps/infrastructure/prometheus-rules/kustomization.yaml`.

**Inventory totals:** 155 Helm alert definitions (142 enabled, 13 disabled) and 48 user-defined alert definitions. Recording rules are not included. Repeated alert names are separate definitions when they have different thresholds or severities.

Helm disable overrides affect chart-managed rules only. Custom rules are independently defined in their own manifests, including external node-exporter variants that may reuse Helm alert names.

## Helm-provided alerts

The inventory below includes every alert definition in the chart snapshot. `Disabled` means its alert name is set to `true` under `defaultRules.disabled`; all others are enabled by the current values.

### `kube-prometheus-stack-alertmanager.rules` — `alertmanager.rules`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `AlertmanagerFailedReload` | Enabled | critical | 10m | Reloading an Alertmanager configuration has failed. |
| `AlertmanagerMembersInconsistent` | Disabled | critical | 15m | A member of an Alertmanager cluster has not found all other cluster members. |
| `AlertmanagerFailedToSendAlerts` | Enabled | warning | 5m | An Alertmanager instance failed to send notifications. |
| `AlertmanagerClusterFailedToSendAlerts` | Enabled | critical | 5m | All Alertmanager instances in a cluster failed to send notifications to a critical integration. |
| `AlertmanagerClusterFailedToSendAlerts` | Enabled | warning | 5m | All Alertmanager instances in a cluster failed to send notifications to a non-critical integration. |
| `AlertmanagerConfigInconsistent` | Disabled | critical | 20m | Alertmanager instances within the same cluster have different configurations. |
| `AlertmanagerClusterDown` | Enabled | critical | 5m | Half or more of the Alertmanager instances within the same cluster are down. |
| `AlertmanagerClusterCrashlooping` | Enabled | critical | 5m | Half or more of the Alertmanager instances within the same cluster are crashlooping. |
| `AlertmanagerClusterFailedPeers` | Disabled | warning | 15m | An Alertmanager instance has failed peers in the cluster. |

### `kube-prometheus-stack-config-reloaders` — `config-reloaders`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `ConfigReloaderSidecarErrors` | Enabled | warning | 10m | config-reloader sidecar has not had a successful reload for 10m |

### `kube-prometheus-stack-etcd` — `etcd`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `etcdMembersDown` | Enabled | warning | 20m | etcd cluster members are down. |
| `etcdInsufficientMembers` | Enabled | critical | 3m | etcd cluster has insufficient number of members. |
| `etcdNoLeader` | Enabled | critical | 1m | etcd cluster has no leader. |
| `etcdHighNumberOfLeaderChanges` | Enabled | warning | 5m | etcd cluster has high number of leader changes. |
| `etcdHighNumberOfFailedGRPCRequests` | Enabled | warning | 10m | etcd cluster has high number of failed grpc requests. |
| `etcdHighNumberOfFailedGRPCRequests` | Enabled | critical | 5m | etcd cluster has high number of failed grpc requests. |
| `etcdGRPCRequestsSlow` | Enabled | critical | 10m | etcd grpc requests are slow |
| `etcdMemberCommunicationSlow` | Enabled | warning | 10m | etcd cluster member communication is slow. |
| `etcdHighNumberOfFailedProposals` | Enabled | warning | 15m | etcd cluster has high number of proposal failures. |
| `etcdHighFsyncDurations` | Enabled | warning | 10m | etcd cluster 99th percentile fsync durations are too high. |
| `etcdHighFsyncDurations` | Enabled | critical | 10m | etcd cluster 99th percentile fsync durations are too high. |
| `etcdHighCommitDurations` | Enabled | warning | 10m | etcd cluster 99th percentile commit durations are too high. |
| `etcdDatabaseQuotaLowSpace` | Enabled | critical | 10m | etcd cluster database is running full. |
| `etcdExcessiveDatabaseGrowth` | Enabled | warning | 10m | etcd cluster database growing very fast. |
| `etcdDatabaseHighFragmentationRatio` | Enabled | warning | 10m | etcd database size in use is less than 50% of the actual allocated storage. |

### `kube-prometheus-stack-general.rules` — `general.rules`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `TargetDown` | Enabled | warning | 10m | One or more targets are unreachable. |
| `Watchdog` | Enabled | none | — | An alert that should always be firing to certify that Alertmanager is working properly. |
| `InfoInhibitor` | Disabled | none | — | Replaced by scope-aware Alertmanager inhibition. |

### `kube-prometheus-stack-kube-apiserver-slos` — `kube-apiserver-slos`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubeAPIErrorBudgetBurn` | Enabled | critical | 2m | The Kube API server is burning too much error budget. |
| `KubeAPIErrorBudgetBurn` | Enabled | critical | 15m | The Kube API server is burning too much error budget. |
| `KubeAPIErrorBudgetBurn` | Enabled | warning | 1h | The Kube API server is burning too much error budget. |
| `KubeAPIErrorBudgetBurn` | Enabled | warning | 3h | The Kube API server is burning too much error budget. |

### `kube-prometheus-stack-kube-state-metrics` — `kube-state-metrics`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubeStateMetricsListErrors` | Enabled | critical | 15m | kube-state-metrics is experiencing errors in list operations. |
| `KubeStateMetricsWatchErrors` | Enabled | critical | 15m | kube-state-metrics is experiencing errors in watch operations. |
| `KubeStateMetricsShardingMismatch` | Enabled | critical | 15m | kube-state-metrics sharding is misconfigured. |
| `KubeStateMetricsShardsMissing` | Enabled | critical | 15m | kube-state-metrics shards are missing. |

### `kube-prometheus-stack-kubernetes-apps` — `kubernetes-apps`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubePodCrashLooping` | Enabled | warning | 15m | Pod is crash looping. |
| `KubePodNotReady` | Enabled | warning | 15m | Pod has been in a non-ready state for more than 15 minutes. |
| `KubeDeploymentGenerationMismatch` | Enabled | warning | 15m | Deployment generation mismatch due to possible roll-back |
| `KubeDeploymentReplicasMismatch` | Enabled | warning | 15m | Deployment has not matched the expected number of replicas. |
| `KubeDeploymentRolloutStuck` | Enabled | warning | 15m | Deployment rollout is not progressing. |
| `KubeStatefulSetReplicasMismatch` | Enabled | warning | 15m | StatefulSet has not matched the expected number of replicas. |
| `KubeStatefulSetGenerationMismatch` | Enabled | warning | 15m | StatefulSet generation mismatch due to possible roll-back |
| `KubeStatefulSetUpdateNotRolledOut` | Enabled | warning | 15m | StatefulSet update has not been rolled out. |
| `KubeDaemonSetRolloutStuck` | Enabled | warning | 15m | DaemonSet rollout is stuck. |
| `KubeContainerWaiting` | Enabled | warning | 1h | Pod container waiting longer than 1 hour |
| `KubeDaemonSetNotScheduled` | Enabled | warning | 10m | DaemonSet pods are not scheduled. |
| `KubeDaemonSetMisScheduled` | Enabled | warning | 15m | DaemonSet pods are misscheduled. |
| `KubeJobNotCompleted` | Enabled | warning | — | Job did not complete in time |
| `KubeJobFailed` | Enabled | warning | 15m | Job failed to complete. |
| `KubeHpaReplicasMismatch` | Enabled | warning | 15m | HPA has not matched desired number of replicas. |
| `KubeHpaMaxedOut` | Enabled | warning | 15m | HPA is running at max replicas |
| `KubePdbNotEnoughHealthyPods` | Enabled | warning | 15m | PDB does not have enough healthy pods. |

### `kube-prometheus-stack-kubernetes-resources` — `kubernetes-resources`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubeCPUOvercommit` | Enabled | warning | 10m | Cluster has overcommitted CPU resource requests. |
| `KubeMemoryOvercommit` | Enabled | warning | 10m | Cluster has overcommitted memory resource requests. |
| `KubeCPUQuotaOvercommit` | Enabled | warning | 5m | Cluster has overcommitted CPU resource requests. |
| `KubeMemoryQuotaOvercommit` | Enabled | warning | 5m | Cluster has overcommitted memory resource requests. |
| `KubeQuotaAlmostFull` | Enabled | info | 15m | Namespace quota is going to be full. |
| `KubeQuotaFullyUsed` | Enabled | info | 15m | Namespace quota is fully used. |
| `KubeQuotaExceeded` | Enabled | warning | 15m | Namespace quota has exceeded the limits. |
| `CPUThrottlingHigh` | Enabled | info | 15m | Processes experience elevated CPU throttling. |

### `kube-prometheus-stack-kubernetes-storage` — `kubernetes-storage`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubePersistentVolumeFillingUp` | Enabled | critical | 1m | PersistentVolume is filling up. |
| `KubePersistentVolumeFillingUp` | Enabled | warning | 1h | PersistentVolume is filling up. |
| `KubePersistentVolumeInodesFillingUp` | Enabled | critical | 1m | PersistentVolumeInodes are filling up. |
| `KubePersistentVolumeInodesFillingUp` | Enabled | warning | 1h | PersistentVolumeInodes are filling up. |
| `KubePersistentVolumeErrors` | Enabled | critical | 5m | PersistentVolume is having issues with provisioning. |

### `kube-prometheus-stack-kubernetes-system` — `kubernetes-system`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubeVersionMismatch` | Enabled | warning | 15m | Different semantic versions of Kubernetes components running. |
| `KubeClientErrors` | Enabled | warning | 15m | Kubernetes API server client is experiencing errors. |

### `kube-prometheus-stack-kubernetes-system-apiserver` — `kubernetes-system-apiserver`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubeClientCertificateExpiration` | Enabled | warning | 5m | Client certificate is about to expire. |
| `KubeClientCertificateExpiration` | Enabled | critical | 5m | Client certificate is about to expire. |
| `KubeAggregatedAPIErrors` | Enabled | warning | 10m | Kubernetes aggregated API has reported errors. |
| `KubeAggregatedAPIDown` | Enabled | warning | 5m | Kubernetes aggregated API is down. |
| `KubeAPIDown` | Enabled | critical | 15m | Target disappeared from Prometheus target discovery. |
| `KubeAPIInstanceUnreachable` | Enabled | warning | 15m | KubeAPI instance is unreachable. |
| `KubeAPITerminatedRequests` | Enabled | warning | 5m | The kubernetes apiserver has terminated {{ $value \| humanizePercentage }} of its incoming requests. |

### `kube-prometheus-stack-kubernetes-system-controller-manager` — `kubernetes-system-controller-manager`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubeControllerManagerDown` | Enabled | critical | 15m | Target disappeared from Prometheus target discovery. |
| `KubeControllerManagerInstanceUnreachable` | Enabled | warning | 15m | KubeControllerManager instance is unreachable. |

### `kube-prometheus-stack-kubernetes-system-kube-proxy` — `kubernetes-system-kube-proxy`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubeProxyDown` | Enabled | critical | 15m | Target disappeared from Prometheus target discovery. |
| `KubeProxyInstanceUnreachable` | Enabled | warning | 15m | KubeProxy instance is unreachable. |

### `kube-prometheus-stack-kubernetes-system-kubelet` — `kubernetes-system-kubelet`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubeNodeNotReady` | Enabled | warning | 15m | Node is not ready. |
| `KubeNodePressure` | Enabled | info | 10m | Node has as active Condition. |
| `KubeNodeUnreachable` | Enabled | warning | 15m | Node is unreachable. |
| `KubeletTooManyPods` | Enabled | info | 15m | Kubelet is running at capacity. |
| `KubeNodeReadinessFlapping` | Enabled | warning | 15m | Node readiness status is flapping. |
| `KubeNodeEviction` | Enabled | info | 0s | Node is evicting pods. |
| `KubeletPlegDurationHigh` | Enabled | warning | 5m | Kubelet Pod Lifecycle Event Generator is taking too long to relist. |
| `KubeletPodStartUpLatencyHigh` | Enabled | warning | 15m | Kubelet Pod startup latency is too high. |
| `KubeletClientCertificateExpiration` | Enabled | warning | — | Kubelet client certificate is about to expire. |
| `KubeletClientCertificateExpiration` | Enabled | critical | — | Kubelet client certificate is about to expire. |
| `KubeletServerCertificateExpiration` | Enabled | warning | — | Kubelet server certificate is about to expire. |
| `KubeletServerCertificateExpiration` | Enabled | critical | — | Kubelet server certificate is about to expire. |
| `KubeletClientCertificateRenewalErrors` | Enabled | warning | 15m | Kubelet has failed to renew its client certificate. |
| `KubeletServerCertificateRenewalErrors` | Enabled | warning | 15m | Kubelet has failed to renew its server certificate. |
| `KubeletInstanceUnreachable` | Enabled | warning | 15m | Kubelet instance is unreachable. |
| `KubeletDown` | Enabled | critical | 15m | Target disappeared from Prometheus target discovery. |

### `kube-prometheus-stack-kubernetes-system-scheduler` — `kubernetes-system-scheduler`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `KubeSchedulerDown` | Enabled | critical | 15m | Target disappeared from Prometheus target discovery. |
| `KubeSchedulerInstanceUnreachable` | Enabled | warning | 15m | KubeScheduler instance is unreachable. |

### `kube-prometheus-stack-node-exporter` — `node-exporter`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `NodeFilesystemSpaceFillingUp` | Enabled | warning | 1h | Filesystem is predicted to run out of space within the next 24 hours. |
| `NodeFilesystemSpaceFillingUp` | Enabled | critical | 1h | Filesystem is predicted to run out of space within the next 4 hours. |
| `NodeFilesystemAlmostOutOfSpace` | Enabled | warning | 30m | Filesystem has less than 5% space left. |
| `NodeFilesystemAlmostOutOfSpace` | Enabled | critical | 30m | Filesystem has less than 3% space left. |
| `NodeFilesystemFilesFillingUp` | Enabled | warning | 1h | Filesystem is predicted to run out of inodes within the next 24 hours. |
| `NodeFilesystemFilesFillingUp` | Enabled | critical | 1h | Filesystem is predicted to run out of inodes within the next 4 hours. |
| `NodeFilesystemAlmostOutOfFiles` | Enabled | warning | 1h | Filesystem has less than 5% inodes left. |
| `NodeFilesystemAlmostOutOfFiles` | Enabled | critical | 1h | Filesystem has less than 3% inodes left. |
| `NodeNetworkReceiveErrs` | Enabled | warning | 1h | Network interface is reporting many receive errors. |
| `NodeNetworkTransmitErrs` | Enabled | warning | 1h | Network interface is reporting many transmit errors. |
| `NodeHighNumberConntrackEntriesUsed` | Enabled | warning | — | Number of conntrack are getting close to the limit. |
| `NodeTextFileCollectorScrapeError` | Enabled | warning | — | Node Exporter text file collector failed to scrape. |
| `NodeClockSkewDetected` | Enabled | warning | 10m | Clock skew detected. |
| `NodeClockNotSynchronising` | Enabled | warning | 10m | Clock not synchronising. |
| `NodeRAIDDegraded` | Disabled | critical | 15m | RAID Array is degraded. |
| `NodeRAIDDiskFailure` | Disabled | warning | — | Failed device in RAID array. |
| `NodeFileDescriptorLimit` | Enabled | warning | 15m | Kernel is predicted to exhaust file descriptors limit soon. |
| `NodeFileDescriptorLimit` | Enabled | critical | 15m | Kernel is predicted to exhaust file descriptors limit soon. |
| `NodeCPUHighUsage` | Disabled | info | 15m | High CPU usage. |
| `NodeSystemSaturation` | Enabled | warning | 15m | System saturated, load per core is very high. |
| `NodeMemoryMajorPagesFaults` | Enabled | warning | 15m | Memory major page faults are occurring at very high rate. |
| `NodeMemoryHighUtilization` | Enabled | warning | 15m | Host is running out of memory. |
| `NodeDiskIOSaturation` | Enabled | warning | 30m | Disk IO queue is high. |
| `NodeSystemdServiceFailed` | Disabled | warning | 5m | Systemd service has entered failed state. |
| `NodeSystemdServiceCrashlooping` | Disabled | warning | 15m | Systemd service keeps restaring, possibly crash looping. |
| `NodeBondingDegraded` | Disabled | warning | 5m | Bonding interface is degraded. |

### `kube-prometheus-stack-node-network` — `node-network`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `NodeNetworkInterfaceFlapping` | Enabled | warning | 2m | Network interface is often changing its status |

### `kube-prometheus-stack-prometheus` — `prometheus`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `PrometheusBadConfig` | Enabled | critical | 10m | Failed Prometheus configuration reload. |
| `PrometheusSDRefreshFailure` | Enabled | warning | 20m | Failed Prometheus SD refresh. |
| `PrometheusKubernetesListWatchFailures` | Enabled | warning | 15m | Requests in Kubernetes SD are failing. |
| `PrometheusNotificationQueueRunningFull` | Enabled | warning | 15m | Prometheus alert notification queue predicted to run full in less than 30m. |
| `PrometheusErrorSendingAlertsToSomeAlertmanagers` | Enabled | warning | 15m | More than 1% of alerts sent by Prometheus to a specific Alertmanager were affected by errors. |
| `PrometheusNotConnectedToAlertmanagers` | Enabled | warning | 10m | Prometheus is not connected to any Alertmanagers. |
| `PrometheusTSDBReloadsFailing` | Enabled | warning | 4h | Prometheus has issues reloading blocks from disk. |
| `PrometheusTSDBCompactionsFailing` | Enabled | warning | 4h | Prometheus has issues compacting blocks. |
| `PrometheusNotIngestingSamples` | Enabled | warning | 10m | Prometheus is not ingesting samples. |
| `PrometheusDuplicateTimestamps` | Enabled | warning | 10m | Prometheus is dropping samples with duplicate timestamps. |
| `PrometheusOutOfOrderTimestamps` | Enabled | warning | 10m | Prometheus drops samples with out-of-order timestamps. |
| `PrometheusRemoteStorageFailures` | Disabled | critical | 15m | Prometheus fails to send samples to remote storage. |
| `PrometheusRemoteWriteBehind` | Disabled | critical | 15m | Prometheus remote write is behind. |
| `PrometheusRemoteWriteDesiredShards` | Disabled | warning | 15m | Prometheus remote write desired shards calculation wants to run more than configured max shards. |
| `PrometheusRuleFailures` | Enabled | critical | 15m | Prometheus is failing rule evaluations. |
| `PrometheusMissingRuleEvaluations` | Enabled | warning | 15m | Prometheus is missing rule evaluations due to slow rule group evaluation. |
| `PrometheusTargetLimitHit` | Enabled | warning | 15m | Prometheus has dropped targets because some scrape configs have exceeded the targets limit. |
| `PrometheusLabelLimitHit` | Enabled | warning | 15m | Prometheus has dropped targets because some scrape configs have exceeded the labels limit. |
| `PrometheusScrapeBodySizeLimitHit` | Enabled | warning | 15m | Prometheus has dropped some targets that exceeded body size limit. |
| `PrometheusScrapeSampleLimitHit` | Enabled | warning | 15m | Prometheus has failed scrapes that have exceeded the configured sample limit. |
| `PrometheusTargetSyncFailure` | Enabled | critical | 5m | Prometheus has failed to sync targets. |
| `PrometheusHighQueryLoad` | Enabled | warning | 15m | Prometheus is reaching its maximum capacity serving concurrent requests. |
| `PrometheusErrorSendingAlertsToAnyAlertmanager` | Enabled | critical | 15m | Prometheus encounters more than 3% errors sending alerts to any Alertmanager. |

### `kube-prometheus-stack-prometheus-operator` — `prometheus-operator`

| Alert | State | Severity | For | Summary |
| --- | --- | --- | --- | --- |
| `PrometheusOperatorListErrors` | Enabled | warning | 15m | Errors while performing list operations in controller. |
| `PrometheusOperatorWatchErrors` | Enabled | warning | 15m | Errors while performing watch operations in controller. |
| `PrometheusOperatorSyncFailed` | Enabled | warning | 10m | Last controller reconciliation failed |
| `PrometheusOperatorReconcileErrors` | Enabled | warning | 10m | Errors while reconciling objects. |
| `PrometheusOperatorStatusUpdateErrors` | Enabled | warning | 10m | Errors while updating objects status. |
| `PrometheusOperatorNodeLookupErrors` | Enabled | warning | 10m | Errors while reconciling Prometheus. |
| `PrometheusOperatorNotReady` | Enabled | warning | 5m | Prometheus operator not ready |
| `PrometheusOperatorRejectedResources` | Enabled | warning | 5m | Resources rejected by Prometheus operator |

## Helm alerts disabled by current values

These overrides are in `apps/infrastructure/kube-prometheus-stack/values.yaml`.

| Alert names | Reason |
| --- | --- |
| `AlertmanagerMembersInconsistent`, `AlertmanagerConfigInconsistent`, `AlertmanagerClusterFailedPeers` | Alertmanager is configured as a single replica, so peer membership, peer health, and cross-replica configuration consistency alerts have no useful peer to check. Re-enable if Alertmanager becomes multi-replica. |
| `PrometheusRemoteStorageFailures`, `PrometheusRemoteWriteBehind`, `PrometheusRemoteWriteDesiredShards` | Prometheus has no `remoteWrite` targets. Re-enable if remote write is configured. |
| `InfoInhibitor` | Replaced by Alertmanager inhibition scoped by namespace, then node, then instance, so unnamespaced Kubernetes and external-node alerts do not share one empty-namespace scope. |
| `NodeCPUHighUsage` | Informational and likely to create noise; `NodeSystemSaturation` remains as the actionable host-load warning. |
| `NodeRAIDDegraded`, `NodeRAIDDiskFailure`, `NodeSystemdServiceFailed`, `NodeSystemdServiceCrashlooping`, `NodeBondingDegraded` | The required RAID, systemd-unit, or bonding metrics were absent on the checked Kubernetes node exporters (and checked external exporters). Re-enable if those collectors/features are added. |

## User-defined alerts

These rules come from the resources included in `apps/infrastructure/prometheus-rules/kustomization.yaml` and are independent of Helm's `defaultRules.disabled` map.

### `apps/infrastructure/prometheus-rules/availability.yaml` — `availability`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `BlackboxProbeFailure` | critical | 2m | Blackbox probe failed — Probe {{ $labels.instance }} (job: {{ $labels.job }}) has been failing for more than 2 minutes. |

### `apps/infrastructure/prometheus-rules/elasticsearch.yaml` — `elasticsearch-cluster-health`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `ElasticsearchClusterRed` | critical | 5m | Elasticsearch cluster is red — Cluster {{ $labels.cluster }} is red; one or more primary shards may be unavailable. |
| `ElasticsearchDataDiskAlmostOutOfSpace` | warning | 5m | Elasticsearch data disk has low free space — Data path {{ $labels.path }} on {{ $labels.host }} has {{ $value \| humanizePercentage }} free, near the low watermark. |
| `ElasticsearchDataDiskAlmostOutOfSpace` | critical | 5m | Elasticsearch data disk has critically low free space — Data path {{ $labels.path }} on {{ $labels.host }} has {{ $value \| humanizePercentage }} free, near the high watermark; Elasticsearch may soon apply a flood-stage write block. |

### `apps/infrastructure/prometheus-rules/external-node.yaml` — `external-node-health`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `NodeFilesystemSpaceFillingUp` | warning | 1h | Filesystem is predicted to run out of space within 24 hours — Filesystem {{ $labels.mountpoint }} ({{ $labels.device }}) on {{ $labels.instance }} is predicted to run out of space within 24 hours. |
| `NodeFilesystemSpaceFillingUp` | critical | 1h | Filesystem is predicted to run out of space within 4 hours — Filesystem {{ $labels.mountpoint }} ({{ $labels.device }}) on {{ $labels.instance }} is predicted to run out of space within 4 hours. |
| `NodeFilesystemAlmostOutOfSpace` | warning | 30m | Filesystem has less than 5% space left — Filesystem {{ $labels.mountpoint }} ({{ $labels.device }}) on {{ $labels.instance }} has less than 5% space left. |
| `NodeFilesystemAlmostOutOfSpace` | critical | 30m | Filesystem has less than 3% space left — Filesystem {{ $labels.mountpoint }} ({{ $labels.device }}) on {{ $labels.instance }} has less than 3% space left. |
| `NodeFilesystemFilesFillingUp` | warning | 1h | Filesystem is predicted to run out of inodes within 24 hours — Filesystem {{ $labels.mountpoint }} ({{ $labels.device }}) on {{ $labels.instance }} is predicted to run out of inodes within 24 hours. |
| `NodeFilesystemFilesFillingUp` | critical | 1h | Filesystem is predicted to run out of inodes within 4 hours — Filesystem {{ $labels.mountpoint }} ({{ $labels.device }}) on {{ $labels.instance }} is predicted to run out of inodes within 4 hours. |
| `NodeFilesystemAlmostOutOfFiles` | warning | 1h | Filesystem has less than 5% inodes left — Filesystem {{ $labels.mountpoint }} ({{ $labels.device }}) on {{ $labels.instance }} has less than 5% inodes left. |
| `NodeFilesystemAlmostOutOfFiles` | critical | 1h | Filesystem has less than 3% inodes left — Filesystem {{ $labels.mountpoint }} ({{ $labels.device }}) on {{ $labels.instance }} has less than 3% inodes left. |
| `NodeNetworkReceiveErrs` | warning | 1h | Network interface is reporting many receive errors — {{ $labels.instance }} interface {{ $labels.device }} has a receive-error rate above 1% for over an hour. |
| `NodeNetworkTransmitErrs` | warning | 1h | Network interface is reporting many transmit errors — {{ $labels.instance }} interface {{ $labels.device }} has a transmit-error rate above 1% for over an hour. |
| `NodeHighNumberConntrackEntriesUsed` | warning | — | Conntrack table is nearing capacity — {{ $labels.instance }} is using {{ $value \| humanizePercentage }} of its conntrack entries. |
| `NodeTextFileCollectorScrapeError` | warning | — | Node Exporter text-file collector failed to scrape — The text-file collector on {{ $labels.instance }} reported a scrape error. |
| `NodeClockSkewDetected` | warning | 10m | Clock skew detected — Clock at {{ $labels.instance }} is out of sync by more than 0.05 seconds; check time synchronization. |
| `NodeClockNotSynchronising` | warning | 10m | Clock is not synchronising — Clock at {{ $labels.instance }} is not synchronising; check NTP configuration. |
| `NodeFileDescriptorLimit` | warning | 15m | Kernel is predicted to exhaust file descriptors — File descriptors on {{ $labels.instance }} are at {{ printf "%.2f" $value }}% of the limit. |
| `NodeFileDescriptorLimit` | critical | 15m | Kernel is predicted to exhaust file descriptors — File descriptors on {{ $labels.instance }} are at {{ printf "%.2f" $value }}% of the limit. |
| `NodeSystemSaturation` | warning | 15m | System load per core is very high — Load per core on {{ $labels.instance }} has exceeded 3 for 15 minutes. |
| `NodeMemoryMajorPagesFaults` | warning | 15m | Memory major page faults are occurring at a high rate — {{ $labels.instance }} has had more than 500 major page faults per second for 15 minutes. |
| `NodeMemoryHighUtilization` | warning | 15m | Host is running out of memory — Memory utilization on {{ $labels.instance }} has been above 90% for 15 minutes. |
| `NodeDiskIOSaturation` | warning | 30m | Disk I/O queue is high — Disk I/O queue on device {{ $labels.device }} at {{ $labels.instance }} has been above 10 for 30 minutes. |
| `NodeNetworkInterfaceFlapping` | warning | 2m | Network interface is frequently changing state — Interface {{ $labels.device }} at {{ $labels.instance }} has changed state more than twice in 2 minutes. |

### `apps/infrastructure/prometheus-rules/jenkins.yaml` — `jenkins-job-health`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `JenkinsSelectedJobLastBuildUnsuccessful` | warning | 5m | Selected Jenkins job's last build did not succeed — Jenkins job {{ $labels.jenkins_job }} has a last-build result indicating failure, not built, or aborted. |

### `apps/infrastructure/prometheus-rules/kafka-connect.yaml` — `kafka-connect-health`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `KafkaConnectConnectorFailedTasks` | warning | 5m | Kafka Connect connector has failed tasks — Connector {{ $labels.connector }} has {{ $value }} failed tasks. |
| `KafkaConnectConnectorUnassignedTasks` | warning | 5m | Kafka Connect connector has unassigned tasks — Connector {{ $labels.connector }} has unassigned tasks while not intentionally paused. |
| `KafkaConnectOffsetCommitFailures` | warning | 5m | Kafka Connect task is failing offset commits — Connector {{ $labels.connector }} task {{ $labels.task }} has had offset-commit failures for 5 minutes. |

### `apps/infrastructure/prometheus-rules/kafka.yaml` — `kafka-broker-health`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `KafkaUnderReplicatedPartitions` | warning | 5m | Kafka has under-replicated partitions — Kafka has {{ $value }} under-replicated partitions for 5 minutes. |
| `KafkaOfflineReplicas` | critical | 5m | Kafka has offline replicas — Kafka has {{ $value }} offline replicas for 5 minutes. |

### `apps/infrastructure/prometheus-rules/kafka.yaml` — `kafka-log-consumer-health`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `KafkaLogConsumerLagPersisting` | warning | 30m | OTel log transformer has a sustained Kafka backlog — Consumer group {{ $labels.consumergroup }} has a backlog of {{ $value }} messages on topic {{ $labels.topic }} for 30 minutes. |
| `KafkaLogConsumerLagPersisting` | warning | 30m | Elasticsearch sink has a sustained Kafka backlog — Consumer group {{ $labels.consumergroup }} has had a backlog above 100 messages on topic {{ $labels.topic }} for 30 minutes. |

### `apps/infrastructure/prometheus-rules/postgresql.yaml` — `postgresql-transaction-health`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `PostgresLongIdleTransaction` | warning | 5m | PostgreSQL transaction is idle for too long — An open PostgreSQL transaction has been idle for {{ $value \| humanizeDuration }}. |

### `apps/infrastructure/prometheus-rules/postgresql.yaml` — `postgresql-connection-capacity`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `PostgresConnectionsNearCapacity` | warning | 5m | PostgreSQL is nearing its connection limit — PostgreSQL is using {{ $value \| humanizePercentage }} of its max_connections setting. |
| `PostgresConnectionsNearCapacity` | critical | 5m | PostgreSQL is close to its connection limit — PostgreSQL is using {{ $value \| humanizePercentage }} of its max_connections setting. |

### `apps/infrastructure/prometheus-rules/proxmox-backup.yaml` — `proxmox-backup`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `ProxmoxGuestNotBackedUp` | warning | 10m | PVE guest is not covered by a backup job — PVE guest {{ $labels.id }} is not covered by any backup job for 10 minutes. |

### `apps/infrastructure/prometheus-rules/proxmox-hardware.yaml` — `proxmox-hardware`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `ProxmoxSmartHealthFailure` | critical | 5m | SMART health check failed — SMART reports a health failure for device {{ $labels.device }} on {{ $labels.instance }}. |
| `ProxmoxNvmeCriticalWarning` | critical | 5m | NVMe critical warning — NVMe device {{ $labels.device }} on {{ $labels.instance }} reports critical warning value {{ $value }}. |
| `ProxmoxNvmeMediaErrors` | critical | 5m | NVMe media errors detected — NVMe device {{ $labels.device }} on {{ $labels.instance }} reports {{ $value }} media errors. |
| `ProxmoxHddPendingSectors` | warning | 5m | Pending sectors detected — Disk {{ $labels.device }} on {{ $labels.instance }} has {{ $value }} pending sectors. |
| `ProxmoxCpuTemperatureHigh` | critical | 5m | CPU temperature critical — CPU temperature on {{ $labels.instance }} is {{ $value }}°C (threshold: 90°C). |
| `ProxmoxNvmeTemperatureHigh` | critical | 5m | NVMe temperature critical — NVMe device {{ $labels.device }} on {{ $labels.instance }} is {{ $value }}°C (threshold: 80°C). |
| `ProxmoxHddTemperatureHigh` | critical | 5m | Disk temperature critical — Disk {{ $labels.device }} on {{ $labels.instance }} is {{ $value }}°C (threshold: 55°C). |

### `apps/infrastructure/prometheus-rules/proxmox-hardware.yaml` — `proxmox-storage-capacity`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `ProxmoxStoragePoolCapacityHigh` | warning | 15m | PVE storage pool is over 80% utilized — Storage {{ $labels.id }} on Proxmox is {{ $value \| humanizePercentage }} utilized. |
| `ProxmoxStoragePoolCapacityHigh` | critical | 15m | PVE storage pool is over 90% utilized — Storage {{ $labels.id }} on Proxmox is {{ $value \| humanizePercentage }} utilized. |

### `apps/infrastructure/prometheus-rules/rabbitmq.yaml` — `rabbitmq-resource-alarms`

| Alert | Severity | For | Summary / condition |
| --- | --- | --- | --- |
| `RabbitMQMemoryWatermarkAlarm` | critical | 2m | RabbitMQ memory watermark alarm is active — RabbitMQ has held its memory resource alarm for 2 minutes and may be flow-controlling publishers. |
| `RabbitMQDiskWatermarkAlarm` | critical | 2m | RabbitMQ free-disk watermark alarm is active — RabbitMQ has held its free-disk resource alarm for 2 minutes. |

