# Awesome-Edge-Serverless-Logging

## Top Edge Serverless Logging Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on High-Cardinality Edge & Serverless Log Ingestion, Real-Time Tail Streaming, Wide-Event Observability, ClickHouse Log Engines & Zero-Overhead Telemetry Pipelines*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge & Serverless Logging**. These tools capture, structure, stream, and index high-cardinality logs, invocation traces, and wide events from short-lived V8 isolates, WebAssembly edge workers, and serverless functions—solving the ephemeral-execution challenge where traditional local log files and long-lived background daemons cannot run.



**Examples** include Cloudflare Workers Logs, Axiom, Datadog, Better Stack, Logtail (Better Stack Logs), Baselime (Cloudflare), Highlight.io, Sentry, Grafana Loki, and Sumo Logic (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-compression ClickHouse-backed log backends (SigNoz, HyperDX, OpenObserve, ClickStack), label-indexed log engines (Grafana Loki, VictoriaLogs), edge-compatible HTTP/OTLP log shippers (Vector, Fluent Bit, OpenTelemetry Collector), and structured edge loggers (Pino) — ideal for serverless developers, SREs, edge architects, and DevOps teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Cloudflare Workers Logs & Logpush](https://cloudflare.com)** | Built-in real-time log tailing (`wrangler tail`), persistent Workers Logs indexing, and automated Logpush streaming from Cloudflare's global edge PoPs directly to SIEMs and object storage. | Starts at **$5/mo** (Workers Paid plan; includes 50 GB ingestion & 10 GB-month storage; overage $0.25/GB ingestion, $0.10/GB-month storage) | **Free forever:** 0.5 GB/day ingestion, 7-day retention |
| **[Axiom](https://axiom.co)** | Serverless, cloud-native log management and event analytics platform engineered for zero-retention-limit, high-cardinality JSON log ingestion over HTTP from Vercel, Cloudflare Workers, and AWS Lambda. | Starts at **$25/mo** (Axiom Cloud base fee + usage) | **Free forever (Personal):** 500 GB/mo data loading, 25 GB compressed storage, 10 GB-hrs/mo query compute, 30-day retention |
| **[Datadog Serverless Monitoring & Log Management](https://datadoghq.com)** | Full-stack cloud observability platform providing real-time serverless log ingestion, cold-start duration tracking, live tailing, and automatic trace-to-log correlation. | Starts at **$0.10/GB** ingested + **$1.06–$2.50+/1M** indexed events | **14-day free trial:** Full platform access (Log Management, APM, Infrastructure) to test ingestion, dashboards, and alerts |
| **[Better Stack & Logtail](https://betterstack.com)** | Modern ClickHouse-powered log management and incident alerting platform offering SQL-queryable structured logs, real-time live tailing, and turnkey integrations for Vercel, Cloudflare, and Netlify. | Starts at **$29/mo** (paid responder/usage-based tier) | **Free forever:** 3 GB logs, 3-day retention, 30 GB metrics, 100k exceptions/mo |
| **[Baselime (by Cloudflare)](https://baselime.io)** | Serverless observability and wide-event debugging platform built around OpenTelemetry and high-cardinality querying for Cloudflare Workers, AWS Lambda, and edge functions. | **$0/mo** (all paid features made free following Cloudflare acquisition) | **Free forever:** Up to 1 billion events/mo, 7-day retention, unlimited seats & alerts |
| **[Highlight.io](https://highlight.io)** | Full-stack developer monitoring platform unifying structured backend/edge logs, distributed traces, error tracking, and frontend session replays in a single timeline. | Starts at **$50/mo** (pay-as-you-go; now integrated into LaunchDarkly) | **Free forever (Developer):** 10M log events/mo, 10M trace spans/mo, 5,000 sessions/mo, 5,000 errors/mo, unlimited seats |
| **[Sentry (Logs, Errors & Serverless Tracing)](https://sentry.io)** | Developer-first error and performance monitoring platform capturing edge worker exceptions, breadcrumbs, structured logs, and request spans across Cloudflare, Vercel, and AWS Lambda. | Starts at **$26/mo** (Team plan billed annually, or ~$29/mo monthly) | **Free forever (Developer):** 1 user, 5 GB logs/mo, 5,000 errors/mo, 5M spans/mo, 50 replays/mo, 30-day retention |
| **[Grafana Cloud Logs (Hosted Loki)](https://grafana.com)** | Managed horizontally scalable log aggregation service built on Grafana Loki allowing teams to query edge logs via LogQL alongside Prometheus metrics and Tempo traces. | Starts at **$19/mo** (Grafana Cloud Pro base fee + usage) | **Free forever:** 50 GB logs/mo, 14-day retention |
| **[Sumo Logic](https://sumologic.com)** | Cloud-native log analytics and SIEM platform providing HTTP source collectors for serverless functions, edge CDN log analysis, and automated anomaly detection. | Starts at **~$297/mo** (legacy/entry Professional tier; modern Cloud Flex Credits are quote-based) | **30-day free trial (Essentials):** Unlimited users, shared trial environment for log analytics, dashboards, and anomaly detection |
| **[Papertrail / Mezmo (LogDNA)](https://mezmo.com)** | Cloud log aggregation and telemetry pipeline platforms offering fast real-time tailing, HTTP/syslog ingestion, and dynamic log routing for distributed serverless workloads. | Papertrail starts at **$7/mo**; Mezmo starts at **$0.20/GB** ingested + **$0.20/GB-mo** retention | **Papertrail Free forever:** 100 GB total log data transfer, 30-day search; **Mezmo:** Free trial (no permanent free tier) |



## Open-Source GitHub Projects



- **[Grafana Loki](https://github.com)**  

  Flagship open-source, horizontally scalable, multi-tenant log aggregation system inspired by Prometheus—indexing only metadata labels while storing compressed log chunks in S3/GCS/MinIO.



- **[VictoriaLogs (`VictoriaMetrics/VictoriaMetrics`)](https://github.com)**  

  Ultra-fast, resource-efficient open-source log database engineered by VictoriaMetrics featuring full-text indexing, native `LogsQL` querying, and HTTP JSON/OTLP ingestion with up to 10x lower RAM/disk usage.



- **[OpenObserve](https://github.com)**  

  Cloud-native, single-binary open-source observability platform written in Rust backed by Parquet and S3/local storage—delivering high-compression log search, SQL/PromQL queries, and an intuitive web UI.



- **[HyperDX](https://github.com)**  

  Open-source developer-friendly observability platform built on ClickHouse and OpenTelemetry correlating structured serverless logs with distributed traces, metrics, and session replays.



- **[SigNoz](https://github.com)**  

  Open-source, OpenTelemetry-native APM and log management suite powered by ClickHouse offering fast high-cardinality log filtering, live tailing, and trace correlation.



- **[Vector (Datadog)](https://github.com)**  

  High-throughput, memory-safe open-source observability pipeline written in Rust acting as an HTTP/OTLP edge log receiver that parses, scrubs PII, and batches logs to ClickHouse, Loki, or S3.



- **[Fluent Bit](https://github.com)**  

  CNCF graduated, super-fast telemetry processor written in C featuring native HTTP/OpenTelemetry input plugins and AWS Lambda extension support for ultra-low-overhead serverless log shipping.



- **[OpenTelemetry Collector (`opentelemetry-collector-contrib`)](https://github.com)**  

  Vendor-neutral open-source telemetry collector receiving OTLP/HTTP logs directly from edge workers and serverless runtimes without blocking invocation responses.



- **[Grafana Alloy](https://github.com)**  

  Open-source OpenTelemetry Collector distribution with native Prometheus, Loki, Pyroscope, and Faro pipelines for unified edge and cloud log collection.



- **[ClickHouse](https://github.com)**  

  Blazing-fast open-source columnar database serving as the underlying high-ingestion storage engine behind modern wide-event and serverless log platforms (Axiom, Logtail, HyperDX, SigNoz).



- **[Quickwit](https://github.com)**  

  Cloud-native, distributed open-source search engine written in Rust built directly on top of S3/object storage with sub-second log search and native OpenTelemetry ingestion.



- **[ZincObserve / ZincSearch](https://github.com)**  

  Lightweight, open-source Elasticsearch alternative written in Go requiring a fraction of the RAM while supporting full-text log indexing and Kibana-compatible APIs.



- **[Graylog (Open Core)](https://github.com)**  

  Mature open-source centralized log management platform featuring GELF/HTTP inputs, stream routing rules, real-time alerting, and OpenSearch/Elasticsearch storage backends.



- **[OpenSearch](https://github.com)**  

  Community-driven, Apache 2.0-licensed distributed search and analytics engine widely deployed for large-scale log indexing, anomaly detection, and OpenSearch Dashboards exploration.



- **[Pino (`pinojs/pino`)](https://github.com)**  

  Ultra-low-overhead, asynchronous JSON logger for Node.js, Cloudflare Workers, and edge runtimes engineered to emit structured wide-event logs without blocking the event loop.



- **[LogTape](https://github.com)**  

  Zero-dependency, cross-runtime open-source structured logging library designed natively for Deno, Cloudflare Workers, Bun, Node.js, and browsers.



- **[Sentry (Self-Hosted)](https://github.com)**  

  Industry-standard open-source error and serverless telemetry suite deployable on your own infrastructure with full support for Cloudflare Workers, Vercel, and AWS Lambda SDKs.



- **[Dozzle](https://github.com)**  

  Lightweight, zero-configuration real-time web log viewer written in Go and Vue for live-tailing self-hosted edge function containers (such as Supabase Edge Runtime or OpenFaaS).



- **[Seq / Structured Logging (`datalust/sqelf`)](https://github.com)**  

  Open-source structured log forwarders and JSON event shippers for routing Docker and serverless container stdout/stderr streams cleanly into centralized log servers.



- **[Logdy](https://github.com)**  

  Single-binary open-source web UI that turns any `stdin`, file, or HTTP webhook log stream into a filterable, real-time structured log viewer in the browser.



### Additional Strong Open-Source Options



- **[Parseable](https://github.com)** — Lightweight, cloud-native open-source log analytics server written in Rust storing compressed Parquet log files directly on S3 or local disk.

- **[GreptimeDB](https://github.com)** — Cloud-native open-source unified time-series, metrics, and logs database written in Rust with SQL and PromQL support.

- **[uPlot & Grafana Explore Logs](https://github.com)** — Open-source queryless log exploration interface built on Grafana Loki for visual volume histograms and JSON field filtering.
