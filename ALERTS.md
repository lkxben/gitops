# Prometheus alert inventory

## Snapshot and scope

This inventory was parsed from `prometheus-rules.yaml`, a `kubectl get
prometheusrules -n monitoring -o yaml` snapshot. It contains **155
kube-prometheus-stack alert rule definitions** from chart version **90.0.0**,
plus **9 repository-defined custom alert rules**, across 21 `PrometheusRule`
objects. The snapshot predates both the `defaultRules.disabled` overrides now
recorded in `apps/infrastructure/kube-prometheus-stack/values.yaml` and the
external node-health rules now configured in
`apps/infrastructure/prometheus-rules/external-node.yaml`. After Argo CD sync,
the 12 disabled chart alert definitions should no longer be rendered.

The tables are grouped by the PrometheusRule group/category. A repeated alert
name is listed more than once when the chart defines separate severity or
duration variants. “Summary” is the rule's annotation summary, not a judgment
that the alert is useful here.

This YAML shows definitions, not whether Prometheus currently loads/evaluates
each rule or whether an alert is pending/firing. It also does not include rules
from other namespaces. Confirm the effective loaded inventory and current
states through the Prometheus rules API before disabling anything.

## Alertmanager and rule reload

| Alert | Summary / condition | For | Severity |
| --- | --- | --- | --- |
| `AlertmanagerFailedReload` | Alertmanager configuration reload failed. | 10m | critical |
| `AlertmanagerMembersInconsistent` | An Alertmanager cluster member cannot see all other members. | 15m | critical |
| `AlertmanagerFailedToSendAlerts` | An Alertmanager instance is failing to send notifications. | 5m | warning |
| `AlertmanagerClusterFailedToSendAlerts` | All cluster instances fail to send to a critical integration. | 5m | critical |
| `AlertmanagerClusterFailedToSendAlerts` | All cluster instances fail to send to a non-critical integration. | 5m | warning |
| `AlertmanagerConfigInconsistent` | Alertmanager instances in a cluster have different configurations. | 20m | critical |
| `AlertmanagerClusterDown` | Half or more of Alertmanager instances in a cluster are down. | 5m | critical |
| `AlertmanagerClusterCrashlooping` | Half or more of Alertmanager instances are crashlooping. | 5m | critical |
| `AlertmanagerClusterFailedPeers` | An Alertmanager instance has failed cluster peers. | 15m | warning |
| `ConfigReloaderSidecarErrors` | Config-reloader sidecar has not successfully reloaded for 10 minutes. | 10m | warning |

## etcd

| Alert | Summary / condition | For | Severity |
| --- | --- | --- | --- |
| `etcdMembersDown` | etcd cluster members are down. | 20m | warning |
| `etcdInsufficientMembers` | etcd cluster has too few members. | 3m | critical |
| `etcdNoLeader` | etcd cluster has no leader. | 1m | critical |
| `etcdHighNumberOfLeaderChanges` | etcd has too many leader changes. | 5m | warning |
| `etcdHighNumberOfFailedGRPCRequests` | High failed gRPC request rate. | 10m | warning |
| `etcdHighNumberOfFailedGRPCRequests` | High failed gRPC request rate. | 5m | critical |
| `etcdGRPCRequestsSlow` | etcd gRPC requests are slow. | 10m | critical |
| `etcdMemberCommunicationSlow` | etcd member communication is slow. | 10m | warning |
| `etcdHighNumberOfFailedProposals` | etcd has too many proposal failures. | 15m | warning |
| `etcdHighFsyncDurations` | etcd 99th-percentile fsync duration is high. | 10m | warning |
| `etcdHighFsyncDurations` | etcd 99th-percentile fsync duration is high. | 10m | critical |
| `etcdHighCommitDurations` | etcd 99th-percentile commit duration is high. | 10m | warning |
| `etcdDatabaseQuotaLowSpace` | etcd database is running full. | 10m | critical |
| `etcdExcessiveDatabaseGrowth` | etcd database is growing very quickly. | 10m | warning |
| `etcdDatabaseHighFragmentationRatio` | In-use etcd database size is less than half of allocated size. | 10m | warning |

## General target health and signaling

| Alert | Summary / condition | For | Severity |
| --- | --- | --- | --- |
| `TargetDown` | One or more scrape targets are unreachable. | 10m | warning |
| `Watchdog` | Always-firing alert intended to verify the Alertmanager notification path. | — | none |
| `InfoInhibitor` | Info-level alert inhibition helper. | — | none |

## Kubernetes API and control plane

