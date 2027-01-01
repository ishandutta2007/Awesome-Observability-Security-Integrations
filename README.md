<p align="center">
  <img src="assets/banner.svg" alt="Awesome Observability &amp; Security Integrations — Integration Catalogs, Telemetry Pipelines, and Self-Hosted SIEM/SOAR" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Observability & Security Integrations

## 🌐 Top Observability, SIEM & Security Integrations Ecosystem

**Curated List of SaaS Integration Catalogs, Telemetry Pipelines & Open-Source GitHub Projects**  
*Focused on Observability Integrations, Security Connectors, OpenTelemetry Pipelines & Self-Hosted SIEM/SOAR Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability & Security Integrations**. These tools connect observability and security platforms to the rest of your stack—data sources, alert destinations, enrichment feeds, and automation endpoints—so telemetry flows in, alerts flow out, and investigations have the context they need without custom glue code.

**Examples** include Elastic Integration Hub, Datadog Developer Hub, Splunkbase, Dynatrace Hub, New Relic Instant Observability, Cribl, Sumo Logic, Chronosphere, Honeycomb, Panther, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the self-hosted platform and pipeline layers**. **LogTide** is a unified observability platform with a built-in SIEM, Sigma rules engine, and multi-engine storage (TimescaleDB, ClickHouse, MongoDB) . **Argus** is an AI-native observability platform with a ReAct agent, 18+ investigation tools, and full-stack monitoring . **CNSL** is a self-hosted SIEM for Linux with multi-source correlation, ML anomaly detection, and kill-chain tracking . The gap versus SaaS is **managed integration catalogs and vendor-maintained connectors**—Elastic Integration Hub lists dozens of connectors for cloud, security, and productivity sources , Datadog Developer Hub catalogs Agent integrations, core integrations, and libraries , and Splunkbase offers a large ecosystem of apps and add-ons . Open-source platforms provide the engine; commercial platforms provide the pre-built connector ecosystem.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global observability and SIEM market is valued at over **$25B+** and growing rapidly as cloud-native architectures and AI workloads multiply telemetry volumes. The sector is **moderately fragmented**: large incumbent platforms (Datadog, Splunk, Dynatrace, Elastic) anchor enterprise spend with broad connector ecosystems, while specialized telemetry pipelines (Cribl) and detection-as-code SIEMs (Panther) compete on composability, routing efficiency, and cost control.

## ☁️ SaaS/Hosted Platforms

