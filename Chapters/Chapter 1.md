---
tags: [huawei, cloud, exam, chapter-1]
source: "1. Architecture Design Methodology on Huawei Cloud.pdf"
---

# Chapter 1 — Architecture Design Methodology on Huawei Cloud

> [!NOTE]
> **Source**
>
> [1. Architecture Design Methodology on Huawei Cloud.pdf](<../Presentations/1. Architecture Design Methodology on Huawei Cloud.pdf>) (42 pages)

> [!NOTE]
> **What you should be able to explain after this chapter**
>
> 1. Basic concepts of cloud computing
> 2. Huawei Cloud infrastructure (Region, AZ)
> 3. Driving forces of cloud migration (3 of them)
> 4. The **five principles** of cloud architecture design

## Contents
1. [1. Development and Key Features of Cloud Computing](#1-development-and-key-features-of-cloud-computing) — pp. 5–8
2. [2. Huawei Cloud Infrastructure](#2-huawei-cloud-infrastructure) — pp. 10–13
3. [3. Major Driving Forces for Service Cloud Migration](#3-major-driving-forces-for-service-cloud-migration) — pp. 15–18
4. [4. Cloud Service Architecture Design Principles](#4-cloud-service-architecture-design-principles) — pp. 20–30
5. [5. Typical Scenario Requirements on the Cloud (Vmall)](#5-typical-scenario-requirements-on-the-cloud-vmall) — pp. 32–39
6. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Development and Key Features of Cloud Computing
###### Pages 5–8

### 1.1 Definition
**Cloud computing** — delivering computing resources as an **on-demand service over the Internet**. Companies **do not buy, configure, or maintain** the resources themselves and **pay only for what they use** (pay-as-you-go).

### 1.2 Stages of development (timeline)
Non-virtualization → **Virtualization** → **Cloud** → **Cloud native**

| Year | Event | Stage |
|---|---|---|
| 2000 | Non-virtualization | physical servers |
| 2001 | VMware releases GSX and ESX | Virtualization |
| 2006 | **KVM** released | Virtualization |
| 2006 | AWS releases **EC2 and S3** | Cloud |
| 2010 | **OpenStack** (release A — Austin) | Cloud |
| 2011 | **Cloud Foundry** (PaaS) | Cloud |
| 2013 | **Docker** | Cloud native |
| 2014 | **AWS Lambda** (serverless) | Cloud native |
| 2015 | **OCI** and **CNCF** founded | Cloud native |
| 2018 | **Kubernetes (K8s)** "graduates" from CNCF (graduation) | Cloud native |

![Chapter-1796101490534](<../assets/Chapter-1796101490534.webp>)

### 1.3 Deployment Models

| Model | Who owns and manages it | Who can use it |
|---|---|---|
| **Private cloud** | The organization itself | Only that single organization (exclusive use) |
| **Public cloud** | The cloud provider (Huawei Cloud, AWS, Azure…) | The public and enterprise customers |
| **Hybrid cloud** | A combination of public + private | Looks **like a single cloud** from the outside |

> [!TIP]
> **Key wording**
>
> - Private — *owned and managed for exclusive use by a single organization*
> - Public — *the provider owns and operates the infrastructure*
> - Hybrid — *combination of public and private, viewed as a single cloud externally*

### 1.4 Huawei Cloud Stack (HCS) architecture
![Chapter-1796102033032](<../assets/Chapter-1796102033032.webp>)

### 1.5 Service Models: IaaS, PaaS, SaaS
A 9-layer stack (bottom to top): **Networking → Storage → Servers → Virtualization → OS → Middleware → Operating environment (Runtime) → Data → Applications**

| Layer | Traditional IT | IaaS | PaaS | SaaS |
|---|:-:|:-:|:-:|:-:|
| Applications | 👤 | 👤 | 👤 | ☁️ |
| Data | 👤 | 👤 | 👤 | ☁️ |
| Operating environment | 👤 | 👤 | ☁️ | ☁️ |
| Middleware | 👤 | 👤 | ☁️ | ☁️ |
| OS | 👤 | 👤 | ☁️ | ☁️ |
| Virtualization | 👤 | ☁️ | ☁️ | ☁️ |
| Servers | 👤 | ☁️ | ☁️ | ☁️ |
| Storage | 👤 | ☁️ | ☁️ | ☁️ |
| Networking | 👤 | ☁️ | ☁️ | ☁️ |

👤 — managed by the user · ☁️ — O&M handled by the cloud platform

- **IaaS** — provides **compute and storage** (e.g. ECS, EVS). The user is responsible for the OS and above.
- **PaaS** — provides an **environment for developing and deploying** applications (e.g. CCE, RDS). The user handles only data and the application.
- **SaaS** — **application as a service** (e.g. WeLink, email). The user simply uses it.

![Chapter-1796102669927](<../assets/Chapter-1796102669927.webp>)

### 1.6 Cloud Computing Benefits
Main idea: **focus on core business value and stop doing repetitive work**.

| # | Benefit | Essence |
|---|---|---|
| 1 | **Reduced investment into fixed assets** | Lower CAPEX up front; fixed assets don't become a "dead weight" during business transformation |
| 2 | **Large-scale resources** | Economies of scale → lower prices; you can assume resources are **always available** |
| 3 | **Quick resource acquisition** | Resources in **a few minutes** → dynamic services and fast innovation |
| 4 | **No need for capacity guessing** | No need to guess capacity in advance — take it when you need it |
| 5 | **Easier O&M** | More automation, less manual work; O&M at the application level, not the infrastructure level |
| 6 | **Operations at different geographical locations** | The same standardized services in any region; access via **API** |
| 7 | **Agile services** | Fast resources → agility; foundation for moving to **cloud native** |

---

## 2. Huawei Cloud Infrastructure
###### Pages 10–13

### 2.1 Global presence
- **29 Regions**, **78 AZs**, **2800+ CDN nodes**
- Three infrastructure tiers:

| Tier | Purpose | Latency | Examples |
|---|---|---|---|
| **CloudOcean** | Global center | **< 50 ms** | Guizhou, Inner Mongolia, Anhui, Singapore, Dublin |
| **CloudSea** | Regional center | **< 10 ms** | Beijing, Shanghai, Guangzhou, Hong Kong (China); Thailand, Indonesia, UAE, South Africa, Brazil, Argentina, Mexico… |
| **CloudLake** | Edge access | **< 5 ms** | Edge / CDN nodes |

### 2.2 Region and AZ — definitions (frequently on the exam!)

> [!IMPORTANT]
> **Region**
>
> **Region** — a set of resources grouped **by geographic location**.
> - Each region contains **one or more AZs**
> - Regions are **completely isolated** from each other
> - AZs within one region communicate over a **private network (LAN)**; AZs in **different** regions **cannot** communicate directly
> - Example names: `CN East-Shanghai3`, `CN North-Beijing4`, `AF-Johannesburg1`

> [!IMPORTANT]
> **Availability Zone (AZ)**
>
> **AZ** — a geographic zone with **independent power and network** within one region.
> - Usually an AZ = **a separate physical equipment room / data center**
> - A region has **several AZs** (1 to n). If one AZ fails, the others keep working
> - AZs are physically distant → **no spillover impacts** from an incident
> - **No standby data center** — all AZs are equal and active
> - Example: region `CN East-Shanghai3` → AZs `Shanghai3a`, `Shanghai3b`, `Shanghai3c`

### 2.3 How to choose a Region? (4 criteria, by priority)
1. **Compliance is a must** — compliance with laws/regulators is mandatory (e.g. storing data within the country)
2. **User experience comes first** — region closer to users → lower latency
3. **Functions are region-specific** — not all services are available in all regions
4. **Cost savings are higher** — prices differ between regions

### 2.4 How to choose an AZ?
- Purpose of AZs: **improving availability**
- AZs let you build **active-active and multi-active** applications
- **AZs are equivalent**; the **application's requirements** decide

| Situation | Recommendation |
|---|---|
| No special requirements | **1 AZ** is enough |
| High availability (HA) required | **At least 2 AZs**. An additional AZ **does not increase cost** |
| More than **3 AZs** | The availability gain is **limited**, while **complexity grows** |

---

## 3. Major Driving Forces for Service Cloud Migration
###### Pages 15–18

Three driving forces of cloud migration:

| # | Force | Essence |
|---|---|---|
| 01 | **Technology-driven** | The cloud is needed for **agile development**, processing **huge volumes of data**, and **resilient IT systems** |
| 02 | **Service-driven** | Providers offer many **PaaS/SaaS** services and ready-made solutions → new business opportunities and competitiveness |
| 03 | **Policy-driven** | **Governments support** cloud adoption (cloud is a key industry) |

### 3.1 Technology-driven — evolution of IT
| Stage | Infrastructure | Development | Data |
|---|---|---|---|
| **History: Traditional IT** | PM silos (physical servers), virtualization silos | Traditional development, vendor-led development, O&M | Traditional data management (App + Database) |
| **Phase 1: Resource integration** | Unified resource management, **resource pooling** | — | — |
| **Phase 2: Agile service** | Infrastructure services, **automated resource orchestration** (Compute/Storage/Networking/Container) | **Agile development**: Container, Microservice, DevOps | **Data services**: intelligent data lake, Database / Big data / AI |
| **Result** | *More efficient, less expensive* | *Service innovation* | *Data intelligence* |

### 3.2 Service-driven — example: Huawei Cloud Healthcare Intelligent Twins
- **Genome engine** (gene sequencing) — AutoGenome (the world's first automatic genome modeling tool), AutoOmics (AutoML for multi-omics)
- **Drug R&D engine** — **Pangu drug molecule model** (hundreds of millions of parameters)
- **Clinical research engine** — **Pangu medical NLP model** (tens of billions of parameters), medical knowledge graph
- Impact: lead compound development cycle — **from years to months**, diagnostic efficiency **+30%**, digital sovereignty control

### 3.3 Policy-driven — examples
- **2016 China** — 13th Five-Year Science and Technology Innovation Plan
- **2019 USA** — Federal Cloud Computing Strategy ("Cloud Smart")
- **2020 Europe** — Shaping Europe's Digital Future
- **2021 China** — 14th Five-Year Plan & Long-Range Objectives Through 2035

---

## 4. Cloud Service Architecture Design Principles
###### Pages 20–30

### 4.1 Enterprise requirements for cloud architecture
The architecture must provide **high reliability, high security, consistency, compliance** and at the same time **flexible, fast, scalable innovation**.

1. **Performance** — fast applications and analytics
2. **Cost** — fewer people supporting IT, more resources for innovation
3. **Security** — data center (physical) security, access, network, storage, data
4. **Availability** — if one data center fails, the second continues working in real time
5. **Maintainability** — on failure, the service recovers/switches over according to plan

> [!NOTE]
> **Gartner: "No one size fits all" (Bimodal IT)**
>
> - **Systems of record** — traditional mode (Mode 1): **reliability** is required (ITIL, CMMI, COBIT), stronger governance
> - **Systems of differentiation** — intermediate layer
> - **Systems of innovation** — nonlinear mode (Mode 2): **instability is tolerated** (DevOps, automation, reuse), rapid changes

### 4.2 ⭐ The Five Design Principles
> [!IMPORTANT]
> **Remember: **S-R-P-C-M****
>
> **Security · Reliability · Performance · Cost-effectiveness · Maintainability**
> These 5 principles apply **throughout the entire** solution design process.

---

### 4.3 Security

**Customer requirements for cloud security:**
| Continuous services | Controllable O&M | Data confidentiality |
|---|---|---|
| Protection against network attacks | Security policies | Protection against external leaks |
| Intrusion prevention | Risk detection and handling | Invisible to unauthorized employees |
| Legal compliance | Auditing and traceability of operations | **Invisible to the cloud provider itself** |

**4 Security design principles:**
1. **Systematically plan the system security** — the best solution is the one that fits the customer's needs; *simply piling on security products is a bad idea*
2. **Implement security at all layers** — the **bucket effect** applies: the security level = **the shortest stave**
3. **Set security objectives based on system compliance standards** — layer-by-layer analysis according to customer requirements
4. **Assess risks and prepare contingency plans** — any identified risk is a potential weak point → a response plan is needed

---

### 4.4 Reliability / High Availability

> [!IMPORTANT]
> **Availability formula**
>
> $$\text{Availability} = \frac{MTBF}{MTBF + MTTR}$$
> - **MTBF** (Mean Time Between Failures, "average lifetime") → reflects **Reliability** (service continuity)
> - **MTTR** (Mean Time To Recover) → reflects **Maintainability** (speed of recovery)
> - Expressed as 0.99999… or **"x nines"**

- **Availability** = service continuity. It is made up of **reliability + maintainability**
- **Instance availability** = (1 − Fault duration / Total service duration) × 100%
- **Example:** 99.995% → over 100,000 minutes (~69 days), downtime of **no more than 5 minutes**
- **Reliability** — the probability that a product performs its specified functions under specified conditions for a specified time

| Availability | Downtime per year (≈) |
|---|---|
| 99% (2 nines) | 3.65 days |
| 99.9% (3 nines) | 8.76 hours |
| 99.99% (4 nines) | 52.6 min |
| 99.999% (5 nines) | 5.26 min |

**Three levels of HA:**
| Level | What it provides |
|---|---|
| **HA of cloud services** | Reliable infrastructure, **automatic recovery** of services once the environment is restored |
| **HA of system architecture design** | Eliminating single nodes, **HA cluster**, **DR** (cross-AZ and cross-region), **backup**, cloud security, standard O&M |
| **HA of service application layer** | Application reliability and resilience: **retry, isolation, graceful failure** |

**5 High-Reliability design principles:**
1. **Set reliability metrics based on service requirements**
2. **Avoid single points of failure (SPOF)**
3. **Predict the fault form and prepare a contingency plan**
4. **Ensure that the design aims to eliminate failures**
5. **Design a loosely coupled architecture**

---

### 4.5 Performance

**4 key metrics** (apply to Compute, Networking, Storage, Database):
| Metric | Definition |
|---|---|
| **Latency** | Time until an operation starts executing. The **most intuitive** performance metric |
| **Throughput** | Data processing rate, in **bytes/s or bits/s**. A frequent **bottleneck** |
| **IOPS** | Number of input/output operations **per second** |
| **Concurrency** | The ability to run **several programs simultaneously** within a period of time |

**4 Performance design principles:**
1. **Determine performance metrics based on service requirements** — *simply cranking up system specs is a bad idea*
2. **Understand advanced technologies and select appropriate ones** — new technologies improve performance but bring **new risks**
3. **Search for data characteristics and popularity, and design cache** — caching according to data characteristics (hot/cold)
4. **Achieve system elasticity** — clusters + cloud features for rapid elasticity

> [!TIP]
> **Key phrase**
>
> *Performance does not need to be extreme. Being slightly higher than the standard requirements is sufficient.*

---

### 4.6 Cost-effectiveness — 6 cost optimization principles
1. **Balancing supply and demand** — avoid over-provisioning
2. **Using cost-effective resources** — appropriate services and specifications
3. **Fostering an awareness of expenditure** — track spending, evaluate profitability by department/product
4. **Continuously reducing costs** — allocate costs according to actual utilization over time
5. **Using cloud hosting (managed) services** — pay only for what you use
6. **Optimizing costs at multiple levels** — optimize from different angles

---

### 4.7 Maintainability — 4 principles
1. **Reduce manual risks through automation** — automation eliminates errors and accumulates O&M experience
2. **Switch to update or replacement instead of simply repairing** — first **replace/update** for fast recovery, then look for the root cause
3. **Stay well informed of the system status through monitoring** — **monitoring is the foundation** of efficient O&M
4. **Focus on applications instead of infrastructure** — use cloud capabilities and focus on the core business

> [!TIP]
> ***A good architecture should be easy to implement and maintain.***
>

### 4.8 When are the principles applied?
At **two stages**: **Architecture design** and **Architecture acceptance** — open questions are resolved using the principles.

---

## 5. Typical Scenario Requirements on the Cloud (Vmall)
###### Pages 32–39

**Vmall** — Huawei's e-commerce platform (device sales, holiday promotions, new device launches), running on Huawei Cloud.

### 5.1 Vmall target service architecture
| Layer | Contents |
|---|---|
| **Front-end app presentation** | Touchpoints: PC website, WAP website, App |
| **Front end** | **Process services** (5 key sales processes: flash sales, reservation, contract phone, internal purchase…); **Function services** (purchase convenience: CPS, invoicing, delivery confirmation) |
| **Middle end** | **Basic services** — the core: User center, PMS, OMS, MMS, AMS, Inventory; **Fulfillment services** — OFS, WMS |
| **Backend** | **Other systems** (Tax & Invoice, Settlement, ERP) and **Third-party systems** (Payments, Credit, Logistics, Repairing) |
| **Open system** | External participants work through **APIs** (open gateway) |
| **Common services** | RPC framework, message bus, monitoring, configuration center |

> [!IMPORTANT]
> **Messaging**
>
> - **RPC framework** — **synchronous** communication between applications (efficient governance)
> - **Message bus** — **asynchronous** messages (performance and reliability)

### 5.2 Vmall business process
Register/Log in → Browse & Buy → Order & Pay → Manage orders → Sharing/Engagement
(User center → Order center → Settlement system → OFS → Comments)

### 5.3 Scenario: Holiday Promotion (Double 11) / New Product Launch
| Load (Performance) | Security & Reliability | User experience |
|---|---|---|
| **Millions** of concurrent shoppers | Protection against massive **DDoS** attacks | **Reliable**: stable 24/7 access |
| **Hundreds of thousands of orders/s** | **Scalper bot prevention** | **Smooth**: no "freezes" at key moments |
| **Tens of thousands of payments/s** | | |
| Load **5–10×** higher than normal (sometimes **×100**) | | |

### 5.4 Flash sale: architecture strategies (11 of them)
| # | Strategy | Category |
|---|---|---|
| 1 | **Pressure isolation** — flash sale separated from the main site | Reliability |
| 2 | **Area isolation** — damage / non-damage areas | Reliability |
| 3 | **Cross-region service decoupling** — split deployment and routing | Reliability |
| 4 | **Service decoupling** — vertical split into centers | Reliability / O&M |
| 5 | **Distributed** — distributed support and middleware for compute and storage | Performance |
| 6 | **Linear expansion** — distributed storage of orders and users | Performance / Cost |
| 7 | **DB design** — vertical split by service + horizontal sharding of large DBs | Performance |
| 8 | **Performance improvement** — read/write isolation, **CDN**, **caching** | Performance |
| 9 | **Attack defense & traffic control** — SLB traffic limiting, Nginx attack defense | Security |
| 10 | **Risk control** — rule-based scalper detection | Security |
| 11 | **Activity support** — dual-order mode: decoupling flash sales, main site hidden | Reliability |

### 5.5 Cloud e-commerce application architecture (by layer)
| Layer | Huawei Cloud services |
|---|---|
| **Front-end / Access** | **CDN**, **OBS** (static content), **ELB**, item/order/cart domains |
| **Cloud security** | **AAD** (Advanced Anti-DDoS), **WAF** |
| **Service layer** | Home page, Search, Order, Payment, Login, Cart, User/Offering/Order/Search/Evaluation/Payment centers |
| **Middleware** | **Memcached/Redis** (cache), **RabbitMQ/Kafka** (queues), **DDM** (Distributed Database Middleware — sharding) |
| **Data layer** | **RDS** primary/standby per shard, **DDS**, replica library |
| **Big data / AI** | CDM, DLF, **MRS**, **DWS**, HBase, ELK, **ModelArts** (recommendation model), DLV |
| **Monitoring & O&M** | **Cloud Eye**, **LTS**, **CTS**, **AOM**, **SMN** |

![Chapter-1796104975084](<../assets/Chapter-1796104975084.webp>)

![Chapter-1796104993317](<../assets/Chapter-1796104993317.webp>)

### 5.6 Final reference architecture (p. 39)
**DNS → CDN → Region (CN East-Shanghai3) → VPC**, deployed across **2 AZs**:
- **ELB** distributes traffic between AZs
- **NAT Gateway** in a subnet for external access (in each AZ)
- Subnets: **Front-end subnet** (web servers) → **Application subnet** (app servers) → **Data subnet** (DB + cache)
- **Auto Scaling (AS)** for web and app servers
- DB: **Primary in AZ1, Standby in AZ2**; **Cache** in each AZ
- **OBS** accessed via **VPC Endpoint** (no Internet egress)

> [!TIP]
> **How this maps to the 5 principles**
>
> - **Reliability**: 2 AZs, primary/standby DB, ELB, no SPOF
> - **Performance**: CDN, cache, Auto Scaling
> - **Security**: subnet separation, NAT, VPC Endpoint
> - **Cost**: AS — pay only for actual load
> - **Maintainability**: standard managed services, monitoring

![Chapter-1796105080776](<../assets/Chapter-1796105080776.webp>)

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) After a service system is deployed on Huawei Cloud, in which aspects can we evaluate and optimize it?**
>
> A. Reliability  B. Performance  C. Security  D. Maintainability
>
> <details><summary>Answer</summary>
>
> **ABCD** — all of the above (these are 4 of the 5 principles; the fifth is Cost-effectiveness).
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - **3 deployment models**: Private / Public / Hybrid (hybrid = looks like a single cloud)
> - **3 service models**: IaaS (compute+storage) / PaaS (development environment) / SaaS (application)
> - **Region** — geographically isolated; **AZ** — independent power and network, communication within a region over a private network
> - **Choosing a Region**: Compliance → User experience → Functions → Cost
> - **Choosing AZs**: 1 AZ by default; HA → ≥2 AZs (no extra cost); >3 AZs — little benefit, more complexity
> - **3 driving forces**: Technology / Service / Policy
> - **5 principles**: Security, Reliability, Performance, Cost-effectiveness, Maintainability
> - **Availability = MTBF / (MTBF + MTTR)**; MTBF ↔ Reliability, MTTR ↔ Maintainability
> - **99.995%** → ≤ 5 min downtime per ~69 days
> - **4 performance metrics**: Latency, Throughput, IOPS, Concurrency
> - **Bucket effect** — security is determined by the weakest link
> - Performance — *not extreme*, just slightly above requirements
> - Maintainability — *replace/update instead of repair*
> - **RPC = synchronous**, **Message bus = asynchronous**

## Acronyms
**ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **AZ** Availability Zone · **MTBF** Mean Time Between Failures · **MTTR** Mean Time To Recover · **HA** High Availability · **DR** Disaster Recovery · **SPOF** Single Point of Failure · **ELB** Elastic Load Balance · **AS** Auto Scaling · **CDN** Content Delivery Network · **OBS** Object Storage Service · **RDS** Relational Database Service · **DDM** Distributed Database Middleware · **WAF** Web Application Firewall · **AAD** Advanced Anti-DDoS · **LTS** Log Tank Service · **CTS** Cloud Trace Service · **AOM** Application Operations Management · **SMN** Simple Message Notification