| Alert | Summary / condition | For | Severity |
| --- | --- | --- | --- |
| `KubeAPIErrorBudgetBurn` | Kube API server is burning error budget too quickly. | 2m | critical |
| `KubeAPIErrorBudgetBurn` | Kube API server is burning error budget too quickly. | 15m | critical |
| `KubeAPIErrorBudgetBurn` | Kube API server is burning error budget too quickly. | 1h | warning |
| `KubeAPIErrorBudgetBurn` | Kube API server is burning error budget too quickly. | 3h | warning |
| `KubeVersionMismatch` | Kubernetes components are running different semantic versions. | 15m | warning |
| `KubeClientErrors` | Kubernetes API client is experiencing errors. | 15m | warning |
| `KubeClientCertificateExpiration` | Client certificate is nearing expiration. | 5m | warning |
| `KubeClientCertificateExpiration` | Client certificate is nearing expiration. | 5m | critical |
| `KubeAggregatedAPIErrors` | Kubernetes aggregated API is reporting errors. | 10m | warning |
| `KubeAggregatedAPIDown` | Kubernetes aggregated API is down. | 5m | warning |
| `KubeAPIDown` | API-server target disappeared from Prometheus discovery. | 15m | critical |
| `KubeAPIInstanceUnreachable` | Kube API instance is unreachable. | 15m | warning |
| `KubeAPITerminatedRequests` | API server is terminating incoming requests. | 5m | warning |
| `KubeControllerManagerDown` | Controller-manager target disappeared from Prometheus discovery. | 15m | critical |
| `KubeControllerManagerInstanceUnreachable` | Controller-manager instance is unreachable. | 15m | warning |
| `KubeProxyDown` | kube-proxy target disappeared from Prometheus discovery. | 15m | critical |
| `KubeProxyInstanceUnreachable` | kube-proxy instance is unreachable. | 15m | warning |
| `KubeNodeNotReady` | Node is not ready. | 15m | warning |
| `KubeNodePressure` | Node has an active condition (source summary: “Node has as active Condition”). | 10m | info |
| `KubeNodeUnreachable` | Node is unreachable. | 15m | warning |
| `KubeletTooManyPods` | Kubelet is running at capacity. | 15m | info |
| `KubeNodeReadinessFlapping` | Node readiness is repeatedly changing. | 15m | warning |
| `KubeNodeEviction` | Node is evicting pods. | 0s | info |
| `KubeletPlegDurationHigh` | Kubelet Pod Lifecycle Event Generator relist is taking too long. | 5m | warning |
| `KubeletPodStartUpLatencyHigh` | Kubelet pod startup latency is too high. | 15m | warning |
| `KubeletClientCertificateExpiration` | Kubelet client certificate is nearing expiration. | — | warning |
| `KubeletClientCertificateExpiration` | Kubelet client certificate is nearing expiration. | — | critical |
| `KubeletServerCertificateExpiration` | Kubelet server certificate is nearing expiration. | — | warning |
| `KubeletServerCertificateExpiration` | Kubelet server certificate is nearing expiration. | — | critical |
| `KubeletClientCertificateRenewalErrors` | Kubelet failed to renew its client certificate. | 15m | warning |
| `KubeletServerCertificateRenewalErrors` | Kubelet failed to renew its server certificate. | 15m | warning |
| `KubeletInstanceUnreachable` | Kubelet instance is unreachable. | 15m | warning |
| `KubeletDown` | Kubelet target disappeared from Prometheus discovery. | 15m | critical |
| `KubeSchedulerDown` | Scheduler target disappeared from Prometheus discovery. | 15m | critical |
| `KubeSchedulerInstanceUnreachable` | Scheduler instance is unreachable. | 15m | warning |

## Kubernetes workloads and state collection

| Alert | Summary / condition | For | Severity |
| --- | --- | --- | --- |
| `KubeStateMetricsListErrors` | kube-state-metrics list operations are failing. | 15m | critical |
| `KubeStateMetricsWatchErrors` | kube-state-metrics watch operations are failing. | 15m | critical |
| `KubeStateMetricsShardingMismatch` | kube-state-metrics sharding is misconfigured. | 15m | critical |
| `KubeStateMetricsShardsMissing` | kube-state-metrics shards are missing. | 15m | critical |
| `KubePodCrashLooping` | Pod is crash-looping. | 15m | warning |
| `KubePodNotReady` | Pod has been non-ready for over 15 minutes. | 15m | warning |
| `KubeDeploymentGenerationMismatch` | Deployment generation mismatch, possibly due to rollback. | 15m | warning |
| `KubeDeploymentReplicasMismatch` | Deployment has fewer or more replicas than expected. | 15m | warning |
| `KubeDeploymentRolloutStuck` | Deployment rollout is not progressing. | 15m | warning |
| `KubeStatefulSetReplicasMismatch` | StatefulSet replica count does not match expected. | 15m | warning |
| `KubeStatefulSetGenerationMismatch` | StatefulSet generation mismatch, possibly due to rollback. | 15m | warning |
| `KubeStatefulSetUpdateNotRolledOut` | StatefulSet update has not rolled out. | 15m | warning |
| `KubeDaemonSetRolloutStuck` | DaemonSet rollout is stuck. | 15m | warning |
| `KubeContainerWaiting` | Container has been waiting for more than one hour. | 1h | warning |
| `KubeDaemonSetNotScheduled` | DaemonSet pods are not scheduled. | 10m | warning |
| `KubeDaemonSetMisScheduled` | DaemonSet pods are incorrectly scheduled. | 15m | warning |
| `KubeJobNotCompleted` | Job did not complete in time. | — | warning |
| `KubeJobFailed` | Job failed to complete. | 15m | warning |
| `KubeHpaReplicasMismatch` | HPA replica count does not match desired count. | 15m | warning |
| `KubeHpaMaxedOut` | HPA is at its maximum replica count. | 15m | warning |
| `KubePdbNotEnoughHealthyPods` | PodDisruptionBudget does not have enough healthy pods. | 15m | warning |

## Kubernetes resource capacity and storage

| Alert | Summary / condition | For | Severity |
| --- | --- | --- | --- |
| `KubeCPUOvercommit` | Cluster CPU requests are overcommitted. | 10m | warning |
| `KubeMemoryOvercommit` | Cluster memory requests are overcommitted. | 10m | warning |
| `KubeCPUQuotaOvercommit` | CPU quota is overcommitted. | 5m | warning |
| `KubeMemoryQuotaOvercommit` | Memory quota is overcommitted. | 5m | warning |
| `KubeQuotaAlmostFull` | Namespace resource quota is nearly full. | 15m | info |
| `KubeQuotaFullyUsed` | Namespace resource quota is fully used. | 15m | info |
| `KubeQuotaExceeded` | Namespace resource quota has been exceeded. | 15m | warning |
| `CPUThrottlingHigh` | Processes are experiencing elevated CPU throttling. | 15m | info |
| `KubePersistentVolumeFillingUp` | Persistent volume is predicted to fill soon (critical variant). | 1m | critical |
| `KubePersistentVolumeFillingUp` | Persistent volume is predicted to fill soon (warning variant). | 1h | warning |
| `KubePersistentVolumeInodesFillingUp` | Persistent volume inode capacity is predicted to fill soon (critical variant). | 1m | critical |
| `KubePersistentVolumeInodesFillingUp` | Persistent volume inode capacity is predicted to fill soon (warning variant). | 1h | warning |
| `KubePersistentVolumeErrors` | Persistent volume provisioning is having issues. | 5m | critical |

