---
tags: [huawei, cloud, exam, chapter-2, architecture, ha, evolution]
source: "2. Typical Service Implementation Solutions on the Cloud.pdf"
---

# Chapter 2 — Typical Service Implementation Solutions on the Cloud

> [!NOTE]
> **Source**
>
> [2. Typical Service Implementation Solutions on the Cloud.pdf](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf>) (38 pages)
> Page numbers refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Explain **common application architectures**: 3-layer, 4-layer, MVC, microservices
> 2. Know the **basic infrastructure services** of Huawei Cloud (ECS, VPC, Security Group, Subnet, Network ACL, EIP, RDS, OBS, CTS, CES, IAM)
> 3. Know the **12 steps of HA architecture evolution** and which Huawei Cloud service covers each step

> [!TIP]
> **Key idea of the chapter**
>
> An **application instance** is the **minimum unit** for deploying and migrating a service to the cloud. The architecture evolves gradually: from a single server to microservices, and each step solves the problem of the previous one.

## Contents
1. [1. Typical Service System Construction on the Cloud](#1-typical-service-system-construction-on-the-cloud) — pp. 5–13
   - [1.1 Application and Application Instance](#11-application-and-application-instance)
   - [1.2 Application Layering](#12-application-layering)
   - [1.3 Example: an online store in the cloud](#13-example-an-online-store-in-the-cloud)
   - [1.4 List of basic services](#14-list-of-basic-services)
2. [2. Discussion on Cloud-based HA Architecture Design](#2-discussion-on-cloud-based-ha-architecture-design) — pp. 15–34
   - [2.1 Problems of the basic architecture](#21-problems-of-the-basic-architecture)
   - [2.2 ⭐ 12 steps of architecture evolution](#22--12-steps-of-architecture-evolution)
   - [2.3 Step-by-step details](#23-step-by-step-details)
3. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Typical Service System Construction on the Cloud

### 1.1 Application and Application Instance
###### [Pages 5–6](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=5>)

#### Definitions (p. 5)
| Concept | Definition |
|---|---|
| **Application** | A logical set of **one or more independent and complete functions** that are closely related to each other and have specific business characteristics. **Application services** expose capabilities to external systems through **reusable APIs** |
| **Business** | The way in which the **value of business capabilities** is presented. **Business services** — goods/services provided by an organization through **explicit APIs** and explicitly governed by it |

Hierarchy (capability framework): **Business domain → Business sub-domain → Business capability → Business service** ↔ **Application domain/group → Application → Application system module → Application service**; data: **Conceptual → Logical → Physical model**.

#### Application vs Application Instance (p. 6) ⭐
> [!IMPORTANT]
> **Application**
>
> The **smallest software unit** that can **independently complete a service process** for a customer. Two elements are mandatory:
> - **Only one vendor** — a single supplier, responsible for **any code changes**
> - **Only one owner** — a single owner on the customer side, responsible for the **lifecycle** (upgrade, update, replacement, elimination), decides **when to perform the cutover** and **accepts** the application
>
> Application = a set of software systems with a unique vendor and owner, **independent of the runtime environment**.

> [!IMPORTANT]
> **Application Instance**
>
> An **independent runtime environment** of an application. It has **environment attributes**: account and password, access address, environment variables.

| Fact | Value |
|---|---|
| Application : instance ratio | **1 : N** |
| Minimum unit of cloud migration | **Application instance** |

---

### 1.2 Application Layering
###### [Pages 7–10](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=7>)

#### Three-layer architecture (3-layer) (p. 7)
Top to bottom:

| Layer | Other names | What it does |
|---|---|---|
| **UIL** — User Interface Layer | **Web layer** | User interface |
| **BLL** — Business Logic Layer | **Domain / Service layer** | Processes the service (business) logic |
| **DAL** — Data Access Layer | **DAO** (Data Access Object) pattern | Works directly with the DB: add, delete, modify, update, query |

#### Four-layer architecture (4-layer) (p. 8)
Problem with 3-layer: **simple to implement, but the BLL becomes "bloated"** — all logic piles up there. Solution — add a **Manager layer** (general processing layer).

| Layer | Functions |
|---|---|
| **Web** (request processing) | Access control forwarding, **basic parameter validation**, handling non-reusable services |
| **Service** | Specific business logic |
| **Manager** ⭐ (general processing) | 1) **Pre-processing of results** and exception translation from **third-party platforms**; 2) **common capabilities** for the Service layer: **cache**, **middleware**; 3) works with DAO, **combining and reusing multiple DAOs** |
| **DAO** (persistence) | Data exchange with **MySQL, Oracle, HBase** |

#### MVC — Model-View-Controller (p. 9)
Splits an application into 3 logical components; business logic is gathered in one place → the UI can be changed **without rewriting the logic**.

| Component | Role |
|---|---|
| **View** | **GUI**, displays Model data, receives user requests |
| **Model** | **Data and business logic**: changes state, saves/deletes/queries data (DB access) |
| **Controller** | **Receives the request** → passes it to the Model → **selects the View** and hands it the Model data |

Flow: User → **Controller** → **Model** → Controller → **View** → User

#### Microservice architecture (p. 10)
- The application is split into a group of **small services (microservices)** that together deliver business capabilities
- Each microservice is **designed, developed, and tested by an independent team**; **deployed separately**
- Each has **its own function** and **its own data persistence layer** (e.g. Payment, User information, Recommendation, Product catalogs)

> [!TIP]
> **How to remember the evolution**
>
> **3-layer** (simple, but bloats) → **4-layer** (+Manager for common things) → **MVC** (separate UI from logic) → **Microservices** (independent services, teams, and deployment)

---

### 1.3 Example: an online store in the cloud
###### [Pages 11–12](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=12>)

A typical 3-layer architecture in region **cn-east-3**:

| Zone | Components |
|---|---|
| Users | → **CDN** (static content from **OBS**) → **ELB** |
| **Service VPC** | **Front-end subnet** (web server) → **Application subnet** (application server, order management) → **Data subnet** (database) |
| **O&M VPC** | **O&M subnet** with a **Jump server** (bastion); access from the customer's **IDC / office** via **VPN** |
| Management services | **CTS** (audit), **Cloud Eye** (monitoring), **IAM** (permissions) |

---

### 1.4 List of basic services
###### [Page 13](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=13>) ⭐

| Service | Essence (for the exam) |
|---|---|
| **ECS** | Basic compute component: **vCPU, memory, OS, EVS disks**; used like a regular computer/physical server |
| **VPC** | A **logically isolated** private virtual network for servers, containers, DBs. You configure subnets, security groups, network ACLs, EIPs, and bandwidth. Connection to an on-prem data center — **Direct Connect** or **VPN** |
| **Security Group** | A set of **access control rules** for resources with **the same security requirements** and **mutual trust**; rules apply to **all resources in the group** (**instance** level) |
| **Subnet** | A unique **CIDR block** within a VPC; **all VPC resources must be in subnets** |
| **Network ACL** | An **optional** layer of protection for **subnets**; controls traffic **into/out of the subnet** |
| **EIP** | An independent **public IP + bandwidth**. Without an EIP (private IP only), a resource **cannot reach the Internet directly**. Bound to **ECS, BMS, virtual IP, load balancer, NAT gateway** |
| **RDS** | Cloud **relational DB**: reliable, scalable, easy to manage, ready to use out of the box |
| **OBS** | Object storage for **massive data**: unlimited, secure, reliable, cheap |
| **CTS** | **Records operations** on the account's cloud resources → **security analysis, change tracking, compliance auditing, troubleshooting** |
| **CES (Cloud Eye)** | **Multi-dimensional monitoring** (ECS, bandwidth…): metrics, **alarm rules**, anomaly detection |
| **IAM** | **Access permission management** for cloud services and resources |

> [!WARNING]
> **Security Group vs Network ACL**
>
> | | Security Group | Network ACL |
> |---|---|---|
> | Level | **Instance** (ECS, container, DB) | **Subnet** |
> | Mandatory? | Yes, a resource is always in an SG | **Optional** |

> [!WARNING]
> **CTS vs Cloud Eye**
>
> **CTS** = **who did what** (operation audit) · **Cloud Eye (CES)** = **how resources are performing** (metrics and alarms)

---

## 2. Discussion on Cloud-based HA Architecture Design

### 2.1 Problems of the basic architecture
###### [Pages 15–16](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=15>)
The architecture from section 1.3 implements the site's **basic functions** but has many problems. They are analyzed using the **5 principles**: **Security · Reliability · Performance · Cost-effectiveness · Maintainability** (see [Chapter 1](<../Chapters RU/Chapter 1.md#42--the-five-design-principles>)).

---

### 2.2 ⭐ 12 steps of architecture evolution
###### [Page 17](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=17>)

> [!NOTE]
> **Important**
>
> The 12 steps **do not have to be performed in order**, and **not every step is mandatory** — apply them **flexibly, as needed**.

| # | Step | Huawei Cloud services | Solves | New problem |
|---|---|---|---|---|
| 1 | **Single-node deployment** | ECS | Starting point: everything on one machine | Resource contention between app and DB |
| 2 | **Separation of applications and data** | ECS + ECS (self-managed DB) **or ECS + RDS** | Load + DR | Single app server, **SPOF** |
| 3a | **App cluster: primary/standby** | ECS + RDS (+ **keepalived**, **virtual IP**) | Removes SPOF | **No load balancing**, capacity of a single server |
| 3b | **App cluster: load balancing** | ECS + RDS + **ELB (L7)** | Availability and scalability | **Sessions**; DB load |
| 4 | **Isolating read & write databases** | ECS + **RDS (primary/standby)** + ELB | Reads go to the standby | The application must choose the data source itself |
| 5 | **Reducing DB read pressure with cache** | … + **DCS** | Hot data served from cache | **Inefficient fuzzy search** |
| 6 | **Improving read efficiency with a search engine** | … + **Elasticsearch (ES)** | Fast and accurate search | High **write load** |
| 7 | **Database sharding** (vertical / horizontal) | … + **DDM** | Data volume bottleneck | Consistency, cross-DB joins, SQL routing; **distant users — high latency** |
| 8 | **Introducing NoSQL** | **MRS** (big data) + **DWS** + **DDS** | Reports, full-text, flexible structures | Many components, hard to update |
| 9 | **Async decoupling with message middleware** | **DMS** | Coupling between subsystems | — |
| 10 | **Nearby access & content decoupling (CDN)** | **CDN** | Static content closer to the user | Refreshing the static content cache |
| 11 | **Multi-site & multi-active DR** | ELB (L4+L7) + **CBR** + RDS (P/S); 3rd-party: **intelligent DNS, GSLB** | Single-site load, availability | Search/analytics requirements grow |
| 12 | **Microservice** | **FusionStage**, **CCE / CCI** + **SWR**, **ASM** (service mesh) | Iteration speed, CD | Complexity of a distributed system |

> [!TIP]
> **How to remember the order**
>
> **Single server → split app/DB → app cluster → split read/write → cache → search → sharding → NoSQL → queue → CDN → multi-site → microservices**
> Logic: each step removes the "bottleneck" that was the "drawback" of the previous one.

---

### 2.3 Step-by-step details

#### Step 1: Single-Node Deployment
###### [Page 18](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=18>)
- All software on **one computer**: JVM container (**Tomcat, Jetty, JBoss**), frameworks (JSP/Servlet, Maven + Spring + Struts + Hibernate / Spring MVC + MyBatis), DBMS (**MySQL, SQL Server, Oracle**) via **JDBC**
- Service: **ECS**
- ❌ **Resource contention** between the application and the DB; a single node can't handle the load

#### Step 2: Separation of Applications and Data
###### [Page 19](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=19>)
- **DB server separate from the web server** → **load capacity** and **DR** improve
- Services: **ECS + ECS (self-managed DB)** or **ECS + RDS**
- ❌ A single app server can't cope with traffic growth; **SPOF**

#### Step 3: Application Server Clusters
###### [Pages 20–21](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=20>)
| | **Primary/Standby** (p. 20) | **Load Balancing** (p. 21) |
|---|---|---|
| How | ≥ 2 app servers, shared DB; failover via **keepalived**; both bound to one **virtual IP** | ≥ 2 app servers, shared DB; **ELB** distributes traffic using an algorithm |
| Services | ECS + RDS | ECS + RDS + **ELB (Layer 7)** |
| ✅ | Removes SPOF | **Greatly improves availability and scalability** |
| ❌ | **No load balancing** — only one works at a time; limited to one server's capacity | **Sessions** must be handled (cookie carrying sessions); **DB load is still high** |

#### Step 4: Isolating Read & Write Databases
###### [Page 22](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=22>)
- You can't simply split the DB into two parts → **data becomes inconsistent**
- Solution: **read/write isolation** + **primary/standby replication**: **writes → primary**, **reads → standby** (synchronized)
- Services: ECS + **RDS (primary/standby)** + ELB
- ✅ Reduces load on the primary
- ❌ **The application must choose the data source itself** among several standbys

#### Step 5: Reducing the Database Read Pressure with Cache
###### [Page 23](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=23>)
- **80/20 rule**: a small portion of **rarely changed but frequently read** data → cache
- **Local cache** — fast, but **no shared access and no HA**; **cache cluster** — **HA, shared, large capacity**
- Services: ECS + RDS (P/S) + ELB + **DCS** (Distributed Cache Service, Redis)
- ✅ Hot data from DCS → fewer DB reads → better UX
- ❌ **Inefficient fuzzy keyword search**

#### Step 6: Improving Read Efficiency Through a Search Engine
###### [Page 24](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=24>)
- Searching products by name via **SQL `LIKE`** — **expensive and inaccurate**
- Solution: the search engine's **inverted index**
- Services: … + **Elasticsearch (ES)**
- ✅ Search speed and accuracy
- ❌ **High write load** on the DB

#### Step 7: Database Sharding
###### [Pages 25–27](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=25>)
Services: ECS + RDS (P/S) + ELB + DCS + ES + **DDM** (Distributed Database Middleware)

| | **Vertical partitioning** | **Horizontal partitioning** |
|---|---|---|
| How | Split data **by function**: transactions, products, users → **different DBs** | When data/update volume reaches **the limit of a single DB/table** → **one table** is split across **2+ DBs** (without creating separate tables) |
| ✅ | No need to store everything in one DB; per-service optimization | Great for **rapidly growing write volume** |
| Problems | **Consistency and synchronization** between DBs; **cross-service transactions** and **cross-DB joins** | **SQL routing** (where is the data?); **primary keys** (auto-increment no longer works); **pagination** |

Overall architecture (p. 27): **vertical partitioning of write DBs** + **horizontal partitioning of read DBs**.
❌ All users go to the **central site** → **high latency** for remote users.

#### Step 8: Introducing the NoSQL Database
###### [Page 28](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=28>)
- Problems with relational DBs: report generation fails on big data, complex queries slow down everything else; **not suitable for full-text** and **variable data structures**
- Solutions by scenario:
  - **MRS HDFS** — storing huge numbers of files
  - **MRS HBase**, **Redis** — key-value
  - **OLAP** — multi-dimensional analysis
  - NoSQL: **HBase, MongoDB, Neo4j**; search: **Lucene, Elasticsearch, Solr**
- Services: **MRS** (MapReduce Service) + **DWS** (Data Warehouse Service) + **DDS** (Document Database Service)
- ✅ Ecosystem compatibility, security, convenience, HA
- ❌ More components → **updates and iterations are harder** (too much code in each application)

#### Step 9: Asynchronous Decoupling with Message-oriented Middleware
###### [Page 29](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=29>)
- Problem: subsystems are **complex and tightly coupled** → hard to develop and maintain
- **DMS** (Distributed Message Service) — fully managed message queue; **HTTP API, TCP SDK, Kafka SDK**
- 3 scenarios:
  1. **Asynchronous decoupling**
  2. **Parallel and scheduled processing**
  3. **Multi-system integration** (with third-party applications)
- The system is divided into centers: **Product center, User center, Transaction center**, connected via message middleware

#### Step 10: Nearby Access and Content Decoupling (CDN)
###### [Page 30](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=30>)
- **Dynamic/static content decoupling**: static content is separated from the backend; cached on the **CDN** at providers → the user gets it from the **nearest node**
- How CDN works (8 steps):
  1. The user opens `www.example.com` → request to **Local DNS**
  2. Local DNS → **Authoritative DNS**
  3. Authoritative DNS returns a **CNAME** (`www.example.com.c.cdnhwc1.com`)
  4. Request to the **CDN DNS**
  5. CDN selects the **optimal PoP** (e.g. Beijing, IP = A)
  6. IP A is returned
  7. `GET` to the PoP
  8. The PoP returns the resource (on a miss — **central PoP (level-2 cache)** → **origin server**)
- ✅ The backend becomes service-oriented — **serves only APIs**; the frontend can use the best technologies
- ❌ **Refreshing the static content cache**, cost of front/back updates

#### Step 11: Multi-site and Multi-active for Improved DR
###### [Page 31](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=31>)
- A single site can't handle heavy load → **DR site**, **active-active** improves concurrency and availability
- Example: on-prem production DC (80% of traffic) + Huawei Cloud (20%), connected via a **private line**; **DRS** — real-time DB DR; **Auto Scaling** of web/app servers
- Services: **ELB (L4 and L7)** + **CBR** + **RDS (P/S)**; third-party: **intelligent DNS, GSLB**, application-level DR
- ✅ Less load on a single site, higher availability
- ❌ Search and analytics requirements grow — a single relational DB is not enough

#### Step 12: Microservice
###### [Pages 32–34](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=32>)
| Part | Essence | Huawei Cloud service |
|---|---|---|
| **Architecture** (p. 32) | Services → components, quickly assembled into a system, deployed independently. Distribution problems: **registration & discovery, unified access & permissions, LB, configuration, circuit breaker, monitoring**. Answer: **registration/discovery, gateway, LB, tracing, centralized configuration, circuit breaker** components | **FusionStage** |
| **Containerization** (p. 33) | An automated deployment tool is needed → **containers (Docker)**: an image with the OS and application → run on a host; deployment scale ×10, ×100, ×1000 | **CCE, CCI**, images in **SWR** |
| **Service Mesh** (p. 34) | Libraries (**Hystrix, Eureka**) are **intrusive** — the developer has to think about network functions. A **service mesh** is an infrastructure layer: **sidecar proxies** take over discovery, LB, circuit breaking, timeouts; **transparent** to services | **ASM** (based on **Istio**) — solves the problems of **ServiceComb** (SDK-based) |

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Which of the following statements about Huawei Cloud infrastructure service features are **false**?**
>
> A. A VPC is a logically isolated network. By default, VPCs can interconnect with each other, and subnets in a VPC are isolated from each other.
> B. SFS provides file storage services on the cloud and has good cross-region read and write performance.
> C. RDS is a one-stop data service provided by Huawei Cloud and has good cross-AZ HA capabilities.
> D. IAM is a permissions management service provided by Huawei Cloud to authorize cross-account access.
>
> <details><summary>Answer</summary>
>
> **AB**.
> A — the opposite: **VPCs are isolated from each other by default**, while **subnets within one VPC are connected by default**.
> B — SFS works **within a region** (within a VPC); there is no good cross-region performance.
> C — correct: RDS primary/standby can be deployed **across different AZs**.
> D — correct: IAM manages permissions, and through an **agency (delegation)** grants access to other accounts.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What is the minimum unit for migrating an application to the cloud?**
>
> A. Application  B. Application instance  C. Business service  D. Application group
>
> <details><summary>Answer</summary>
>
> **B — application instance** (application : instance = 1 : N).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which layer is added in the four-layer architecture compared with the three-layer architecture?**
>
> A. Web  B. Service  C. Manager  D. DAO
>
> <details><summary>Answer</summary>
>
> **C — Manager** (general processing layer: cache, middleware, combining DAOs, handling third-party platform responses).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Product search via SQL LIKE is slow and inaccurate. Which step of the architecture evolution solves this?**
>
> A. Cache (DCS)  B. Search engine (Elasticsearch)  C. Database sharding (DDM)  D. CDN
>
> <details><summary>Answer</summary>
>
> **B** — the search engine's inverted index.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which are problems of horizontal database partitioning?**
>
> A. SQL routing  B. Auto-increment primary keys cannot be used directly  C. Pagination queries become harder  D. Session data must be shared
>
> <details><summary>Answer</summary>
>
> **ABC**. D is a problem of step 3 (load balancing).
>
> </details>

> [!NOTE]
> The first question is from slide 35; the rest were written for self-testing based on the chapter material.

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - **Application** = 1 vendor + 1 owner, no runtime environment · **Application instance** = environment (account/password, address, env vars) · **1 : N** · **instance = minimum unit of migration**
> - **3-layer**: UIL (Web) → BLL (Service/Domain) → DAL (DAO) · drawback: **BLL bloats**
> - **4-layer**: Web → Service → **Manager** → DAO (MySQL, Oracle, HBase)
> - **MVC**: Controller receives the request → Model (data, logic) → View (GUI)
> - **Microservices**: independent teams, separate deployment, own persistence
> - **Security Group** — instance; **Network ACL** — subnet, optional; **Subnet** — CIDR, all VPC resources are in subnets
> - **EIP** → ECS, BMS, virtual IP, LB, NAT GW · VPC ↔ on-prem: **Direct Connect / VPN**
> - **CTS** — operation audit · **Cloud Eye** — monitoring and alarms · **IAM** — permissions
> - **12 steps**: single node → app/data split → cluster (**keepalived + VIP** or **ELB L7**) → read/write split (**RDS P/S**) → cache (**DCS**, 80/20) → search (**ES**, inverted index) → sharding (**DDM**, vertical/horizontal) → NoSQL (**MRS, DWS, DDS**) → MQ (**DMS**: HTTP / TCP / Kafka SDK) → **CDN** (CNAME, nearest PoP) → multi-site (**ELB L4+L7, CBR, RDS**, GSLB, DRS) → microservices (**FusionStage, CCE/CCI + SWR, ASM/Istio**)
> - The steps are **not necessarily in order** and **not all are mandatory**
> - Vertical = **by function** into different DBs; Horizontal = **one table** across several DBs (SQL routing, PK, pagination)
> - Service mesh = **sidecar**, non-intrusive, unlike Hystrix/Eureka
> - VPCs are **isolated** from each other by default; subnets in one VPC are **connected**

## Acronyms
**ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **VPC** Virtual Private Cloud · **ACL** Access Control List · **CIDR** Classless Inter-Domain Routing · **EIP** Elastic IP · **RDS** Relational Database Service · **OBS** Object Storage Service · **CTS** Cloud Trace Service · **CES** Cloud Eye Service · **IAM** Identity and Access Management · **ELB** Elastic Load Balance · **VPN** Virtual Private Network · **CDN** Content Delivery Network · **PoP** Point of Presence · **DCS** Distributed Cache Service · **ES** Elasticsearch · **DDM** Distributed Database Middleware · **MRS** MapReduce Service · **DWS** Data Warehouse Service · **DDS** Document Database Service · **DMS** Distributed Message Service · **CBR** Cloud Backup and Recovery · **DRS** Data Replication Service · **GSLB** Global Server Load Balancing · **SLB** Server Load Balancing · **CCE** Cloud Container Engine · **CCI** Cloud Container Instance · **SWR** SoftWare Repository for Container · **ASM** Application Service Mesh · **SPOF** Single Point of Failure · **UIL** User Interface Layer · **BLL** Business Logic Layer · **DAL** Data Access Layer · **DAO** Data Access Object · **MVC** Model-View-Controller · **OLAP** Online Analytical Processing · **HDFS** Hadoop Distributed File System · **JDBC** Java Database Connectivity
