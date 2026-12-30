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
| `ProxmoxCpuTemperatureHigh` | `node_thermal_zone_temp{instance="192.168.10.2:9100",type="x86_pkg_temp"} >= 95` | 5m | critical |
| `ProxmoxNvmeTemperatureHigh` | `smartctl_device_temperature{instance="192.168.10.2:9633",device=~"nvme.*",temperature_type="current"} >= 80` | 5m | critical |
| `ProxmoxHddTemperatureHigh` | `smartctl_device_temperature{instance="192.168.10.2:9633",device!~"nvme.*",temperature_type="current"} >= 60` | 5m | critical |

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

- `Watchdog` is explicitly routed to the `null` receiver in
  `apps/infrastructure/kube-prometheus-stack/values.yaml`. It therefore cannot
  notify Telegram or an external dead-man's-switch service. Keep the rule only
  if a separate external system checks its presence; otherwise route it to an
  out-of-band heartbeat monitor so a broken Prometheus/Alertmanager path is
  detectable.
- The same values file has no `inhibit_rules`, and it does not route
  `InfoInhibitor` to `null`. The chart's `InfoInhibitor` rule is intended to
  suppress info alerts when a warning/critical alert exists for that namespace.
  As configured, info alerts (and potentially `InfoInhibitor` itself) can reach
  Telegram. Add the intended inhibition/null route, or deliberately route
  informational alerts away from Telegram.
- Alertmanager currently has 1 desired and 1 available replica. That is a
  reasonable homelab tradeoff, but it leaves notification handling dependent
  on one instance; paired with `Watchdog` going to `null`, an independent
  dead-man's-switch check is especially important.

## Coverage gaps and additions to consider

Recommendations are grouped by operational value, not implementation order.
On 2026-12-30, read-only GETs were made to the metrics paths configured in
`apps/infrastructure/prometheus-external`. Metric names and aggregate values
are recorded below; metric labels were not collected. Vault was skipped because
its metrics endpoint requires authentication. These are point-in-time samples,
not alert rules or threshold decisions.

### Live exporter findings (2026-12-30)

| Component | Observed metrics and values | Alerting implication |
| --- | --- | --- |
| Proxmox | `pve_not_backed_up_total` is `3`; `pve_not_backed_up_info` has 3 series. | Strong evidence for a backup-coverage alert, after checking whether those guests are intentionally excluded. This metric detects guests not covered by any backup job; it does not prove that recent backups succeeded or can be restored. |
| External node-exporters | All 17 checked external node-exporter targets expose `node_filesystem_avail_bytes`, `node_filesystem_files_free`, and `node_filesystem_readonly`. The Vault host's node-exporter was not queried. Current minimum free space is 10.4%; minimum free inodes are 60%. | Filesystem-space and inode alerts are available across these hosts; none currently meets the direct 5%/3% thresholds. Predictive alerts depend on Prometheus's six-hour trend. |
| Other external host-health metrics | All 17 checked targets expose network error/packet counters, CPU/load, and the textfile scrape-error metric. Sixteen expose conntrack, clock, file-descriptor, memory/page-fault, disk-I/O, and interface-up metrics; OPNsense lacks those Linux-specific families. None exposes RAID, systemd-unit, or bonding metrics. | Extend general host alerts only where their metric families exist. Conntrack/textfile alerts are conditional on the corresponding feature being used; don't add RAID/systemd/bonding rules for targets with no series. |
| PostgreSQL | `pg_up` is `1`; `max_connections` is `100`, and observed backends peak at `8`. `pg_stat_activity_max_tx_duration{state="idle in transaction"}` reaches `229188` seconds (about 63.7 hours). | Connection saturation is not a current problem. Investigate the very long idle transaction and add one sustained-age alert if it is not intentional; its duration may retain old snapshots or locks. |
| Kafka and Kafka Connect | One Kafka broker; `underreplicatedpartitions` is `0`. Consumer-group lag peaks at `8`. Connect reports 1 connector/task running, 0 failed tasks, and 0 offset-commit failure percentage. | Alert on sustained lag only for groups with a processing objective, and on failed/non-running tasks for required connectors. A single broker has no broker-failure redundancy even while replication metrics are healthy. |
| RabbitMQ | Memory and disk watermark alarm metrics are both `0`; queue depth is `31`. | Alert on an active resource alarm and on sustained growth/stuck backlog for important queues, not on a one-time nonzero queue depth. |
| Elasticsearch | One data node, 92 active primary shards, 18 unassigned shards; data path has about 11.6 GB available of 21.0 GB. | With one node, unassigned replica shards may be expected. Alert on red health or unavailable primaries and data-path exhaustion; do not alert merely because unassigned-shard count is nonzero. |
| SMART and Jenkins | Both SMART devices report healthy; NVMe critical warning and media errors are `0`, temperatures are 46–49°C. All 7 Jenkins last-build-result series report success. | Existing SMART alerts cover the useful disk-health signals; no additional temperature/drive alert is indicated by this snapshot. A failure alert on the last result is useful only for Jenkins jobs whose failures need action. |