## Node and host health

| Alert | Summary / condition | For | Severity |
| --- | --- | --- | --- |
| `NodeFilesystemSpaceFillingUp` | Filesystem predicted to run out of space within 24 hours. | 1h | warning |
| `NodeFilesystemSpaceFillingUp` | Filesystem predicted to run out of space within 4 hours. | 1h | critical |
| `NodeFilesystemAlmostOutOfSpace` | Filesystem has less than 5% space left. | 30m | warning |
| `NodeFilesystemAlmostOutOfSpace` | Filesystem has less than 3% space left. | 30m | critical |
| `NodeFilesystemFilesFillingUp` | Filesystem predicted to run out of inodes within 24 hours. | 1h | warning |
| `NodeFilesystemFilesFillingUp` | Filesystem predicted to run out of inodes within 4 hours. | 1h | critical |
| `NodeFilesystemAlmostOutOfFiles` | Filesystem has less than 5% inodes left. | 1h | warning |
| `NodeFilesystemAlmostOutOfFiles` | Filesystem has less than 3% inodes left. | 1h | critical |
| `NodeNetworkReceiveErrs` | Network interface reports many receive errors. | 1h | warning |
| `NodeNetworkTransmitErrs` | Network interface reports many transmit errors. | 1h | warning |
| `NodeHighNumberConntrackEntriesUsed` | Conntrack entries are close to the limit. | — | warning |
| `NodeTextFileCollectorScrapeError` | Node Exporter text-file collector scrape failed. | — | warning |
| `NodeClockSkewDetected` | Clock skew detected. | 10m | warning |
| `NodeClockNotSynchronising` | Clock is not synchronizing. | 10m | warning |
| `NodeRAIDDegraded` | RAID array is degraded. | 15m | critical |
| `NodeRAIDDiskFailure` | RAID array has a failed device. | — | warning |
| `NodeFileDescriptorLimit` | Kernel is predicted to exhaust file descriptors soon. | 15m | warning |
| `NodeFileDescriptorLimit` | Kernel is predicted to exhaust file descriptors soon. | 15m | critical |
| `NodeCPUHighUsage` | High CPU usage. | 15m | info |
| `NodeSystemSaturation` | System load per core is very high. | 15m | warning |
| `NodeMemoryMajorPagesFaults` | Memory major page faults are occurring at a high rate. | 15m | warning |
| `NodeMemoryHighUtilization` | Host is running out of memory. | 15m | warning |
| `NodeDiskIOSaturation` | Disk I/O queue is high. | 30m | warning |
| `NodeSystemdServiceFailed` | systemd service entered failed state. | 5m | warning |
| `NodeSystemdServiceCrashlooping` | systemd service repeatedly restarts. | 15m | warning |
| `NodeBondingDegraded` | Bonding interface is degraded. | 5m | warning |
| `NodeNetworkInterfaceFlapping` | Network interface frequently changes status. | 2m | warning |

## Prometheus and Prometheus Operator health

| Alert | Summary / condition | For | Severity |
| --- | --- | --- | --- |
| `PrometheusBadConfig` | Prometheus configuration reload failed. | 10m | critical |
| `PrometheusSDRefreshFailure` | Prometheus service-discovery refresh failed. | 20m | warning |
| `PrometheusKubernetesListWatchFailures` | Kubernetes service-discovery requests are failing. | 15m | warning |
| `PrometheusNotificationQueueRunningFull` | Alert notification queue is predicted to fill in under 30 minutes. | 15m | warning |
| `PrometheusErrorSendingAlertsToSomeAlertmanagers` | More than 1% of alerts to a specific Alertmanager had errors. | 15m | warning |
| `PrometheusNotConnectedToAlertmanagers` | Prometheus is connected to no Alertmanagers. | 10m | warning |
| `PrometheusTSDBReloadsFailing` | Prometheus is having trouble reloading blocks from disk. | 4h | warning |
| `PrometheusTSDBCompactionsFailing` | Prometheus is having trouble compacting blocks. | 4h | warning |
| `PrometheusNotIngestingSamples` | Prometheus is not ingesting samples. | 10m | warning |
| `PrometheusDuplicateTimestamps` | Prometheus is dropping samples with duplicate timestamps. | 10m | warning |
| `PrometheusOutOfOrderTimestamps` | Prometheus is dropping out-of-order samples. | 10m | warning |
| `PrometheusRemoteStorageFailures` | Prometheus cannot send samples to remote storage. | 15m | critical |
| `PrometheusRemoteWriteBehind` | Prometheus remote write is behind. | 15m | critical |
| `PrometheusRemoteWriteDesiredShards` | Remote-write shard calculation wants more than the configured maximum. | 15m | warning |
| `PrometheusRuleFailures` | Prometheus rule evaluations are failing. | 15m | critical |
| `PrometheusMissingRuleEvaluations` | Slow rule-group evaluation is causing missed evaluations. | 15m | warning |
| `PrometheusTargetLimitHit` | Targets dropped because a scrape config exceeded its target limit. | 15m | warning |
| `PrometheusLabelLimitHit` | Targets dropped because a scrape config exceeded its label limit. | 15m | warning |
| `PrometheusScrapeBodySizeLimitHit` | Targets dropped because scrape body size exceeded its limit. | 15m | warning |
| `PrometheusScrapeSampleLimitHit` | Scrapes failed because the configured sample limit was exceeded. | 15m | warning |
| `PrometheusTargetSyncFailure` | Prometheus failed to sync targets. | 5m | critical |
| `PrometheusHighQueryLoad` | Prometheus is nearing its concurrent-query serving capacity. | 15m | warning |
| `PrometheusErrorSendingAlertsToAnyAlertmanager` | More than 3% errors sending alerts to any Alertmanager. | 15m | critical |
| `PrometheusOperatorListErrors` | Prometheus Operator controller list operations are failing. | 15m | warning |
| `PrometheusOperatorWatchErrors` | Prometheus Operator controller watch operations are failing. | 15m | warning |
| `PrometheusOperatorSyncFailed` | Last Prometheus Operator controller reconciliation failed. | 10m | warning |
| `PrometheusOperatorReconcileErrors` | Prometheus Operator is encountering reconciliation errors. | 10m | warning |
| `PrometheusOperatorStatusUpdateErrors` | Prometheus Operator is failing to update object status. | 10m | warning |
| `PrometheusOperatorNodeLookupErrors` | Prometheus Operator is encountering node lookup errors while reconciling Prometheus. | 10m | warning |
| `PrometheusOperatorNotReady` | Prometheus Operator is not ready. | 5m | warning |
| `PrometheusOperatorRejectedResources` | Prometheus Operator rejected resources. | 5m | warning |

