---
tags: [huawei, cloud, exam, chapter-8, om, cloud-eye, apm, lts, aom, rfs]
source: "8. Cloud O&M Solution Design.pdf"
---

# Chapter 8 — Cloud O&M Solution Design

> [!NOTE]
> **Source**
>
> [8. Cloud O&M Solution Design.pdf](<../Presentations/8. Cloud O&M Solution Design.pdf>) (47 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Understand Huawei Cloud's **multi-layer O&M solution**
> 2. Know the functions, architecture, and scenarios of **Cloud Eye, APM, AOM, LTS**
> 3. Understand **automated O&M** (scripts, jobs, **RFS**)
> 4. Be able to **distinguish** the four O&M services and choose the right one

## Contents
1. [1. Huawei Cloud Multi-Dimensional O&M](#1-huawei-cloud-multi-dimensional-om) — pp. 5–10
2. [2. Key O&M Services](#2-key-om-services) — pp. 12–38
   - [2.1 Cloud Eye](#21-cloud-eye)
   - [2.2 APM — Application Performance Management](#22-apm--application-performance-management)
   - [2.3 LTS — Log Tank Service](#23-lts--log-tank-service)
   - [2.4 AOM — Application Operations Management](#24-aom--application-operations-management)
   - [2.5 ⭐ Comparison of AOM, Cloud Eye, LTS, APM](#25--comparison-of-aom-cloud-eye-lts-apm)
3. [3. O&M Solution Design and Practice](#3-om-solution-design-and-practice) — pp. 40–43
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Huawei Cloud Multi-Dimensional O&M

### 1.1 Cloud O&M pain points
###### [Page 5](<../Presentations/8. Cloud O&M Solution Design.pdf#page=5>)

| Problem | Essence |
|---|---|
| **Complex service systems, insufficient automation** | Complexity grows → more staff needed; fault finding, inspections, alarm handling, log audits — **manual** |
| **Low observability, slow response** | Problem solving depends on engineers' **experience**; many platforms and tools; dependencies, topology, and logs are **not managed centrally** |

### 1.2 ⭐ O&M Panorama — who is responsible for what
###### [Pages 7–8](<../Presentations/8. Cloud O&M Solution Design.pdf#page=7>)

> [!IMPORTANT]
> **Monitoring levels**
>
> | Question | Level | Service |
> |---|---|---|
> | How to monitor the **business level**? (APIs, traces) | Application performance | **APM** — API performance monitoring, trace monitoring |
> | How to monitor **application exceptions** in real time? | Application O&M | **AOM** — fault analysis, alarm management, metric threshold alarms |
> | How to monitor **processes and resources**? | Infrastructure O&M | **AOM / Cloud Eye / CTS** — IaaS resources, middleware |
> | How to get **error logs**? | Log analysis | **LTS** (and AOM: log monitoring & analysis) |

- The solution monitors not only infrastructure (CPU), but also **application call relationships** and even **user behavior / business data**.
- Example: **ride-hailing** companies use **Cloud Eye** to track user behavior (order cancellations, response times) in real time thanks to **time series databases**.
- **One-stop O&M**: **AOM + LTS + APM** — monitoring of resources and performance at all levels: infrastructure (VMs, disks, networks, containers, clusters) → platform software (OS, DBs, middleware, processes) → application (microservices, performance). The **IaaS/PaaS/SaaS** model.

### 1.3 Scenarios
###### [Pages 9–10](<../Presentations/8. Cloud O&M Solution Design.pdf#page=9>)

**Scenario 1 — APM: association analysis and fault locating (p. 9)**
- **Application-centric**: linking services, instances, hosts, and middleware (Application → Component → Instance → Host model)
- **200+ metrics**
- Association analysis of metrics and alarms for applications, services, instances, hosts, transactions

**Scenario 2 — log and security event analysis (p. 10)**
- **Exploration of log value**: problem analysis (queries + real-time), service analysis (reports, BI), **intelligent clustering** (automatic grouping of related logs)
- **Management of many logs**: **ELK** (Elasticsearch, Logstash, Kibana) + big data engine → **full-text index**, fast filtering by application, node, file, instance
- Backend: log cleaning, real-time analysis, SQL engines, intelligent clustering
- Capabilities: reports (charts), **threshold alarms**, **search by keyword or SQL**, **context** for precise localization, **log dumping** (export to PC, storage in **OBS**)
- **Security events**: detection of security events, recommendations

---

## 2. Key O&M Services

### 2.1 Cloud Eye
###### [Pages 12–14](<../Presentations/8. Cloud O&M Solution Design.pdf#page=12>)

> [!IMPORTANT]
> **Definition**
>
> **Cloud Eye** — a **multi-dimensional resource monitoring** service: resource monitoring, alarm rules, exception detection, rapid response to changes.

**Functions (p. 12):** data collection → processing → storage → alarm notification → display

| Property | Details |
|---|---|
| **Automatic provisioning** ⭐ | Enabled **automatically for all** users |
| Metric retention ⭐ | Several aggregation methods; metrics are retained **for up to 5 years**; the console shows **the last 6 months** |
| **Reliable real-time monitoring** | Raw data → Cloud Eye; real-time alarms and notifications |
| **Multiple notification types** | **Email, SMS, HTTP/HTTPS** |
| **Visualized monitoring** | Dashboards, charts for comparing metrics, auto-refresh |

**Architecture (p. 13) ⭐**
- After a resource is created, Cloud Eye **automatically** collects metrics and **aggregates them every 5 minutes**
- **Agent** on ECS — for OS metrics: **CPU, memory, disk usage**
- Alarms on Cloud Eye metrics **or custom metrics** → notification via **SMN** (email/SMS) → scaling decision / **Auto Scaling**
- Data beyond the retention period → **OBS**

**Scenarios (p. 14)**

| Scenario | What it does |
|---|---|
| **Server monitoring** | **ECS/BMS** metrics, preventing overload |
| **Cloud service monitoring** | Status and metrics of cloud services, alarm rules |
| **Performance issues** | Root cause analysis from alarms |
| **Capacity expansion** | Alarm on load growth → manual expansion or **AS policies** |
| **Website monitoring** | Site health via **HTTP, HTTPS, TCP, UDP, PING** |
| **Custom monitoring** | Supplements standard monitoring: your own metrics, charts, alarms |
| **Log monitoring** | Together with **LTS** — real-time log monitoring |
| **Event monitoring** | **System events** (automatic) + **custom events** (via **API**); alarms on events |

---

### 2.2 APM — Application Performance Management
###### [Pages 16–21](<../Presentations/8. Cloud O&M Solution Design.pdf#page=16>)

> [!IMPORTANT]
> **Definition**
>
> **APM** detects and diagnoses live network problems in a **distributed microservice architecture** for a better user experience.

**O&M challenges (p. 16):** many services · complex call relationships and hidden performance problems · poor experience → **high churn rate**

**4 monitoring functions (p. 17)**

| Function | Essence |
|---|---|
| **Device-side analysis** | Experience and performance by region — from the **web/mobile client to the server** |
| **Tracing** | Response time, number of calls and errors; trace reconstruction → finding bottlenecks |
| **Full-link topology** | Call and dependency relationships; evaluation via **Apdex** (Application Performance Index) |
| **Transaction analysis** | Transaction KPIs: **throughput, error rate, latency**; alarms on abnormal transactions |

**⭐ Six capabilities (p. 18)**
1. **Non-intrusive data collection** — install an **Agent** on the server and change startup parameters, **no code changes**
2. **Metric drill-down analysis** — by application, component, environment, DB, middleware
3. **Metric monitoring** — **JVM, JavaMethod, URL, Exception, Tomcat, HttpClient, MySQL, Redis, Kafka**
4. **Error/slow transaction detection** — automatic association with **SQL, MQ**, and other APIs
5. **Auto tracing** — request sampling, collecting call relationships and the health of intermediate calls
6. **Auto application discovery** — building relationships based on **RPC** analysis

**Architecture (p. 19)**
- **Agents**: **Java, PHP, .NET, Istio**
- Data: application / infrastructure / experience → transmission & storage → topology, trace, transaction, device-side analysis
- Integrations: **IAM**, **AOM** (real-time metrics), **CodeArts PerfTest** (performance reports), **MLS** (feature extraction, automatic fault detection)

**Scenarios (pp. 20–21)**

| Scenario | Pain point | APM solution |
|---|---|---|
| **Application exception diagnosis** | Slow loading/freezes — network, resources, or code? Need to reproduce and find it in the code | **No code modification** + **full-link tracing** (distributed tracing finds the bottleneck in the code) |
| **Application experience management** | No feedback from users, hard to reproduce → churn | **KPI analysis** (throughput, latency, call success rate) + full-link tracing (web, caches, DBs) |

---

### 2.3 LTS — Log Tank Service
###### [Pages 23–29](<../Presentations/8. Cloud O&M Solution Design.pdf#page=23>)

> [!IMPORTANT]
> **Definition**
>
> **LTS** collects logs from **hosts and cloud services** and analyzes large volumes in real time → optimizing availability and performance, real-time decisions, O&M, trend analysis.

**Functions (p. 23):** sources — **ELB, ECS, container, open source** logs → log cleaning, real-time analysis, intelligent clustering, SQL engine →
- **Log search** — by **keyword and SQL**
- **Quick analysis** — statistics
- **Report display** — charts
- **Alarms** — thresholds on reports
- **AI capabilities** — analysis of offline/online features
- **Data analysis** — integration with a **big data** platform
- Full-text indexing by application, node, file name, instance

**⭐ 3 ways to collect logs (p. 24)**
1. **API** — writing data via the API
2. **Ingest from cloud services**
3. **Collecting local logs** via **ICAgent** (install/upgrade/uninstall) — if you **don't want to change code**, use the agent

**Log search / real-time analysis (pp. 25–26):** logs are **instantly available** for search by keyword or **fuzzy match**; context for localization; security diagnostics; statistics (visits, clicks).

**⭐ Log transfer (p. 27)**

| Where | Why |
|---|---|
| **OBS** | **Long-term cold** storage |
| **DIS** | Connection to **EI** (analytics) |
| **DMS** (Kafka) | **Real-time consumption** |

**Scenarios (p. 28)**
- **Collection and analysis**: logs **centrally**; developers see logs **without logging in to the faulty server**
- **Service optimization**: events and alarms (visits, clicks) → finding bottlenecks → expansion or traffic **downgrade**

> [!WARNING]
> **⭐ LTS vs CTS**
>
> | | **LTS** | **CTS** |
> |---|---|---|
> | Focus | Centralized **log management, analysis, and search** | **Audit and compliance of operations** on cloud resources |
> | Used for | **Performance analysis and troubleshooting** | **Security management and compliance supervision** |

**Typical Cloud Eye + LTS workflow (p. 29)**
- ECS → **built-in metrics** and **user-defined metrics** → **Cloud Eye** → dashboards, alarms → **SMN** (email, SMS)
- Application logs → **LTS** → **log conversion metrics** (metrics from logs) → Cloud Eye; plus **LTS dashboards and alarms**

---

### 2.4 AOM — Application Operations Management
###### [Pages 31–38](<../Presentations/8. Cloud O&M Solution Design.pdf#page=31>)

> [!IMPORTANT]
> **Definition**
>
> **AOM** monitors **hundreds of metrics** of cloud services in real time, detects **host and process** alarms, supports **association analysis** and log search. Covers resources, applications, and user experience — for IT managers, O&M staff, and developers.

**Functions (p. 31):** application monitoring · host monitoring · **auto application discovery** · dashboard · alarm management · log management

**Application monitoring (p. 33)**
- Scenarios: high concurrency → stable resources needed; peak traffic → **fast expansion**
- Features: precise metrics (ECS **memory, CPU, NIC**); key metrics linked to the **alarm center**
- Monitoring of resources/network, applications, **middleware**, integration with **Auto Scaling**, ELB, DBs (cloud and self-built)

**⭐ Log management in AOM (p. 34)**
- **Quick log search**
- **Log dump** — long-term storage
- **Log statistics rules** — periodic counting of **keywords → metrics** for monitoring
- **Log structuring** — **extraction rules**: extracting similar/fixed-format logs, filtering out noise
- **Log subscription** — real-time forwarding of logs to the customer's O&M platforms

**Scenarios (pp. 37–38)**

| Scenario | Capabilities |
|---|---|
| **Inspection and problem demarcation** | **Application discovery** (collectors find applications themselves), monitoring distributed applications across several services, many error detection policies and **APIs** for alarms |
| **Multi-dimensional O&M** | **Experience assurance** (key metrics, root cause), **fault diagnosis** (distributed tracing), **resource running assurance** (hundreds of metrics for containers, disks, network; linking clusters, VMs, applications, containers) |

---

### 2.5 ⭐ Comparison of AOM, Cloud Eye, LTS, APM
###### [Pages 35–36](<../Presentations/8. Cloud O&M Solution Design.pdf#page=35>)

**Common ground:** all four **monitor application performance** (response time, throughput, error rate) and **send alarms** based on thresholds.

> [!IMPORTANT]
> **Differences**
>
> | Service | Focus | What data |
> |---|---|---|
> | **AOM** | Application monitoring, **comprehensive operations management**, **automated O&M** | **Application** performance metrics |
> | **APM** | **In-depth analysis and optimization** of application performance (traces, topology) | **Application** performance metrics |
> | **LTS** | **Unified log management and analysis** | Application **logs** (collection, storage, search, analysis) |
> | **Cloud Eye** | Performance and alarms of **cloud resources** | **Cloud resource** metrics |

> [!TIP]
> **How to remember**
>
> **Cloud Eye** — the "eye" on resources (ECS, EVS, VPC). **AOM** — the "dispatcher" for applications and O&M. **APM** — the "microscope" for traces and code. **LTS** — the log "archive". **CTS** — the operations "audit journal".

---

## 3. O&M Solution Design and Practice
###### [Pages 40–43](<../Presentations/8. Cloud O&M Solution Design.pdf#page=40>)

### 3.1 Game App Monitoring (p. 40)
> [!NOTE]
> **AOM + APM for games**
>
> **Pain points:** how to collect **50+ metrics per node within seconds**? how to configure alarms on key metrics (network, **packet loss**)? how to quickly locate a fault when an alarm fires?
> **AOM + APM solution:** analysis of alarms, logs, performance, **full-link tracing**; monitoring **200+ metrics within seconds**; linking hosts, applications, and middleware (**Redis, MySQL, MongoDB**); **batch** configuration of threshold rules
> **Benefits:** a ready-made one-stop monitoring/alarm platform · resource, application, and middleware metrics within seconds · real-time thresholds and notifications · association analysis

### 3.2 Automated O&M (p. 41)
- Manual O&M is expensive and inefficient → automation: **batch password changes, patch installation, updates, inspections**
- **Script management** — creating/running/modifying scripts on target hosts
- **Job management** — creating/running/modifying jobs on hosts

### 3.3 ⭐ RFS — Resource Formation Service (p. 42)
> [!IMPORTANT]
> **Definition**
>
> **RFS** automatically creates cloud resources **in batches** — efficiently, securely, **consistently** (Infrastructure as Code).

1. Describe the parameters in an **HCL** (Terraform) template: **.tf, .tf.json, or .zip**
2. Upload the template to RFS → a **resource stack** is created
3. RFS automatically configures the resources from the template

### 3.4 What is excellent O&M? (p. 43)
A good architecture is **stable, efficient, and easy to maintain**:
- **Visualized monitoring**
- **Automated O&M**
- Focus on **applications, not infrastructure**
- A **stable** architecture and **fewer changes**

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) A customer deploys their service system on Huawei Cloud and now plans to deploy an O&M system. Which of the following services are recommended?**
>
> A. Application Operations Management (AOM)
> B. Application Performance Management (APM)
> C. Log Tank Service (LTS)
> D. Data Encryption Workshop (DEW)
>
> <details><summary>Answer</summary>
>
> **ABC**. DEW is an **encryption** service (data security), not O&M.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) How long can Cloud Eye retain metric data, and for what period can it be viewed on the console?**
>
> A. 1 year / 1 month  B. 5 years / 6 months  C. 6 months / 5 years  D. Forever / 1 year
>
> <details><summary>Answer</summary>
>
> **B** — retention **up to 5 years**, the console shows **the last 6 months**. Aggregation — every **5 minutes**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service is designed for audit and compliance of cloud resource operations?**
>
> A. LTS  B. AOM  C. CTS  D. APM
>
> <details><summary>Answer</summary>
>
> **C — CTS**. LTS is for log analysis and troubleshooting.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) A developer needs to locate a performance bottleneck in code across microservices without modifying code. Which service?**
>
> A. Cloud Eye  B. APM  C. LTS  D. RFS
>
> <details><summary>Answer</summary>
>
> **B — APM**: non-intrusive agents + **full-link (distributed) tracing**.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Where can LTS transfer logs?**
>
> A. OBS  B. DIS  C. DMS (Kafka)  D. EVS
>
> <details><summary>Answer</summary>
>
> **ABC**. OBS — cold storage, DIS — to EI, DMS — real-time consumption.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which template formats does RFS accept?**
>
> A. .yaml only  B. .tf, .tf.json, .zip (HCL)  C. .json (CloudFormation)  D. .sh scripts
>
> <details><summary>Answer</summary>
>
> **B**.
>
> </details>

> [!IMPORTANT]
> **(True/False) Cloud Eye must be manually enabled before it starts monitoring ECS metrics.**
>
>
> <details><summary>Answer</summary>
>
> **False** — Cloud Eye is **automatically** enabled for all users. (For OS metrics — memory, disk — an **agent** is installed.)
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - Pain points: complex tools, **little automation**, **low observability**
> - Panorama: **APM** — business/API/traces · **AOM** — applications, alarms, resources, middleware · **Cloud Eye / CTS** — infrastructure · **LTS** — logs
> - **One-stop O&M = AOM + LTS + APM**
> - **Cloud Eye**: **auto-enabled**, aggregation **every 5 min**, retention **5 years**, console **6 months**, beyond that — to **OBS**; notifications **email/SMS/HTTP(S)** via **SMN**; **agent** for CPU/memory/disk; **custom metrics**; **website monitoring** (HTTP, HTTPS, TCP, UDP, PING); **event monitoring** (system + custom via API); integration with **Auto Scaling** and **LTS**
> - **APM**: distributed microservices; **device-side, tracing, full-link topology (Apdex), transaction analysis**; **non-intrusive** (agent + startup parameters, **no code changes**); metrics **JVM, Tomcat, MySQL, Redis, Kafka**; agents **Java/PHP/.NET/Istio**; linked with AOM, **CodeArts PerfTest**, MLS
> - **LTS**: logs from ELB/ECS/containers; search **by keyword / SQL / fuzzy**; **intelligent clustering**; collection: **API / cloud services / ICAgent**; transfer: **OBS** (cold), **DIS** (EI), **DMS Kafka** (real-time)
> - **LTS ≠ CTS**: LTS — analysis and troubleshooting; CTS — **audit and compliance**
> - **AOM**: hundreds of metrics, host/process alarms, **auto application discovery**, association analysis; logs: search, dump, **statistics rules** (keywords → metrics), **structuring** (extraction rules), **subscription**
> - Differences: **AOM** — management and automation · **APM** — in-depth analysis · **LTS** — logs · **Cloud Eye** — cloud resources
> - Game app: **AOM + APM**, **200+ metrics within seconds**, Redis/MySQL/MongoDB
> - Automated O&M: **script management + job management** (passwords, patches, inspections)
> - **RFS** — IaC: **HCL templates (.tf/.tf.json/.zip)** → **resource stack**
> - Excellent O&M: visualization, automation, focus on applications, stability

## Acronyms
**O&M** Operations and Maintenance · **AOM** Application Operations Management · **APM** Application Performance Management · **LTS** Log Tank Service · **CTS** Cloud Trace Service · **RFS** Resource Formation Service · **HCL** HashiCorp Configuration Language · **SMN** Simple Message Notification · **OBS** Object Storage Service · **ECS** Elastic Cloud Server · **BMS** Bare Metal Server · **EVS** Elastic Volume Service · **VPC** Virtual Private Cloud · **ELB** Elastic Load Balance · **AS** Auto Scaling · **DIS** Data Ingestion Service · **DMS** Distributed Message Service · **EI** Enterprise Intelligence · **MLS** Machine Learning Service · **ELK** Elasticsearch, Logstash, Kibana · **Apdex** Application Performance Index · **RPC** Remote Procedure Call · **JVM** Java Virtual Machine · **MQ** Message Queue · **KPI** Key Performance Indicator · **DEW** Data Encryption Workshop
