![Awesome Full-Stack Observability](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Full-Stack-Observability/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://opentelemetry.io/"><img src="https://img.shields.io/badge/OpenTelemetry-Ecosystem-blue?style=flat-square&logo=opentelemetry" alt="OpenTelemetry" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔭 Awesome Full-Stack Observability

### 🌐 Top Full-Stack Observability Ecosystem — SaaS Platforms, OpenTelemetry, eBPF & Open-Source Tools

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Unified Metrics, Logs & Distributed Traces (MELT), OpenTelemetry Instrumentation & Collectors, eBPF Zero-Code Profiling & Network Telemetry, AIOps Alert Correlation, Real User Monitoring (RUM) & High-Scale Time-Series Storage*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Full-Stack Observability**. These telemetry collectors, distributed tracing backends, time-series metric engines, log aggregators, eBPF profilers, and unified visualization suites give SREs, platform engineers, and developers end-to-end visibility from browser/mobile frontends and Kubernetes clusters down to microservices, databases, and Linux kernel syscalls.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [🌟 Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

- **Market Size:** The global Full-Stack Observability market is estimated at **$6.5B–$8.0B in 2025**, scaling toward **$8.0B–$11.7B in 2026** (growing at ~19%–22% CAGR) as cloud-native microservices, Kubernetes, and AI/LLM workloads drive telemetry volume.
- **Market Structure:** The sector exhibits a **hybrid structure**—**concentrated at the top** among a few enterprise oligopolies (Datadog, Dynatrace, Cisco/Splunk/AppDynamics, New Relic, and Elastic) that capture large unified contracts, while **highly fragmented across open-source and specialized categories** (OpenTelemetry-native backends, eBPF profilers, and AI observability startups) competing for best-of-breed workloads.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Splunk Observability Cloud (Cisco)](https://splunk.com)** | Real-time, no-sample enterprise observability suite combining Infrastructure Monitoring, APM, RUM, Synthetic Monitoring, and Splunk Log Observer for cloud-native environments. | **$15/host/month** (Infrastructure Monitoring); **$60/host/month** (App & Infrastructure); **$75/host/month** (End-to-End Full-Stack). | **Free Edition:** Up to **15 hosts** with core infrastructure monitoring features (no credit card required). | **~$63.3B** FY26 revenue (parent Cisco; acquired Splunk for $28B in 2024) |
| **[Cisco AppDynamics](https://appdynamics.com)** | Enterprise Application Performance Monitoring (APM) and business-transaction observability platform connecting application code execution directly to real-time business KPIs. | **$6/vCPU/month** (Infrastructure Edition); **$33/host/month** (Premium APM); **$50/host/month** (Enterprise). | **15-day free trial** (up to 5 applications, 24-hour rolling retention); downgrades to **AppDynamics Lite** (1 agent per language stack). | **~$63.3B** FY26 revenue (parent Cisco; acquired AppDynamics for $3.7B in 2017) |
| **[Datadog](https://datadoghq.com)** | Cloud-scale monitoring and security platform integrating infrastructure metrics, APM distributed tracing, log management, Real User Monitoring (RUM), synthetic tests, and Watchdog AI anomaly detection. | **$15/host/month** (Infrastructure Pro, billed annually; $18/month on-demand); **$23/host/month** (Enterprise). | **Free Forever Tier:** Up to **5 hosts** with **1-day** metric retention (excludes APM, full log management, and security add-ons). | **~$70B** market cap / **~$4.28B** TTM revenue |
| **[Dynatrace End-to-End Observability](https://dynatrace.com)** | AI-powered full-stack observability platform uniting OneAgent automatic discovery, Smartscape topology mapping, Davis causal AI root-cause analysis, APM, infrastructure, and security monitoring. | **$7/host/month** (Foundation & Discovery, $0.01/hr); **$29/host/month** (Infrastructure); **$58/month per 8 GiB host** (Full-Stack). | **15-day free trial** of full platform capabilities (no permanent free tier; requires annual DPS commitment after trial). | **~$13B–$15B** market cap / **~$2.18B** TTM revenue |
| **[Grafana Cloud](https://grafana.com)** | Managed composable observability stack built around Grafana, Mimir (Prometheus metrics), Loki (logs), Tempo (traces), Pyroscope (continuous profiling), and k6 load testing. | **$19/month** platform fee (Pro Plan) + pay-as-you-go usage; Enterprise starts at **$25,000/year**. | **Free Forever Tier:** **10,000** active metric series, **50 GB** logs, **50 GB** traces, **50 GB** profiles (14-day retention), **3** users, **500** k6 VUh/month. | **$9B** valuation / **$400M–$600M+** ARR |
| **[Elastic Observability (Elastic Cloud)](https://elastic.co)** | Unified search-powered observability platform built on Elasticsearch uniting logs, metrics, OpenTelemetry APM traces, eBPF profiling, and AI Assistant root-cause diagnostics. | **$99/month** (Hosted Standard, ~120 GB storage); **$114/month** (Gold); **$0.07–$0.09/GB** ingested (Serverless). | **14-day free trial** on Elastic Cloud & Serverless (capped resource size, Search Power, and LLM token limits; 30 days for self-managed). | **~$8.2B–$8.5B** market cap / **~$1.65B+** TTM revenue |
| **[New Relic](https://newrelic.com)** | All-in-one observability platform ingesting metrics, events, logs, and traces (MELT) with NRQL querying, full-stack APM, browser/mobile monitoring, and usage-based pricing. | **$0.40/GB** ingested beyond free tier ($0.60/GB for Data Plus); **$49/month** Core user; **$99–$349+/month** Full-Platform user. | **Free Forever Tier:** **100 GB/month** data ingest (pauses when hit), **1** full-platform user, and **unlimited** basic users. | **$6.5B** acquisition valuation / **~$968M** TTM revenue |
| **[Chronosphere](https://chronosphere.io)** | Cloud-native observability platform engineered for high-cardinality Kubernetes and microservice environments featuring a Control Plane that shapes, aggregates, and reduces telemetry volume and cost. | **~$180,000/year** baseline enterprise commitment (AWS Marketplace / custom contract based on retained data). | **2–3 week production POC pilot** (no self-serve free tier; capacity governed by contractual ingestion caps and retention pools). | **$3.35B** acquisition valuation (Palo Alto Networks, 2026) / **~$160M** ARR |
| **[Sumo Logic](https://sumologic.com)** | Cloud-native log analytics, SaaS observability, and Cloud SIEM platform delivering real-time log intelligence, OpenTelemetry tracing, and infrastructure monitoring. | **~$2,988/year** entry-level credit pack (Essentials); Cloud Flex starts at **~$3.14/TB** scanned. | **Free Tier:** **~1 GB/day** logs (approx. 20 credits/day), **7-day** retention, and maximum **3 users**. | **$1.7B** acquisition valuation (Francisco Partners, 2023) / **~$242M** LTM revenue |
| **[Honeycomb](https://honeycomb.io)** | High-cardinality event and distributed-tracing observability platform empowering engineering teams to debug complex production systems via BubbleUp anomaly detection and wide structured events. | **$150/month** (Pro Plan, includes 50M events/month, 250M time-series data points, 100 triggers, 2 SLOs). | **Free Forever Tier:** **20 million events/month**, **100 million** time-series data points, **2** triggers, **2,000 EPS** rate limit, unlimited seats. | **$480M** valuation (Series C) / **~$27M–$43M+** ARR |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars_Count (descending):*

- **[Uptime Kuma (`louislam/uptime-kuma`)](https://github.com/louislam/uptime-kuma)** [![GitHub_Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  Self-hosted synthetic uptime monitoring, status-page, and automated health-check engine supporting HTTP(S), TCP, DNS, Ping, Docker, and 90+ alert channels.

- **[Netdata (`netdata/netdata`)](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  Zero-configuration, real-time per-second Linux/container infrastructure and hardware health monitor with built-in ML anomaly detection and web dashboards.

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Industry-standard open-source observability visualization and dashboarding platform unifying metrics, logs, traces, and alerts across 100+ data sources.

- **[Prometheus (`prometheus/prometheus`)](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  Foundational CNCF graduated time-series metrics monitoring system, PromQL query engine, and Alertmanager for cloud-native infrastructure.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  High-performance columnar OLAP database powering modern open-source log, trace, and high-cardinality observability backends at petabyte scale.

- **[Sentry (`getsentry/sentry`)](https://github.com/getsentry/sentry)** [![GitHub_Stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers)  
  Developer-first error tracking, performance monitoring, session replay, and distributed tracing platform for frontend, mobile, and backend services.

- **[PostHog (`PostHog/posthog`)](https://github.com/PostHog/posthog)** [![GitHub_Stars](https://img.shields.io/github/stars/PostHog/posthog?style=social&color=white)](https://github.com/PostHog/posthog/stargazers)  
  All-in-one open-source product analytics, session replay, feature flags, and web/LLM observability suite built on ClickHouse.

- **[SigNoz (`SigNoz/signoz`)](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  OpenTelemetry-native full-stack APM and observability platform (self-hosted Datadog/New Relic alternative) backed by ClickHouse for unified metrics, traces, and logs.

- **[Grafana Loki (`grafana/loki`)](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, highly available log aggregation system inspired by Prometheus that indexes only metadata labels rather than full-text log bodies.

- **[Beszel (`henrygd/beszel`)](https://github.com/henrygd/beszel)** [![GitHub_Stars](https://img.shields.io/github/stars/henrygd/beszel?style=social&color=white)](https://github.com/henrygd/beszel/stargazers)  
  Lightweight server and Docker container monitoring hub with historical stats, configurable alerts, and minimal resource footprint.

- **[Apache SkyWalking (`apache/skywalking`)](https://github.com/apache/skywalking)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers)  
  Distributed APM, service mesh telemetry, and eBPF-powered observability platform for microservices, cloud-native, and Kubernetes architectures.

- **[Jaeger (`jaegertracing/jaeger`)](https://github.com/jaegertracing/jaeger)** [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  CNCF graduated distributed tracing platform for monitoring and troubleshooting complex microservices transactions and root-cause latency.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  Cloud-native observability platform written in Rust using Parquet and S3 object storage—delivering logs, metrics, traces, and RUM at low storage cost.

- **[Vector (`vectordotdev/vector`)](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance, vendor-neutral observability data pipeline built in Rust for collecting, transforming, and routing logs and metrics.

- **[Matomo (`matomo-org/matomo`)](https://github.com/matomo-org/matomo)** [![GitHub_Stars](https://img.shields.io/github/stars/matomo-org/matomo?style=social&color=white)](https://github.com/matomo-org/matomo/stargazers)  
  Privacy-first open-source web analytics and Real User Monitoring (RUM) platform with full data ownership.

- **[VictoriaMetrics (`VictoriaMetrics/VictoriaMetrics`)](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, resource-efficient open-source time-series database and monitoring solution offering PromQL/MetricsQL compatibility and high compression.

- **[Thanos (`thanos-io/thanos`)](https://github.com/thanos-io/thanos)** [![GitHub_Stars](https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white)](https://github.com/thanos-io/thanos/stargazers)  
  Highly available Prometheus setup with global querying, deduplication, and unlimited long-term object storage retention.

- **[Gatus (`TwiN/gatus`)](https://github.com/TwiN/gatus)** [![GitHub_Stars](https://img.shields.io/github/stars/TwiN/gatus?style=social&color=white)](https://github.com/TwiN/gatus/stargazers)  
  Developer-oriented automated health dashboard and synthetic monitoring tool supporting HTTP, ICMP, TCP, DNS, and custom alert conditions.

- **[Keep (`keephq/keep`)](https://github.com/keephq/keep)** [![GitHub_Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Open-source AIOps and alert management platform for deduplicating, correlating, and automating incident workflows across monitoring tools.

- **[Grafana Pyroscope (`grafana/pyroscope`)](https://github.com/grafana/pyroscope)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/pyroscope?style=social&color=white)](https://github.com/grafana/pyroscope/stargazers)  
  Continuous profiling platform for CPU, memory, and goroutine/thread flamegraphs to pinpoint code-level performance bottlenecks in production.

- **[HyperDX (`hyperdxio/hyperdx`)](https://github.com/hyperdxio/hyperdx)** [![GitHub_Stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  Developer-centric open-source OpenTelemetry APM, session replay, and wide-event log/trace exploration platform powered by ClickHouse.

- **[OpenTelemetry Collector (`open-telemetry/opentelemetry-collector`)](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  Vendor-neutral CNCF telemetry proxy for receiving, processing, and exporting metrics, logs, traces, and profiles at scale.

- **[Pixie (`pixie-io/pixie`)](https://github.com/pixie-io/pixie)** [![GitHub_Stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers)  
  CNCF instant Kubernetes observability platform using eBPF to capture network, service, and application telemetry without code changes.

- **[Grafana Tempo (`grafana/tempo`)](https://github.com/grafana/tempo)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers)  
  High-scale, object-storage-backed distributed tracing backend requiring zero external indexing, integrated natively with Grafana and OpenTelemetry.

- **[Grafana Mimir (`grafana/mimir`)](https://github.com/grafana/mimir)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/mimir?style=social&color=white)](https://github.com/grafana/mimir/stargazers)  
  Horizontally scalable, multi-tenant, long-term Prometheus-compatible time-series metrics storage engine.

- **[Parca (`parca-dev/parca`)](https://github.com/parca-dev/parca)** [![GitHub_Stars](https://img.shields.io/github/stars/parca-dev/parca?style=social&color=white)](https://github.com/parca-dev/parca/stargazers)  
  eBPF-based continuous profiling system for tracking CPU and memory usage across clusters with minimal overhead.

- **[Cilium Hubble (`cilium/hubble`)](https://github.com/cilium/hubble)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/hubble?style=social&color=white)](https://github.com/cilium/hubble/stargazers)  
  Deeply distributed network, service, and security observability for Kubernetes built on top of Cilium and eBPF.

- **[Uptrace (`uptrace/uptrace`)](https://github.com/uptrace/uptrace)** [![GitHub_Stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers)  
  OpenTelemetry-native distributed tracing, metrics, and logs APM platform built on ClickHouse with SQL-like querying.

- **[Grafana OnCall (`grafana/oncall`)](https://github.com/grafana/oncall)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/oncall?style=social&color=white)](https://github.com/grafana/oncall/stargazers)  
  Developer-friendly incident response and on-call scheduling engine integrating with Prometheus, Grafana, and Slack/Teams.

- **[Grafana Beyla (`grafana/beyla`)](https://github.com/grafana/beyla)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/beyla?style=social&color=white)](https://github.com/grafana/beyla/stargazers)  
  eBPF-based zero-code auto-instrumentation tool that generates OpenTelemetry traces and RED metrics for Linux services.

---

## 🤝 How to Contribute

Contributions are always welcome! Feel free to open a Pull Request to add new SaaS or open-source observability tools, update pricing/metrics, or fix links.

---

## 💖 Support

Thank you for exploring **Awesome Full-Stack Observability**! If you find this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute your favorite observability tools
- 📢 **Share** it with your SRE, DevOps, and platform engineering teams

☕ **Buy me a coffee** on my [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007) to support ongoing curation and open-source work!

---

## 🌟 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Full-Stack-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Full-Stack-Observability&type=date&legend=top-left)
