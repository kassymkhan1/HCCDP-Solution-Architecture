---
tags: [huawei, cloud, exam, chapter-13, containers, cce, cci, swr, serverless, functiongraph, microservices, agile, devops, codearts]
source: "13. Containers and Agility.pdf"
---

# Chapter 13 — Containers and Agility

> [!NOTE]
> **Source**
>
> [13. Containers and Agility.pdf](<../Presentations/13. Containers and Agility.pdf>) (48 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Know Huawei Cloud's container services: **CCE, CCI, SWR**, as well as **serverless / FunctionGraph**
> 2. Compare architectures: **monolithic → SOA → microservice**
> 3. Distinguish **waterfall** from **agile**, know the **Agile Manifesto**, **DevOps**
> 4. Understand how an agile system is built on Huawei Cloud (**CodeArts**, pipeline, gray release)

## Contents
1. [1. Value and Usage of Containers](#1-value-and-usage-of-containers) — pp. 5–21
   - [1.1 CCE — Cloud Container Engine](#11-cce--cloud-container-engine)
   - [1.2 CCI — Cloud Container Instance](#12-cci--cloud-container-instance)
   - [1.3 SWR — SoftWare Repository for Container](#13-swr--software-repository-for-container)
   - [1.4 Full-stack container services](#14-full-stack-container-services)
   - [1.5 Serverless](#15-serverless)
   - [1.6 FunctionGraph](#16-functiongraph)
2. [2. Container-based Microservice Deployment](#2-container-based-microservice-deployment) — pp. 23–31
3. [3. Building and Using an Agile System](#3-building-and-using-an-agile-system) — pp. 33–43
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Value and Usage of Containers

### 1.1 CCE — Cloud Container Engine
###### [Pages 5–6](<../Presentations/13. Containers and Agility.pdf#page=5>)

> [!IMPORTANT]
> **Definition**
>
> **CCE** — Huawei Cloud's **container orchestration and scheduling** service.

**Capabilities (p. 5):**
- Supports **Kubernetes and Docker**
- Container networks are managed **in a VPC**
- **Master node HA** — automatically when a cluster is created
- **Probes** on nodes for monitoring
- Adding, managing, and **auto-scaling worker nodes**
- Cluster management via **kubectl**

**⭐ 4 properties of CCE clusters (p. 6)**

| Property | Details |
|---|---|
| **Heterogeneous compute** | Various ECSs and existing instances; **Kunpeng**; **GPU and Ascend** for AI/big data; hybrid **VM + BMS** |
| **High-performance cloud native network** | **Overlay**: **30% faster** than open-source **Flannel**; **Underlay**: losses **≤ 5%** compared with direct connection; network policies, container-level isolation |
| **Comprehensive cloud native security** | **Security-hardened container runtime**; **image** scanning; real-time runtime monitoring |
| **Unified large-scale scheduling** | Up to **10,000 nodes** per cluster; **Volcano** — scheduling efficiency **+30%** |

- Access: **console**, **native Kubernetes API and CLI**
- O&M: monitoring, logs, alarms, events; **Cluster Autoscaler** (nodes), **custom HPA** (pods)
- Add-ons: **virtual-kubelet, Volcano, Prometheus, KubeFlow**; service governance, **gray release**
- Hierarchy: **cluster → node → pod → container**

### 1.2 CCI — Cloud Container Instance
###### [Pages 7–9](<../Presentations/13. Containers and Agility.pdf#page=7>)

> [!IMPORTANT]
> **Definition**
>
> **CCI** — a **serverless container engine**: run containers **without creating or managing server clusters**. Applications run on servers, but **all their management is handled by CCI**.

- **Billed by second**, you pay only for workload resources
- **Starts in seconds**, fast elasticity
- **Built-in scheduler**
- Integration with **SWR**
- Deployment via the **console, kubectl, or Kubernetes API**
- A unified pool: **x86, Arm64, GPU, Ascend**; scenarios — **AI, CI/CD, genomics**, web applications, functions

> [!TIP]
> **⭐ CCE vs CCI**
>
> **CCE** — you manage the **cluster and nodes** (full control, long-running services). **CCI** — **serverless**, no nodes, **per-second** billing (peaks, batch, CI/CD).

### 1.3 SWR — SoftWare Repository for Container
###### [Pages 10–11](<../Presentations/13. Containers and Agility.pdf#page=10>)

> [!IMPORTANT]
> **Definition**
>
> **SWR** — simple, secure, and reliable management of **container images across their entire lifecycle**. **Push, pull, and manage Docker images** via the **SWR console, Docker API, or Docker CLI**.

- Works with **CCE and CCI** or as an **independent** image registry
- Usage: via the **console or API**

### 1.4 Full-stack container services
###### [Page 12](<../Presentations/13. Containers and Agility.pdf#page=12>)

| Level | Components |
|---|---|
| Container infrastructure | **CCE, CCI**, **CCE@HCS Online** |
| Container O&M | **SWR, RFS, ASM, AOM** |
| ⭐ Cloud native platform (open source) | **Volcano** — batch scheduling · **KubeEdge** — edge containers · **Karmada** — multi-cloud containers |
| Solutions | Intelligent Edge Computing · High-Performance Batch Computing · Multi & Hybrid Cloud Container |

Properties: **ease of use** · **easy O&M** · **high performance**.

### 1.5 Serverless
###### [Pages 13–17](<../Presentations/13. Containers and Agility.pdf#page=13>)

> [!IMPORTANT]
> **What serverless is (p. 13)**
>
> A model in which the **platform** launches, executes, and removes functions and **configures** compute, networking, security, and HA **itself**. The developer writes **only the logic**. The platform watches the **event source** and runs the function when an event occurs; it **automatically** scales for concurrent events and scales down afterwards. Billing — **only for execution time**.

**⭐ Classification (p. 14)**

| Type | Essence |
|---|---|
| **BaaS** (Backend-as-a-Service) | **Third-party API services** that replace parts of an application's functionality (DB, messaging, security); scale automatically |
| **FaaS** (Functions-as-a-Service) | **Event-driven** computing: functions are triggered **by events or HTTP requests**; small blocks of code, no server management |

**Why serverless (p. 15):** **fast** (rollout **in seconds** instead of weeks/months) · **simple** (scaling in **milliseconds**, HA, **O&M-free**) · **cost-effective** (**pay per use**, precise billing).

**Huawei's solution (p. 17):**
- **FaaS**: function computing, **function orchestration**
- **BaaS**: DBs, messaging, security…; **EventBridge** (events), **Service Bridge** (services)
- Tools: **CloudIDE, CI/CD, DevStar**; observability: logs, monitoring, **tracing**
- Applications: web, mobile, big data, AI, video, office
- ⭐ Advantages: **fast rollout**, **simple versioning**, **pay per use**, **auto scaling**, **lower O&M costs**

### 1.6 FunctionGraph
###### [Pages 18–21](<../Presentations/13. Containers and Agility.pdf#page=18>)

> [!IMPORTANT]
> **Definition**
>
> **FunctionGraph** — a **serverless function service** (Huawei Cloud's FaaS).

- **Multi-version lifecycle** of functions
- **Pay only for what you use**; a **free quota every month**
- **No maintenance**
- **Visualized workflow orchestration**

**Why FunctionGraph (p. 19):**
- **Simplified development**: upload **code or a container image**; development — **hours**, deployment — **minutes**; serverless application center (templates)
- **Auto scaling**: resources according to the number of **concurrent requests**, CPU/GPU — **within milliseconds**
- **Extremely low cost**: billed by **time and number of invocations**, savings **up to 90%**
- Scenarios: **AIGC**, **audio/video** processing, **web backend**

**Example (p. 20):** a photo from a smartphone → **bucket** → **SMN** → workflow: **recognition** → **compression** → thumbnail bucket + **GaussDB(for Mongo)**. Event-driven, almost no maintenance, easy to implement microservices.

**⭐ How to use it (p. 21)**
1. Code in **Node.js, Python, Java, Go, C#, PHP**
2. Upload: **inline editor, ZIP, JAR**, or **ZIP from OBS**
3. **Trigger**: a **RESTful API** or **cloud service events**
4. **Auto scaling** — **no configuration needed**
5. Logs — via **LTS**
6. Monitoring charts — via **AOM**
7. Billing — by **number of requests** and execution **duration**

---

## 2. Container-based Microservice Deployment

### 2.1 ⭐ Architecture evolution
###### [Page 23](<../Presentations/13. Containers and Agility.pdf#page=23>)

| | **1st gen: Monolithic** | **2nd gen: SOA** | **3rd gen: Microservice** |
|---|---|---|---|
| Coupling | **Tightly coupled**, one change affects the whole system | **Loosely coupled** | **Decoupled** |
| Who uses it | — | **Large** enterprises | **SMEs, startups, Internet companies** |
| Integration | Closed architecture; repeated investment in OS, DB, middleware | Via an **ESB** | Lightweight APIs |
| Teams | — | **100–200** people | **Two-pizza teams** |
| **TTM** | — | **Months** | **Days or weeks** |
| Scaling | — | Centralized, **planned downtime** | **Auto scaling**, **hitless** upgrade, DevOps (**CI/CD**) |

### 2.2 Monolithic
###### [Page 24](<../Presentations/13. Containers and Agility.pdf#page=24>)
- **Easy** to deploy and test; works well at an **early** stage
- As requirements and the team grow, the code "bloats" → **lower** maintainability and flexibility, **higher** cost
- A typical example — **MVC** (Model, View, Controller)

### 2.3 ⭐ Microservices
###### [Pages 25–28](<../Presentations/13. Containers and Agility.pdf#page=25>)

> [!NOTE]
> **James Lewis & Martin Fowler**
>
> The microservice architectural style is an approach to developing a single application as a **suite of small services**, each running **in its own process** and communicating with **lightweight mechanisms** (often an **HTTP resource API**). These services are built **around business capabilities** and are **independently deployable** by fully automated machinery.

**⭐ 4 characteristics — all must be met (p. 26)**

| | Characteristic | Explanation |
|---|---|---|
| **Small** | Small, **a single task** | Size isn't measured in lines of code but by a **2-pizza team** (Amazon) per service; **one clear responsibility** |
| **Independent** | **Its own process** | Unlike a monolith, where everything runs in one big process |
| **Light** | **Lightweight** communication (HTTP, REST) | Unlike **SOA with an ESB** and centralized governance |
| **Loose** | **Independent deployment** | Independent **compilation** (no dependency on binary APIs), **deployment** (no deployment order), **startup** (no startup order) |

**⭐ Advantages (p. 28)**
- **Easy to develop and maintain** — one function, little code
- **Fast startup** of an individual service
- **Deploy only the changed** microservice (a monolith — in its entirety)
- **Free choice of technologies**: MySQL / **Neo4j** (graphs), Java / Node.js

> [!IMPORTANT]
> **Discussion (p. 29)**
>
> Are microservices suitable for **all** applications? (no) · Must they be deployed **in containers**? (no — VMs work too, but containers are more convenient)

### 2.4 From VMs to serverless
###### [Page 31](<../Presentations/13. Containers and Agility.pdf#page=31>)

| Model | Stack |
|---|---|
| **VM** | BMS → Host OS → **Hypervisor** → **Guest OS** → Bin/Libs → App |
| **Container** | BMS → Host OS → **Container Engine / Orchestrator** → Bin/Libs → App (no guest OS) |
| **Serverless** | Only **code** → **FunctionGraph** |

---

## 3. Building and Using an Agile System

### 3.1 Waterfall
###### [Pages 33–34](<../Presentations/13. Containers and Agility.pdf#page=33>)

> [!IMPORTANT]
> **Definition**
>
> **Waterfall** — a **sequential** process: requirements → design → development → testing → deployment → maintenance. Each phase happens **once**, after the previous one is complete. Suitable when **requirements are fixed** or changes are **expensive**.

| ✅ Pros | ❌ Cons |
|---|---|
| **Clear structure** | **Feedback** only on the current phase |
| **Clear responsibilities** | **The customer is not involved** after requirements are set |
| **Precise backtracking** of problems | **Expensive and inflexible**: later phases wait for earlier ones; not for urgent projects |
| Clear separation of phases (not parallel) | **Rigid processes** |
| Smooth information transfer: **review** of the deliverable at each phase | |

### 3.2 ⭐ Agile Manifesto
###### [Page 35](<../Presentations/13. Containers and Agility.pdf#page=35>)

> [!IMPORTANT]
> **4 values**
>
> - **Individuals and interactions** over processes and tools
> - **Working software** over comprehensive documentation
> - **Customer collaboration** over contract negotiation
> - **Responding to change** over following a plan
>
> There is value in the items on the right, but we **value the items on the left more**.

**12 principles (summary):**
1. The highest priority is to **satisfy the customer through early and continuous delivery**
2. **Welcome changing** requirements, even late
3. Deliver working software **frequently** (from weeks to months, preferably shorter)
4. Business people and developers work **together daily**
5. Motivated individuals + environment + **trust**
6. The best communication is **face-to-face**
7. **Working software is the primary measure of progress**
8. A **sustainable pace** indefinitely
9. Attention to **technical excellence** and good design
10. **Simplicity** — the art of maximizing the amount of work not done
11. The best designs emerge from **self-organizing teams**
12. Regular **retrospectives** and adjustment

### 3.3 ⭐ Agile vs Waterfall
###### [Pages 36–37](<../Presentations/13. Containers and Agility.pdf#page=36>)

| | **Waterfall** | **Agile** |
|---|---|---|
| Approach | **Plan-driven** | **Value-driven** |
| Fixed | **Requirements** | **Resources and Time** |
| Estimated | Resources, Time | **Features** |
| Value | At the end | **Continuously**; higher **visibility and adaptability**, risks are discovered **earlier** |

**Methodologies (13th State of Agile Report):** **Scrum — 54%** (leader), multiple methods — 14%, **Scrum/XP — 10%**, **Kanban — 5%**, iterative — 3%, Lean startup — 2%, **XP — 1%**. Also DSDM, FDD, RAD.

### 3.4 ⭐ DevOps
###### [Pages 38–39](<../Presentations/13. Containers and Agility.pdf#page=38>)

> [!IMPORTANT]
> **Definition (Wikipedia)**
>
> **DevOps** (Development + Operations) — a **culture, movement, or practice**: collaboration between developers and IT professionals + **automation of software delivery and infrastructure changes** → building, testing, and releasing **faster, more frequently, and more reliably**.

- **Amazon**: extending agility from development to **business and operations**; applications — build, coverage, unit test, packaging, deploy; infrastructure — provisioning, configuration, orchestration
- **Microsoft**: not a technology but a **mindset** and a **cultural evolution**; **a journey, not a destination**; adopt it **gradually**
- Experts: optimize the **whole**, not "silos" (**Theory of Constraints**); faster TTM, less IT waste

**DevOps lifecycle (p. 39):** Plan → Code → Build → Test → Release → Deploy → Monitor. **CI** (plan–test) + **CD** (up to deploy). Foundation — **Culture, Automation, Lean, Measurement, Sharing** (CALMS), Agile, **break down barriers**.

### 3.5 CodeArts and the pipeline
###### [Pages 40–43](<../Presentations/13. Containers and Agility.pdf#page=40>)

> [!IMPORTANT]
> **CodeArts**
>
> A **one-stop DevSecOps** platform: out-of-the-box cloud services for **requirements, code commits, checks, builds, verification, deployment, and release** across the entire software lifecycle.

**One-stop microservice change platform (p. 41):** value orientation; **urgent items first**; **branch development mode** (feature branches → master → releases); **delivery by feature**.

**⭐ DevOps pipeline panorama (p. 42)**

| Stage | Service | Essence |
|---|---|---|
| Plan / Design | **Project management** | Multi-project, **agile iterations** |
| Develop | **Code hosting** | **Git** hosting |
| | **Code check** | **Static** analysis and **security check** (many languages) |
| Test | **CloudTest** | Test management, **API test**, **performance test** |
| Compile | **Build** | **Parallel** builds in the cloud, many languages |
| Package | **SWR** | Container images |
| Deploy | **Deploy** | **One-click**, script and container deployment |
| Run | **CCE** | Enterprise containers |

**Cloud native gray release (p. 43):** rollout in rings **Ring 0 → Ring 4** (gray environment → gradually to everyone).

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Compared with the waterfall model, what are the advantages of agile development?**
>
> A. Timely response to changes
> B. Short period
> C. Timely feedback
> D. Customers engagement
>
> <details><summary>Answer</summary>
>
> **ABCD**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service runs containers without creating or managing server clusters and is billed by second?**
>
> A. CCE  B. CCI  C. SWR  D. ECS
>
> <details><summary>Answer</summary>
>
> **B — CCI** (serverless containers).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What is the maximum number of nodes in a single CCE cluster?**
>
> A. 1,000  B. 5,000  C. 10,000  D. Unlimited
>
> <details><summary>Answer</summary>
>
> **C — 10,000**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which of the following is a FaaS service on Huawei Cloud?**
>
> A. CCE  B. FunctionGraph  C. SWR  D. RFS
>
> <details><summary>Answer</summary>
>
> **B — FunctionGraph**.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which are characteristics of microservices?**
>
> A. Small, single responsibility  B. Run in their own processes  C. Communicate via ESB with centralized governance  D. Independently deployable
>
> <details><summary>Answer</summary>
>
> **ABD**. An ESB and centralized governance are features of **SOA**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) In the Agile Manifesto, which is valued more?**
>
> A. Following a plan  B. Comprehensive documentation  C. Customer collaboration  D. Processes and tools
>
> <details><summary>Answer</summary>
>
> **C**. (Also individuals & interactions, working software, responding to change.)
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which open source project from Huawei is a batch scheduling engine?**
>
> A. KubeEdge  B. Karmada  C. Volcano  D. Istio
>
> <details><summary>Answer</summary>
>
> **C — Volcano**. KubeEdge — edge, Karmada — multi-cloud.
>
> </details>

> [!IMPORTANT]
> **(True/False) Microservices must be deployed using containers.**
>
>
> <details><summary>Answer</summary>
>
> **False** — containers are convenient but not mandatory.
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - **CCE**: orchestration, **Kubernetes + Docker**, networks in a **VPC**, **master HA** automatically, **kubectl**; **up to 10,000 nodes**; **Volcano +30%**; overlay **+30% vs Flannel**, underlay **≤ 5%** loss; Kunpeng, **GPU/Ascend**, VM + BMS; hardened runtime, image scanning
> - **CCI**: **serverless containers**, **per-second** billing, starts in seconds, built-in scheduler, integration with **SWR**; kubectl / K8s API
> - **SWR**: **Docker image** registry, push/pull via **console, Docker API, Docker CLI**; with CCE/CCI or standalone
> - Open source: **Volcano** (batch), **KubeEdge** (edge), **Karmada** (multi-cloud)
> - **Serverless**: the platform manages everything, billing **only for execution**; **BaaS** (API services) + **FaaS** (event-driven functions)
> - **FunctionGraph**: multi-version, **free quota**, workflow orchestration; **Node.js, Python, Java, Go, C#, PHP**; code inline / **ZIP / JAR / OBS** / container image; triggers — **API or events**; logs **LTS**, monitoring **AOM**; billing — **number of requests × duration**; savings **up to 90%**
> - Architectures: **Monolithic** (tightly coupled, **MVC**) → **SOA** (loosely coupled, **ESB**, teams of 100–200, TTM months) → **Microservice** (decoupled, **two-pizza**, TTM days/weeks, CI/CD)
> - Microservices (Lewis & Fowler): **Small, Independent, Light, Loose** — **all four**; pros — simplicity, fast startup, deploy only what changed, **any tech stack**
> - **Waterfall**: sequential, **plan-driven**, **requirements** are fixed; cons — late feedback, customer not involved, expensive, rigid
> - **Agile**: **value-driven**, **resources and time** are fixed, **features** are estimated; the manifesto's 4 values; **Scrum 54%**
> - **DevOps** = Dev + Ops: culture + **automation**; lifecycle Plan → Code → Build → Test → Release → Deploy → Monitor; **CI/CD**
> - **CodeArts** — **one-stop DevSecOps**: project mgmt → code hosting (Git) → code check → **CloudTest** → build → **SWR** → deploy → **CCE**
> - **Gray release** — rings **Ring 0–4**

## Acronyms
**CCE** Cloud Container Engine · **CCI** Cloud Container Instance · **SWR** SoftWare Repository for Container · **ASM** Application Service Mesh · **AOM** Application Operations Management · **RFS** Resource Formation Service · **HCS** Huawei Cloud Stack · **HPA** Horizontal Pod Autoscaler · **BaaS** Backend-as-a-Service · **FaaS** Function-as-a-Service · **AIGC** AI-Generated Content · **SOA** Service-Oriented Architecture · **ESB** Enterprise Service Bus · **MVC** Model-View-Controller · **TTM** Time to Market · **SME** Small and Medium-sized Enterprise · **REST** Representational State Transfer · **CI/CD** Continuous Integration / Continuous Delivery · **DevOps** Development + Operations · **DevSecOps** Development, Security, Operations · **XP** Extreme Programming · **DSDM** Dynamic Systems Development Method · **FDD** Feature-Driven Development · **RAD** Rapid Application Development · **BMS** Bare Metal Server · **VM** Virtual Machine · **LTS** Log Tank Service · **SMN** Simple Message Notification
