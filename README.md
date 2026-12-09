# Awesome-Business-Process-Observability

## Top Business Process Observability Ecosystem



<div align="center">



<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>

[![Awesome](https://awesome.re)](https://github.com)

[![GitHub_Stars](https://shields.io)](https://github.com)

[![GitHub forks](https://shields.io)](https://github.com)

[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)

[![License: MIT](https://shields.io)](LICENSE)

<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>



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



> The convergence of **Application Observability** and **Process Intelligence / Mining** represents a **$25B+ enterprise software market** accelerated by distributed microservices, hybrid ERP estates, and autonomous AI agent workflows. Observability leaders (**Dynatrace**, **Cisco AppDynamics**, **Datadog**, **New Relic**, **Splunk**) now capture business events directly inside distributed traces, while process intelligence and workflow platforms (**Celonis**, **SAP Signavio**, **UiPath**, **Camunda**, **Pega**) provide deep process-step analytics—and open-source teams build custom process observability pipelines atop **OpenTelemetry**, **Temporal**, **Camunda**, **SigNoz**, and **PM4Py**.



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