## Repository-defined custom alerts

These are configured in this repository, in addition to the chart rules above.
The PromQL conditions are included so the thresholds and target restrictions
are explicit. This table reflects the nine custom alerts present in the
provided snapshot; the current repository also has 21 external node-health
alert variants described below.

| Alert | PromQL condition | For | Severity |
| --- | --- | --- | --- |
| `BlackboxProbeFailure` | `probe_success == 0` | 2m | critical |
| `ProxmoxSmartHealthFailure` | `smartctl_device_smart_status{instance="192.168.10.2:9633"} == 0` | 5m | critical |
| `ProxmoxNvmeCriticalWarning` | `smartctl_device_critical_warning{instance="192.168.10.2:9633"} > 0` | 5m | critical |
| `ProxmoxNvmeMediaErrors` | `smartctl_device_media_errors{instance="192.168.10.2:9633"} > 0` | 5m | critical |
| `ProxmoxHddPendingSectors` | `smartctl_device_attribute{instance="192.168.10.2:9633",attribute_id="197",attribute_value_type="raw"} > 0` | 5m | warning |
| `ProxmoxCpuTemperatureHigh` | `node_thermal_zone_temp{instance="192.168.10.2:9100",type="x86_pkg_temp"} >= 90` | 5m | critical |
| `ProxmoxNvmeTemperatureHigh` | `smartctl_device_temperature{instance="192.168.10.2:9633",device=~"nvme.*",temperature_type="current"} >= 80` | 5m | critical |
| `ProxmoxHddTemperatureHigh` | `smartctl_device_temperature{instance="192.168.10.2:9633",device!~"nvme.*",temperature_type="current"} >= 55` | 5m | critical |
| `ProxmoxGuestNotBackedUp` | `pve_not_backed_up_info{id!~"lxc/(104|111|117)"} == 1` | 10m | warning |
| `ProxmoxStoragePoolCapacityHigh` | `pve_disk_usage_bytes / pve_disk_size_bytes > 0.8`, for `id="storage/pve/local-lvm"` | 15m | warning |
| `ProxmoxStoragePoolCapacityHigh` | `pve_disk_usage_bytes / pve_disk_size_bytes > 0.9`, for `id="storage/pve/local-lvm"` | 15m | critical |
| `PostgresLongIdleTransaction` | `pg_stat_activity_max_tx_duration{state="idle in transaction"} > 900` | 5m | warning |
| `PostgresConnectionsNearCapacity` | `sum by (job, instance) (pg_stat_database_numbackends) / on (job, instance) pg_settings_max_connections > 0.8` | 5m | warning |
| `PostgresConnectionsNearCapacity` | `sum by (job, instance) (pg_stat_database_numbackends) / on (job, instance) pg_settings_max_connections > 0.9` | 5m | critical |
| `ElasticsearchClusterRed` | `elasticsearch_cluster_health_status{color="red"} == 1` | 5m | critical |
| `ElasticsearchDataDiskNearLowWatermark` | `elasticsearch_filesystem_data_available_bytes / elasticsearch_filesystem_data_size_bytes < 0.15` | 5m | warning |
| `ElasticsearchDataDiskNearHighWatermark` | `elasticsearch_filesystem_data_available_bytes / elasticsearch_filesystem_data_size_bytes < 0.10` | 5m | critical |
| `RabbitMQMemoryWatermarkAlarm` | `rabbitmq_alarms_memory_used_watermark == 1` | 2m | critical |
| `RabbitMQDiskWatermarkAlarm` | `rabbitmq_alarms_free_disk_space_watermark == 1` | 2m | critical |
| `JenkinsSelectedJobLastBuildUnsuccessful` | `default_jenkins_builds_last_build_result{jenkins_job=~"telegram-server|physique-tracker|application-tracker|finance-tracker|reminder-bot"} == 0` | 5m | warning |

## Assessment of the Helm-provided rules

**Keep the core rules by default.** The workload, node, storage, Prometheus,
Operator, Alertmanager, and generic target-health groups provide useful
coverage for this cluster. The repo config identifies a kubeadm cluster with
local etcd, so don't disable etcd rules just because they are less common in
managed Kubernetes. The kubeadm config explicitly binds controller-manager
and scheduler metrics to `0.0.0.0`; confirm Prometheus can scrape those and
the API server, then keep the corresponding component alerts.

