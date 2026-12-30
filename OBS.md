## 1. Overview

### Objectives

The observability stack collects and correlates telemetry from three primary sources: Kubernetes applications, Kubernetes infrastructure, and Proxmox infrastructure. Kubernetes applications use OpenTelemetry for metrics, logs, and traces. Infrastructure metrics use the existing exporter-to-Prometheus pipeline, separate from the OTel application metrics pipeline.

The design aims to:

- Give application metrics, logs, and traces a consistent service identity.
- Preserve trace context in application logs when a trace is active.
- Collect Kubernetes infrastructure logs without duplicating application logs.
- Collect Proxmox service logs and only selected operating-system logs.
- Normalise logs from all sources into a common Elasticsearch document schema.
- Keep source-specific metadata where useful without blindly retaining raw collector attributes.

### Observability Sources

| Source | Metrics | Logs | Traces |
|---|---|---|---|
| Kubernetes applications | Software | Application | Distributed |
| Kubernetes infrastructure | Hardware and software | Infrastructure | — |
| Proxmox infrastructure | Hardware and software | Infrastructure | — |

Infrastructure services, including RabbitMQ and PostgreSQL, are also relevant metric sources and can be dependencies instrumented as part of application distributed traces.

### Architecture Overview

```text
 Kubernetes applications                 Kubernetes infrastructure
 (OTel SDKs: metrics, logs, traces)      (exporters: metrics; OTel Agent: logs)
              │                                         │
              │ OTLP                                    ├── metrics ────────┐
              ▼                                         │                   │
       ┌─────────────────┐                              ▼                   │
       │  OTel Gateway   │◀── OTLP logs ── OTel Agent (DaemonSet)           │
       │   Kubernetes    │                                                  │
       └───────┬─────────┘                                                  │
               │                                                            │
     ┌─────────┼───────────────┐                                            │
     │         │               │                                            │
     ▼         ▼               ▼                                            │
 Prometheus  Tempo           Kafka: logs                                    │
 (app metrics) (traces)        │                                            │
                               ▼                                            │
                       Log Transformer                                      │
                               │                                            │
                               ▼                                            │
                         Kafka: logs-flat                                   │
                               │                                            │
                               ▼                                            │
                       Kafka Connect                                        │
                               │                                            │
                               ▼                                            │
                        Elasticsearch ──► Kibana                            │
                                                                            │
 Proxmox infrastructure                                                     │
 (node-exporter: metrics; OTel Collector: logs)                             │
        │                           │                                       ▼
        ├── node-exporter ──────────────────────────────────────────► Prometheus
        └── OTel Collector ── OTLP ──► OTel Gateway ─► Kafka log pipeline
```

The OTel Gateway is the central processing and routing layer for OTel application telemetry and infrastructure logs. The infrastructure metrics pipeline remains separate from the OTel application metrics pipeline; both ultimately use Prometheus.

### Design Principles

- Keep the three observability sources as the primary grouping.
- Distinguish hardware metrics from software metrics.
- Keep Kubernetes infrastructure and Proxmox infrastructure metric and log collection paths separate.
- Use OTel for all three Kubernetes application signals.
- Exclude application container logs from the Kubernetes infrastructure log path because applications emit their own logs through the OTel SDK.
- Preserve original log content, OTel timestamps and severity, trace context, and useful source metadata.
- Do not fabricate unavailable metadata, severity, or trace identifiers.
- Keep raw OTLP batches separate from flattened Elasticsearch documents.

## 2. Observability Sources

### 2.1 Kubernetes Applications

Kubernetes applications use the OpenTelemetry SDK and instrumentation to emit software metrics, application logs, and distributed traces. All three signals use the same OTel resource identity and are sent to the OTel Gateway over OTLP. The application only needs to know the Gateway's OTLP endpoint; the Gateway handles processing and routing.

Currently, only `telegram-server` is implemented. Its logs, application metrics, and traces are done and verified; its metrics and traces have Grafana dashboards.

#### Software Metrics

```text
Application
     │ OTLP metrics
     ▼
OTel Gateway
     │
     ▼
Prometheus
```

Application metrics use a stable resource identity:

```text
service.name
service.version
deployment.environment.name
```

High-cardinality Kubernetes metadata is generally excluded from application metrics. `trace_id` and `span_id` are not metric attributes because they would create excessive Prometheus time series. Metrics are used for aggregation and monitoring; logs and traces provide request-level correlation.

#### Application Logs

Application logging uses the OpenTelemetry logging SDK and OTLP log exporter rather than Kubernetes node log collection:

```text
Application logging
       │
       ▼
OpenTelemetry LoggerProvider
       │
       ▼
OTLPLogExporter
       │ OTLP/gRPC
       ▼
OTel Gateway
```

The OTel logging SDK can attach the active tracing context to a log record. A log emitted outside a trace has no `trace_id` or `span_id`; a log emitted while a span is active contains the corresponding context.

