# Awesome-Full-Stack-Observability

## Top Full-Stack Observability Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Unified Metrics, Logs & Distributed Traces (MELT), OpenTelemetry Instrumentation & Collectors, eBPF Zero-Code Profiling & Network Telemetry, AIOps Alert Correlation, Real User Monitoring (RUM) & High-Scale Time-Series Storage*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Full-Stack Observability**. These telemetry collectors, distributed tracing backends, time-series metric engines, log aggregators, eBPF profilers, and unified visualization suites give SREs, platform engineers, and developers end-to-end visibility from browser/mobile frontends and Kubernetes clusters down to microservices, databases, and Linux kernel syscalls.

**Examples** include Dynatrace End-to-End Observability, Datadog, New Relic, Grafana Cloud, Splunk Observability Cloud, Elastic Observability, Chronosphere, Honeycomb, Sumo Logic, and Cisco AppDynamics (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship unified observability & OpenTelemetry platforms (OpenTelemetry, Grafana LGTM Stack, SigNoz, Uptrace, HyperDX, OpenObserve, SkyWalking), high-scale metrics & log engines (Prometheus, VictoriaMetrics, Thanos, Grafana Loki, ClickHouse, Vector), eBPF zero-code instrumentation & continuous profiling (Grafana Beyla, Pixie, Cilium Hubble, Parca, Pyroscope), and synthetic/incident suites (Uptime Kuma, Keep, Sentry) — ideal for SREs, platform architects, DevOps engineers, and observability leads.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace End-to-End Observability](https://dynatrace.com)**  
  AI-powered full-stack observability platform uniting OneAgent automatic discovery, Smartscape topology mapping, Davis causal AI root-cause analysis, APM, infrastructure, and security monitoring.

- **[Datadog](https://datadoghq.com)**  
  Cloud-scale monitoring and security platform integrating infrastructure metrics, APM distributed tracing, log management, Real User Monitoring (RUM), synthetic tests, and Watchdog AI anomaly detection.

- **[New Relic](https://newrelic.com)**  
  All-in-one observability platform ingesting metrics, events, logs, and traces (MELT) with NRQL querying, full-stack APM, browser/mobile monitoring, and usage-based pricing.

- **[Grafana Cloud](https://grafana.com)**  
  Managed composable observability stack built around Grafana, Mimir (Prometheus metrics), Loki (logs), Tempo (traces), Pyroscope (continuous profiling), and k6 load testing.

- **[Splunk Observability Cloud (Cisco)](https://splunk.com)**  
  Real-time, no-sample enterprise observability suite combining Infrastructure Monitoring, APM, RUM, Synthetic Monitoring, and Splunk Log Observer for cloud-native environments.

- **[Elastic Observability (Elastic Cloud)](https://elastic.co)**  
  Unified search-powered observability platform built on Elasticsearch uniting logs, metrics, OpenTelemetry APM traces, eBPF profiling, and AI Assistant root-cause diagnostics.

- **[Chronosphere](https://chronosphere.io)**  
  Cloud-native observability platform engineered for high-cardinality Kubernetes and microservice environments featuring a Control Plane that shapes, aggregates, and reduces telemetry volume and cost.

- **[Honeycomb](https://honeycomb.io)**  
  High-cardinality event and distributed-tracing observability platform empowering engineering teams to debug complex production systems via BubbleUp anomaly detection and wide structured events.

- **[Sumo Logic](https://sumologic.com)**  
  Cloud-native log analytics, SaaS observability, and Cloud SIEM platform delivering real-time log intelligence, OpenTelemetry tracing, and infrastructure monitoring.

- **[Cisco AppDynamics](https://appdynamics.com)**  
  Enterprise Application Performance Monitoring (APM) and business-transaction observability platform connecting application code execution directly to real-time business KPIs.

## Open-Source GitHub Projects

- **[OpenTelemetry (`open-telemetry/opentelemetry-collector` & SDKs)](https://github.com)**  
  Flagship CNCF open-source observability framework providing vendor-neutral SDKs, auto-instrumentation agents, and a high-performance Collector pipeline for metrics, logs, traces, and profiles.

- **[Grafana LGTM Stack (`grafana/grafana`, `grafana/loki`, `grafana/tempo`, `grafana/mimir`)](https://github.com)**  
  Industry-benchmark composable open-source observability stack uniting Grafana dashboards, Mimir/Prometheus metrics, Loki label-indexed logs, and Tempo object-storage distributed tracing.

- **[SigNoz (`SigNoz/signoz`)](https://github.com)**  
  Leading open-source, OpenTelemetry-native full-stack APM and observability platform (self-hosted Datadog/New Relic alternative) backed by ClickHouse for unified metrics, traces, logs, and exception tracking.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com)**  
  Ultra-fast, cloud-native open-source observability platform written in Rust using Parquet and S3 object storage—delivering logs, metrics, traces, and RUM at a fraction of Elasticsearch storage costs.

- **[Uptrace (`uptrace/uptrace`) & HyperDX (`hyperdxio/hyperdx`)](https://github.com)**  
  Modern, developer-centric open-source OpenTelemetry APM and wide-event log/trace exploration platforms (Honeycomb/Datadog alternatives) powered by ClickHouse.

- **[Prometheus (`prometheus/prometheus`) & Thanos (`thanos-io/thanos`)](https://github.com)**  
  Foundational CNCF graduated time-series metrics monitoring system, PromQL query engine, and Alertmanager paired with Thanos for global querying and unlimited S3 long-term retention.

- **[VictoriaMetrics (`VictoriaMetrics/VictoriaMetrics`) & VictoriaLogs](https://github.com)**  
  Blazing-fast, resource-efficient open-source time-series database and log management engine offering Prometheus/MetricsQL compatibility, high compression, and single-node or clustered deployment.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  High-speed open-source column-oriented OLAP database serving as the analytical storage backbone behind modern high-cardinality observability platforms (`SigNoz`, `HyperDX`, `Qryn`).

- **[Apache SkyWalking (`apache/skywalking`)](https://github.com)**  
  Comprehensive Apache Foundation open-source APM and observability platform featuring automatic service-mesh topology maps, distributed tracing, and eBPF network/process profiling.

- **[Jaeger (`jaegertracing/jaeger`)](https://github.com)**  
  CNCF graduated open-source end-to-end distributed tracing system engineered for monitoring and troubleshooting complex microservice transaction latencies and root-cause dependencies.

- **[Grafana Beyla (`grafana/beyla`) & Pixie (`pixie-io/pixie`)](https://github.com)**  
  Zero-code open-source **eBPF** auto-instrumentation platforms capturing HTTP/gRPC RED metrics, distributed trace spans, and SQL/Redis calls directly from Linux kernel space without modifying application code.

- **[Cilium Hubble (`cilium/hubble`)](https://github.com)**  
  CNCF open-source eBPF-powered network and security observability layer for Kubernetes providing real-time service dependency maps, DNS visibility, and L3/L4/L7 packet drop diagnostics.

- **[Parca (`parca-dev/parca`) & Grafana Pyroscope (`grafana/pyroscope`)](https://github.com)**  
  Leading open-source **Continuous Profiling** platforms using eBPF and language agents to pinpoint CPU, memory allocation, and lock-contention hotspots down to exact lines of production code.

- **[Vector (`vectordotdev/vector`) & Fluent Bit (`fluent/fluent-bit`)](https://github.com)**  
  Ultra-fast, lightweight open-source telemetry pipelines written in Rust and C collecting, parsing, redacting PII, and routing logs and metrics at massive throughput.

- **[Sentry (`getsentry/sentry`)](https://github.com)**  
  Premier open-source application error tracking, performance monitoring, session replay, and stack-trace debugging platform across web, mobile, and backend runtimes.

- **[Uptime Kuma (`louislam/uptime-kuma`) & Gatus (`TwiN/gatus`)](https://github.com)**  
  Popular, self-hosted open-source synthetic uptime monitoring, status-page, and automated health-check engines supporting HTTP(S), TCP, DNS, Ping, Docker, and 90+ alert channels.

- **[Keep (`keephq/keep`) & Grafana OnCall (`grafana/oncall`)](https://github.com)**  
  Modern open-source AIOps alert correlation, deduplication, and on-call incident escalation engines uniting alerts across Prometheus, OpenTelemetry, Sentry, and Kubernetes.

- **[Netdata (`netdata/netdata`) & Beszel (`henrygd/beszel`)](https://github.com)**  
  Zero-configuration, real-time per-second open-source Linux/container infrastructure and hardware health monitors with built-in anomaly detection and sleek web dashboards.

- **[Matomo (`matomo-org/matomo`) & PostHog (`PostHog/posthog`)](https://github.com)**