### Recommended additions by component

The external node-health rules below are now configured as custom rules; they
leave the Helm chart's Kubernetes-only rules in place. Other entries remain
candidates, not changes to the Helm chart. Prioritize the first two; add the
others only for workloads whose failure would require action.

| Component | Priority | Alert to add |
| --- | --- | --- |
| **Proxmox** | Very high | Warn when `pve_not_backed_up_total > 0` for 10 minutes, after confirming the three currently uncovered guests are meant to be backed up. Add storage-pool capacity alerts from the storage-specific `pve_disk_usage_bytes` / `pve_disk_size_bytes` series if not covered by host filesystem rules. Add a separate stale/failed-backup alert only after exposing last-success time or job status; coverage alone does not establish backup freshness. |
| **PostgreSQL** | Very high | Warn when `pg_stat_activity_max_tx_duration{state="idle in transaction"} > 900` for 5 minutes. The current maximum is about 63.7 hours, so investigate that session first. Do not add a connection-saturation alert yet: observed backends peak at 8 against `max_connections=100`. |
| **External host filesystems** | Configured; pending GitOps sync | `external-node.yaml` adds the four space and four inode alert variants for external `*-node-exporter` jobs; the chart's stock rules remain for `job="node-exporter"`. The shared direct 5% warning now includes PVE; its duplicate PVE-specific warning was removed. |
| **External host health** | Configured where supported; pending GitOps sync | `external-node.yaml` adds network errors, conntrack, textfile scrape errors, clock, file descriptor, system load, memory pressure, disk-I/O, and interface-flapping alerts. OPNsense is excluded from Linux-only metric families. CPU-high-usage (`info`) is not copied; RAID, systemd, and bonding rules were omitted because no checked external target exposes those metrics. |
| **Kafka Connect** | High | Alert when a required connector has failed or unassigned tasks (`kafka_connect_connect_worker_metrics_connector_failed_task_count`, `kafka_connect_connect_worker_metrics_connector_unassigned_task_count`) and when `kafka_connect_connector_task_metrics_offset_commit_failure_percentage` remains above zero. Restrict to required connectors and allow for intentionally paused tasks. The current exporter reports one running task and no failed tasks. |
| **Kafka** | High | Alert on sustained `kafka_server_replicamanager_underreplicatedpartitions` / `kafka_server_replicamanager_offlinereplicacount` and sustained `kafka_consumergroup_lag_sum` for explicitly important consumer groups. Set lag thresholds from each pipeline's delay tolerance; the current observed lag peaks at 8, which is not by itself a reason to page. One broker means there is no broker-failure redundancy. |
| **Elasticsearch** | High | Alert on red `elasticsearch_cluster_health_status` or unavailable primaries, and on `elasticsearch_filesystem_data_available_bytes` approaching the configured disk watermarks relative to `elasticsearch_filesystem_data_size_bytes`. Do not alert on any unassigned shard: this single-node cluster currently has 18 unassigned shards, which may be replicas. |
| **RabbitMQ** | High | Alert when `rabbitmq_alarms_memory_used_watermark` or `rabbitmq_alarms_free_disk_space_watermark` is `1`. For queues, alert on sustained growth or a stuck backlog only for queues with a defined processing expectation; do not alert on a raw nonzero depth. |
| **Jenkins** | Medium | Alert when `default_jenkins_builds_last_build_result` indicates failure for selected deployment/backup jobs. All 7 current last-build-result series report success; the lifetime failed-build counter is not a suitable failure alert. |
| **Cilium/Hubble** | High, after metric check | Add sustained dataplane-drop and DNS-failure/latency alerts after confirming the exact loaded metric series in Prometheus. Target-up alerts already cover basic scrape availability. |
| **Pi-hole / OPNsense / Headscale** | Conditional | Keep availability checks. Add DNS failure-rate, gateway/WAN, or Headscale database/API-key-expiry alerts only after verifying the relevant metric semantics and which failures need an action; the inspected OPNsense endpoint exposed packet-filter counters, not a clear gateway-health signal. |

### Very high value