```text
Application startup
    trace_id = absent
    span_id  = absent

HTTP request
    trace_id = abc123
    span_id  = 111

RabbitMQ operation
    trace_id = abc123
    span_id  = 222
```

The HTTP request and RabbitMQ operation belong to the same distributed trace but have different spans.

Python applications use the OpenTelemetry logging SDK with the standard OTLP/gRPC log exporter. `LoggingInstrumentor` integrates trace context with Python logging. It may add helper attributes to Python `LogRecord` objects:

```text
otelSpanID
otelTraceID
otelTraceSampled
otelServiceName
```

These are Python logging attributes, not canonical OTLP trace fields. The log transformer removes these helper attributes before Elasticsearch ingestion. The canonical OTLP fields are `traceId`, `spanId`, and `flags`; these are flattened to `trace.id`, `span.id`, and `trace.flags`.

#### Distributed Traces

```text
Application
     │ OTLP traces
     ▼
OTel Gateway
     │
     ▼
Tempo
```

A trace consists of one or more spans. For example:

```text
Trace
 ├── HTTP server span
 ├── application processing span
 ├── RabbitMQ span
 ├── database span
 └── HTTP client span
```

Each span contains information such as:

```text
trace_id
span_id
service.name
service.version
deployment.environment.name
```

Instrumentation propagates trace context between services and supported dependencies. Calls to infrastructure services such as RabbitMQ and PostgreSQL remain part of the application trace design.

#### Application Identity

The same resource identity is used across application metrics, logs, and traces.

| Field | Example | Signals |
|---|---|---|
| `service.name` | `telegram-server` | Metrics, logs, traces |
| `service.version` | `1.2.0` | Metrics, logs, traces |
| `deployment.environment.name` | `dev` | Metrics, logs, traces |

#### Kubernetes Metadata

The OTel Gateway enriches application telemetry with Kubernetes metadata where appropriate:

```text
k8s.namespace.name
k8s.pod.name
k8s.container.name
k8s.node.name
```

Example:

```text
service.name                   = telegram-server
service.version                = 1.2.0
deployment.environment.name   = dev
k8s.namespace.name             = telegram-server-dev
k8s.pod.name                   = telegram-server-7d8d...
k8s.container.name             = backend
k8s.node.name                  = k8s-worker-01
```

Not all metadata is included in every signal. High-cardinality Kubernetes fields are avoided in metrics where they would unnecessarily increase Prometheus series cardinality.

#### Instrumentation Requirements

- Instrument applications with the OpenTelemetry SDK for metrics, logs, and traces.
- Send all three signals to the OTel Gateway over OTLP.
- Use a consistent `service.name`, `service.version`, and `deployment.environment.name`.
- Ensure application logs retain trace context when available.
- Instrument calls to supported dependencies, including RabbitMQ and PostgreSQL, so they can be represented in distributed traces.
- Do not add `trace_id` or `span_id` as metric attributes.

### 2.2 Kubernetes Infrastructure

Kubernetes infrastructure includes hardware and software metric sources and infrastructure logs from Kubernetes system components and nodes. Its metrics and logs use separate collection paths.

#### Hardware Metrics

Kubernetes hardware metrics are part of the existing infrastructure exporter pipeline to Prometheus, not the OTel application metrics pipeline. The source lists Kubernetes infrastructure metrics generally and identifies `node-exporter` as an infrastructure metrics source.

#### Software Metrics

The existing exporter and native-metrics pipeline includes:

```text
node-exporter ──────────────→ Prometheus
Cilium metrics ─────────────→ Prometheus
kube-state-metrics ─────────→ Prometheus
```

OTel does not replace the existing infrastructure metrics architecture.

Kubernetes infrastructure hardware and software metrics are done and verified, with a Grafana dashboard.

#### Infrastructure Logs

Each Kubernetes node runs an OTel Collector as a DaemonSet, called the OTel Agent. It collects Kubernetes infrastructure logs locally, enriches them with Kubernetes metadata, filters sources, and forwards logs to the OTel Gateway over OTLP.

```text
Kubernetes node
      │
      ▼
OTel Agent
      ├── filelog
      ├── k8sattributes
      └── filtering
      │ OTLP
      ▼
OTel Gateway
```

Infrastructure log sources include:

```text
kube-apiserver
kube-controller-manager
kube-scheduler
etcd
kube-proxy
CoreDNS
Cilium
Hubble
other kube-system components
```

The Agent enriches logs with available Kubernetes metadata:

```text
k8s.namespace.name
k8s.pod.name
k8s.container.name
k8s.node.name
```

Host-level logs such as kubelet and containerd can also be collected through sources such as journald. Application container logs are excluded from this path because Kubernetes applications emit their own application logs through the OpenTelemetry SDK; this prevents duplicate ingestion.

#### Log Collection and Filtering