| Candidate | Recommendation | Why / condition |
| --- | --- | --- |
| `KubeProxyDown`, `KubeProxyInstanceUnreachable` | **Keep.** | The kube-proxy DaemonSet has 3/3 ready pods and the `kube-prometheus-stack-kube-proxy` ServiceMonitor exists. Prometheus scrapes all 3 kube-proxy targets successfully; both rules are loaded and healthy (`ok`), currently inactive with no active instances. Cilium's `kubeProxyReplacement: true` does not mean kube-proxy is absent in this cluster. |
| `PrometheusRemoteStorageFailures`, `PrometheusRemoteWriteBehind`, `PrometheusRemoteWriteDesiredShards` | **Disabled declaratively.** | The live Prometheus custom resource reports 0 `remoteWrite` entries. These names are set to `true` under `defaultRules.disabled` in `apps/infrastructure/kube-prometheus-stack/values.yaml`; remove those overrides if remote write is added later. |
| `etcd*` | **Keep.** | Prometheus reports the `kube-etcd` target at `192.168.30.101:2381` as `up`. All 15 etcd alert rule definitions are loaded, healthy, inactive, and have no active instances. |
| `KubeControllerManagerDown`, `KubeControllerManagerInstanceUnreachable`, `KubeSchedulerDown`, `KubeSchedulerInstanceUnreachable` | **Keep.** | Prometheus reports controller-manager `192.168.30.101:10257` and scheduler `192.168.30.101:10259` targets `up`; their rules are loaded, healthy, inactive, and have no active instances. |
| `KubeAPIDown`, `KubeAPIInstanceUnreachable`, `KubeAPITerminatedRequests`, `KubeAPIErrorBudgetBurn` | **Keep.** | The API-server ServiceMonitor exists and Prometheus reports `192.168.30.101:6443` as `up`. These rules are loaded, healthy, inactive, and have no active instances. |
| `AlertmanagerMembersInconsistent`, `AlertmanagerConfigInconsistent`, `AlertmanagerClusterFailedPeers` | **Disabled declaratively for the current single-replica setup.** | The live Alertmanager custom resource reports 1 desired and 1 available replica, so there are no peers whose membership/configuration/peer health can differ. These names are set to `true` under `defaultRules.disabled` in `apps/infrastructure/kube-prometheus-stack/values.yaml`. Retain notification-send, reload, and availability alerts; remove these overrides if Alertmanager becomes multi-replica. |
| `NodeCPUHighUsage` | **Disabled declaratively.** | CPU metrics exist on all three Kubernetes node exporters, but this chart alert is severity `info` and may add Telegram noise. `NodeSystemSaturation` remains as the actionable warning for sustained host load; Kubernetes resource/workload alerts also remain. |
| `NodeRAIDDegraded`, `NodeRAIDDiskFailure`, `NodeSystemdServiceFailed`, `NodeSystemdServiceCrashlooping`, `NodeBondingDegraded` | **Disabled declaratively for current node exporters.** | None of the three Kubernetes node exporters exposes the required RAID, systemd, or bonding metric families; those families were also absent on the checked external targets. Re-enable the matching rules if you add RAID, enable the systemd collector, or configure bonding and expose its metrics. |
| `KubeCPUOvercommit`, `KubeMemoryOvercommit`, `KubeQuotaAlmostFull`, `KubeQuotaFullyUsed`, `CPUThrottlingHigh`, `KubeNodePressure`, `KubeNodeEviction`, and other `severity: info` alerts | **Tune notification routing and severity; don't ignore active node pressure.** | The Alertmanager payload sends non-warning/non-critical alerts to Telegram as `info`. These can be useful context but may be noisy without an info-notification policy. Current alerts show `k8s-worker-01` in `DiskPressure` and evicting pods because of `imagefs.available`; consider warning severity for actionable pressure/eviction alerts. |
| PVE filesystem warning | **Use the shared `NodeFilesystemAlmostOutOfSpace` alert.** | The external rule selects PVE's `pve-node-exporter` job and fires below 5% available space for 30m, matching the common host warning. The PVE-specific `ProxmoxFilesystemAlmostFull` rule was removed; predictive, critical, and inode alerts remain in the shared external rules. |

### Alertmanager configuration issues

- `InfoInhibitor` is a sentinel, not the underlying cause. Keep its chart rule,
  add a child route matching `alertname = "InfoInhibitor"` to the `null`
  receiver, and add an inhibit rule with source `severity =~ "warning|critical"`,
  target `severity = "info"`, and `equal: [namespace]`. This is the intended
  same-namespace behavior: the sentinel itself stays out of Telegram, and an
  info alert is suppressed only while a warning/critical alert exists in that
  namespace. Standalone info alerts still reach Telegram as their real alert
  names, so their summaries identify what needs attention without requiring a
  Prometheus query. Do not route all `severity: info` alerts to null unless the
  deliberate policy is to discard all standalone info notifications too.
- Until that routing and inhibition are applied, identify the current source
  alerts with `ALERTS{severity="info"} == 1` and inspect their `alertname`,
  `namespace`, and `alertstate` labels. `InfoInhibitor` itself has severity
  `none`, which is why its Telegram message does not explain the underlying
  info alert.
- `Watchdog` is explicitly routed to the `null` receiver in
  `apps/infrastructure/kube-prometheus-stack/values.yaml`. Route it instead to
  an external dead-man's-switch/heartbeat receiver, not Telegram, and set its
  repeat interval shorter than that monitor's timeout (with enough grace for
  normal notification delays). The monitor should be outside the cluster's
  failure domain. An in-cluster Blackbox probe of Alertmanager's health endpoint
  is useful as a separate availability check, but it does not confirm that
  Alertmanager delivered a notification or that Telegram received it. For
  Telegram end-to-end assurance, a canary must traverse the Telegram route and
  have receipt checked independently.
- Alertmanager currently has 1 desired and 1 available replica. That is a
  reasonable homelab tradeoff, but it leaves notification handling dependent
  on one instance, making an external heartbeat check especially important.

