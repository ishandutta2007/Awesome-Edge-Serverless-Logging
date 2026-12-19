<div align="center">

![Awesome Edge & Serverless Logging Banner](assets/banner.svg)

<p>
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Edge-Serverless-Logging/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
<a href="https://opentelemetry.io/"><img src="https://img.shields.io/badge/OpenTelemetry-Compatible-blue?style=flat-square&logo=opentelemetry" alt="OpenTelemetry" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 🚀 Awesome Edge & Serverless Logging

> **Curated List of Edge & Serverless Log Management, High-Cardinality Observability, Real-Time Tail Streaming, ClickHouse Log Engines & OpenTelemetry Pipelines**  
> *Last updated: December 2026*

This repository tracks the top **SaaS/commercial platforms** and **open-source GitHub projects** for **Edge & Serverless Logging**. These tools capture, structure, stream, and index high-cardinality logs, invocation traces, and wide events from short-lived V8 isolates, WebAssembly edge workers, and serverless functions (Cloudflare Workers, Vercel Edge, AWS Lambda, Deno Deploy, Supabase Edge Functions)—solving the ephemeral-execution challenge where traditional local log files and long-lived background daemons cannot run.

**Keywords:** `edge-logging`, `serverless-logging`, `high-cardinality-logs`, `wide-events`, `opentelemetry`, `clickhouse-logs`, `grafana-loki`, `cloudflare-workers-logs`, `aws-lambda-logging`, `real-time-log-tailing`.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **log management market** is estimated at **$4.09 billion to $4.35 billion in 2026** (growing at ~12%–15.6% CAGR), while the broader **observability market** spans **$3.35 billion to $11.71 billion** depending on platform scope. The commercial observability tier is **moderately concentrated** around a few dominant heavyweights (such as Datadog and Cloudflare), whereas the broader log management and edge-native tooling landscape remains **highly fragmented**, fueled by open-source standards like OpenTelemetry and ClickHouse-backed challengers.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Revenue / Valuation, descending).*

