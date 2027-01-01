# Awesome-Observability-Security-Integrations

## Top Observability & Security Integrations Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Integration Catalogs, Telemetry Pipelines & Self-Hosted Security Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability & Security Integrations**. These tools connect observability and security platforms to the rest of your stack—data sources, alert destinations, enrichment feeds, and automation endpoints—so telemetry flows in, alerts flow out, and investigations have the context they need without custom glue code.

**Examples** include Elastic Integration Hub, Datadog Developer Hub, Splunkbase, Dynatrace Hub, New Relic Instant Observability, Cribl, Sumo Logic, Chronosphere, Honeycomb, Panther, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the self-hosted platform and pipeline layers**. **LogTide** is a unified observability platform with a built-in SIEM, Sigma rules engine, and multi-engine storage (TimescaleDB, ClickHouse, MongoDB) . **Argus** is an AI-native observability platform with a ReAct agent, 18+ investigation tools, and full-stack monitoring . **CNSL** is a self-hosted SIEM for Linux with multi-source correlation, ML anomaly detection, and kill-chain tracking . The gap versus SaaS is **managed integration catalogs and vendor-maintained connectors**—Elastic Integration Hub lists dozens of connectors for cloud, security, and productivity sources , Datadog Developer Hub catalogs Agent integrations, core integrations, and libraries , and Splunkbase offers a large ecosystem of apps and add-ons . Open-source platforms provide the engine; commercial platforms provide the pre-built connector ecosystem.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Elastic Integration Hub](https://www.elastic.co/integrations)**  
  **Broad catalog of integrations for logs, metrics, traces, and security**—connectors for cloud providers (Google Cloud, Microsoft Azure), security tools (CrowdStrike Falcon, SentinelOne, Palo Alto Networks, Check Point, Fortinet), identity providers (Okta, Microsoft Entra ID), productivity suites (Microsoft 365, Google Workspace, Slack, Teams, Jira), and databases (MongoDB, MySQL, PostgreSQL, Oracle) . **Data transformation**: Circle ingest processor, match & geo-match enrich processor, redact ingest processor . **Elastic Common Schema (ECS)** compatibility across integrations . **Connector Framework**: Connector API for building custom connectors; connectors for Azure Blob Storage, Box, Confluence, Dropbox, GitHub, Gmail, Google Cloud Storage, Google Drive, GraphQL, Jira, MongoDB, Microsoft SQL, MySQL, Network Drive, Notion, OneDrive, Oracle, Outlook, PostgreSQL, Redis, S3, Salesforce, ServiceNow, SharePoint, Slack, Teams, Zoom . **Best for**: Elastic users wanting the broadest set of pre-built connectors with ECS normalization—accepting that some advanced processors require Platinum/Enterprise subscriptions .

- **[Datadog Developer Hub](https://docs.datadoghq.com/)**  
  **Centralized catalog of Agent integrations, core integrations, libraries, and sample apps**—replaces resources previously spread across repositories and documentation . **Agent integrations**: extend the Datadog Agent by specifying data it can ingest, how it processes it, and where it sends it . **Core integrations**: Datadog-maintained for databases, cloud providers, messaging systems . **Libraries**: API and DogStatsD client libraries, APM and Continuous Profiler libraries, serverless client libraries, CLI tools, UI wrappers . **Sample apps**: growing collection to kick-start instrumentation . **Community**: learning resources on building integrations and joining the Developer Hub contributors . **Best for**: developers wanting to extend Datadog Agent or build custom integrations with official and community-contributed components .

- **[Splunkbase](https://splunkbase.splunk.com/)**  
  **Large ecosystem of apps and add-ons for Splunk**—apps target specific data types and handle everything from configuring inputs to generating views . **Examples**: Splunk Add-on for Microsoft Windows, Splunk Add-on for Unix and Linux, Splunk DB Connect, Splunk Stream, Splunk Add-on for Amazon Web Services . **Best for**: Splunk customers wanting pre-built integrations for data ingestion and analysis—accepting varying support levels across community-contributed listings.

- **[Dynatrace Hub](https://www.dynatrace.com/hub/)**  
  **Integration catalog with AI observability focus**—integrations for AI agents (Amazon Bedrock AgentCore Gateway, AWS Strands Agents, Pydantic AI), model providers (Amazon Bedrock, Anthropic, Groq, Hugging Face, Ollama, OpenAI, Red Hat OpenShift AI, Together AI), data management and vector stores (Elasticsearch, LanceDB, Marqo, Milvus, Weaviate), and infrastructure/compute (LiteLLM) . **Best for**: Dynatrace customers wanting AI/LLM observability integrations alongside traditional infrastructure monitoring .

- **[New Relic Instant Observability](https://newrelic.com/instant-observability)**  
  **798 quickstarts across categories**—AWS (103), Application monitoring (115), Azure (107), Infrastructure & OS (270), Kubernetes & containers (27), Logging (26), Generative AI/LLM (13), Security (15), Prometheus (20) . **Guided Install**: install an agent with a single command and start monitoring logs and infrastructure in real time . **Best for**: New Relic customers wanting one-click observability setups with pre-built dashboards and alerts .

- **[Cribl](https://cribl.io/)**  
  **Observability pipeline with 40+ new integrations added in 2026**—27 sources and 14 destinations, on track for 100+ this year . **Three integration buckets**: AI inference/use-case data (OpenAI, Anthropic, Bedrock), telemetry sources (Okta, Microsoft Graph, F5 BIG-IP, Azure Event Hubs, AMQP), and tiered data architecture (Dell OneFS, Nutanix Objects, IBM Cloud Storage, StorageGRID) . **Platform scale**: Stream processes **~2 petabytes per day** (~100 GB/s) . **Agent-native**: MCP support, SDK, CLI, and Terraform provider (GA September 2026) for complete automation . **StreamAI**: enterprise AI gateway with intelligent model routing across models and providers . **Best for**: organizations wanting to reduce integration burden and route telemetry across destinations—accepting Cribl's commercial licensing .

- **[Sumo Logic Cloud SIEM](https://www.sumologic.com/)**  
  **Automations and integrations via App Catalog**—hundreds of pre-built playbooks, integrations, and use cases . **Integration types**: Enrichment (threat intelligence), Notification (Slack, PagerDuty, email), Custom (YAML, Perl, Python, PowerShell, Bash scripts), Daemons (background processes for data ingestion) . **Examples**: CrowdStrike, ServiceNow, Jira . **Best for**: security operations teams wanting a central location for orchestrating security response—accepting credit-based Flex pricing .

- **[Chronosphere](https://chronosphere.io/)**  
  **Partner Program with best-in-class ISVs for composable observability**—integrates with Arize (LLM monitoring), Checkly (synthetic monitoring), Embrace (RUM), Polar Signals (continuous profiling), and Rootly (incident management) . **Philosophy**: rather than an "all-in-one" platform that falls short of the single-pane promise, Chronosphere integrates best-in-class depth across domains . **Best for**: enterprises wanting composable observability with vendor choice—accepting that you manage multiple vendor relationships .

- **[Honeycomb](https://www.honeycomb.io/)**  
  **Native OpenTelemetry support with dedicated integrations**—any system that can send data using OpenTelemetry is natively supported . **Integrations directory** covers AWS, HashiCorp, Prometheus, log forwarders, service meshes, build pipelines . **Community-contributed integrations** available on GitHub . **Best for**: teams standardized on OpenTelemetry wanting high-cardinality observability—accepting that Honeycomb is the backend, not the connector catalog .

- **[Panther](https://panther.com/)**  
  **Security integrations for modern SOC operations**—log sources for AWS, Okta, GitHub, password managers, communication platforms, managed endpoints, Atlassian audit logs, cloud services, network traffic . **Alert destinations**, enrichment feeds (Google Threat Intelligence), cloud resources, and **MCP Servers** . **AI integrations**: monitor Anthropic organization activity, Slack workspace search, Notion workspace updates, Jira/Confluence actions, browser activity and DLP events . **Best for**: security teams wanting detection-as-code with broad log source coverage—accepting that Panther is a SIEM, not a general observability platform .

## Open-Source GitHub Projects

- **[LogTide](https://github.com/logtide-dev/logtide)**  
  **Open-source observability platform and SIEM**—unified logs, traces, and metrics with built-in security detection . **Multi-engine storage**: TimescaleDB (standard), ClickHouse (massive scale), or MongoDB (flexibility) . **SIEM & incident management**: native **Sigma rules engine** for real-time threat detection, detectors, MITRE ATT&CK coverage, optional risk score, incidents as cases, IP reputation from IPsum and NetAPI honeypot feed . **PII masking**: mask, redact, or hash sensitive data before storage . **Audit logs**: track user and system actions for SOC2/GDPR compliance . **OpenTelemetry native**: OTLP support over HTTP and gRPC for logs, traces, and metrics . **Log parsing pipelines**: 6 built-in parsers (nginx, apache, syslog, logfmt, Odoo, JSON) with GeoIP enrichment; YAML import/export . **Browser SDK**: Web Vitals (LCP, INP, CLS), user session tracking, click/network breadcrumbs . **Best for**: teams wanting a self-hosted observability platform with built-in SIEM and Sigma rule detection—accepting multi-engine storage operational overhead .

- **[Argus](https://github.com/precious112/Argus)**  
  **AI-native observability platform with built-in ReAct agent**—replaces dashboards with conversation . **AI agent**: 18+ tools for autonomous investigation—reads logs, queries metrics, traces requests, correlates errors, proposes remediation actions (with human approval before execution) . **Full-stack**: logs, metrics, traces, errors, and security in one place . **Security scanning**: brute-force login detection, open port scanning, suspicious process identification, file permission auditing . **Smart alerting**: rules engine with Slack, email, and webhook delivery; AI-enhanced alert summaries . **Token budget management**: daily/hourly limits, priority reserves, cost analytics dashboard . **LLM-agnostic**: OpenAI, Anthropic, Gemini, Google Vertex AI—swap providers with one config change . **Tech stack**: Python/FastAPI/SQLAlchemy agent server; SQLite operational DB; DuckDB time-series DB . **Best for**: teams wanting AI-assisted observability with natural-language investigation—accepting that AI token costs require budget management .

- **[CNSL (Correlated Network Security Layer)](https://pypi.org/project/cnsl/)**  
  **Self-hosted SIEM for Linux with multi-source correlation**—correlates SSH, web, database, and firewall signals to detect attacks no single log source can see alone . **Detection**: SSH brute-force, credential breach, credential stuffing, web scanner/exploit paths, honeypot port probes, privilege escalation, file tampering, behavioral anomalies (IsolationForest ML) . **Kill chain tracking**: per-IP attack progression across 7 stages (Recon to Actions), confidence score (0-100%), SQLite persistence . **Response**: iptables/ipset auto-block with configurable auto-unblock timer; honeypot redirect to fake Ubuntu shell . **Intelligence**: GeoIP enrichment (MaxMind offline or ip-api.com fallback); ECS-compatible event schema, CEF export for ArcSight/Splunk . **Compliance**: PDF/HTML reports for SOC2, ISO27001, PCI-DSS . **Best for**: Linux security teams wanting multi-source correlation and automated blocking—accepting that it is Linux-focused and single-host .

### Additional Strong Open-Source Options

- **OpenTelemetry Collector** — Vendor-neutral telemetry pipeline with 100+ receivers and exporters—the foundation for many commercial integrations . **Best for**: teams building custom observability pipelines with open-source components.
- **Vector** — High-performance Rust-based observability pipeline with VRL transforms and sinks to Datadog, Splunk, Dynatrace, and more. **Best for**: teams wanting programmable transforms and high-throughput routing.
- **Fluent Bit** — Lightweight C-based log processor with 70+ plugins—CNCF graduated. **Best for**: Kubernetes and resource-constrained environments needing log collection.

**Frameworks for building custom systems**: For **a self-hosted observability platform with built-in SIEM and Sigma rules**, **LogTide** provides unified logs, traces, and metrics with multi-engine storage—accepting operational overhead . For **AI-native observability with natural-language investigation**, **Argus** provides a ReAct agent with 18+ tools and full-stack monitoring—accepting token budget management . For **Linux security correlation and automated blocking**, **CNSL** provides multi-source attack detection with kill-chain tracking . For **vendor-neutral telemetry pipelines**, **OpenTelemetry Collector** provides the foundation that commercial platforms build on . **No open-source project matches Elastic Integration Hub's broad connector catalog** or **Datadog Developer Hub's Agent integration ecosystem**—those are commercial platform capabilities .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Integration catalogs vs. observability platforms vs. security platforms are distinct**: **Elastic Integration Hub**, **Datadog Developer Hub**, and **Splunkbase** are **integration catalogs**—they provide pre-built connectors for data ingestion and alerting . **LogTide**, **Argus**, and **CNSL** are **self-hosted platforms**—they provide the observability/SIEM engine but fewer pre-built connectors . **Cribl** is a **pipeline**—it routes and transforms telemetry between sources and destinations . These solve different problems and are often combined.
- **Open-source platforms require you to build or maintain connectors**: LogTide supports OpenTelemetry, Fluent Bit, and Sigma rules—but does not ship pre-built connectors for every SaaS source . Elastic Integration Hub lists dozens of connectors for cloud, security, and productivity tools—but many require Platinum/Enterprise subscriptions for advanced processors .
- **Argus's AI agent requires token budget management**: It includes daily/hourly token limits and priority reserves to prevent runaway LLM spending . Without budget configuration, AI-assisted investigation can become expensive .
- **CNSL is Linux-focused and single-host**: It correlates SSH, web, database, and firewall signals on a Linux host—it is not a distributed platform for multi-node enterprise deployments . For large-scale SIEM, commercial platforms or distributed open-source stacks (OpenSearch + Shuffle + TheHive) are more appropriate .
- **Chronosphere's Partner Program is a composable observability strategy**: It integrates best-in-class ISVs (Arize, Checkly, Embrace, Polar Signals, Rootly) rather than building every capability in-house . This means you manage multiple vendor relationships—but get deeper capabilities in each domain .

---

**Made for platform engineers, security architects, and observability teams evaluating integration catalogs and self-hosted observability/security platforms.**  
Let's make integration choices more open, connector-aware, and honestly scoped.
