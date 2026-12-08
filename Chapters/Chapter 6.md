---
tags: [huawei, cloud, exam, chapter-6, database, rds, gaussdb, geminidb, dds, ddm, drs, dcs, cache]
source: "6. Cloud Database Solution Design.pdf"
---

# Chapter 6 — Cloud Database Solution Design

> [!NOTE]
> **Source**
>
> [6. Cloud Database Solution Design.pdf](<../Presentations/6. Cloud Database Solution Design.pdf>) (82 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Know Huawei Cloud's database services: **RDS, GaussDB, DDS, GeminiDB, DDM, DRS, UGO, DCS**
> 2. Choose **SQL vs NoSQL** and the scaling method (**scale up / out, read replicas, sharding**)
> 3. Design **caching** (CDN, Redis, write-through / lazy loading)
> 4. Apply the **5 design principles** to databases (see [Chapter 1](<../Chapters RU/Chapter 1.md#42--the-five-design-principles>))

## Contents
1. [1. Database Overview](#1-database-overview) — pp. 5–10
2. [2. Typical Database Services of Huawei Cloud](#2-typical-database-services-of-huawei-cloud) — pp. 12–49
   - [2.1 Huawei Cloud database portfolio](#21-huawei-cloud-database-portfolio)
   - [2.2 RDS and GaussDB](#22-rds-and-gaussdb)
   - [2.3 HA architecture, backups, read replicas](#23-ha-architecture-backups-read-replicas)
   - [2.4 NoSQL — DDS](#24-nosql--dds)
   - [2.5 GeminiDB](#25-geminidb)
   - [2.6 Database scaling — Scale up vs Scale out](#26-database-scaling--scale-up-vs-scale-out)
   - [2.7 DDM — Distributed Database Middleware](#27-ddm--distributed-database-middleware)
   - [2.8 DRS and UGO — migration and replication](#28-drs-and-ugo--migration-and-replication)
3. [3. Data Caching](#3-data-caching) — pp. 51–68
4. [4. Database Solution Design Principles](#4-database-solution-design-principles) — pp. 70–76
5. [5. Database Solution Design Cases](#5-database-solution-design-cases) — p. 78
6. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Database Overview
###### [Pages 5–10](<../Presentations/6. Cloud Database Solution Design.pdf#page=5>)

### 1.1 Customer requirements and engine selection (pp. 5–8)
> [!NOTE]
> **Case**
>
> "We need a user management system (a DB for **user information**) + collection of **operational data from smart devices**: **a huge number of records**, but **each one is small**. **Server HA is not important**, but **DB reliability is mandatory**."
>
> Analysis: users are **structured** data → a **relational** DB (MySQL/PostgreSQL → **RDS**). Device data (many small, semi-structured records) → **NoSQL** (MongoDB/Cassandra → **DDS / GeminiDB**). Reliability — backups in **OBS**.

Engines: **Redis, MongoDB, Cassandra** (NoSQL) · **MySQL, PostgreSQL, SQL Server** (SQL).

**Data types (p. 8):**
| Type | Example | Where to store |
|---|---|---|
| **Unstructured** | Documents, packages, audio/video | **OBS** (or EVS) |
| **Fully structured** | Table (Title, Published, Author) | **Relational DB** (MySQL, PostgreSQL, SQL Server) |
| **Semi-structured** | JSON `{Year: 2018, Author: {...}}` | **NoSQL** (MongoDB, Cassandra, Redis) |

### 1.2 ⭐ SQL vs NoSQL (p. 9)

| Parameter | **Relational (SQL)** | **Non-relational (NoSQL)** |
|---|---|---|
| Engines | **MySQL, SQL Server** | **MongoDB, Redis** |
| Structure | **Structured tables** | **Semi-structured** datasets |
| Storage | Checks **data integrity** (by the engine), but **limited performance** | Focuses only on **reads/writes**, integrity is barely checked — it's ensured by the **application** |
| Scaling | **Vertical**; horizontal: **primary + read replicas** | **Vertical**; horizontal: **cluster + read replicas** |
| Consistency | **Strong** | Depends on settings: **strong or eventual** |
| Transactions | **Well** supported | **Not supported** |

### 1.3 Evolution of database deployment (p. 10)
Levels of responsibility (bottom to top): buildings → power/cooling → hardware maintenance → **OS** → software → patches and configuration → **engine management** → **HA** → **backup & restore** → DB development → DB optimization.

| Model | Who does what |
|---|---|
| **Traditional DC** | The customer does **everything** |
| **Cloud server** (DB on ECS) | The cloud takes **infrastructure and hardware**; OS, engine, HA, backups — the customer |
| **Cloud-native** (RDS, etc.) | The cloud takes everything up to and including **backup & restore**; the customer keeps **DB development and optimization** |

---

## 2. Typical Database Services of Huawei Cloud

### 2.1 Huawei Cloud database portfolio
###### [Page 12](<../Presentations/6. Cloud Database Solution Design.pdf#page=12>)

| Category | Services |
|---|---|
| **Relational** (traditional workloads) | **RDS** (for MySQL, for PostgreSQL, SQL Server, MariaDB), **GaussDB**, **GaussDB(for MySQL)**, **GaussDB(DWS)** — Data Warehouse Service |
| **NoSQL** (fast-growing workloads) | **DDS** — Document Database Service; **GeminiDB** (Mongo / Cassandra / Influx / Redis API) |
| **Ecosystem tools** | **DRS** — Data Replication Service; **UGO** — Database and Application Migration; **DDM** — Distributed Database Middleware; **DAS** — Data Admin Service; **DBSS** — Database Security Service |

---

### 2.2 RDS and GaussDB
###### [Pages 13–14](<../Presentations/6. Cloud Database Solution Design.pdf#page=13>)

> [!IMPORTANT]
> **RDS — Relational Database Service**
>
> - A **cloud-based online relational** database service
> - Engines: **MySQL, PostgreSQL, SQL Server, MariaDB**
> - Modes: **single** or **primary/standby**; instance creation **in minutes**
> - Provides: **HA, DR, backup & restore, elastic scaling, performance monitoring** → lower O&M complexity and cost

> [!IMPORTANT]
> **GaussDB**
>
> - Huawei's **enterprise-grade distributed relational** DB based on the **openGauss** ecosystem
> - **HTAP** (hybrid transactional/analytical processing)
> - **Strong consistency** for distributed transactions
> - **Intra-city cross-AZ** deployment **with no data loss**
> - Up to **4 PB** of storage, **> 1000 compute nodes** per instance
> - HA, reliability, security, scalability; fast deployment, backup, monitoring, alarms

---

### 2.3 HA architecture, backups, read replicas
###### [Pages 15–19](<../Presentations/6. Cloud Database Solution Design.pdf#page=15>)

#### Simple architecture (p. 15)
**ELB → App Servers → RDS (Primary)**, backups in **OBS**.
- RDS is a **DB resource manager**; applications work with the DB **as before**
- The engine and version are chosen **at creation**
- ❗ Problem: **service availability** (single point of failure)

#### High Availability (pp. 16–17)
| Option | Description |
|---|---|
| **Primary/standby in one AZ** | Failover within the AZ |
| **Primary/standby across AZs** ⭐ | Primary in AZ 1, standby in AZ 2 — protection against AZ failure |

- Switchover **within seconds** (depends on the engine)
- Primary/standby allows you to **avoid downtime during maintenance**
- If the primary fails → the load **smoothly** moves to the standby

#### Backups (p. 18)
1. **Automatic binlog backup** and **manual** backup
2. **Binlog** allows restoring to a **specific point in time** (PITR)
3. Backups are stored in **OBS** and can also be restored to the customer's **on-premises data center**

#### Read Replicas (pp. 19, 36)
- Added/removed **as needed**
- Usually **5–10 read replicas** per instance (depends on the engine)
- Replication **across AZs** within a region
- Offload **read** traffic from the primary

> [!IMPORTANT]
> **Discussion (p. 20): what if there are many **concurrent writes**?**
>
> Read replicas only help with reads. For writes → **sharding (DDM)**, **NoSQL**, **cache (DCS / GeminiDB Redis)**.

---

### 2.4 NoSQL — DDS
###### [Pages 22–25](<../Presentations/6. Cloud Database Solution Design.pdf#page=22>)

**NoSQL characteristics (p. 22):**
1. Each record is a **structured document**
2. Data is looked up **by key**, not via complex queries
3. **No logical relationships** between records in a collection

> [!IMPORTANT]
> **DDS — Document Database Service**
>
> - **100% MongoDB compatible**
> - Various instance types, flexible scaling
> - Visual management, multi-layer security, rich O&M tools

#### ⭐ DDS instance types (p. 24)
| Type | Used for |
|---|---|
| **Cluster** | When **both HA and scalability** are needed |
| **Replica set** | **Small and medium** applications that need **HA** |
| **Single node** | **Cheaper**, for **non-core** data |

#### DDS in Internet scenarios (p. 25)
- **High-performance asynchronous** writes; sometimes comparable to an **in-memory** DB
- Scales with rapid data growth (e.g. **CMS**)
- **Replica set = 3 nodes**; primary and secondary serve requests, each has **its own private IP**, the driver distributes reads

---

### 2.5 GeminiDB
###### [Pages 26–30](<../Presentations/6. Cloud Database Solution Design.pdf#page=26>)

> [!IMPORTANT]
> **GeminiDB**
>
> A **distributed multi-model NoSQL** DB with **decoupled compute and storage**.
> Compatible with the APIs of: **Cassandra, MongoDB, Redis, InfluxDB**.

**Advantages (p. 26):**
- **Compatibility with NoSQL APIs**
- **Fast setup** — accessed from ECS **over the private network** → lower latency, no public network costs
- **Network security** — VPC, subnets, security groups, anti-DDoS
- **Easy O&M** — creation/deletion, backup, alarms, adding nodes in a couple of clicks

**HA (p. 27):** multiple cluster instances **share common distributed storage**; possible failures — **compute node** and **storage node**.

**Online scaling (p. 28) ⭐**
- Compute nodes are **stateless** → easy to scale
- When a node is added, the instance **splits in two**, virtual storage instances are added
- Nodes **share data files** → **data is not copied**
- The new instance builds its data via **compaction**; the old one cleans up garbage via **compaction / GC**

**GeminiDB Mongo API (pp. 29–30):** 100% MongoDB compatibility; **compute nodes are added flexibly**, **fast recovery**, storage scales smoothly; primary + standby; backups in OBS.

---

### 2.6 Database scaling — Scale up vs Scale out
###### [Pages 33–36](<../Presentations/6. Cloud Database Solution Design.pdf#page=33>)

#### 3 problems of a single-node architecture (p. 33)
| Problem | Essence |
|---|---|
| **Storage is hard to scale** | Capacity is limited by SSDs/disks; **IOPS is limited** |
| **Compute is hard to scale** | CPU, memory, network are limited to one node; operations on large tables sharply reduce performance |
| **Low reliability** | Failure = complete outage. **Primary/standby RDS solves only part of the problems** |

Single-node is only suitable for **small and medium** systems.

| | **Scale up** (vertical, p. 34) | **Scale out** (horizontal, p. 35) |
|---|---|---|
| How | More resources for one node: 4 vCPU/8 GB → 64 vCPU/512 GB → midrange | More nodes |
| ✅ | **Simple**, scales independently | Simple devices, **unlimited** scalability, **higher availability** |
| ❌ | **Quickly hits the storage limit** | Requires **coordination technologies** |

> [!IMPORTANT]
> **Question (p. 35): if the structure is complex and **database/table sharding** is needed — how do you simplify working with the DB? → **DDM****
>

---

### 2.7 DDM — Distributed Database Middleware
###### [Pages 37–44](<../Presentations/6. Cloud Database Solution Design.pdf#page=37>)

> [!IMPORTANT]
> **Definition**
>
> **DDM** — **MySQL-compatible** middleware for solving **distributed scaling** problems.
> Uses **RDS as the storage engine**; full O&M lifecycle: **automated deployment, database & table sharding, auto scaling, HA**.

**Architecture (p. 38):** applications → DDM (**route redistribution**) → **Shard 1, 2, 3** (read/write). Via the console: instance management, **shard configuration**, schemas, backup/restore, **slow SQL**, MySQL management.

**Scalability (p. 39):** DDM SQL engine = **SQL parser → SQL optimizer → SQL executor + distributed transactions**.
- **DDM nodes are stateless** → scale up/out
- **RDS instances** → scale up/out (db_00…db_07 across multiple RDS for MySQL instances)

#### ⭐ Vertical vs Horizontal sharding (pp. 40–42)

| | **Vertical sharding** | **Horizontal sharding** |
|---|---|---|
| Principle | Split **by domain/business** (orders, members → different shards) | Split **by data volume** (one table → many shards) |
| When | **Rapid growth of core workloads** | **Explosive growth**; done **after** vertical sharding |
| Pro | **No impact on business systems**; separate storage | **Impact of failures is greatly reduced** (only some shards go down) |
| Benefit | Steady service growth | Supports **explosive growth** |

**Horizontal sharding example (p. 42):**
- **Order details → by user ID** (Order table_0…_9 across shards)
- **System logs → by time range** (Log table_202001, _202002…)
- DDM offers **14 sharding functions**
- It's recommended to **preserve data aggregation** (related data in the same shard)

#### Read/Write splitting (p. 43)
- **Read replicas** offload read traffic
- If reads are still heavy after horizontal sharding → enable **read/write splitting**
- **No changes to business systems are needed**
- Writes/reads on the primary — **strong consistency**; reads from a replica — **weak consistency**
- ❗ Suitable for **time-insensitive** queries (delay of fractions of a second)
- For **read-intensive** services

**DDM architecture (p. 44):** application → DDM → **primary + standby + read replicas** (data synchronization).

> [!TIP]
> **When to use DDM?**
>
> Large data volumes and high concurrency on **MySQL**, when a single RDS can no longer cope with storage/compute/writes, and you don't want to rewrite the application.

---

### 2.8 DRS and UGO — migration and replication
###### [Pages 46–49](<../Presentations/6. Cloud Database Solution Design.pdf#page=46>)

> [!IMPORTANT]
> **DRS — Data Replication Service**
>
> Migrates DBs to the cloud **with no downtime**. Supports migration between **homogeneous, heterogeneous, distributed, and sharded** DBs. Integrates DB data → DB / DWH / big data **within seconds**.

**How it works (p. 46):** DRS instance (VM) — **data extraction** from the source DB via **JDBC** → **data replay** into the destination DB via JDBC.

| Design | Features |
|---|---|
| **Minimum permission** | **JDBC** — no need to install programs on the DBs themselves; tasks run on **dedicated VMs** (tenant data is isolated); DB access only from the **DRS instance's IP** |
| **Reliability** | **Automatic reconnection** on DB disconnect/switchover; **resumable transfer** — DRS remembers the **log position** and continues without data loss; on VM failure — switchover to a **new VM with the same IP** |

#### ⭐ Real-time migration vs Real-time synchronization (pp. 47–48)

| | **Real-time migration** | **Real-time synchronization** |
|---|---|---|
| Essence | **Moving the entire DB** from one platform to another | A **continuous flow** of key data between services |
| Features | **Full + incremental** migration → minimal downtime; **all DB objects** are migrated; source/destination comparison to pick the cutover moment | **Many-to-one, one-to-many**, dynamic adding/removing of tables, syncing tables **with different names** |
| Afterwards | Source → offline, destination → running | Both systems keep running |
| Scenarios | Moving to the cloud | **Real-time analytics, reports, DWH** |

Channels: **public network / VPN / Direct Connect / VPC**.

> [!IMPORTANT]
> **UGO — Database and Application Migration UGO (p. 49)**
>
> For **heterogeneous** migration: **schema migration** and **SQL conversion** of the application. Provides: **DB assessment, object migration, automatic syntax conversion**.
>
> Combination: **UGO** — **schema** migration (heterogeneous) → **DRS** — migration and **verification of data** (change logs in real time). Targets: **RDS, GaussDB**.

---

## 3. Data Caching
###### [Pages 51–68](<../Presentations/6. Cloud Database Solution Design.pdf#page=51>)

### 3.1 Data by "temperature" (pp. 51–52)

| Data | Examples | Service |
|---|---|---|
| **Hot** (being processed now) | Context of active customers, popular products, recent patches, just-read data | **GeminiDB Redis API** (cache) |
| **Warm** (needed soon) | All regular customers, products on sale, historical patches, data for the month | **RDS**, **GaussDB(DWS)** |
| **Cold / historical** | Inactive customers, discontinued products, obsolete patches, rarely read | **OBS**, **OBS Deep Archive** |

### 3.2 Where caching is applied (pp. 53–60)
Chain: **customer's phone → web server → app server → RDS**

| Level | What to cache | Service |
|---|---|---|
| **Mobile phone** | Data on the device | Client-side cache |
| **Content delivery** (lots of content) | Static content | **CDN** |
| **Session management** | Sessions — **session ID as the key** | **GeminiDB Mongo API** / Redis |
| **Complex queries** | DB query results | **GeminiDB Redis API** / **DCS** |

### 3.3 CDN (pp. 55–58)
- **2800+ PoPs** (points of presence) close to users
- High bandwidth → high concurrency and throughput
- Comprehensive security control

**Principle (p. 56):** the client requests from the **nearest PoP** → if it's not in the cache, the CDN **pulls the data from the origin (OBS)** → returns it to the client.

**Content sources (p. 58):**
- **Static** (jpg, mpg…) — origin: **OBS** or an on-premises data center → **long TTL**
- **Dynamic** (html, csv…) — origin: **ECS** or an on-premises data center → **short TTL**

### 3.4 Why a cache DB is needed (p. 61)
- **Faster** data access
- Shift from **calculating** data to **locating** it (data calculation → data locating)
- **Lower overhead**
- **Less need for compute**

### 3.5 DCS and GeminiDB Redis API (pp. 62–64)

> [!IMPORTANT]
> **DCS — Distributed Cache Service**
>
> An **in-memory** cache, **Redis-compatible**; online, distributed, reliable, scalable, easy to manage; for **high concurrency and fast access**.

> [!IMPORTANT]
> **GeminiDB Redis API**
>
> - **Cloud-native, distributed** architecture, **decoupled storage and compute**
> - **Fully compatible with Redis 5.0** and earlier
> - Enterprise features: **dedicated resources**, **no traffic limiting for shards**, scaling **within seconds**, a single DB simplifies the architecture

#### ⭐ GeminiDB Redis API vs Open-source Redis (p. 64)
| | **GeminiDB Redis API** | **Open-source Redis** |
|---|---|---|
| Storage | **Everything is flushed to disk**, **3 copies** in a distributed pool → **zero data loss** | Data is **in memory** of individual nodes; if a master/slave pair fails — **data loss** |
| Writes | **All compute nodes are writable** | **Half of the nodes are slaves, read-only** |
| Consistency | **Strong consistency**, no dirty reads | **Asynchronous** replication → **inconsistent** data |
| Cluster | Large clusters; takeover **within seconds**; dynamic request distribution | The **Gossip protocol** loses efficiency as the cluster grows |
| Scaling | Compute and storage separately, **without interruption** | Adding physical nodes has a **strong impact** on the service |

### 3.6 ⭐ Caching strategies (pp. 65–66)

| | **Write-Through** | **Lazy Loading** (cache-aside) |
|---|---|---|
| Write | The application writes **to the cache and the DB** | Writes **only to the DB** |
| Read | **Only from the cache** | Cache first; on a **cache miss** — from the DB, then **write to the cache** |
| ✅ | Simple logic; **fast reads**; **data is consistent** | **No reliability requirements for the cache**; **only needed** data is cached |
| ❌ | A corrupted cache is **hard to recover**; **penalty on every write**; **high cache overhead** | **Cache miss → performance penalty**; **dirty data** is possible |

### 3.7 Dirty data and inconsistency (pp. 67–68)
- Set an **appropriate TTL** → minimize dirty data
- For business logic, **some delay is acceptable**
- The application logic **tolerates dirty data** without exceptions
- Even a **TTL of 1 second** noticeably affects cost and performance

---

## 4. Database Solution Design Principles
###### [Pages 70–76](<../Presentations/6. Cloud Database Solution Design.pdf#page=70>)

Five principles: **Security · Reliability · Performance · Cost-effectiveness · Maintainability**

### 4.1 Data Security (p. 71) — 6 aspects
| # | Aspect | Measures |
|---|---|---|
| 1 | **Static data security** | Decide whether engine encryption is needed, including **transparent encryption (TDE)** |
| 2 | **Dynamic data security** | Enable **TLS** connections |
| 3 | **Network security** | Control via **VPC**; open **only the required** engine ports |
| 4 | **Access control** | ❗ **Don't store DB passwords in plaintext** → **DEW** |
| 5 | **Auditing & logging** | Store **CDN access logs in OBS** |
| 6 | **Incident response** | Conduct DB **DR drills** |

### 4.2 Reliability (pp. 72–73)
**Storage reliability:**
1. Choose **cluster** or **primary/standby** according to requirements — **cluster** is recommended for **low cost**
2. A proper **backup policy**:
   - **delete outdated** backups (savings)
   - remember **the difference between backup and replication** — continuous replication can **replicate an error** (e.g. data deletion)
3. Some engines support **cross-region replication**

**Data reliability (p. 73) ⭐**
- **Online data** (DB on **EVS** in an AZ): **9 nines**
- **Backup data** (in **OBS**): **12 nines**

### 4.3 Performance (p. 74)
1. **Monitoring** is key to tracking performance
2. DB type — **according to data characteristics**
3. Define handling of **hot and cold** data (different performance requirements)
4. **Minimize locks** in relational DBs — locks turn a parallel system into a **sequential** one
5. In NoSQL — design **keys** carefully: avoid **hot keys and hot partitions**
6. **Caching** fundamentally improves performance

### 4.4 Cost-effectiveness (p. 75)
1. Evaluate the **price and performance** of different engines
2. **Shutdown** — stop **unneeded read replicas**, **shrink the cluster**
3. **Purchase** — choose **pay-per-use / yearly** billing correctly
4. "**High price ≠ high cost**" — look at the final monthly reports
5. **Optimize the architecture** — **add a cache**, revisit the **data design**
6. **Monitoring** — improve resource utilization

### 4.5 Maintainability (p. 76)
1. **Cloud-native services** reduce maintenance complexity
2. Manage backups **across the entire lifecycle**
3. Assess maintenance complexity and service impact — **primary/standby** minimizes downtime during maintenance
4. **Test the recovery plan**

---

## 5. Database Solution Design Cases
###### [Page 78](<../Presentations/6. Cloud Database Solution Design.pdf#page=78>)

> [!NOTE]
> **Case: a DB for flash sales (e-commerce)**
>
> Requirements:
> - Each customer can buy an item **only once** (limited stock)
> - **Massive concurrency**, data **consistency and reliability**
> - **Fast response** and fast transactions
> - After the sale — **summaries, analysis, export, viewing** of data

Solution guidelines (based on the chapter material):
- **CDN + OBS** — static content of the sale pages
- **DCS / GeminiDB Redis API** — **cache of stock levels** and counters, atomic operations (protection against repeat purchases), **absorbing peak load** from the DB
- **RDS (primary/standby, cross-AZ)** or **GaussDB** — order **transactions**, strong consistency
- **DDM** — sharding orders **by user ID** at large volumes; **read replicas / read-write splitting** for reads
- **DRS → GaussDB(DWS)** — real-time synchronization for **analytics and reports** after the sale
- Backups in **OBS**, passwords in **DEW**, monitoring

---

## Quiz
> [!IMPORTANT]
> **(Single-choice) When you design a database solution using Huawei Cloud services, which of the following services is recommended for reducing the impact of high-concurrency workloads on databases in a single-service scenario?**
>
> A. GaussDB
> B. DCS
> C. RDS
> D. EVS
>
> <details><summary>Answer</summary>
>
> **B — DCS** (in-memory cache, Redis-compatible). The cache absorbs the high-concurrency load and reduces DB hits. GaussDB and RDS are DBs themselves; EVS is block storage.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which DDS instance type is recommended for small and medium applications that require high availability?**
>
> A. Single node  B. Replica set  C. Cluster  D. Read replica
>
> <details><summary>Answer</summary>
>
> **B — Replica set**. Cluster — HA + scalability; single node — non-core data.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service is used for heterogeneous database schema migration and application SQL conversion?**
>
> A. DRS  B. DDM  C. UGO  D. DAS
>
> <details><summary>Answer</summary>
>
> **C — UGO**. DRS migrates and verifies **data**; DDM is for sharding.
>
> </details>

> [!IMPORTANT]
> **(True/False) In the lazy loading caching strategy, data is written to both the cache and the database.**
>
>
> <details><summary>Answer</summary>
>
> **False** — that's **write-through**. With lazy loading, data is written only to the DB and enters the cache on a cache miss.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which statements about GeminiDB are correct?**
>
> A. Uses decoupled compute and storage
> B. Compatible with Cassandra, MongoDB, Redis and InfluxDB APIs
> C. Adding compute nodes requires copying all data
> D. Compute nodes are stateless
>
> <details><summary>Answer</summary>
>
> **ABD**. When nodes are added, data is **not copied** — nodes share common data files.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What is the reliability of backup data stored in OBS compared with online data on EVS?**
>
> A. 9 nines vs 12 nines  B. 12 nines vs 9 nines  C. Both 12 nines  D. Both 9 nines
>
> <details><summary>Answer</summary>
>
> **B** — backup in OBS: **12 nines**, online on EVS: **9 nines**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Read/write splitting in DDM is most suitable for:**
>
> A. Write-intensive, strongly consistent workloads
> B. Read-intensive, time-insensitive queries
> C. Distributed transactions across shards
> D. Schema migration
>
> <details><summary>Answer</summary>
>
> **B** — reads from replicas have **weak consistency** (delay of fractions of a second).
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - **Unstructured → OBS**, **structured → SQL (RDS)**, **semi-structured → NoSQL (DDS/GeminiDB)**
> - **SQL**: tables, integrity by the engine, **strong consistency**, **transactions**, scale: primary + read replicas. **NoSQL**: integrity by the application, strong/**eventual**, **no transactions**, scale: cluster + read replicas
> - Cloud-native DB: the customer only keeps **development and optimization**
> - **RDS**: MySQL, PostgreSQL, SQL Server, MariaDB; single / primary-standby; HA, DR, backups, scaling, monitoring
> - **GaussDB**: openGauss, **HTAP**, strong consistency, cross-AZ with no loss, **4 PB, 1000+ nodes**
> - HA: primary/standby **in one AZ or across AZs**; switchover **within seconds**
> - Backups: **auto binlog + manual**, **PITR**, stored in **OBS**, can be restored on-premises
> - **Read replicas: 5–10** per instance, cross-AZ within a region
> - **DDS** = 100% MongoDB; **cluster** (HA + scale) / **replica set** (small/medium + HA, **3 nodes**) / **single node** (non-core, cheap)
> - **GeminiDB**: multi-model NoSQL (**Cassandra, Mongo, Redis, Influx**), **decoupled compute/storage**, **stateless compute**, when scaling **data isn't copied** (compaction/GC)
> - Single node: problems with **storage, compute, reliability**. **Scale up** — simple but hits storage limits. **Scale out** — unlimited but requires coordination
> - **DDM**: MySQL-compatible middleware, storage = **RDS**, **stateless**; **vertical sharding** (by domain, no business impact) → **horizontal** (by volume, explosive growth); **14 sharding functions**; orders by **user ID**, logs by **time range**
> - **Read/write splitting**: no application changes; replica = **weak consistency** → for **read-intensive, time-insensitive**
> - **DRS**: migration **with no downtime**, homo/heterogeneous; **JDBC** (no agents on the DB); dedicated VMs; **auto reconnect, resumable transfer**, VM failover with the same IP. **Migration** (move, full + incremental) vs **Synchronization** (continuous, many-to-one/one-to-many, for analytics/DWH)
> - **UGO**: heterogeneous **schema + SQL conversion** → then **DRS** moves the data
> - Temperature: **hot → GeminiDB Redis**, warm → **RDS / DWS**, cold → **OBS / Deep Archive**
> - **CDN**: **2800+ PoPs**; static (OBS) — long TTL, dynamic (ECS) — short
> - Cache: phone → **CDN** → **sessions** (session ID = key) → **complex queries** (Redis)
> - **DCS** = Redis-compatible in-memory cache. **GeminiDB Redis API**: Redis 5.0, on disk **3 copies, zero data loss**, **all nodes writable**, strong consistency
> - **Write-through**: write to cache + DB, read from cache; consistent, but write penalty. **Lazy loading**: write to DB, cache on miss; cheap, but miss penalty and **dirty data** → solved with **TTL**
> - **Security**: TDE, **TLS**, VPC + only necessary ports, passwords in **DEW**, CDN logs in OBS, **DR drill**
> - **Reliability**: cluster (cheaper) / primary-standby; delete old backups; **backup ≠ replication**; online **9 nines** (EVS), backup **12 nines** (OBS)
> - **Performance**: monitoring, **minimal locks**, avoid **hot keys/partitions**, cache
> - **Cost**: stop unneeded read replicas, correct billing, cache, monitoring
> - **Maintainability**: cloud-native, backup lifecycle, primary/standby, **test the recovery plan**

## Acronyms
**RDS** Relational Database Service · **DDS** Document Database Service · **DDM** Distributed Database Middleware · **DRS** Data Replication Service · **UGO** Database and Application Migration UGO · **DCS** Distributed Cache Service · **DAS** Data Admin Service · **DBSS** Database Security Service · **DWS** Data Warehouse Service · **HTAP** Hybrid Transactional/Analytical Processing · **JDBC** Java Database Connectivity · **CDN** Content Delivery Network · **PoP** Point of Presence · **TTL** Time To Live · **GC** Garbage Collection · **TLS** Transport Layer Security · **TDE** Transparent Data Encryption · **DEW** Data Encryption Workshop · **PITR** Point-In-Time Recovery · **CMS** Content Management System · **DWH** Data Warehouse · **AZ** Availability Zone · **ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **OBS** Object Storage Service · **SFS** Scalable File Service · **EIP** Elastic IP · **VPC** Virtual Private Cloud · **ELB** Elastic Load Balance