## Coverage gaps and additions to consider

Recommendations are grouped by operational value, not implementation order.
On 2026-12-30, read-only GETs were made to the metrics paths configured in
`apps/infrastructure/prometheus-external`. Metric names and aggregate values
are recorded below. A later PVE endpoint check also recorded guest IDs and
storage IDs for backup and capacity rules. Vault was skipped because its
metrics endpoint requires authentication. These are point-in-time samples,
not alert rules or threshold decisions.

### Live exporter findings (2026-12-30)

| Component | Observed metrics and values | Alerting implication |
| --- | --- | --- |
| Proxmox | `pve_not_backed_up_total` is `3`; `pve_not_backed_up_info` identifies `lxc/104`, `lxc/111`, and `lxc/117`. User confirmed these three guests do not need backups. `local-lvm` is about 54.7% full in the checked sample. | `ProxmoxGuestNotBackedUp` warns for uncovered guests other than the three intentional exclusions. Storage capacity alerts cover `local-lvm`, which has no corresponding host filesystem; `local` and `hdd-storage` are covered by node-exporter filesystem alerts. Backup coverage does not prove recent backup success or restorability. |
| External node-exporters | All 17 checked external node-exporter targets expose `node_filesystem_avail_bytes`, `node_filesystem_files_free`, and `node_filesystem_readonly`. The Vault host's node-exporter was not queried. Current minimum free space is 10.4%; minimum free inodes are 60%. | Filesystem-space and inode alerts are available across these hosts; none currently meets the direct 5%/3% thresholds. Predictive alerts depend on Prometheus's six-hour trend. |
| Other external host-health metrics | All 17 checked targets expose network error/packet counters, CPU/load, and the textfile scrape-error metric. Sixteen expose conntrack, clock, file-descriptor, memory/page-fault, disk-I/O, and interface-up metrics; OPNsense lacks those Linux-specific families. None exposes RAID, systemd-unit, or bonding metrics. | Extend general host alerts only where their metric families exist. Conntrack/textfile alerts are conditional on the corresponding feature being used; don't add RAID/systemd/bonding rules for targets with no series. |
| PostgreSQL | `pg_up` is `1`; `pg_settings_max_connections` is `100`. A later sample summed `pg_stat_database_numbackends` to `24` across databases. The exporter reported a maximum idle-in-transaction age of `229188` seconds (about 63.7 hours). Direct inspection found PID `1268287` in `physique-tracker-prod`, user `physique_tracker_prod`, from `192.168.30.103`, idle for about 2 days 16 hours with `backend_xmin=21750`; `application_name` was blank and its last query was `SELECT pg_try_advisory_lock($1)`. | `PostgresLongIdleTransaction` warns above 900 seconds for 5 minutes. `PostgresConnectionsNearCapacity` warns above 80% and is critical above 90% for 5 minutes. The sampled connection use was about 24%; no connection alert is currently expected. The last query alone does not prove why the advisory lock was used. |
| Kafka and Kafka Connect | One Kafka broker; under-replicated partitions and offline replicas are `0`. The `elasticsearch-sink` connector has 1 running, 0 paused, failed, or unassigned tasks, and 0 offset-commit failure percentage. The `otel-log-transformer` / `logs` and `connect-elasticsearch-sink` / `logs-flat` consumer groups both currently have lag `0`; an earlier sample peaked at `8`. | Rules now cover replica health, these required log-pipeline consumers, and the Elasticsearch sink connector. A 30-minute sustained backlog is the initial log-delay tolerance assumption; one broker still has no broker-failure redundancy. |
| RabbitMQ | Memory and disk watermark alarm metrics are both `0`; aggregate queue-ready depth is `31`, with no per-queue labels in the checked metrics. | Alert on active resource alarms. Do not alert on aggregate/nonzero queue depth; no per-queue processing expectations were identified for a targeted backlog rule. |
| Elasticsearch | Health is yellow (`red=0`, `yellow=1`), with 92 active primary shards and 18 unassigned shards. The data path has about 11.6 GB available of 21.0 GB (about 55% free). No custom watermark override was found in the checked-in config or exposed metrics. | Red health catches unavailable primaries; do not alert on unassigned-shard count because replicas are expected on this single-node cluster. Disk alerts use Elasticsearch's default 85% low / 90% high used-space watermarks (15% / 10% free); the 95% flood-stage threshold is beyond the critical alert. Adjust if runtime settings override defaults. |
| SMART and Jenkins | Both SMART devices report healthy; NVMe critical warning and media errors are `0`, temperatures are 46–49°C. All 7 Jenkins last-build-result series report success. The 5 app-named jobs are selected; the 2 `agent-*` test jobs are excluded. | Existing SMART alerts cover the useful disk-health signals. Alert on unsuccessful last results for the selected application jobs; no backup job appears in the current exporter series. |

### Recommended additions by component

The external node-health, Proxmox, PostgreSQL, Kafka, Elasticsearch, RabbitMQ,
and Jenkins rules described as configured below are custom rules; they leave
the Helm chart's Kubernetes-only rules in place. Other entries remain
candidates. Add them only for workloads whose failure would require action.