| Platform | Description | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare Workers Logs & Logpush](https://cloudflare.com)** | Built-in real-time log tailing (`wrangler tail`), persistent Workers Logs indexing, and automated Logpush streaming from Cloudflare's global edge PoPs directly to SIEMs and object storage. | **~$110B–$125B Market Cap** ($2.73B TTM revenue) | Starts at **$5/mo** (Workers Paid plan; includes 50 GB ingestion & 10 GB-month storage; overage $0.25/GB ingestion, $0.10/GB-month storage) | **Free forever:** 0.5 GB/day ingestion, 7-day retention |
| **[Datadog Serverless Monitoring & Log Management](https://datadoghq.com)** | Full-stack cloud observability platform providing real-time serverless log ingestion, cold-start duration tracking, live tailing, and automatic trace-to-log correlation. | **$4.28B TTM Revenue** (Large-cap public, NASDAQ: DDOG) | Starts at **$0.10/GB** ingested + **$1.06–$2.50+/1M** indexed events | **14-day free trial:** Full platform access (Log Management, APM, Infrastructure) to test ingestion, dashboards, and alerts |
| **[Grafana Cloud Logs (Hosted Loki)](https://grafana.com)** | Managed horizontally scalable log aggregation service built on Grafana Loki allowing teams to query edge logs via LogQL alongside Prometheus metrics and Tempo traces. | **$9B Valuation** ($600M+ ARR) | Starts at **$19/mo** (Grafana Cloud Pro base fee + usage) | **Free forever:** 50 GB logs/mo, 14-day retention |
| **[Papertrail / Mezmo (LogDNA)](https://mezmo.com)** | Cloud log aggregation and telemetry pipeline platforms offering fast real-time tailing, HTTP/syslog ingestion, and dynamic log routing for distributed serverless workloads. | **Papertrail:** $4.4B parent acquisition (SolarWinds, $796.9M rev); **Mezmo:** $370M Valuation ($25M–$35M+ rev) | Papertrail starts at **$7/mo**; Mezmo starts at **$0.20/GB** ingested + **$0.20/GB-mo** retention | **Papertrail Free forever:** 100 GB total log data transfer, 30-day search; **Mezmo:** Free trial (no permanent free tier) |
| **[Sentry (Logs, Errors & Serverless Tracing)](https://sentry.io)** | Developer-first error and performance monitoring platform capturing edge worker exceptions, breadcrumbs, structured logs, and request spans across Cloudflare, Vercel, and AWS Lambda. | **$3B Valuation** ($120M+ ARR) | Starts at **$26/mo** (Team plan billed annually, or ~$29/mo monthly) | **Free forever (Developer):** 1 user, 5 GB logs/mo, 5,000 errors/mo, 5M spans/mo, 50 replays/mo, 30-day retention |
| **[Sumo Logic](https://sumologic.com)** | Cloud-native log analytics and SIEM platform providing HTTP source collectors for serverless functions, edge CDN log analysis, and automated anomaly detection. | **$1.7B Acquisition Valuation** ($100M–$500M rev) | Starts at **~$297/mo** (legacy/entry Professional tier; modern Cloud Flex Credits are quote-based) | **30-day free trial (Essentials):** Unlimited users, shared trial environment for log analytics, dashboards, and anomaly detection |
| **[Axiom](https://axiom.co)** | Serverless, cloud-native log management and event analytics platform engineered for zero-retention-limit, high-cardinality JSON log ingestion over HTTP from Vercel, Cloudflare Workers, and AWS Lambda. | **~$10M–$100M+ Est. Revenue** (Privately held, VC-backed) | Starts at **$25/mo** (Axiom Cloud base fee + usage) | **Free forever (Personal):** 500 GB/mo data loading, 25 GB compressed storage, 10 GB-hrs/mo query compute, 30-day retention |
| **[Better Stack & Logtail](https://betterstack.com)** | Modern ClickHouse-powered log management and incident alerting platform offering SQL-queryable structured logs, real-time live tailing, and turnkey integrations for Vercel, Cloudflare, and Netlify. | **~$50M–$100M Est. Valuation** (~$3.8M ARR) | Starts at **$29/mo** (paid responder/usage-based tier) | **Free forever:** 3 GB logs, 3-day retention, 30 GB metrics, 100k exceptions/mo |
| **[Highlight.io](https://highlight.io)** | Full-stack developer monitoring platform unifying structured backend/edge logs, distributed traces, error tracking, and frontend session replays in a single timeline. | **Acquired by LaunchDarkly** (~$1.5M ARR prior to acquisition) | Starts at **$50/mo** (pay-as-you-go; now integrated into LaunchDarkly) | **Free forever (Developer):** 10M log events/mo, 10M trace spans/mo, 5,000 sessions/mo, 5,000 errors/mo, unlimited seats |
| **[Baselime (by Cloudflare)](https://baselime.io)** | Serverless observability and wide-event debugging platform built around OpenTelemetry and high-cardinality querying for Cloudflare Workers, AWS Lambda, and edge functions. | **Acquired by Cloudflare** (Integrated into Cloudflare) | **$0/mo** (all paid features made free following Cloudflare acquisition) | **Free forever:** Up to 1 billion events/mo, 7-day retention, unlimited seats & alerts |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source columnar database serving as the underlying high-ingestion storage engine behind modern wide-event and serverless log platforms (Axiom, Logtail, HyperDX, SigNoz).

- **[SigNoz](https://github.com/SigNoz/signoz)** [![Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source, OpenTelemetry-native APM and log management suite powered by ClickHouse offering fast high-cardinality log filtering, live tailing, and trace correlation.

- **[Grafana Loki](https://github.com/grafana/loki)** [![Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Flagship open-source, horizontally scalable, multi-tenant log aggregation system inspired by Prometheus—indexing only metadata labels while storing compressed log chunks in S3/GCS/MinIO.

- **[Winston](https://github.com/winstonjs/winston)** [![Stars](https://img.shields.io/github/stars/winstonjs/winston?style=social&color=white)](https://github.com/winstonjs/winston/stargazers)  
  Versatile, multi-transport asynchronous logging library for Node.js and serverless functions supporting custom JSON formatters and HTTP/console transports.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  Cloud-native, single-binary open-source observability platform written in Rust backed by Parquet and S3/local storage—delivering high-compression log search, SQL/PromQL queries, and an intuitive web UI.

- **[Vector (Datadog)](https://github.com/vectordotdev/vector)** [![Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-throughput, memory-safe open-source observability pipeline written in Rust acting as an HTTP/OTLP edge log receiver that parses, scrubs PII, and batches logs to ClickHouse, Loki, or S3.

- **[VictoriaLogs (`VictoriaMetrics/VictoriaMetrics`)](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Ultra-fast, resource-efficient open-source log database engineered by VictoriaMetrics featuring full-text indexing, native `LogsQL` querying, and HTTP JSON/OTLP ingestion with up to 10x lower RAM/disk usage.

- **[Pino (`pinojs/pino`)](https://github.com/pinojs/pino)** [![Stars](https://img.shields.io/github/stars/pinojs/pino?style=social&color=white)](https://github.com/pinojs/pino/stargazers)  
  Ultra-low-overhead, asynchronous JSON logger for Node.js, Cloudflare Workers, and edge runtimes engineered to emit structured wide-event logs without blocking the event loop.

- **[ZincObserve / ZincSearch](https://github.com/zincsearch/zincsearch)** [![Stars](https://img.shields.io/github/stars/zincsearch/zincsearch?style=social&color=white)](https://github.com/zincsearch/zincsearch/stargazers)  
  Lightweight, open-source Elasticsearch alternative written in Go requiring a fraction of the RAM while supporting full-text log indexing and Kibana-compatible APIs.

- **[Dozzle](https://github.com/amir20/dozzle)** [![Stars](https://img.shields.io/github/stars/amir20/dozzle?style=social&color=white)](https://github.com/amir20/dozzle/stargazers)  
  Lightweight, zero-configuration real-time web log viewer written in Go and Vue for live-tailing self-hosted edge function containers (such as Supabase Edge Runtime or OpenFaaS).

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Community-driven, Apache 2.0-licensed distributed search and analytics engine widely deployed for large-scale log indexing, anomaly detection, and OpenSearch Dashboards exploration.

- **[Fluentd](https://github.com/fluent/fluentd)** [![Stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers)  
  CNCF graduated unified logging layer with hundreds of plugins for collecting, filtering, and routing serverless and cloud-native JSON log streams.

- **[Quickwit](https://github.com/quickwit-oss/quickwit)** [![Stars](https://img.shields.io/github/stars/quickwit-oss/quickwit?style=social&color=white)](https://github.com/quickwit-oss/quickwit/stargazers)  
  Cloud-native, distributed open-source search engine written in Rust built directly on top of S3/object storage with sub-second log search and native OpenTelemetry ingestion.

- **[HyperDX](https://github.com/hyperdxio/hyperdx)** [![Stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  Open-source developer-friendly observability platform built on ClickHouse and OpenTelemetry correlating structured serverless logs with distributed traces, metrics, and session replays.

- **[Sentry (Self-Hosted)](https://github.com/getsentry/self-hosted)** [![Stars](https://img.shields.io/github/stars/getsentry/self-hosted?style=social&color=white)](https://github.com/getsentry/self-hosted/stargazers)  
  Industry-standard open-source error and serverless telemetry suite deployable on your own infrastructure with full support for Cloudflare Workers, Vercel, and AWS Lambda SDKs.

- **[Highlight](https://github.com/highlight/highlight)** [![Stars](https://img.shields.io/github/stars/highlight/highlight?style=social&color=white)](https://github.com/highlight/highlight/stargazers)  
  Open-source full-stack monitoring platform unifying structured logs, distributed traces, error monitoring, and session replay backed by ClickHouse.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  CNCF graduated, super-fast telemetry processor written in C featuring native HTTP/OpenTelemetry input plugins and AWS Lambda extension support for ultra-low-overhead serverless log shipping.

- **[Graylog (Open Core)](https://github.com/Graylog2/graylog2-server)** [![Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Mature open-source centralized log management platform featuring GELF/HTTP inputs, stream routing rules, real-time alerting, and OpenSearch/Elasticsearch storage backends.

- **[GreptimeDB](https://github.com/GreptimeTeam/greptimedb)** [![Stars](https://img.shields.io/github/stars/GreptimeTeam/greptimedb?style=social&color=white)](https://github.com/GreptimeTeam/greptimedb/stargazers)  
  Cloud-native open-source unified time-series, metrics, and logs database written in Rust with SQL and PromQL support.

- **[OpenTelemetry Collector (`opentelemetry-collector-contrib`)](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  Vendor-neutral open-source telemetry collector receiving OTLP/HTTP logs directly from edge workers and serverless runtimes without blocking invocation responses.

- **[Uptrace](https://github.com/uptrace/uptrace)** [![Stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers)  
  Open-source OpenTelemetry APM & log management tool powered by ClickHouse, offering fast SQL-like log queries and distributed trace correlation.

- **[Grafana Alloy](https://github.com/grafana/alloy)** [![Stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers)  
  Open-source OpenTelemetry Collector distribution with native Prometheus, Loki, Pyroscope, and Faro pipelines for unified edge and cloud log collection.

- **[Parseable](https://github.com/parseablehq/parseable)** [![Stars](https://img.shields.io/github/stars/parseablehq/parseable?style=social&color=white)](https://github.com/parseablehq/parseable/stargazers)  
  Lightweight, cloud-native open-source log analytics server written in Rust storing compressed Parquet log files directly on S3 or local disk.

- **[Logdy](https://github.com/logdyhq/logdy-core)** [![Stars](https://img.shields.io/github/stars/logdyhq/logdy-core?style=social&color=white)](https://github.com/logdyhq/logdy-core/stargazers)  
  Single-binary open-source web UI that turns any `stdin`, file, or HTTP webhook log stream into a filterable, real-time structured log viewer in the browser.

- **[LogTape](https://github.com/dahlia/logtape)** [![Stars](https://img.shields.io/github/stars/dahlia/logtape?style=social&color=white)](https://github.com/dahlia/logtape/stargazers)  
  Zero-dependency, cross-runtime open-source structured logging library designed natively for Deno, Cloudflare Workers, Bun, Node.js, and browsers.

- **[Logflare](https://github.com/Logflare/logflare)** [![Stars](https://img.shields.io/github/stars/Logflare/logflare?style=social&color=white)](https://github.com/Logflare/logflare/stargazers)  
  Open-source, serverless-first log ingestion and querying backend (used by Supabase & Cloudflare Workers) built on Elixir and BigQuery/Postgres.

- **[Grafana Explore Logs](https://github.com/grafana/explore-logs)** [![Stars](https://img.shields.io/github/stars/grafana/explore-logs?style=social&color=white)](https://github.com/grafana/explore-logs/stargazers)  
  Open-source queryless log exploration interface built on Grafana Loki for visual volume histograms and JSON field filtering.

- **[Seq / Structured Logging (`datalust/sqelf`)](https://github.com/datalust/sqelf)** [![Stars](https://img.shields.io/github/stars/datalust/sqelf?style=social&color=white)](https://github.com/datalust/sqelf/stargazers)  
  Open-source structured log forwarders and JSON event shippers for routing Docker and serverless container stdout/stderr streams cleanly into centralized log servers.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add your tool/project in the appropriate section (alphabetical or by Stars_Count / company size).
3. Ensure descriptions are concise, factual, and link to official documentation or GitHub repositories.
4. Open a Pull Request!

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Serverless-Logging&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Serverless-Logging&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge & Serverless Logging**! If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it.
- 🍴 **Fork** it to customize your own stack.
- 📢 **Share** it with your team and community!

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚖️ Disclaimer

Pricing, free tier limits, company valuations, and GitHub Stars_Counts are accurate as of December 2026 and are subject to change. Always verify current terms on each vendor's official website.