Add Kubernetes infrastructure log sources to the OTel Agent whitelist filter in `otel-agent/values.yaml` in GitOps, and update the log transformer on the Kafka host when the source requires schema handling. See [Adding Kubernetes Infrastructure](#adding-kubernetes-infrastructure) and [Updating Log Schema and Transformer](#updating-log-schema-and-transformer).

Kubernetes infrastructure logs are done and verified, deployed with the OTel Agent DaemonSet.

### 2.3 Proxmox Infrastructure

Proxmox infrastructure covers PVE hosts and LXC/VM workloads. Ansible installs `node-exporter` and an OTel Collector for PVE infrastructure. Prometheus scrapes `node-exporter` directly; the OTel Collector sends logs to the OTel Gateway. These are separate collection paths.

#### Hardware Metrics

Proxmox host hardware metrics are exposed by `node-exporter`, which Prometheus scrapes directly. This collection is implemented.

#### Software Metrics

The existing infrastructure metrics pipeline includes PVE and software exporters, as applicable:

```text
node-exporter (PVE hosts) ──→ Prometheus (direct scrape)
PVE exporter ───────────────→ Prometheus
OPNsense exporter ──────────→ Prometheus
RabbitMQ exporter ──────────→ Prometheus
PostgreSQL exporter ────────→ Prometheus
```

Software metrics are currently collected for only these sources: PVE, OPNsense, PostgreSQL, Kafka, Pi-hole, Jenkins, Elasticsearch, Headscale, RabbitMQ, and Vault.

#### Infrastructure Logs

An OTel Collector is installed for PVE infrastructure by Ansible and configured to send logs to the OTel Gateway over OTLP. It collects PVE logs and selected service logs from PVE LXC/VM workloads.

```text
Proxmox host / LXC / VM
          │
          ├── service logs
          ├── selected OS logs
          └── PVE logs
                  │
                  ▼
            OTel Collector
                  │ OTLP
                  ▼
            OTel Gateway
```

#### Log Collection Policy

Proxmox infrastructure log collection is implemented. Collect the service logs required for each host's role and collect OS-level logs selectively rather than ingesting all system logs:

1. **Primary application logs:** The service the machine exists to run.
2. **Supporting service logs:** Services that materially affect its operation.
3. **Relevant system logs:** SSH authentication, service failures, kernel or disk errors where useful.

## 3. Telemetry Collection Architecture

### OpenTelemetry Architecture

Kubernetes applications send OTel metrics, logs, and traces to the OTel Gateway. Kubernetes infrastructure logs are collected locally by the OTel Agent; Proxmox logs are collected by an OTel Collector installed by Ansible. Both infrastructure log paths forward OTLP logs to the Gateway. Prometheus scrapes PVE `node-exporter` directly. The Gateway routes application metrics to Prometheus, traces to Tempo, and logs to Kafka.

Infrastructure metrics do not pass through the OTel application metrics pipeline. Exporters and native infrastructure metrics continue to send metrics directly to Prometheus.

The architecture overview diagram in [Section 1](#architecture-overview) is the overall component diagram; the following subsections define collector responsibilities and telemetry paths.

### OTel Agent

- OTel Collector deployed as a Kubernetes DaemonSet, one instance per Kubernetes node.
- Collects Kubernetes infrastructure logs locally using sources such as `filelog`.
- Enriches logs with Kubernetes metadata using `k8sattributes`.
- Applies filtering, including excluding application container logs.
- Can collect selected host-level logs such as journald.
- Forwards infrastructure logs to the OTel Gateway over OTLP.

### OTel Gateway

- OTel Collector deployed as a Kubernetes Deployment.
- Central processing and routing layer.
- Receives telemetry from Kubernetes applications, OTel Agents, and OTel Collectors on Proxmox hosts.
- Enriches telemetry with Kubernetes metadata where applicable.
- Performs batching and processing.
- Routes telemetry to the appropriate backends:

```text
Application metrics → Prometheus
Application traces  → Tempo
Logs                → Kafka
```

### Proxmox OTel Collector

- OTel Collector installed for Proxmox infrastructure by Ansible.
- Collects PVE and selected host/service logs, including service logs from LXC/VM workloads where required.
- Collects OS-level logs selectively.
- Forwards logs to the Kubernetes OTel Gateway over OTLP.
- Does not collect metrics for Prometheus; PVE `node-exporter` is scraped directly by Prometheus.

### Metrics Collection

The infrastructure metrics pipeline is independent of the OTel application metrics pipeline:

```text
PVE node-exporter (directly scraped)
pve-exporter
Kubernetes node-exporter
OPNsense exporter
RabbitMQ exporter
PostgreSQL exporter
Cilium metrics
kube-state-metrics
       │
       ▼
   Prometheus
```

Kubernetes application metrics instead travel from application SDKs through the OTel Gateway to Prometheus.

### Blackbox Probes
  
Blackbox Exporter runs in an LXC on a Proxmox node and performs active availability checks for targets configured in GitOps. Prometheus Operator `Probe` resources under `apps/infrastructure/blackbox-probe/` define the targets and use the exporter at `192.168.20.130:9115`; the probes run every 30 seconds.
  
The configured checks cover HTTP/HTTPS, TCP, ICMP, and DNS. External dependencies are maintained separately from internal targets; currently the Tailscale Funnel endpoint `https://headscale.tail6fccd5.ts.net` is checked over HTTPS. Probe failures are exposed to Prometheus as `probe_success`; the `BlackboxProbeFailure` alert fires when a probe has failed for two minutes.

### Telemetry Routing

| Telemetry | Collection path | Destination |
|---|---|---|
| Kubernetes application metrics | Application OTel SDK → OTel Gateway | Prometheus |
| Kubernetes application traces | Application OTel SDK → OTel Gateway | Tempo |
| Kubernetes application logs | Application OTel SDK → OTel Gateway | Kafka log pipeline |
| Kubernetes infrastructure metrics | Infrastructure exporters/native metrics | Prometheus |
| Kubernetes infrastructure logs | OTel Agent → OTel Gateway | Kafka log pipeline |
| Proxmox infrastructure metrics | PVE node-exporter, scraped directly | Prometheus |
| Proxmox infrastructure logs | OTel Collector → OTel Gateway | Kafka log pipeline |

## 4. Log Processing Pipeline

### Pipeline Architecture

Logs from Kubernetes applications, Kubernetes infrastructure, and Proxmox infrastructure converge at the OTel Gateway. The Gateway exports OTLP/JSON batches to Kafka's `logs` topic. The transformer expands each batch into individual records and publishes flattened documents to `logs-flat`; Kafka Connect then delivers them to Elasticsearch for Kibana investigation.

```text
Kubernetes applications ───────┐
                               │
Kubernetes infrastructure ─────┼─► OTel Gateway
                               │        │ OTLP/JSON batches
Proxmox infrastructure ────────┘        ▼
                                     Kafka: logs
                                         │
                                         ▼
                                  Log Transformer
                                         │ one message per LogRecord
                                         ▼
                                   Kafka: logs-flat
                                         │
                                         ▼
                              Kafka Connect Elasticsearch Sink
                                         │
                                         ▼
                                    Elasticsearch
                                         │
                                         ▼
                                      Kibana
```

### Kafka Topics and Message Flow

- `logs` contains OTLP JSON batches. A single Kafka message can contain multiple OpenTelemetry log records.
- The transformer expands each batch into individual log documents.
- `logs-flat` contains one flattened JSON document per log record.
- Kafka Connect consumes `logs-flat` and writes individual documents to Elasticsearch.
- Keeping the two topics separate leaves the raw OTLP transport format independent from the Elasticsearch document format.

### Raw OTLP Log Format

The following examples show raw OTLP JSON batches before transformation. They are not flattened Elasticsearch documents.

#### Kubernetes Logs

```json
{
  "resourceLogs": [
    {
      "resource": {
        "attributes": [
          {
            "key": "k8s.namespace.name",
            "value": { "stringValue": "monitoring" }
          },
          {
            "key": "k8s.pod.name",
            "value": { "stringValue": "example-pod" }
          },
          {
            "key": "k8s.container.name",
            "value": { "stringValue": "example-container" }
          },
          {
            "key": "k8s.node.name",
            "value": { "stringValue": "k8s-worker-01" }
          }
        ]
      },
      "scopeLogs": [
        {
          "scope": {},
          "logRecords": [
            {
              "timeUnixNano": "1796978813882029712",
              "observedTimeUnixNano": "1796978814060785543",
              "body": {
                "stringValue": "Example Kubernetes log message"
              },
              "attributes": [
                {
                  "key": "log.file.path",
                  "value": { "stringValue": "/var/log/pods/example-pod/0.log" }
                },
                {
                  "key": "log.iostream",
                  "value": { "stringValue": "stderr" }
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

#### Proxmox / Journald Logs

```json
{
  "resourceLogs": [
    {
      "resource": {
        "attributes": [
          {
            "key": "host.name",
            "value": { "stringValue": "samba" }
          },
          {
            "key": "host.role",
            "value": { "stringValue": "samba" }
          },
          {
            "key": "host.id",
            "value": { "stringValue": "example-machine-id" }
          }
        ]
      },
      "scopeLogs": [
        {
          "scope": {},
          "logRecords": [
            {
              "timeUnixNano": "1797045696922821000",
              "observedTimeUnixNano": "1797045697280862847",
              "severityNumber": 17,
              "severityText": "ERROR",
              "body": {
                "stringValue": "Example journald log message"
              },
              "attributes": [
                {
                  "key": "systemd.unit",
                  "value": { "stringValue": "ssh.service" }
                },
                {
                  "key": "syslog.identifier",
                  "value": { "stringValue": "sshd" }
                },
                {
                  "key": "journald.cursor",
                  "value": { "stringValue": "example-journald-cursor" }
                },
                {
                  "key": "journald.sequence_number",
                  "value": { "intValue": "9411" }
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

### Log Transformer

The log transformer runs on the Kafka LXC as a systemd service:

```text
/opt/kafka/otel-log-transformer.py
```

It uses:

```text
/opt/kafka/otel-transformer-venv/bin/python
```

Responsibilities:

- Consume OTLP JSON messages from `logs`.
- Extract individual `LogRecord` objects.
- Flatten resource and log attributes.
- Convert OTLP timestamps to `@timestamp`.
- Preserve severity, message, and trace context.
- Remove unwanted Python `otel*` helper attributes.
- Produce one flattened JSON document per log record to `logs-flat`.

```text
logs
  │ OTLP JSON batch
  ▼
Transformer
  ├── resource attributes
  ├── scope information
  ├── log attributes
  ├── timestamp
  ├── severity
  ├── body
  └── trace context
  │
  ▼
logs-flat
  │ one record per message
  ▼
Elasticsearch
```

### Standardised Log Schema

The OTel Log Transformer normalises logs from Kubernetes applications, Kubernetes infrastructure, and Proxmox infrastructure into a common flat Elasticsearch document structure. The schema has shared core fields and optional source-specific metadata. Omit fields when unavailable rather than filling them with empty or fabricated values.

#### Common Fields

| Field | Type | Description |
|---|---|---|
| `@timestamp` | date | Original event timestamp (UTC) |
| `observed_timestamp` | date | Timestamp when the log was observed by OTel |
| `message` | text | Human-readable log message |
| `event.original` | text | Original, unmodified log body before parsing or transformation; does not include the OTel envelope |
| `severity` | keyword | Normalised severity text |
| `severity_number` | integer | OpenTelemetry severity number |
| `log.source` | keyword | Original log source type: `kubernetes` or `journald`; `journald` identifies logs collected from Proxmox infrastructure through systemd-journald |
| `log.category` | keyword | `application` or `infrastructure` |
| `host.name` | keyword | Host that generated the log |
| `host.role` | keyword | Host role, e.g. `proxmox` |

#### Kubernetes Metadata

Applicable to Kubernetes application and infrastructure logs. Populate fields only when the corresponding Kubernetes metadata is available.

| Field | Type | Description |
|---|---|---|
| `k8s.namespace.name` | keyword | Kubernetes namespace |
| `k8s.pod.name` | keyword | Pod name |
| `k8s.pod.uid` | keyword | Pod UID |
| `k8s.container.name` | keyword | Container name |
| `k8s.container.restart_count` | integer | Container restart count |
| `k8s.node.name` | keyword | Kubernetes node name |
| `log.iostream` | keyword | `stdout` or `stderr` |
| `log.file.path` | keyword | Container log file path |
| `log.file.name` | keyword | Container log filename |
| `log.tag` | keyword | CRI log tag |

#### Application and Service Metadata

These optional fields describe the application that generated the log.

| Field | Type | Description |
|---|---|---|
| `service.name` | keyword | Service name |
| `service.version` | keyword | Service version |
| `service.instance.id` | keyword | Service instance identifier |
| `deployment.environment.name` | keyword | Deployment environment, e.g. `prod` |
| `otel.scope.name` | keyword | OpenTelemetry instrumentation scope |
| `telemetry.sdk.language` | keyword | SDK language |
| `telemetry.sdk.name` | keyword | SDK name |
| `telemetry.sdk.version` | keyword | SDK version |
| `app.*` | Varies | Application-specific attributes, e.g. `app.resource` |

Preserve application-specific attributes such as `chat_id` and `update_id` using appropriate mappings.

#### Distributed Tracing Metadata

These optional fields correlate logs with distributed traces.

| Field | Type | Description |
|---|---|---|
| `trace.id` | keyword | Trace ID |
| `span.id` | keyword | Span ID |
| `trace.flags` | integer | Trace flags |

#### PVE / Journald Metadata

These optional fields apply to Proxmox infrastructure logs.

| Field | Type | Description |
|---|---|---|
| `process.pid` | long | Process ID |
| `process.name` | keyword | Process name |
| `process.executable` | keyword | Executable path |
| `process.command_line` | keyword | Process command line |
| `process.user.id` | keyword | User ID |
| `process.group.id` | keyword | Group ID |
| `systemd.unit` | keyword | Systemd unit |
| `systemd.slice` | keyword | Systemd slice |
| `systemd.cgroup` | keyword | Systemd cgroup |
| `systemd.transport` | keyword | Journald transport |
| `syslog.identifier` | keyword | Syslog identifier |
| `syslog.pid` | long | Syslog process ID |
| `syslog.facility` | integer | Syslog facility |
| `journald.cursor` | keyword | Journald cursor for record identification |
| `journald.sequence_number` | long | Journald sequence number |
| `journald.sequence_id` | keyword | Journald sequence ID |
| `journald.boot_id` | keyword | Boot ID |
| `journald.monotonic_timestamp` | long | Monotonic timestamp |

Other useful journald attributes may be retained when required. Unnecessary raw metadata such as `_CAP_EFFECTIVE`, `_SELINUX_CONTEXT`, and `SYSLOG_RAW` should not be included by default.

### Normalisation Rules

| Field | Rule |
|---|---|
| `@timestamp` | Use OTel `timeUnixNano`; fall back to `observedTimeUnixNano` if unavailable. |
| `observed_timestamp` | Use OTel `observedTimeUnixNano`. |
| `message` | Extract the human-readable message from structured logs; otherwise preserve the original body. |
| `event.original` | Preserve the original, unmodified log body before parsing or transformation. Do not store the entire OTel envelope. |
| `severity` | Preserve existing OTel severity; otherwise extract from recognised application log fields. |
| `severity_number` | Preserve existing OTel severity number; otherwise derive from the normalised severity. |
| `host.name` | Use Kubernetes node name for Kubernetes logs and hostname for Proxmox logs. |
| `log.source` | Set to `kubernetes` for Kubernetes-originated logs and `journald` for Proxmox infrastructure logs collected through journald. |
| `log.category` | Set to `application` or `infrastructure` based on the originating workload or source context, not merely the transport mechanism. |
| Source metadata | Map source-specific attributes into their corresponding standardised namespaces. Preserve useful metadata without blindly copying raw source attributes. |
| Unknown attributes | Preserve useful application-specific attributes without blindly copying all source metadata. |

### Severity Mapping

Use the OpenTelemetry severity model, with the minimum severity number for each range.

| Severity | Severity Number |
|---|---:|
| TRACE | 1 |
| DEBUG | 5 |
| INFO | 9 |
| WARN | 13 |
| ERROR | 17 |
| FATAL | 21 |

Severity extraction should support common application logging formats:

- JSON: `{"level":"info","msg":"Example"}`
- Logfmt: `level=info msg="Example"`

Recognised severity keys may include `level`, `severity`, `lvl`, and `log_level`. Matching is case-insensitive. Unknown levels must not be mapped arbitrarily. If severity cannot be determined, omit both severity fields. Existing OTel severity values take precedence over extracted values. Do not infer severity from `stdout` or `stderr`.

### Elasticsearch Mapping Guidelines

| Field category | Mapping |
|---|---|
| Timestamps | `date` |
| Severity | `keyword` |
| Severity number | `integer` |
| Identifiers (trace, span, pod UID) | `keyword` |
| Names and labels | `keyword` |
| Paths and executable names | `keyword` |
| Message and original event | `text` |
| Process IDs and sequence numbers | `long` |
| Restart count and trace flags | `integer` |

Use explicit mappings for known fields rather than relying entirely on dynamic mapping. Avoid unnecessary `.keyword` subfields on fields already mapped as `keyword`.

Schema design principles:

- Maintain a consistent common schema across all log sources.
- Keep source-specific metadata optional and namespaced.
- Preserve original log content and useful application attributes.
- Preserve existing OTel timestamps and severity metadata.
- Separate OTel metadata mapping from application message parsing.
- Avoid discarding useful journald identifiers required for troubleshooting and deduplication.
- Keep documents flat; use ordinary JSON objects rather than Elasticsearch `nested` mappings unless nested query semantics are required.
- Distinguish the original log source from the transport and collection mechanism.
- Preserve the original log body separately from the OTel envelope and transformed message.

### Processed Log Format

The transformer emits one flattened JSON document per record to `logs-flat`. Kafka Connect consumes that topic and writes individual documents to Elasticsearch.

```json
{
  "@timestamp": "2026-09-24T14:12:21.083Z",
  "severity": "INFO",
  "severity_number": 9,
  "message": "Telegram update processed",
  "service.name": "telegram-server",
  "service.version": "1.2.0",
  "deployment.environment.name": "dev",
  "k8s.namespace.name": "telegram-server-dev",
  "k8s.pod.name": "telegram-server-7d8d...",
  "k8s.container.name": "backend",
  "trace.id": "abc123...",
  "span.id": "111...",
  "trace.flags": 1
}
```

`trace.id` and `span.id` are present only when the original OTLP log record contains trace context. Logs outside a trace do not receive fabricated or zero-valued trace IDs.

## 5. Telemetry Backends and Visualisation

| Component | Responsibility and telemetry |
|---|---|
| **Prometheus** | Metrics storage and querying. Receives application metrics routed through the OTel Gateway and infrastructure metrics from the separate exporter/native-metrics pipeline. |
| **Tempo** | Distributed trace storage and querying. Receives application traces routed through the OTel Gateway. |
| **Kafka** | Durable log transport. `logs` holds OTLP JSON batches; `logs-flat` holds one flattened log record per message. |
| **Elasticsearch** | Log storage and querying. Receives flattened log documents from Kafka Connect. |
| **Kibana** | Log visualisation and investigation over Elasticsearch. |
| **Grafana** | Observability dashboards, including metrics and traces dashboards where implemented. It stores configuration, not telemetry; it has no telemetry retention setting. |

The log processing path and distinction between raw OTLP batches and flattened documents are described in [Section 4](#4-log-processing-pipeline).

## 6. Distributed Tracing and Log Correlation

### Trace Context Propagation

Application instrumentation propagates trace context between services and supported dependencies. Calls to infrastructure services such as RabbitMQ and PostgreSQL are part of the distributed tracing design. A request can include spans for frontend, backend, classification, database, RabbitMQ, and HTTP client/server work, as appropriate to the instrumented application.

### Application Log Correlation

Application logs and traces share OpenTelemetry trace context. A trace can be identified in Tempo and its logs found in Elasticsearch using the same trace ID:

```text
Trace ID: 4bf92f3577b34da6a3ce929d0e0e4736

Tempo
 ├── frontend span
 ├── backend span
 ├── classification span
 └── database span

Elasticsearch
 ├── backend log
 │     trace.id = 4bf92f3577b34da6a3ce929d0e0e4736
 │
 └── classification log
       trace.id = 4bf92f3577b34da6a3ce929d0e0e4736
```

The span ID identifies the specific span that emitted a log:

```text
backend log
    trace.id = abc123
    span.id  = 111

database log
    trace.id = abc123
    span.id  = 222
```

Investigation workflow:

1. Identify a trace in Tempo.
2. Obtain its `trace.id`.
3. Search Elasticsearch for logs with the same `trace.id`.
4. Use `span.id` to associate logs with individual spans.
5. Investigate the request across services and infrastructure dependencies.

### Infrastructure Service Instrumentation

Calls to infrastructure services, including RabbitMQ and PostgreSQL, should remain part of application distributed traces when the application and dependency instrumentation support them. The same trace can then connect application spans and logs with dependency operations. No separate infrastructure-service tracing collector or additional implementation is specified here.

## 7. Alerting and Notifications

### Alerting Architecture

Alertmanager is deployed as part of `kube-prometheus-stack` and handles alert grouping, routing, and notifications from Prometheus. The configured notification flow is:

```text
Prometheus → Alertmanager → Telegram Notification Server → Telegram
```

Prometheus alert rules provide alerts to Alertmanager. No individual Prometheus alert-rule definitions are specified in the source documentation.

### Prometheus Alert Rules

Prometheus is the source of alerts handled by Alertmanager. Specific rule names, expressions, and thresholds are not documented here.

### Alertmanager

#### Notification Flow

Alertmanager sends notifications to the Telegram Notification Server through this webhook endpoint:

```text
http://telegram-server.telegram-server-prod.svc.cluster.local:8000/v1/notifications
```

The notification server then delivers notifications to Telegram.

#### Routing and Grouping

- **Default receiver:** `telegram-notifications`
- **Group by:** `alertname`, `severity`
- **Group wait:** 30s before the first notification.
- **Group interval:** 5m between notifications when a group changes.
- **Repeat interval:** 4h for ongoing alerts.
- **Resolve timeout:** 5m.
- **Send resolved:** Enabled.
- **Maximum alerts per notification:** 20.

#### Webhook Configuration

Alertmanager is part of `kube-prometheus-stack`. Its configured default receiver is `telegram-notifications`, which sends to the notification server webhook endpoint above. The source documentation does not provide a complete Alertmanager YAML configuration.

#### Custom Webhook Payload

The webhook sends four fields:

| Field      | Purpose                                                                  |
| ---------- | ------------------------------------------------------------------------ |
| `title`    | Alert status and name.                                                   |
| `message`  | Alert name, summary, description, and instance.                          |
| `severity` | Maps firing/resolved alerts to `info`, `warning`, `error`, or `success`. |
| `source`   | Identifies the source as `alertmanager`.                                 |

The `toJson` template function encodes the rendered title and message as JSON strings. This prevents annotation text containing colons or other special characters from being incorrectly parsed as YAML mappings.

#### Watchdog

The built-in `Watchdog` alert is continuously firing as a monitoring heartbeat. It is routed to a `null` receiver to prevent unnecessary Telegram notifications.

## 8. Retention Policy

| Storage | Retention | Reason |
|---|---|---|
| OTel Agent/Gateway queues | No long-term retention | Transient buffering only |
| Kafka `logs` | 3–7 days | Replay window |
| Kafka `logs-flat` / other output topics, if present | 3–7 days | Avoid unnecessary duplicate retention |
| Kafka `logs-dlq` | 7–14 days | Keep failed records for investigation |
| Elasticsearch `logs-flat` | 30 days | Primary searchable log store |
| Prometheus | 30 days | Primary metrics store |
| Tempo | 30 days | Primary trace store |
| Kubernetes container log files | 1–3 days, size-limited | Local operational buffer |
| Grafana | No telemetry retention setting | Stores configuration, not telemetry |

## 9. Deployment and Configuration

### GitOps

Kubernetes observability components and configuration are managed through GitOps. The source explicitly references:

```text
otel-agent/values.yaml
```

Use the OTel Agent values to update the infrastructure log whitelist filter when adding Kubernetes infrastructure log sources. The GitOps configuration also contains ServiceMonitors and Prometheus external-target configuration used when adding metric exporters; exact paths beyond the references in the operational workflow are not specified.

The OTel Agent is deployed as a DaemonSet and the OTel Gateway as a Kubernetes Deployment. Alertmanager is deployed as part of `kube-prometheus-stack`.

### Ansible

Use Ansible to install `node-exporter` and an OTel Collector for PVE infrastructure. Prometheus scrapes `node-exporter` directly; the OTel Collector sends logs to the OTel Gateway. The source does not identify a specific Ansible playbook or role path.

### Collector Configuration

- Kubernetes infrastructure logs: OTel Agent DaemonSet, including `filelog`, `k8sattributes`, and filtering; the referenced GitOps values path is `otel-agent/values.yaml`.
- Central processing and routing: OTel Gateway Kubernetes Deployment.
- Proxmox metrics: Ansible installs `node-exporter`, which Prometheus scrapes directly.
- Proxmox and selected LXC/VM logs: Ansible installs an OTel Collector configured to send logs to the OTel Gateway.
- Kubernetes application signals: application OTel SDKs/exporters send OTLP to the Gateway.

The source does not include full Agent, Gateway, or Proxmox OTel Collector YAML configuration.

### Backend Configuration

The documented log transformer deployment details are:

```text
/opt/kafka/otel-log-transformer.py
/opt/kafka/otel-transformer-venv/bin/python
```

The transformer runs as a systemd service on the Kafka LXC and reads from `logs`, publishing flattened records to `logs-flat`. Kafka Connect consumes `logs-flat` and writes documents to Elasticsearch. Prometheus stores metrics, Tempo stores traces, Elasticsearch stores searchable logs, Kibana supports log investigation, and Grafana holds dashboard configuration and visualisations.

## 10. Operational Workflows

### Adding a Kubernetes Application

1. Instrument the application with OTel to export logs, metrics, and traces to the OTel Gateway.
2. Use a consistent application identity across all three signals.
3. Ensure application logs include trace context when present.
4. Create an observability dashboard in Grafana.
5. Add the application to Blackbox monitoring.

### Adding Kubernetes Infrastructure

1. If software metrics are available, add the relevant Grafana dashboard.
2. For logs, add the source to the OTel Agent whitelist filter in `otel-agent/values.yaml` in GitOps.
3. Update `/opt/kafka/otel-log-transformer.py` on Kafka when the source needs transformer/schema handling.
4. Add the source to Blackbox monitoring.

### Adding Proxmox Infrastructure

1. Use Ansible to install `node-exporter` and an OTel Collector for PVE infrastructure.
2. Ensure Prometheus scrapes `node-exporter` directly and configure the OTel Collector to send logs to the OTel Gateway.
3. Add a ServiceMonitor in GitOps.
4. Add an infrastructure dashboard in Grafana.
5. If software metrics are applicable, add the target to `prometheus-external` in GitOps and add an observability dashboard in Grafana.
6. Add the source to Blackbox monitoring.
7. Follow the selective log collection policy in [Section 2.3](#23-proxmox-infrastructure).

### Adding Metrics Exporters

For new Proxmox infrastructure, use Ansible to install `node-exporter` and an OTel Collector. Prometheus scrapes `node-exporter` directly, while the OTel Collector sends logs to the OTel Gateway. Add a ServiceMonitor in GitOps and an infrastructure Grafana dashboard. If software metrics apply, add the target to `prometheus-external` in GitOps and create an observability dashboard. The source provides no more specific exporter configuration path.

### Adding Log Sources

- For Kubernetes infrastructure, update the OTel Agent whitelist filter in `otel-agent/values.yaml`.
- For Proxmox infrastructure, use Ansible to install/configure the OTel Collector to send logs to the OTel Gateway; collect only the appropriate service and selected OS logs.
- Add the source to Blackbox monitoring where required by the source-specific workflows.
- Update the transformer if the new source requires new field mappings or normalisation.

### Updating Log Schema and Transformer

Update the transformer on the Kafka LXC at `/opt/kafka/otel-log-transformer.py` when adding support for source-specific attributes, parsing, or schema mappings. Keep `logs` as the raw OTLP JSON batch topic and `logs-flat` as the one-record-per-message flattened output. Preserve useful application attributes, OTel timestamps/severity/trace context, and useful journald identifiers; avoid blindly copying raw attributes or fabricating unavailable fields. The service uses `/opt/kafka/otel-transformer-venv/bin/python`.