| Component | Priority | Alert to add |
| --- | --- | --- |
| **Proxmox** | Configured; pending GitOps sync | `proxmox-backup.yaml` defines `ProxmoxGuestNotBackedUp` (10m, excluding intentionally unbacked-up guests `lxc/104`, `lxc/111`, and `lxc/117`). `proxmox-hardware.yaml` defines `ProxmoxStoragePoolCapacityHigh` (warning above 80%, critical above 90% for `storage/pve/local-lvm`, the pool not covered by a host filesystem metric). The `local` and `hdd-storage` stores are already represented by filesystem alerts. No separate stale/failed-backup alert was added because no last-success/job-status metric was confirmed. |
| **PostgreSQL** | Configured; pending GitOps sync | `postgresql.yaml` defines `PostgresLongIdleTransaction` and `PostgresConnectionsNearCapacity` (warning above 80%, critical above 90%, each held 5 minutes). Current sampled use is about 24 of 100 connections; the saturation rules are proactive guardrails. Investigate the observed long-idle application session separately. |
| **External host filesystems** | Configured; pending GitOps sync | `external-node.yaml` adds the four space and four inode alert variants for external `*-node-exporter` jobs; the chart's stock rules remain for `job="node-exporter"`. The shared direct 5% warning now includes PVE; its duplicate PVE-specific warning was removed. |
| **External host health** | Configured where supported; pending GitOps sync | `external-node.yaml` adds network errors, conntrack, textfile scrape errors, clock, file descriptor, system load, memory pressure, disk-I/O, and interface-flapping alerts. OPNsense is excluded from Linux-only metric families. CPU-high-usage (`info`) is not copied; RAID, systemd, and bonding rules were omitted because no checked external target exposes those metrics. |
| **Kafka Connect** | Configured; pending GitOps sync | `kafka-connect.yaml` alerts on failed tasks, unassigned tasks, and sustained offset-commit failures for the required `elasticsearch-sink` connector. Unassigned-task alerts are suppressed while the connector reports paused tasks. All three conditions hold for 5 minutes. |
| **Kafka** | Configured; pending GitOps sync | `kafka.yaml` warns on under-replicated partitions and goes critical on offline replicas after 5 minutes. It also warns if either required log consumer group (`otel-log-transformer` on `logs`, `connect-elasticsearch-sink` on `logs-flat`) has any lag for 30 minutes. The 30-minute persistence window is an initial delay-tolerance assumption; current lag is zero and an earlier peak of 8 did not persist. One broker has no broker-failure redundancy. |
| **Elasticsearch** | Configured; pending GitOps sync | `elasticsearch.yaml` alerts on red cluster health and data-disk free space below 15% (warning) / 10% (critical), using default 85%/90% used-space watermarks because no custom override was found in checked-in config or exporter metrics. Red health catches unavailable primaries; unassigned shards are intentionally not alerted on for this single-node cluster. |
| **RabbitMQ** | Configured; pending GitOps sync | `rabbitmq.yaml` raises critical alerts when either memory or free-disk watermark alarm remains active for 2 minutes. No queue backlog alert was added: current queue metrics are aggregate without per-queue labels, and no queue processing SLO was identified. |
| **Jenkins** | Configured; pending GitOps sync | `jenkins.yaml` warns if the last result is unsuccessful for the selected application jobs (`telegram-server`, `physique-tracker`, `application-tracker`, `finance-tracker`, `reminder-bot`) for 5 minutes. The two `agent-*` test jobs and any backup jobs are not selected; no backup job is exposed by the current metric series. |
| **Cilium/Hubble** | High, after metric check | Add sustained dataplane-drop and DNS-failure/latency alerts after confirming the exact loaded metric series in Prometheus. Target-up alerts already cover basic scrape availability. |
| **Pi-hole / OPNsense / Headscale** | Conditional | Keep availability checks. Add DNS failure-rate, gateway/WAN, or Headscale database/API-key-expiry alerts only after verifying the relevant metric semantics and which failures need an action; the inspected OPNsense endpoint exposed packet-filter counters, not a clear gateway-health signal. |

### Very high value

| Area | Current evidence | Recommended addition or change |
| --- | --- | --- |
| **Node storage and host coverage** | Kubelet alerts detected a real `imagefs.available` eviction on `k8s-worker-01`. Helm node-exporter alerts select only `job="node-exporter"`; external jobs now have filesystem/inode rules in the custom rule set. | Keep `KubeNodePressure`/`KubeNodeEviction`. Add an early warning for Kubernetes image/ephemeral storage that reflects observed eviction thresholds. Consider external memory/CPU rules only where they are actionable and baselined. |
| **Alert delivery path** | Alertmanager is 1/1 replica. `Watchdog` is routed to `null`; `InfoInhibitor` fires twice and is currently reaching Telegram. | Route `InfoInhibitor` to null and inhibit `severity: info` only when `warning`/`critical` is firing in the same namespace; standalone info alerts then arrive under their own names. Route Watchdog to an external dead-man's switch with a repeat interval shorter than its timeout. Blackbox health probes are complementary, not delivery confirmation. Consider raising actionable node pressure/eviction alerts above `info`. |
| **Backup coverage and freshness** | Proxmox exposes three uncovered guests (`lxc/104`, `lxc/111`, `lxc/117`), all confirmed as not requiring backups. No metric was confirmed for backup-job success age or restore testing. | Alert on any future uncovered guest except those three intentional exclusions. Separately expose job failure and age of last successful backup against the recovery-point objective, and periodically test restores. |
| **PostgreSQL transaction health** | `pg_stat_activity_max_tx_duration{state="idle in transaction"}` reached about 63.7 hours. The investigated backend was idle for about 2 days 16 hours and had `backend_xmin=21750`; latest total connection use was 24 of 100. | `PostgresLongIdleTransaction` warns above 15 minutes for 5 minutes. Investigate the application session and its locks. |
| **PostgreSQL connection capacity** | `pg_settings_max_connections` is `100`; a current sample summed `pg_stat_database_numbackends` to `24`. | `PostgresConnectionsNearCapacity` warns above 80% and is critical above 90%, sustained for 5 minutes. |
| **Data and observability pipeline health** | Exporters expose RabbitMQ alarm/queue metrics, Kafka broker and consumer-lag metrics, Kafka Connect task metrics, and Elasticsearch health/filesystem metrics. Current sample: no RabbitMQ memory/disk alarm, one running Connect task, no Kafka consumer lag, and one Elasticsearch data node. | Kafka, Kafka Connect, Elasticsearch, RabbitMQ resource-alarm, and selected Jenkins-job alerts are configured. Do not treat Elasticsearch's expected unassigned replicas or RabbitMQ's aggregate nonzero queue depth as failures. Add queue/transformer backlog alerts only after defining queue-specific delay objectives and exposing suitable metrics. |