| Platform | Key Capabilities & Best For | Company Size (Revenue / Valuation) | Starting Price | Free Tier Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Developer Hub](https://docs.datadoghq.com/)** | Centralized catalog of Agent integrations, core integrations, DogStatsD/APM libraries, and sample apps. Best for developers extending Datadog Agent or building custom integrations. | `$45B market cap ($2.7B ARR)` | `$15/host/mo` (Pro, annual) | Free forever up to 5 hosts, 1-day metric retention |
| **[Splunkbase](https://splunkbase.splunk.com/)** | Large ecosystem of apps and add-ons for Splunk (Windows, Linux, DB Connect, Stream, AWS) handling inputs to views. Best for Splunk customers wanting pre-built data ingestion apps. | `$28B acquisition ($4.2B ARR)` | `$15/host/mo` (Observability Cloud; Cloud SIEM quote-based) | 14-day free trial, up to 5 GB/day ingest, no CC required |
| **[Dynatrace Hub](https://www.dynatrace.com/hub/)** | Integration catalog with AI observability focus—AI agents (Bedrock AgentCore, Pydantic AI), LLMs (OpenAI, Anthropic, Ollama), vector stores, and infrastructure. Best for AI/LLM observability. | `$16B market cap ($1.7B ARR)` | `~$7/host/mo` ($0.01/hr Foundation; ~$29/host/mo Infra) | 15-day free trial (no permanent free tier) |
| **[Elastic Integration Hub](https://www.elastic.co/integrations)** | Broad catalog of connectors for cloud (GCP, Azure), security (CrowdStrike, SentinelOne, Palo Alto), identity (Okta, Entra ID), and ECS normalization. Best for Elastic users wanting pre-built connectors. | `$10B market cap ($1.5B ARR)` | `$99/mo` (Elastic Cloud Standard) | 14-day free trial (no permanent free tier) |
| **[New Relic Instant Observability](https://newrelic.com/instant-observability)** | 798 quickstarts across AWS, Azure, Kubernetes, Infra, GenAI/LLM, and Security with single-command Guided Install. Best for one-click observability setups with pre-built dashboards. | `$6.5B acquisition ($1B+ ARR)` | `$49/user/mo` (Core user; `$0.40/GB` overage) | 100 GB/mo free ingest, 1 Full Platform User, unlimited Basic Users |
| **[Cribl](https://cribl.io/)** | Observability pipeline (~2 PB/day scale) with 40+ new integrations, StreamAI gateway, MCP support, and Terraform provider. Best for routing/transforming telemetry across destinations. | `$3.5B valuation ($200M+ ARR)` | `$400/mo` ($4,800/yr up to 100 GB/day; `$0.27/GB` Cloud) | Up to 1 TB/day ingest, 1 worker group, 50 GB Cribl Lake |
| **[Sumo Logic Cloud SIEM](https://www.sumologic.com/)** | App Catalog with hundreds of playbooks, enrichment feeds, notifications (Slack, PagerDuty), and custom script integrations. Best for SecOps teams orchestrating security response. | `$1.7B acquisition ($300M+ ARR)` | `$0.15/credit` (Essentials annual commitment) | 20 daily credits, 7-day log retention |
| **[Chronosphere](https://chronosphere.io/)** | Partner Program with best-in-class ISVs (Arize, Checkly, Embrace, Polar Signals, Rootly) for composable observability. Best for enterprises wanting vendor choice without all-in-one compromises. | `$1.6B valuation` | `~$15,000/mo` ($180,000/yr AWS Marketplace baseline) | Guided PoC pilot via sales (no self-serve free tier) |
| **[Panther](https://panther.com/)** | Security integrations for AWS, Okta, GitHub, AI/MCP servers, Anthropic org activity, Slack, and detection-as-code. Best for security teams needing broad log source coverage. | `$1.4B valuation` | `~$4,167/mo` ($50,000/yr per 1 TB/mo ingest) | Sales-guided PoC / demo (no self-serve free tier) |
| **[Honeycomb](https://www.honeycomb.io/)** | Native OpenTelemetry support with integrations directory for AWS, HashiCorp, Prometheus, service meshes, and CI/CD. Best for OTel-standardized teams wanting high-cardinality observability. | `$50M+ est. rev ($150M+ raised)` | `$150/mo` (Pro, up to 50M events/mo) | Up to 20M events/mo, 100M data points, 2 triggers |

## 🔓 Open-Source GitHub Projects

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  **High-performance Rust-based observability pipeline**—features Vector Remap Language (VRL) transforms and sinks to Datadog, Splunk, Dynatrace, Elasticsearch, and more. **Best for**: teams wanting programmable transforms and high-throughput telemetry routing.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  **Unified XDR and SIEM protection for endpoints and cloud workloads**—includes log data analysis, intrusion detection, vulnerability detection, and native integrations with Slack, PagerDuty, Jira, and VirusTotal. **Best for**: organizations wanting an open-source enterprise SIEM/XDR with broad endpoint coverage.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  **Community-driven, Apache 2.0-licensed search and analytics suite**—powers distributed log analytics, observability dashboards, and security analytics with OTel, Fluent Bit, and Data Prepper integrations. **Best for**: teams building a scalable, self-hosted observability and SIEM backend.

- **[Sigma](https://github.com/sigmahq/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/sigmahq/sigma?style=social&color=white)](https://github.com/sigmahq/sigma/stargazers)  
  **Generic signature format for SIEM systems**—provides thousands of community-maintained detection rules that convert into queries for Splunk, Elastic, Sentinel, QRadar, and LogTide. **Best for**: detection engineering teams standardizing cross-platform threat detection rules.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  **Lightweight C-based log, metrics, and traces processor (CNCF graduated)**—ships with 70+ input, filter, and output plugins for Kubernetes, cloud, and SIEM destinations. **Best for**: Kubernetes and resource-constrained environments needing fast telemetry collection.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  **Vendor-neutral telemetry pipeline with 100+ receivers, processors, and exporters**—the foundational open-source standard that commercial observability and security platforms build on. **Best for**: teams building vendor-neutral observability pipelines.

- **[Shuffle](https://github.com/Shuffle/Shuffle)** [![GitHub_Stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  **Open-source SOAR (Security Orchestration, Automation, and Response) platform**—connects SIEMs, ticketing, threat intel, and EDR tools using OpenAPI-driven workflows. **Best for**: SOC teams automating alert triage and security response across tools.

- **[LogTide](https://github.com/logtide-dev/logtide)** [![GitHub_Stars](https://img.shields.io/github/stars/logtide-dev/logtide?style=social&color=white)](https://github.com/logtide-dev/logtide/stargazers)  
  **Open-source observability platform and SIEM**—unified logs, traces, and metrics with built-in security detection, native **Sigma rules engine**, PII masking, and multi-engine storage (TimescaleDB, ClickHouse, MongoDB). **Best for**: teams wanting a self-hosted observability platform with built-in SIEM.

- **[Argus](https://github.com/precious112/Argus)** [![GitHub_Stars](https://img.shields.io/github/stars/precious112/Argus?style=social&color=white)](https://github.com/precious112/Argus/stargazers)  
  **AI-native observability platform with built-in ReAct agent**—18+ autonomous investigation tools for logs, metrics, traces, and security scanning, with token budget management and LLM-agnostic support. **Best for**: teams wanting AI-assisted observability with natural-language investigation.

- **[CNSL (Correlated Network Security Layer)](https://pypi.org/project/cnsl/)**  
  **Self-hosted SIEM for Linux with multi-source correlation**—correlates SSH, web, database, and firewall signals with 7-stage kill-chain tracking, IsolationForest ML anomaly detection, and automated `iptables`/`ipset` blocking. **Best for**: Linux security teams wanting single-host multi-source correlation.

**Frameworks for building custom systems**: For **a self-hosted observability platform with built-in SIEM and Sigma rules**, **LogTide** provides unified logs, traces, and metrics with multi-engine storage—accepting operational overhead . For **AI-native observability with natural-language investigation**, **Argus** provides a ReAct agent with 18+ tools and full-stack monitoring—accepting token budget management . For **Linux security correlation and automated blocking**, **CNSL** provides multi-source attack detection with kill-chain tracking . For **vendor-neutral telemetry pipelines**, **OpenTelemetry Collector** provides the foundation that commercial platforms build on . **No open-source project matches Elastic Integration Hub's broad connector catalog** or **Datadog Developer Hub's Agent integration ecosystem**—those are commercial platform capabilities .

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Integration catalogs vs. observability platforms vs. security platforms are distinct**: **Elastic Integration Hub**, **Datadog Developer Hub**, and **Splunkbase** are **integration catalogs**—they provide pre-built connectors for data ingestion and alerting . **LogTide**, **Argus**, and **CNSL** are **self-hosted platforms**—they provide the observability/SIEM engine but fewer pre-built connectors . **Cribl** is a **pipeline**—it routes and transforms telemetry between sources and destinations . These solve different problems and are often combined.
- **Open-source platforms require you to build or maintain connectors**: LogTide supports OpenTelemetry, Fluent Bit, and Sigma rules—but does not ship pre-built connectors for every SaaS source . Elastic Integration Hub lists dozens of connectors for cloud, security, and productivity tools—but many require Platinum/Enterprise subscriptions for advanced processors .
- **Argus's AI agent requires token budget management**: It includes daily/hourly token limits and priority reserves to prevent runaway LLM spending . Without budget configuration, AI-assisted investigation can become expensive .
- **CNSL is Linux-focused and single-host**: It correlates SSH, web, database, and firewall signals on a Linux host—it is not a distributed platform for multi-node enterprise deployments . For large-scale SIEM, commercial platforms or distributed open-source stacks (OpenSearch + Shuffle + TheHive) are more appropriate .
- **Chronosphere's Partner Program is a composable observability strategy**: It integrates best-in-class ISVs (Arize, Checkly, Embrace, Polar Signals, Rootly) rather than building every capability in-house . This means you manage multiple vendor relationships—but get deeper capabilities in each domain .

---

**Made for platform engineers, security architects, and observability teams evaluating integration catalogs, telemetry pipelines, and self-hosted SIEM/SOAR platforms.**  
Let's make integration choices more open, connector-aware, and honestly scoped.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Observability-Security-Integrations&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Observability-Security-Integrations&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Observability & Security Integrations**! If this curated list helped you evaluate integration catalogs, telemetry pipelines, or open-source SIEM/SOAR tools, please consider **starring, forking, and sharing** the repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Observability-Security-Integrations&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Observability-Security-Integrations_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Observability-Security-Integrations_growth.svg">
  </picture>
</a>
