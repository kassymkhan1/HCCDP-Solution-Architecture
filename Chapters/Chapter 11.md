---
tags: [huawei, cloud, exam, chapter-11, dr, ha, rto, rpo, sla, chaos-engineering, two-city-three-center]
source: "11. Disaster Recovery System Design.pdf"
---

# Chapter 11 — Disaster Recovery System Design

> [!NOTE]
> **Source**
>
> [11. Disaster Recovery System Design.pdf](<../Presentations/11. Disaster Recovery System Design.pdf>) (50 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide). In the PDF, the number on the slide sometimes differs from the page number — go by the links.

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Explain the importance of **backup and DR**, and the concepts of **RTO / RPO**
> 2. Distinguish **HA** from **fault tolerance**, calculate **availability** (MTBF / MTTR), know the **SLA** table
> 3. Understand **chaos engineering** and **blast radius**
> 4. Know the **5 DR solutions** (cold standby, hot standby, active-active, intra-region active-active, two-city three-center) and their RPO/RTO
> 5. Evaluate a DR architecture across **5 aspects**; walk through **VMALL**

## Contents
1. [1. Importance of Backup and DR](#1-importance-of-backup-and-dr) — p. 5
2. [2. Definition of Service HA](#2-definition-of-service-ha) — pp. 7–20
3. [3. ⭐ DR solutions — cross-AZ and cross-region HA](#3--dr-solutions--cross-az-and-cross-region-ha) — pp. 22–33
4. [4. Review of DR Architecture from Five Aspects](#4-review-of-dr-architecture-from-five-aspects) — pp. 35–40
5. [5. DR Solution Design and Practices — VMALL](#5-dr-solution-design-and-practices--vmall) — pp. 42–46
6. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Importance of Backup and DR
###### [Page 5](<../Presentations/11. Disaster Recovery System Design.pdf#page=5>)

> [!NOTE]
> **Customer requirements**
>
> The system is growing and working well, but if something happens, **business continuity** will suffer. We need to build a **DR system from scratch**.

---

## 2. Definition of Service HA

### 2.1 ⭐ RTO and RPO
###### [Page 8](<../Presentations/11. Disaster Recovery System Design.pdf#page=8>)

> [!IMPORTANT]
> **Objective criteria of "good" DR**
>
> | Metric | Question | Meaning |
> |---|---|---|
> | **RTO** — Recovery Time Objective | How long does **recovery** take? | **Speed** of recovery (from failure to application recovery) |
> | **RPO** — Recovery Point Objective | To which **point in time** do we recover? | **How much data is lost** (from the last backup to the failure) |

> [!TIP]
> **How to remember**
>
> **RP**O — **P**oint → a "point" in the past, **data**. **RT**O — **T**ime → "time" in the future, **downtime**.

### 2.2 HA vs Fault tolerance
###### [Page 9](<../Presentations/11. Disaster Recovery System Design.pdf#page=9>)

| | Definition |
|---|---|
| **Fault tolerance** | When a component fails, users **keep working without noticing** the failure |
| **HA** | In a disaster, the system **recovers within a defined time without manual intervention** |

### 2.3 ⭐ SLA — downtime table
###### [Page 11](<../Presentations/11. Disaster Recovery System Design.pdf#page=11>)

| Availability | Per year | Per month | Per day |
|---|---|---|---|
| 90% | 36.5 days | 3.04 days | 2.4 h |
| 99% | 3.65 days | 7.3 h | 14.4 min |
| **99.9%** | **8.76 h** | 43.8 min | 1.44 min |
| **99.99%** | **52.56 min** | 4.38 min | 8.64 s |
| **99.999%** | **5.26 min** | 26.28 s | 0.86 s |

### 2.4 ⭐ Availability formula
###### [Page 12](<../Presentations/11. Disaster Recovery System Design.pdf#page=12>)

> [!IMPORTANT]
> **Availability = MTBF / (MTBF + MTTR)**
>
> - **MTBF** (Mean Time Between Failures, "average lifetime") → **Reliability**
> - **MTTR** (Mean Time To Recover) → **Maintainability**
> - Expressed as 0.999… or "**x nines**"

- **High reliability + High maintainability = High availability**
- **High reliability ≠ High availability**: a product may rarely fail (high MTBF) but take a long time to repair (high MTTR) → low availability
- Example: **OBS SLA = 99.995%** → over **100,000 minutes (~69 days)** unavailability **< 5 minutes**

### 2.5 DR design goal and measures
###### [Pages 13–14](<../Presentations/11. Disaster Recovery System Design.pdf#page=13>)

> [!WARNING]
> **HA = high cost**
>
> The goal is **automatic recovery within an acceptable time at an acceptable cost**. This is determined by the **business**.

| Direction | Measures |
|---|---|
| **HA design** (redundancy) | **Multi-active**, **Active/Standby** |
| **Fault tolerance design** (narrowing the fault zone) | **Service splitting**, **physical isolation** |
| **Safety measures** (fast response) | **Gray release**, full-process monitoring |
| **Improved security capabilities** | **Automated testing**, **DR drills** |

### 2.6 ⭐ Chaos Engineering
###### [Pages 15–19](<../Presentations/11. Disaster Recovery System Design.pdf#page=15>)

> [!IMPORTANT]
> **Definition**
>
> **Chaos Engineering** — the discipline of **experimenting on a system** to build confidence in its ability to withstand **turbulent conditions in production**. Better to watch in real time than to react after the fact.

**Online acceptance (p. 16):** availability = **low fault rate** + **fast fault recovery** → analysis of failure scenarios, fault-tolerant architecture, recovery plans, **fault simulations**, deterministic recovery.

**⭐ 3 organizational forms (p. 17)**

| Form | Essence | What it verifies |
|---|---|---|
| **Reliability test** | Regular tests based on failure scenarios, growing coverage | **Product reliability** |
| **Red/Blue testing** | **Blue** **creates** faults, **Red** **fixes** them; regularly | **Plans and alarm accuracy** |
| **Production raids** | The Blue team runs exercises **without warning** | Comprehensive: monitoring, people's response, localization, recovery, **public opinion** |

Cycle: fault scenario mining → **fault injection** → observation → fault recovery → **fault rollback**. Example faults: network disconnection, power outage, high concurrency.

**⭐ Blast radius control (pp. 18–19)**
- **Blast radius** — the area where damage can occur (in deployment — the zone of potential impact)
- **Reduce the blast radius in production**; drills **cannot be run at any time**
- Rules:
  - Respect the **change window**
  - The fault injection method must be **reversible**
  - **Rollback time is controllable**
  - In order: **tests → attack & defense → raids**
- Example operations: change a host's SG, switch DB primary/standby, delete a host, delete an LB / change a health check
- Many people are **afraid** of chaos tests in production because the blast radius is hard to control

### 2.7 HA Architecture Design
###### [Page 20](<../Presentations/11. Disaster Recovery System Design.pdf#page=20>)

HA is **not independent** — it's implemented together with: scalability design · software update & rollback · **blast radius reduction** · **tipping point test** · architecture redundancy · **AZ-level fault design** · **flow control** · incorrect content management · dependency management · fault test · **queue design** · pressure test.

---

## 3. ⭐ DR solutions — cross-AZ and cross-region HA

### 3.1 Solution 1: Cold Standby DR
###### [Pages 22–24](<../Presentations/11. Disaster Recovery System Design.pdf#page=22>)

**Setup:** production — **own data center**; DR — Huawei Cloud.
- Standby **servers are created but not started**; standby **DBs are running**, data is synchronized
- All traffic → own data center; DB status — via **heartbeat**
- The DR site **starts only when production fails**; **DNS** switches traffic (100% / 0% → 0% / 100%)
- Web/App — **stateless**: **images** are created on updates, **AS with min = 0**
- DB: primary on-prem, standby in the cloud, replication via **DRS** (or restore from backups)
- Switchover and drills — manually, via scripts, or third-party software

**Cloud Eye website monitoring for switchover (p. 23):** Cloud Eye checks the production site → **alarm → SMN topic → FunctionGraph** → **DNS** changed to the DR site.

| | |
|---|---|
| **RPO** | **Minutes** (depends on the sync method) |
| **RTO** | **Minutes** (detection + DNS + **starting servers**) |
| Pros | Relatively low RPO and RTO |
| Cons | Relatively high cost (servers are created but not used) |
| Feature | **Cost-effective** application-level DR; automation via **Cloud Eye** or third-party tools |
| For whom | Application DR is needed, **very low RTO is not required**, **TCO-sensitive** |

### 3.2 Solution 2: Hot Standby DR
###### [Pages 25–26](<../Presentations/11. Disaster Recovery System Design.pdf#page=25>)

- Standby servers are **running but don't serve** traffic
- DBs are synchronized (**DRS** or third-party tools)
- Automatic switchover via **Cloud Eye website monitoring**; in a disaster AS **scales out ECSs**

| | |
|---|---|
| **RPO** | **Minutes** |
| **RTO** | **Minutes** (detection + DNS); servers are already running → **almost 0** |
| Pros | **Low** RPO and RTO |
| Cons | **High** cost (servers run constantly without load) |
| For whom | Application DR with **high RTO requirements** |

### 3.3 Solution 3: Application Active-Active DR
###### [Pages 27–28](<../Presentations/11. Disaster Recovery System Design.pdf#page=27>)

- Standby servers are **running and serving** traffic
- **Intelligent DNS** splits traffic according to a policy (e.g. **80% / 20%**); in a disaster (based on the **domain health check**) — 100% to DR
- DB primary on-prem / standby in the cloud (DRS)

| | |
|---|---|
| **RPO** | **Minutes** |
| **RTO** | **Almost 0** |
| Pros | Low RPO and RTO, **high resource utilization** |
| Cons | DB synchronization places **high demands on the network** (a high-quality link between sites) |
| For whom | DR for applications with **high reliability** |

### 3.4 Solution 4: On-Cloud Intra-Region Active-Active DR
###### [Pages 29–30](<../Presentations/11. Disaster Recovery System Design.pdf#page=29>)

- Identical servers in **two AZs**, traffic split evenly via **ELB**; **health check** excludes unhealthy ones
- **Cross-AZ backbone** + **RDS multi-AZ** (primary/standby in different AZs)
- Images are updated on all sites simultaneously

| | |
|---|---|
| **RPO** | **0** (RDS synchronizes in real time) |
| **RTO** | **Seconds** (ELB health check) — almost 0 |
| Pros | **RPO = 0**, RTO ≈ 0, **low cost**, high utilization |
| Cons | The application must **handle exceptions and fail over itself** |
| Feature | Automatic switchover via **ELB health check** greatly simplifies DR |
| For whom | DR **in the cloud, intra-city**, **zero RPO** |

### 3.5 Solution 5: On-Cloud Two-City Three-Center DR
###### [Pages 31–32](<../Presentations/11. Disaster Recovery System Design.pdf#page=31>)

- Built on active-active (2 AZs in Region 1) + a **standby center in another region**
- **DNS** routes traffic (100% production → in a disaster 100% DR)
- RDS primary/standby **across AZs** of one region + **DRS** for replication **between regions**

| | |
|---|---|
| **RPO** | Active-active: **0**; remote: depends on the replication type |
| **RTO** | Active-active: health check (minutes); remote: detection + DNS + startup (minutes) |
| Pros | High availability, **cross-region DR** |
| Cons | **High cost** (depends on whether the standby is running) |
| Feature | **Maximum continuity**, protection even against **regional disasters**; switchover time depends on **DNS cache refresh** (minutes), faster with **GSLB** |
| For whom | **Mission-critical**: keeps working even if **any two** of the three centers fail |

### 3.6 ⭐ Summary table

| Solution | Standby servers | RPO | RTO | Cost | Switchover |
|---|---|---|---|---|---|
| **Cold standby** | Created, **powered off** | Minutes | Minutes | Lower | DNS + startup |
| **Hot standby** | **Running**, no traffic | Minutes | ≈ 0 / minutes | High | DNS (Cloud Eye) |
| **App active-active** | Running **with traffic** | Minutes | ≈ 0 | High utilization | Intelligent DNS |
| **Intra-region active-active** | 2 AZs, ELB | **0** | **Seconds** | **Low** | **ELB health check** |
| **Two-city three-center** | 2 AZs + another region | 0 / depends | ≈ 0 / minutes | **Highest** | ELB + DNS |

### 3.7 DR recommendations (p. 33)
###### [Page 33](<../Presentations/11. Disaster Recovery System Design.pdf#page=33>)
1. **Start DR planning** — begin with something simple
2. Define the optimization direction **based on business goals**
3. Design and implement; **regular DR drills** are mandatory

---

## 4. Review of DR Architecture from Five Aspects

### 4.1 Huawei Cloud Two-City Three-Center DR
###### [Page 35](<../Presentations/11. Disaster Recovery System Design.pdf#page=35>)

> [!NOTE]
> **Solution**
>
> **Services:** **ECS, DNS, ELB, Auto Scaling, RDS, OBS** (+ AAD, WAF, Cloud Eye)
> - Production and DR are in **two different regions**
> - Production — **2 AZs**, AS works across AZs; DR — **1 AZ**
> - RDS in both centers — **1:1:1** primary/standby replication
> - Configurations, logs, snapshots, backups — **OBS cross-region replication**
> - Patches, updates, antivirus are applied regularly at the DR center
> - AZ failure → switchover to the other AZ + DB switchover
> - Failure of all of production → DB switchover + **DNS 100%** to DR; after recovery — switch back
> - DNS can split the load; DR serves **read-only workloads and analytics**

### 4.2 Five aspects
###### [Pages 36–40](<../Presentations/11. Disaster Recovery System Design.pdf#page=36>)

| Aspect | Key points |
|---|---|
| **Security** (p. 36) | Managing backups of different systems and versions; **static data security** (encryption, transparent encryption); **dynamic** (security in transit); cold/hot nodes **must not become a breach point**; **logs during DR switchovers** |
| **Reliability** (p. 37) | **Backup and synchronization are the foundation of DR**; reliable backup plans; **point-in-time recovery** — so that **errors aren't replicated**; test the reliability of monitoring; consider **UX** during recovery, proper **elastic boundaries** |
| **Performance** (p. 38) | The key metrics are **RTO and RPO**; DR performance — **according to business requirements** (not everyone needs the maximum); tune **DNS and TTL** — balance between DNS load and switchover speed |
| **Cost-effectiveness** (p. 39) | Costs in phases: **normal operation, switchover, after switchover**; component costs: transfer, **backup storage**, monitoring; **fewer resources kept "just in case of disaster"** |
| **Maintainability** (p. 40) | Use **multi-AZ** infrastructure; manage backups **across the entire lifecycle**; monitoring → **a model of normal** → quickly decide whether a switchover is needed; check the state of cold/hot standbys; **rehearse the plan** |

---

## 5. DR Solution Design and Practices — VMALL
###### [Pages 42–46](<../Presentations/11. Disaster Recovery System Design.pdf#page=42>)

**⭐ Core requirements (p. 43)**

| Load | Solution |
|---|---|
| Hundreds of millions of logins in a short time, millions of concurrent requests, **DDoS**, **scalpers**, massive orders and payments | **Cross-region isolation**: **pressure isolation** (flash sale separated from the main site), **region isolation** (regions where data loss is acceptable / unacceptable), **cross-region decoupling** (split deployment, routing) |
| | **Distributed**: **vertical** split of services into centers; all resources and middleware are distributed; **linear expansion** for orders and users; DB: first **vertical**, then **horizontal** splitting; **read/write splitting, CDN, cache** |

**⭐ VMALL Active-Active DC (pp. 44–45)**
1. **DNS** resolves IPs of different regions → load balancing
2. **ELB** splits traffic between **2 AZs**, health check against SPOF
3. Web and app servers are **not cross-connected**; traffic between AZs goes via ELB
4. **GaussDB(for Redis)** — front-end **cache** for peaks
5. **GaussDB(for MySQL)** — multi-AZ primary/standby, **up to 15 read replicas**
6. **AZ 1** failure → DBs in **AZ 2** become primary

**VMALL Two-City Three-Center (p. 46):** Region 1 (2 AZs, **100% DNS**) + Region 2 (DR, **0% DNS**), GaussDB **1:1:1**, OBS cross-region replication, AAD + WAF + Cloud Eye.

---

## Quiz
> [!IMPORTANT]
> **(Single-choice) When an AZ at the production site fails, which of the following services is used to switch services to the other AZ?**
>
> A. Auto Scaling
> B. Content Delivery Network (CDN)
> C. Domain Name Service (DNS)
> D. Elastic Load Balance (ELB)
>
> <details><summary>Answer</summary>
>
> **D — ELB** (cross-AZ, health check). **DNS** — switchover between **regions / sites**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which metric describes how much data can be lost?**
>
> A. RTO  B. RPO  C. MTTR  D. SLA
>
> <details><summary>Answer</summary>
>
> **B — RPO**. RTO — how much time recovery takes.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) A system has MTBF = 999 h and MTTR = 1 h. What is its availability?**
>
> A. 99%  B. 99.9%  C. 99.99%  D. 90%
>
> <details><summary>Answer</summary>
>
> **B** — 999 / (999 + 1) = **99.9%**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What is the approximate yearly downtime for 99.99% availability?**
>
> A. 8.76 hours  B. 52.56 minutes  C. 5.26 minutes  D. 3.65 days
>
> <details><summary>Answer</summary>
>
> **B — 52.56 min**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which DR solution achieves RPO = 0 and an RTO of seconds at a low cost?**
>
> A. Cold standby  B. Hot standby  C. Application active-active  D. On-cloud intra-region active-active
>
> <details><summary>Answer</summary>
>
> **D** — 2 AZs + ELB health check + RDS multi-AZ.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) In red/blue testing, which team creates faults?**
>
> A. Red  B. Blue  C. Both  D. Neither
>
> <details><summary>Answer</summary>
>
> **B — Blue** creates faults, **Red** fixes them.
>
> </details>

> [!IMPORTANT]
> **(True/False) High reliability always means high availability.**
>
>
> <details><summary>Answer</summary>
>
> **False** — high **maintainability** (low MTTR) is also needed.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) In cold standby DR, how are web/app servers at the DR site configured normally?**
>
> A. Running and serving traffic  B. Running but idle  C. Created via image + AS with minimum instances = 0, not started  D. Not created
>
> <details><summary>Answer</summary>
>
> **C**.
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - **RTO** — recovery time (speed) · **RPO** — recovery point (data loss)
> - **Fault tolerance** — the user doesn't notice the failure · **HA** — recovery within a time **without manual intervention**
> - SLA: **99.9% = 8.76 h/year** · **99.99% = 52.56 min/year** · **99.999% = 5.26 min/year**
> - **Availability = MTBF / (MTBF + MTTR)**; MTBF → reliability, MTTR → maintainability; **reliability ≠ availability**
> - **OBS SLA 99.995%** (< 5 min per 100,000 min)
> - DR goal: automatic recovery within **acceptable time and cost** — decided by the **business**
> - Measures: multi-active, active/standby · service splitting, physical isolation · **gray release**, monitoring · automated testing, **DR drills**
> - **Chaos engineering**: experiments in production; forms — **reliability test**, **red/blue** (blue breaks, red fixes), **production raids** (without warning); **blast radius**: change window, reversible injections, controlled rollback time, order **tests → attack/defense → raids**
> - **Cold standby**: servers created, **not started** (AS **min = 0**), DB via **DRS**; RPO/RTO — **minutes**; **cheap**, for **TCO**-sensitive customers
> - **Cloud Eye website monitoring → SMN → FunctionGraph → DNS** — automatic switchover (DNS has no health check)
> - **Hot standby**: servers **running without traffic**; RTO ≈ 0; **expensive**
> - **App active-active**: both sites **serve traffic** (intelligent DNS 80/20); RTO ≈ 0; **network requirements**
> - **Intra-region active-active**: 2 AZs + **ELB** + **RDS multi-AZ**; **RPO = 0**, RTO — **seconds**, **cheap**; the application must be able to fail over
> - **Two-city three-center**: 2 AZs + **another region**, **DNS**, **DRS** cross-region, **OBS cross-region replication**, RDS **1:1:1**; protection against **regional** disasters, survives the failure of **two** centers; expensive; faster with **GSLB**
> - 2C3C services: **ECS, DNS, ELB, AS, RDS, OBS**
> - 5 aspects: security (static/dynamic encryption, switchover logs) · reliability (**PITR**, so errors aren't replicated) · performance (**RTO/RPO**, **DNS TTL**) · cost (phases, backup storage, fewer "disaster-only" resources) · maintainability (multi-AZ, backup lifecycle, drills)
> - AZ failure → **ELB**; region failure → **DNS**
> - VMALL: DNS → ELB (2 AZs) → **GaussDB(for Redis)** cache → **GaussDB(for MySQL)** multi-AZ, **up to 15 read replicas**

## Acronyms
**DR** Disaster Recovery · **HA** High Availability · **RTO** Recovery Time Objective · **RPO** Recovery Point Objective · **SLA** Service Level Agreement · **MTBF** Mean Time Between Failures · **MTTR** Mean Time To Recover · **DRS** Data Replication Service · **RDS** Relational Database Service · **ELB** Elastic Load Balance · **AS** Auto Scaling · **DNS** Domain Name Service · **GSLB** Global Server Load Balancing · **TTL** Time To Live · **SMN** Simple Message Notification · **OBS** Object Storage Service · **ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **LTS** Log Tank Service · **AAD** Advanced Anti-DDoS · **WAF** Web Application Firewall · **TCO** Total Cost of Ownership · **PITR** Point-In-Time Recovery · **SLB** Server Load Balancer · **AZ** Availability Zone · **2C3C** Two-City Three-Center
