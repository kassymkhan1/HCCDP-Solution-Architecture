---
tags: [huawei, cloud, exam, chapter-10, scalability, auto-scaling, akf, cloud-eye, elb]
source: "10. Highly Scalable System Design.pdf"
---

# Chapter 10 — Highly Scalable System Design

> [!NOTE]
> **Source**
>
> [10. Highly Scalable System Design.pdf](<../Presentations/10. Highly Scalable System Design.pdf>) (50 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Understand what a **scalable system** is and why it's needed
> 2. Know the **AKF Scale Cube** (X / Y / Z) and **scale-up vs scale-out**
> 3. Know **Auto Scaling**: groups, configurations, policies, instance removal, protection, bandwidth scaling
> 4. Evaluate a scalable architecture across **5 aspects**
> 5. Walk through the **e-commerce (VMALL)** example

## Contents
1. [1. What Is a Scalable System?](#1-what-is-a-scalable-system) — pp. 5–19
2. [2. Scalable System Design and Implementation on Huawei Cloud](#2-scalable-system-design-and-implementation-on-huawei-cloud) — pp. 21–35
3. [3. Five Aspects of Scalable System Design](#3-five-aspects-of-scalable-system-design) — pp. 37–42
4. [4. Scalable System Design and Practices](#4-scalable-system-design-and-practices) — pp. 44–46
5. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. What Is a Scalable System?

### 1.1 Requirements and why scalability matters
###### [Pages 5–9](<../Presentations/10. Highly Scalable System Design.pdf#page=5>)

> [!NOTE]
> **Customer requirements**
>
> The whole cluster runs and **waits for peaks** — wasteful. How many servers are really needed? Can servers be **added/removed automatically**? How do you quickly replace a **faulty** server?

**⭐ Why scalability (p. 6):**
- **Matching resources to demand → lower costs**
- **Replacing faulty servers with new ones → high reliability**

**E-commerce example (p. 7):** user behavior is **periodic** (browsing, favorites, cart, purchase): minimum at **4:00–5:00**, rising until **10:00**, strong growth after **18:00**, **peak at 22:00**, then a decline.

**11.11-type promotions (pp. 8–9):**
- A non-scalable system: **> 70% of resources sit idle** most of the time
- Fixed resources **don't adapt** to forecasting errors
- During promotions, the number of requests grows **hundreds of times** → server overload, bandwidth exhaustion, DB crashes, **system collapse** or high latency

### 1.2 ⭐ AKF Scale Cube
###### [Pages 10–12](<../Presentations/10. Highly Scalable System Design.pdf#page=10>)

| Axis | What it means | When to apply | Analogy (Ford) |
|---|---|---|---|
| **X — horizontal duplication** | **Cloning** instances, evenly distributing traffic | **Early stage** of a product | Build **more identical** workshops, each makes a whole car |
| **Y — function decoupling** | Splitting into **microservices** by data/transaction type, scaling individual services (service-/resource-oriented) | Complex logic, loosely related data, **large teams and codebases** | **Henry Ford's assembly line**: each line is its own stage (engine, painting, windows) |
| **Z — data partitioning** | **Partitioning** services and data (e.g. **by region**, by requests) | Large distributed systems under load, where X and Y are no longer enough | **Ford's plant in China** — isolated but complete |

**⭐ Two X-axis scaling technologies (p. 12)**

| | **Load balancing** | **Data replication** |
|---|---|---|
| Essence | Distributing requests across a cluster of replicas; on failure — to the others | Copying data evenly → no I/O bottleneck and no storage availability problems |
| Technologies | Reverse proxy, **DNS polling**, **consistent hashing**, dynamic LB (by CPU, I/O) | **Primary/secondary** (read/write isolation), **dual-active**; sync / async |
| Difficulty | Replicas **share nothing** → must be **stateless** | Storage is **stateful** → **data consistency** (algorithms such as **Paxos**) |

### 1.3 ⭐ Scale-up vs Scale-out
###### [Page 13](<../Presentations/10. Highly Scalable System Design.pdf#page=13>)

| | **Scale-up** (vertical) | **Scale-out** (horizontal) |
|---|---|---|
| How | Add **CPU, memory**, upgrade disks (**SAS → SSD**) | Add **nodes** (a node handles 1000 TPS → add more) |

### 1.4 Fault tolerance and availability
###### [Pages 15–16](<../Presentations/10. Highly Scalable System Design.pdf#page=15>)

- **Fault tolerance**: Auto Scaling watches the servers and **replaces faulty ones** with new ones → performance stays stable
- **Availability (cross-AZ)**: if an AZ becomes unavailable, traffic **stops going** there, and new servers are created in a **healthy AZ**. After the AZ recovers, you can **manually remove** the added servers → the system **rebalances** servers across AZs

### 1.5 Scalability factors
###### [Pages 17–19](<../Presentations/10. Highly Scalable System Design.pdf#page=17>)

**1. Robust network architecture (p. 17)**
- Cloud access: **ELB, EIP, NAT Gateway, IPv4/IPv6, DNS**
- Cloud network: **VPC, VPCEP**, **Cloud Connect**
- Hybrid cloud: **VPN, Direct Connect** to the IDC

**2. Appropriate application architecture (pp. 18–19)**
- Options: **monolithic, SOA, microservice**; design **in layers**
- Example: a 3-tier monolith during a promotion — load grows on the **UI**, while business logic and data access are fine → **scale only the UI layer**
- **Modularity**: high cohesion, **low coupling**, high reusability; changes affect few modules → less risk
- Technical means:
  - **Event-driven architecture** — **message queues**, producers and consumers are decoupled → **low coupling**
  - **Distributed services** — the business is split into services in a distributed service framework → **low change complexity**, independent scaling

---

## 2. Scalable System Design and Implementation on Huawei Cloud

### 2.1 Key elements
###### [Pages 21–23](<../Presentations/10. Highly Scalable System Design.pdf#page=21>)

> [!IMPORTANT]
> **Two steps to scalability**
>
> 1. **Perceivable** — know **when** to add/remove resources → **Cloud Eye**
> 2. **Scalable** — scale **immediately** → **Auto Scaling**

### 2.2 Auto Scaling — overview
###### [Pages 24–27](<../Presentations/10. Highly Scalable System Design.pdf#page=24>)

**Capabilities (p. 24):**
- **Starts and stops ECSs**; a group's ECSs can be in **multiple AZs**
- Various conditions and **policies**
- **Detects and replaces** unhealthy ECSs
- Works with **ELB** — traffic goes to healthy ECSs

**⭐ Scaling types (p. 25)**

| | **Dynamic scaling** | **Scheduled scaling** |
|---|---|---|
| Basis | Performance and load | **Predictable** load changes |
| Nature | Real-time monitoring, automatic, **reactive** | Regular changes, on a schedule, **proactive** |

**Architecture (p. 26) ⭐**
- AS adds/removes **ECSs** or changes **bandwidth** (EIP) when **Cloud Eye** raises an alarm (e.g. CPU)
- **Policies:**
  - **Alarm-based** — when **CPU, memory, disk usage** thresholds are reached
  - **Scheduled** — at a **specific time**
  - **Periodic** — at an interval, at a certain time, or within a time range
- **Scaling control** checks the policies and triggers actions

**Scalable website (p. 27):** targets — **ECS and EIP bandwidth**; alarm-based (CPU, memory, network) for **fluctuating** traffic; scheduled/periodic for **predictable** traffic; flexible management: **lifecycle hooks, instance protection, standby instances**.

### 2.3 ⭐ Auto Scaling basic concepts
###### [Page 28](<../Presentations/10. Highly Scalable System Design.pdf#page=28>)

| Concept | Contains |
|---|---|
| **Scaling group** | Region, scaling configuration, **number of instances** (min/expected/max), **instance removal policy**, **health check** |
| **Scaling configuration** | Region, **template** (new or based on an existing ECS) |
| **Scaling policy** | Type (**alarm / scheduled / periodic**), conditions, actions |
| **Scaling action** | The action AS takes according to a policy |
| **Cooldown period** | **Interval** between executions of alarm-based policies (protection against "flapping") |
| **Bandwidth scaling** | Scaling **EIP bandwidth** according to policies |

### 2.4 ⭐ Precautions
###### [Pages 29–30](<../Presentations/10. Highly Scalable System Design.pdf#page=29>)

- **Proper scaling configuration**: **image + initialization script** = the instance works immediately after startup
- **Proper health check**: **ELB health check > ECS health check > no checks** (order of preference)
- **Proper scaling limits**: **Maximum** — keeps you within budget; **Expected** — the desired number; **Minimum** — the lower bound

**Scaling configuration (p. 30):**
- **Create new template** — for special requirements, specify the needed specifications
- **Use existing ECS** — copy the **vCPU, memory, image, disk, type** of an existing ECS

### 2.5 ⭐ Instance removal and protection
###### [Pages 32–33](<../Presentations/10. Highly Scalable System Design.pdf#page=32>)

**Removal order:**
1. **AZ balancing**: first instances **not in the group's AZs**, then from the AZ that has **more** instances than the others
2. **Instance removal policy** — one of four:
   - **Oldest instance**
   - **Newest instance**
   - **Oldest instance created from oldest AS configuration**
   - **Newest instance created from oldest AS configuration**
3. **Manually added instances** are removed **only after** all instances added by AS have been removed; **FIFO**; manual instances — **removal, but not deletion** (taken out of the group but not deleted)

> [!WARNING]
> **Instance protection (p. 33)**
>
> Protects selected instances from **automatic removal** during scale-in. **Does not protect** instances that **failed the health check** or that are **removed manually**.

### 2.6 Bandwidth scaling policy
###### [Page 34](<../Presentations/10. Highly Scalable System Design.pdf#page=34>)
- Basic information: name, resource type, policy type, conditions
- Types: **Alarm, Scheduled, Periodic**
- Metrics: **inbound/outbound bandwidth**, **inbound/outbound traffic**, **outbound bandwidth usage**

### 2.7 Auto Scaling limitations
###### [Page 35](<../Presentations/10. Highly Scalable System Design.pdf#page=35>)
- AS has a **"slope"** — resources catch up with load with a delay
- In **extreme** cases, **manual scaling** helps
- **Tuning** AS settings → ideal scalability

---

## 3. Five Aspects of Scalable System Design

### 3.1 Typical architecture (p. 37)
###### [Page 37](<../Presentations/10. Highly Scalable System Design.pdf#page=37>)
A region (e.g. **cn-east-3**), **2 AZs**, a VPC with subnets: **external access** (NAT Gateway, ELB) → **front-end** (web servers + **AS**) → **application** (app servers + **AS**, ELB) → **data** (primary/standby DB, **cache**). Outside: **DNS, CDN, OBS**, **VPC Endpoint**.

### 3.2 Five aspects
###### [Pages 38–42](<../Presentations/10. Highly Scalable System Design.pdf#page=38>)

| Aspect | Key points |
|---|---|
| **Security** (p. 38) | Resource management — **from static to dynamic** (objects may disappear) · **Security group — the application's "second identity"** · **Don't log in** to nodes to manage them · **Access logs** — sometimes the only way to track changes · **Situational awareness** — understand what's normal, spot anomalies quickly |
| **Reliability** (p. 39) | **Cross-AZ** if needed · proper **health check** (find unhealthy nodes quickly) · proper scale-out/in policies: **sensitive monitoring**, **increased quotas** (ECS, EVS, EIP) |
| **Performance** (p. 40) | **Monitoring** · scaling settings matched to requirements · **not everything scales** — a good architecture is needed |
| **Cost-effectiveness** (p. 41) | A reasonable **maximum** number of instances · Cloud Eye for unhealthy ones · **are DDoS attacks inflating costs?** · watch for **unnecessary additions/removals** · choose the **right types** (large vs small flavors) |
| **Maintainability** (p. 42) | **Automate** node maintenance · nodes are **stateless** · update nodes via **AS** · rehearse the **recovery plan** |

---

## 4. Scalable System Design and Practices
###### [Pages 44–46](<../Presentations/10. Highly Scalable System Design.pdf#page=44>)

**E-commerce scenarios (p. 44):** front-end (PC, WAP, apps, booking, flash sale) → middle-end (**OMS**, PMS, user center, promotion, inventory; RPC framework, message bus, monitoring, config center) → back-end (**OFS, WMS**, invoicing, settlement, ERP) + third-party (payment, credit, logistics).

**⭐ Core scalability requirements (p. 45):**
- **A huge number of concurrent sessions**
- **Idle resources** after promotions
- **Attacks and scalpers**

> [!NOTE]
> **Highly scalable e-commerce architecture (p. 46)**
>
> - **Dual-AZ** — high availability and reliability
> - **ELB + Auto Scaling** — fast response to sudden and forecast spikes
> - **Horizontal and vertical** scaling of **GaussDB** nodes
> - GaussDB — **P999 latency < 10 ms**
> - Results: **2.4 million** concurrent users · **1625** attacks repelled · peaks of **457%**

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Which of the following are key services in elastic system design on Huawei Cloud?**
>
> A. Auto Scaling
> B. ELB
> C. Cloud Eye
> D. CDN
>
> <details><summary>Answer</summary>
>
> **ABC**. Cloud Eye — **perceivable** (when), Auto Scaling — **scalable** (scale), ELB — distribution to healthy ECSs. CDN speeds up content but isn't a key element of elasticity.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Splitting a monolith into microservices and scaling specific microservices corresponds to which AKF axis?**
>
> A. X  B. Y  C. Z  D. None
>
> <details><summary>Answer</summary>
>
> **B — Y-axis** (function decoupling). X — cloning, Z — data partitioning (e.g. by region).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Replacing a SAS disk with an SSD and adding memory is an example of:**
>
> A. Scale-out  B. Scale-up  C. Z-axis scaling  D. Data replication
>
> <details><summary>Answer</summary>
>
> **B — Scale-up** (vertical).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) A website has predictable traffic peaks every evening at 22:00. Which AS policy is most suitable?**
>
> A. Alarm-based  B. Scheduled / Periodic  C. Manual only  D. Bandwidth only
>
> <details><summary>Answer</summary>
>
> **B** — proactive scaling for predictable load.
>
> </details>

> [!IMPORTANT]
> **(True/False) Instance protection prevents an instance from being removed even if it fails a health check.**
>
>
> <details><summary>Answer</summary>
>
> **False** — protection **does not apply** to instances that fail the health check or are removed manually.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which health check is preferred for an AS group?**
>
> A. No health check  B. ECS health check  C. ELB health check  D. DNS health check
>
> <details><summary>Answer</summary>
>
> **C — ELB health check** (> ECS > none).
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which are AS instance removal policies?**
>
> A. Oldest instance  B. Newest instance  C. Oldest instance created from oldest AS configuration  D. Instance with highest CPU
>
> <details><summary>Answer</summary>
>
> **ABC** (+ **Newest instance created from oldest AS configuration**).
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - Why scalability: **lower costs** + **replacing faulty servers**; non-scalable e-commerce wastes **> 70%**; during promotions load grows ×**hundreds**
> - **AKF Scale Cube**: **X** — cloning (product launch) · **Y** — functional decomposition/microservices (complex logic, large teams) · **Z** — data partitioning (region, large systems)
> - X-axis: **load balancing** (stateless replicas; reverse proxy, DNS polling, consistent hashing) and **data replication** (primary/secondary, dual-active; consistency — **Paxos**)
> - **Scale-up** = a more powerful node (CPU, RAM, SSD) · **Scale-out** = more nodes
> - AZ failure → AS creates servers in a healthy AZ; after recovery — manual removal, rebalancing
> - Factors: **network architecture** (ELB, EIP, NAT, VPCEP, Cloud Connect, VPN, DC) + **application architecture** (monolith/SOA/microservices, **event-driven**, distributed services)
> - Steps: **Perceivable (Cloud Eye)** → **Scalable (Auto Scaling)**
> - **AS**: ECS + **EIP bandwidth**; multi-AZ; replaces unhealthy instances; works with **ELB**
> - Policies: **alarm-based** (CPU/memory/disk, **reactive**) · **scheduled** (at a point in time) · **periodic** (interval/range) — scheduled/periodic = **proactive**
> - Concepts: **scaling group** (min/expected/max, removal policy, health check) · **configuration** (new template or **from an existing ECS**) · **policy** · **action** · **cooldown** · **bandwidth scaling**
> - Precautions: **image + init script**; health check **ELB > ECS > none**; **max** = budget, **min** = lower bound
> - Removal: **AZ balancing** → **removal policy** (oldest / newest / oldest-from-oldest-config / newest-from-oldest-config) → manual instances last, **removed from the group but not deleted**
> - **Instance protection** doesn't save you from a **failed health check** or manual removal
> - Bandwidth policy: inbound/outbound bandwidth and traffic metrics, **outbound bandwidth usage**
> - AS has a **slope** — in extreme cases scale **manually**
> - 5 aspects: security (SG — second identity, **no logins**, logs) · reliability (cross-AZ, health check, **quotas**) · performance (not everything scales) · cost (max instances, **DDoS costs**, right flavors) · maintainability (**stateless**, automation, drills)
> - E-commerce: **dual-AZ + ELB + AS + GaussDB** (P999 < 10 ms); 2.4 million users

## Acronyms
**AS** Auto Scaling · **AKF** Abbott, Keeven, Fisher (Scale Cube) · **ELB** Elastic Load Balance · **ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **EIP** Elastic IP · **NAT** Network Address Translation · **VPC** Virtual Private Cloud · **VPCEP** VPC Endpoint · **VPN** Virtual Private Network · **IDC** Internet Data Center · **CDN** Content Delivery Network · **OBS** Object Storage Service · **SMN** Simple Message Notification · **LTS** Log Tank Service · **SOA** Service-Oriented Architecture · **SAS** Serial Attached SCSI · **SSD** Solid State Drive · **TPS** Transactions Per Second · **FIFO** First In, First Out · **OMS** Order Management System · **PMS** Product Management System · **OFS** Order Fulfillment System · **WMS** Warehouse Management System · **ERP** Enterprise Resource Planning · **RPC** Remote Procedure Call · **P999** 99.9th percentile latency
