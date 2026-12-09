# Awesome-Business-Process-Observability

## Top Business Process Observability Ecosystem



<div align="center">

<img src="assets/banner.svg" alt="Awesome Business Process Observability Banner" width="100%" />

<br/><br/>

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Business-Process-Observability?style=social)](https://github.com/ishandutta2007/Awesome-Business-Process-Observability/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Business-Process-Observability?style=social)](https://github.com/ishandutta2007/Awesome-Business-Process-Observability/network/members)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishanuutta2007?label=Follow" /></a>

</div>



---



# 🚀 Awesome Business Process Observability



> 🌟 A curated directory of leading real-time Business Process Observability platforms, Process Intelligence & Mining suites, Business Transaction Monitoring (BTM) tools, open-source distributed tracing & OpenTelemetry engines, workflow execution observers (`Camunda Optimize`, `Temporal`, `Conductor`), and event-log process discovery libraries for **End-to-End Business Flow Visibility**, **SLA & Bottleneck Detection**, and **Revenue-Linked Telemetry**.



---



## 📌 Overview



As modern business journeys (`Order-to-Cash`, `Loan Origination`, `Claim Processing`, `Checkout-to-Fulfillment`) span dozens of microservices, SaaS ERPs, message queues, and AI agents, **Business Process Observability** bridges the gap between **IT infrastructure telemetry** (`traces`, `logs`, `metrics`) and **end-to-end business process execution** (`BPMN steps`, `SLA timers`, `conversion funnels`, `dollar-at-risk`).



This repository tracks the end-to-end business process observability stack:

- ☁️ **SaaS / Hosted Platforms**: Real-time Business Transaction & Process Observability leaders (**Dynatrace Business Processes Monitoring**, **Cisco AppDynamics Business iQ**, **Datadog**, **New Relic Pathpoint**, **Splunk Observability / IT Service Intelligence**) and Process Intelligence & Workflow Observability platforms (**Celonis**, **SAP Signavio**, **UiPath Process Mining**, **Camunda Optimize**, **Pega Process AI**).

- 🛠️ **Open-Source GitHub Projects**: OpenTelemetry & distributed tracing backbones (**OpenTelemetry Collector**, **Grafana Tempo**, **Jaeger**, **SigNoz**, **Apache SkyWalking**, **OpenObserve**, **OpenSearch**), observable workflow & BPMN orchestration engines (**Temporal**, **Camunda / Zeebe**, **Flowable**, **Conductor**, **n8n**, **Apache Airflow**), and open-source process discovery & event-log analytics (**PM4Py**, **bupaR**, **Apromore**, **bpmn-js**).

- 📑 **Telemetry & Process Standards**: Open specifications (`OpenTelemetry Distributed Context & Baggage`, `BPMN 2.0`, `OCEL 2.0 — Object-Centric Event Logs`, `XES — IEEE 1849`, `CloudEvents`) enabling correlation of technical spans with business process instance IDs.



---



## 📑 Table of Contents



- [💡 What is Business Process Observability?](#-what-is-business-process-observability)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 What is Business Process Observability?



| Layer / Capability | Telemetry & Correlation Model | Primary Focus |

|:---|:---|:---|

| **Real-Time Business Flow & BTM** | Distributed Traces + Business Event Payloads | ⚡ Stitching together multi-service transactions (`Order ID`, `Loan ID`) in real time to detect stalled steps, SLA breaches, and lost revenue (`Dynatrace`, `AppDynamics`, `New Relic`). |

| **Workflow & BPMN Process Analytics** | Execution State Logs + Heatmaps (`Camunda`, `Temporal`) | 📊 Monitoring live BPMN process instances, human task queue backlogs, retry loops, and duration heatmaps across automated and human workflows. |

| **Continuous Process Discovery & Mining** | ERP/CRM Event Logs + `OpenTelemetry` / `PM4Py` | 🔍 Automatically reconstructing actual vs. expected process paths (`conformance checking`) and identifying rework bottlenecks across enterprise systems (`Celonis`, `Signavio`, `PM4Py`). |



---



## 📊 Sector Overview & Market Dynamics

> 🌐 **Market Size & Fragmentation:** The convergence of **Application Observability**, **Business Transaction Monitoring (BTM)**, and **Process Intelligence / Mining** represents a **$25B+ enterprise software market** accelerated by distributed microservices, hybrid ERP estates, and autonomous AI agent workflows. The sector is **moderately fragmented**—not a winner-take-all market—split between full-stack observability suites (**Dynatrace**, **Cisco AppDynamics**, **Datadog**, **New Relic**, **Splunk**) that embed business events into distributed traces, and specialized process intelligence & workflow platforms (**Celonis**, **SAP Signavio**, **Camunda**) that lead in ERP event-log mining and BPMN orchestration.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial SaaS platforms for Business Process Observability, Business Transaction Monitoring, and Process Intelligence. Companies are **sorted by size (market cap/valuation/revenue, descending)**:



| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Observability & Process Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[SAP Signavio (Process Intelligence)](https://signavio.com)** | **~$280B+ Parent Market Cap** (NYSE: SAP; €34B+ SAP annual revenue) | 🔵 Enterprise process observability and transformation suite connecting **SAP S/4HANA** and third-party event logs to live process KPIs, conformance checks, and BPMN models. | Live ERP/CRM process telemetry, bottleneck root-cause analysis & process simulation | **Starts ~$50/user/mo** (Essentials); **~$140/user/mo** (Pro); **~$280+/user/mo** (Premium/Process Intelligence) | **30-day free trial** of SAP Signavio Process Transformation Suite (plus **$0/mo** view-only repository access) |

| **[Cisco AppDynamics (Business iQ)](https://appdynamics.com)** | **~$230B+ Parent Market Cap** (NASDAQ: CSCO; $53B+ Cisco annual revenue) | 🔷 Real-time **Business Transaction Monitoring (BTM)** and **Business iQ** correlating code-level traces and infrastructure metrics with live conversion funnels and revenue impact. | End-to-end business transaction tagging, funnel drop-off alerts & baseline anomaly detection | **Custom enterprise pricing** (Starts **~$6–$60/CPU-core/month**; Business iQ in Enterprise tier) | **15-day free trial** with full access to APM and Business iQ dashboards |

| **[Splunk (ITSI & Observability Cloud)](https://splunk.com)** | **~$230B+ Parent Market Cap** (Acquired by Cisco for $28B; $4B+ Splunk revenue) | 🟢 Enterprise **IT Service Intelligence (ITSI)** and **Observability Cloud** modeling multi-tier business services, glass-table process KPIs, and real-time OpenTelemetry traces. | Glass-table business process health trees, predictive SLA alerts & full-fidelity trace analytics | **Starts $15/host/mo** (Infra); **$60/host/mo** (App & Infra); **$75/host/mo** (End-to-End, billed annually) | **14-day free trial** of Splunk Observability Cloud & Splunk Cloud (plus free tier up to 15 hosts with limited capabilities) |

| **[Datadog (APM, RUM & Watchdog)](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG; $2.6B+ annual revenue) | 🐶 Cloud-scale observability platform uniting distributed tracing, custom business metrics, **Real User Monitoring (RUM)** funnels, and **Watchdog AI** root-cause detection. | Service dependency maps, custom span business tags, SLO error budgets & Watchdog insights | **Pay-as-you-go per host/span** (APM starts **$31/host/mo**; RUM starts **$1.50/1K sessions**) | **Permanent Free Tier** (Core infrastructure up to 5 hosts) + **14-day full free trial** |

| **[Dynatrace (Business Processes Monitoring)](https://dynatrace.com)** | **~$16B+ Market Cap** (NYSE: DT; $1.6B+ annual revenue) | ⚡ Purpose-built **Business Processes Monitoring** powered by **Grail** data lakehouse, **OneAgent** business events, and **Davis AI** to track multi-step processes and dollar-at-risk in real time. | Live multi-step business flow tracking, SLA monitoring, Davis causal AI & Smartscape topology | **Consumption-based DPS** (Starts **~$0.08/hour** per 8 GiB host + Grail business event ingest/query) | **15-day free trial** with full Business Processes Monitoring, Grail & Davis AI |

| **[Celonis](https://celonis.com)** | **$13B Valuation** ($1.4B+ raised, Series D unicorn) | 🌟 Market-leading **Process Intelligence** platform capturing real-time operational telemetry across ERPs, CRMs, and custom apps via the **Process Intelligence Graph** and OCPM. | Real-time streaming event ingestion, Object-Centric Process Mining, KPI alerts & AI agents | **Starts ~$50,000–$250,000+/year** (Enterprise licensing scoped by processes & data volume) | **Permanent Free Plan** (Up to **1 GB** data upload, **100K rows/table** sandbox limits) & **Celonis Academic** |


---

## 🛠️ Open-Source GitHub Projects

### 🏆 Top Open-Source Repositories (Ranked by Stars)

1. **[Grafana](https://github.com/grafana/grafana)** [![GitHub stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) — 📊 Open-source observability & business KPI visualization platform uniting metrics, logs, traces, and SLA dashboards.
2. **[n8n](https://github.com/n8n-io/n8n)** [![GitHub stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers) — ⚡ Fair-code workflow automation & AI agent orchestration with built-in execution logs and step-level observability.
3. **[Apache Airflow](https://github.com/apache/airflow)** [![GitHub stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers) — 🔄 Programmatic workflow orchestration platform with DAG-level SLA monitoring, task duration heatmaps, and lineage.
4. **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) — 🔍 OpenTelemetry-native APM, distributed tracing, and business-event analytics powered by ClickHouse.
5. **[Jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers) — 🧵 CNCF graduated distributed tracing system for end-to-end transaction correlation across microservices.
6. **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers) — 🚀 Cloud-native observability platform for logs, metrics, traces, and real-time business event streams.
7. **[Temporal](https://github.com/temporalio/temporal)** [![GitHub stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers) — ⏱️ Durable execution engine with full workflow history, state-transition visibility, and retry/timeout observability.
8. **[Apache SkyWalking](https://github.com/apache/skywalking)** [![GitHub stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers) — 🛰️ APM and service mesh observability platform with distributed business-transaction topology mapping.
9. **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers) — 🔎 Distributed search & analytics engine powering Trace Analytics and business-process log correlation.
10. **[bpmn-js](https://github.com/bpmn-io/bpmn-js)** [![GitHub stars](https://img.shields.io/github/stars/bpmn-io/bpmn-js?style=social&color=white)](https://github.com/bpmn-io/bpmn-js/stargazers) — 🗺️ BPMN 2.0 rendering toolkit and web modeler for embedding live process heatmaps and execution overlays.
11. **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) — 📡 Vendor-agnostic telemetry pipeline for collecting, transforming, and routing traces, metrics, and business context.
12. **[Grafana Tempo](https://github.com/grafana/tempo)** [![GitHub stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers) — 🗄️ High-scale, cost-effective distributed tracing backend with TraceQL for querying business-process spans.
13. **[Camunda](https://github.com/camunda/camunda)** [![GitHub stars](https://img.shields.io/github/stars/camunda/camunda?style=social&color=white)](https://github.com/camunda/camunda/stargazers) — ⚙️ Process orchestration engine (Zeebe) for executing and monitoring end-to-end BPMN workflows at scale.
14. **[PM4Py](https://github.com/pm4py/pm4py-core)** [![GitHub stars](https://img.shields.io/github/stars/pm4py/pm4py-core?style=social&color=white)](https://github.com/pm4py/pm4py-core/stargazers) — 🐍 Leading Python process mining library for event-log discovery, conformance checking, and OCEL 2.0 analytics.
15. **[Apromore](https://github.com/apromore/ApromoreCore)** [![GitHub stars](https://img.shields.io/github/stars/apromore/ApromoreCore?style=social&color=white)](https://github.com/apromore/ApromoreCore/stargazers) — 📈 Open-source process mining & predictive process monitoring platform for bottleneck and SLA analysis.

---

## Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Business-Process-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Business-Process-Observability&type=date&legend=top-left)


---

## 💖 Support

Thank you for exploring **Awesome Business Process Observability**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it and submit a PR to add new tools, platforms, or resources
- 📢 **Share** it with your team, community, or on social media

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