| Area | Current evidence | Recommended addition or change |
| --- | --- | --- |
| **Node storage and host coverage** | Kubelet alerts detected a real `imagefs.available` eviction on `k8s-worker-01`. Helm node-exporter alerts select only `job="node-exporter"`; external jobs now have filesystem/inode rules in the custom rule set. | Keep `KubeNodePressure`/`KubeNodeEviction`. Add an early warning for Kubernetes image/ephemeral storage that reflects observed eviction thresholds. Consider external memory/CPU rules only where they are actionable and baselined. |
| **Alert delivery path** | Alertmanager is 1/1 replica. `Watchdog` fires but is routed to `null`; `InfoInhibitor` fires twice and the checked-in config has no inhibition rules or null route for it. | Configure Watchdog to reach an independent dead-man's-switch outside this Alertmanager. Configure the intended InfoInhibitor/null routing and severity inhibition, or explicitly route info alerts away from Telegram. Consider raising actionable node pressure/eviction alerts above `info`. |
| **Backup coverage and freshness** | Proxmox exposes `pve_not_backed_up_total`, currently `3`. No metric was confirmed for backup-job success age or restore testing. | First add a warning when a backup-required guest is not covered by any job; exempt only intentionally disposable guests. Separately expose job failure and age of last successful backup against the recovery-point objective, and periodically test restores. |
| **PostgreSQL transaction health** | `pg_stat_activity_max_tx_duration{state="idle in transaction"}` currently reaches about 63.7 hours. Connection use is low (up to 8 of 100). | Investigate the current long-lived transaction. Add one warning for an idle transaction exceeding an actionable age (for example 15 minutes, sustained for 5 minutes); do not add a connection-saturation alert until usage warrants it. |
| **Data and observability pipeline health** | Exporters expose RabbitMQ alarm/queue metrics, Kafka broker and consumer-lag metrics, Kafka Connect task metrics, and Elasticsearch health/filesystem metrics. Current sample: no RabbitMQ memory/disk alarm, one running Connect task, Kafka lag up to 8, and one Elasticsearch data node. | Alert on RabbitMQ resource alarms and sustained backlog for important queues; failed/non-running Kafka Connect tasks; sustained lag for selected consumer groups; and Elasticsearch red health/data-path exhaustion. Because Elasticsearch is single-node, do not treat all unassigned replicas as failure. Add OTel Collector/transformer queue or export-failure alerts only after confirming their metrics from Prometheus. |

### High value

| Area | Current evidence | Recommended addition |
| --- | --- | --- |
| **Cilium and Hubble behavior** | Cilium agent, Envoy, Operator, and Hubble targets are currently `up`; Hubble DNS/drop/TCP/flow/ICMP/HTTP metrics are enabled, but there are no dedicated rules. | Alert on sustained packet drops, Cilium agent/operator unavailability, and Hubble DNS errors/latency or flow-loss signals. Generic target health already covers basic scrape outages; focus new rules on dataplane degradation. |
| **Application service levels** | `OBS.md` says only `telegram-server` has completed OTel instrumentation; blackbox checks cover endpoint reachability for many services. | For user-critical applications, add request error-rate and latency alerts from application metrics, plus failed/stalled background work where applicable. Keep blackbox probes as external availability checks; they cannot detect an endpoint that responds successfully while its business operation is failing. |
| **Service-specific health** | Software exporters are listed for PVE, OPNsense, PostgreSQL, Kafka, Pi-hole, Jenkins, Elasticsearch, Headscale, RabbitMQ, and Vault; Prometheus rules do not currently use their internal health metrics. | Add only the checks tied to a real response: Vault sealed/unhealthy; Elasticsearch red/unassigned shards; Pi-hole query failures; OPNsense WAN/gateway health; PVE guest/backup state; and replication/consumer lag where those features are used. Confirm exporter metric names first. |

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
| `Watchdog` | Firing, as expected. | Its route goes to `null`, so it is not testing delivery to Telegram or an external heartbeat receiver. |
| `InfoInhibitor` | Two firing instances (one in `monitoring`, one without a namespace label). | The values file has no inhibit rules and does not route this alert to `null`; informational alerts are not currently being inhibited as the rule intends. |
| `KubeNodePressure` | Initially pending on `k8s-worker-01` with `DiskPressure=True` and a `disk-pressure:NoSchedule` taint. At the follow-up check, `DiskPressure=False` and `Ready=True`; kubelet had reported 5.34 GB available of 31.49 GB. Node-exporter showed `/` about 16.94% free and `/boot/efi` about 92.81% free. | The node condition recovered after the eviction/reclaim episode. The built-in node-exporter thresholds were not expected to fire at the sampled `/` free percentage; retain the kubelet pressure alert. |
| `KubeNodeEviction` | Still firing on `k8s-worker-01` after `DiskPressure` cleared; eviction signal is `imagefs.available`. Node events report `EvictionThresholdMet`, and the pod listing contains many evicted Argo CD notification-controller, Prometheus Operator, and reminder-bot pods. | Expected to remain active briefly: the rule is `rate(kubelet_evictions[15m]) > 0` with `for: 0s`, so it records recent evictions even after the node condition clears. Keep it; investigate the storage cause and review evicted-pod cleanup separately. |