### High value

| Area | Current evidence | Recommended addition |
| --- | --- | --- |
| **Cilium and Hubble behavior** | Cilium agent, Envoy, Operator, and Hubble targets are currently `up`; Hubble DNS/drop/TCP/flow/ICMP/HTTP metrics are enabled, but there are no dedicated rules. | Alert on sustained packet drops, Cilium agent/operator unavailability, and Hubble DNS errors/latency or flow-loss signals. Generic target health already covers basic scrape outages; focus new rules on dataplane degradation. |
| **Application service levels** | `OBS.md` says only `telegram-server` has completed OTel instrumentation; blackbox checks cover endpoint reachability for many services. | For user-critical applications, add request error-rate and latency alerts from application metrics, plus failed/stalled background work where applicable. Keep blackbox probes as external availability checks; they cannot detect an endpoint that responds successfully while its business operation is failing. |
| **Service-specific health** | Exporter-based alerts are now configured for PostgreSQL, Kafka/Kafka Connect, Elasticsearch, RabbitMQ resource alarms, and selected Jenkins jobs. Pi-hole, OPNsense, Headscale, and Vault still have no service-specific rules here. | Add only checks tied to a real response: Vault sealed/unhealthy; Pi-hole query failures; OPNsense WAN/gateway health; and Headscale service/database health. Confirm metric semantics and actionable thresholds first. |

### Medium value

| Area | Current evidence | Recommended addition |
| --- | --- | --- |
| **Internet, DNS correctness, and TLS** | Blackbox covers internal HTTP/TCP/ICMP, one Pi-hole DNS target, OPNsense/PVE HTTPS, and one external Headscale URL. The OPNsense/PVE HTTPS module skips certificate validation. | Add an independent external connectivity check, DNS checks that assert expected answers against more than one resolver, and TLS expiry/validity checks using verified probes. Consider latency degradation as well as total failure. |
| **Per-target scrape failures** | `TargetDown` waits 10m and requires more than 10% of targets in a job/service group to be down. | Add per-target alerts only for critical singletons or multi-target groups where one failed target is important; existing BlackboxProbeFailure already gives per-probe availability. |
| **PVC/quota specifics** | Helm rules cover PV capacity/inodes/errors and namespace quota saturation. | Confirm metrics for the deployed SMB/local-path storage and quotas are present. Add provider-specific alerts only for failure modes the generic PV rules do not represent. |

These are recommendations from the checked-in configuration, not proof that a
rule is currently firing or that a metric is absent. Confirm the live Prometheus
targets, loaded rules, and metric series before removing or adding rules.

## Review notes and next checks

- In the latest live Prometheus rule summary, all 23 alert groups had zero
  unhealthy rule definitions. The selected kube-state-metrics, kubelet,
  node-exporter, and Cilium-related scrape targets were `up`. The rule summary
  showed no unhealthy rule definitions. The current alert API output identified
  the instances below; the node pressure/eviction alerts are an active
  operational issue, not a reason to remove the rules.
- Treat this as a catalog, not a keep/disable decision. Confirm each rule is
  loaded and has the expected targets/metrics before changing chart settings.
- The etcd, API-server, controller-manager, scheduler, and kube-proxy alerts are
  especially dependent on the Kubernetes distribution exposing those component
  metrics. Check target availability before deciding they are useful or noisy.
- Review `Watchdog` together with the Alertmanager route: this repository's
  Alertmanager config routes `Watchdog` to the `null` receiver, so it is
  intentionally not delivered to Telegram.
- `—` in the `For` column means the source rule has no `for` field; `0s` is an
  explicitly configured zero-second hold.
- To complete the review, add a decision and reason for each alert (or group of
  variants), and record any missing coverage below.

| Alert / group | Decision (keep, tune, disable) | Reason / follow-up |
| --- | --- | --- |
| _Pending rule-by-rule review_ | | |

### Current live alerts to investigate

| Alert | State / observed detail | Assessment |
| --- | --- | --- |
| `Watchdog` | Firing, as expected. | Its route goes to `null`, so it does not test any external notification path. Send it to an external heartbeat receiver; use an external monitor rather than relying only on an in-cluster Blackbox probe. |
| `InfoInhibitor` | Two firing instances (one in `monitoring`, one without a namespace label). | This is the sentinel, not the cause. Route it to null and inhibit info alerts only when a warning/critical alert is firing in the same namespace. Until then, query `ALERTS{severity="info"} == 1` to see active underlying alerts and their states. |
| `KubeNodePressure` | Initially pending on `k8s-worker-01` with `DiskPressure=True` and a `disk-pressure:NoSchedule` taint. At the follow-up check, `DiskPressure=False` and `Ready=True`; kubelet had reported 5.34 GB available of 31.49 GB. Node-exporter showed `/` about 16.94% free and `/boot/efi` about 92.81% free. | The node condition recovered after the eviction/reclaim episode. The built-in node-exporter thresholds were not expected to fire at the sampled `/` free percentage; retain the kubelet pressure alert. |
| `KubeNodeEviction` | Still firing on `k8s-worker-01` after `DiskPressure` cleared; eviction signal is `imagefs.available`. Node events report `EvictionThresholdMet`, and the pod listing contains many evicted Argo CD notification-controller, Prometheus Operator, and reminder-bot pods. | Expected to remain active briefly: the rule is `rate(kubelet_evictions[15m]) > 0` with `for: 0s`, so it records recent evictions even after the node condition clears. Keep it; investigate the storage cause and review evicted-pod cleanup separately. |

