---
tags: [huawei, cloud, exam, chapter-9, distributed, elb, dns, dms, kafka, rabbitmq, rocketmq, loose-coupling]
source: "9. Distributed Architecture Design.pdf"
---

# Chapter 9 — Distributed Architecture Design

> [!NOTE]
> **Source**
>
> [9. Distributed Architecture Design.pdf](<../Presentations/9. Distributed Architecture Design.pdf>) (37 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Understand why a **distributed** and **loosely coupled** architecture is needed
> 2. Know the Huawei Cloud services for it: **ELB, DNS, DMS** (Kafka / RabbitMQ / RocketMQ), EIP, SMN
> 3. Apply the **5 design principles** to a distributed architecture

## Contents
1. [1. Distributed Architecture Design](#1-distributed-architecture-design) — pp. 5–10
2. [2. Huawei Cloud Distributed Architecture Design and Implementation](#2-huawei-cloud-distributed-architecture-design-and-implementation) — pp. 12–26
   - [2.1 ELB — Elastic Load Balance](#21-elb--elastic-load-balance)
   - [2.2 DNS](#22-dns)
   - [2.3 DMS — Distributed Message Service](#23-dms--distributed-message-service)
3. [3. Five Principles of Solution Design](#3-five-principles-of-solution-design) — pp. 28–33
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Distributed Architecture Design

### 1.1 Customer requirements
###### [Page 5](<../Presentations/9. Distributed Architecture Design.pdf#page=5>)

> [!NOTE]
> **Customer feedback**
>
> As traffic grows, **one server is not enough** → a distributed architecture is needed, where resources work **together** and **dependencies between components are reduced**: changes in one component **do not affect** the others.

### 1.2 Benefits and models
###### [Pages 6–7](<../Presentations/9. Distributed Architecture Design.pdf#page=6>)

**⭐ Benefits of distributed deployment:**
- **Better fault recovery** from errors
- **Massive resource pool** → massive performance
- **Robust load balancing** → stable performance

**Common distributed models:**
- **Request distribution**
- **Task polling** (polling tasks / queues)
- **Synchronous communication and coordination**

### 1.3 ⭐ Why loose coupling
###### [Pages 8–10](<../Presentations/9. Distributed Architecture Design.pdf#page=8>)

> [!WARNING]
> **Distributed ≠ loosely coupled**
>
> If **every frontend** is connected **to every backend**, and vice versa — this is a distributed but **tightly coupled** model: all servers depend on each other.

**Examples of loosely coupled models:**

| Model | How it works |
|---|---|
| **EIP** (p. 9) | The EIP **hides the backend's private IP**; requests are not tied to a specific server; on failure/update — **rebind the EIP** to another server (a server from an **IMS** image) |
| **SMN pub/sub** (p. 10) | A **publisher** publishes to a **topic**, a **subscriber** subscribes and receives notifications (email, SMS, function invocation); **publishers and subscribers don't know about each other** |

---

## 2. Huawei Cloud Distributed Architecture Design and Implementation

### 2.1 ELB — Elastic Load Balance
###### [Pages 12–18](<../Presentations/9. Distributed Architecture Design.pdf#page=12>)

> [!IMPORTANT]
> **Definition**
>
> **ELB** automatically distributes incoming traffic across **multiple backend servers** according to **listening rules**. Extends application capacity and improves availability by **eliminating SPOFs**.

**Security considerations (p. 13)**
- **Whitelist / blacklist** to control access to a **listener**
- **Redirect HTTP → HTTPS** listener
- **Mutual authentication**: server + client certificate; **SNI** when adding an HTTPS listener
- **EIP** on the load balancer → **backends' private IPs are not visible** from the Internet

**How it works (p. 14) ⭐**
- The load balancer works **across AZs**; backends can also be spread across AZs
- **Sticky sessions** can be enabled, **but this does not solve the problem** → **stateless servers** are needed

**⭐ Health check (pp. 15–16)**
- Goal: **don't send requests to faulty** backends
- How it checks:
  - **TCP** — connects to the backend port (connection established = OK)
  - **HTTP** — requests a page (usually the root) → expects **2xx**
- Recommendation: a **dedicated page** for health checks
- Parameters: **timeout**, **interval**, check path; **200 → healthy**, other codes / timeout → unhealthy
- After the **maximum number of consecutive failed** checks, the server is declared **unhealthy**; results are kept in a **cache with timestamps** and constantly updated

**⭐ Load balancing algorithms (p. 17)**

| Algorithm | How it works |
|---|---|
| **Weighted round robin** | Round-robin **taking server weights into account** |
| **Weighted least connections** | New requests go to the server with the **fewest connections** relative to its weight (example: 50 vs 100 connections with weight 100 → goes to the first) |
| **Source IP hash** | Hash of the client IP → **one client always goes to the same server** |
| **Connection ID** | By connection ID (QUIC) |

**Scenarios (p. 18)**

| Scenario | Essence |
|---|---|
| **Heavy-traffic applications** | Web portals, app stores — even distribution |
| **Zero SPOFs** | Health check → traffic only to healthy servers |
| **Cross-AZ load balancing** | AZ failure → traffic goes to **other AZs** |

> [!TIP]
> **⭐ ELB limitation**
>
> ELB distributes traffic **within a single region**. For load balancing **across regions** → **DNS** (p. 19).

---

### 2.2 DNS
###### [Pages 20–22](<../Presentations/9. Distributed Architecture Design.pdf#page=20>)

**DNS capabilities (p. 20):**
- Domain registration and **public DNS resolution**
- **Private resolution within a VPC**
- **Tens of millions** of concurrent connections
- Several **resolution policies**

**⭐ Resolution policies (p. 21)**

| Policy | How it works | Benefit |
|---|---|---|
| **Geographic routing** | By the **user's region** (China North → 4.5.6.7, Brazil → 5.6.7.8, UK → 6.7.8.9) | **Nearby access**, lower latency |
| **Weighted routing** | By record **weights** (2 : 4 : 5) | **Hybrid deployment**, precise distribution |
| **ISP-based routing** | By **carrier** (Carrier A/B/C) | Better UX, lower latency |

**Geographic routing (p. 22):** users go to the **nearest** access point; a **DR design** is possible — switching sites via DNS.

---

### 2.3 DMS — Distributed Message Service
###### [Pages 23–26](<../Presentations/9. Distributed Architecture Design.pdf#page=23>)

**DMS (p. 23):** high throughput and availability · fast deployment, **open-source compatibility with Kafka, RocketMQ, RabbitMQ** · **tens of millions of TPS** · **24/7 O&M**, monitoring, automatic fault detection

**⭐ DMS flavors (pp. 24–26)**

| | **DMS for Kafka** | **DMS for RabbitMQ** | **DMS for RocketMQ** |
|---|---|---|---|
| Scenarios | **Real-time data transmission, stream processing**, decoupling, traffic balancing | **Flash sales**, flow control, decoupling | Business messages with ordering and transactions |
| Features | Fully managed, high reliability, concurrency, scalability | **Broadcast**, transactional messages, **routing**, **dead letter queues**, **priority queues** | **Ordered delivery**, **delayed delivery**, **retry**, transactional, dead letter, session messages |
| QPS (single node) | **10⁶** — the fastest | **10⁵** | **10⁵** (higher than RabbitMQ, lower than Kafka) |
| Reliability | Multiple replicas | Multiple replicas | **3 replicas, Raft protocol** — **most consistent** |

> [!TIP]
> **How to remember**
>
> **Kafka** — "speed" (streams, logs, big data). **RabbitMQ** — "flexible routing" (priority, broadcast). **RocketMQ** — "ordering and consistency" (ordered, delay, Raft).

---

## 3. Five Principles of Solution Design
###### [Pages 28–33](<../Presentations/9. Distributed Architecture Design.pdf#page=28>)

> [!IMPORTANT]
> **5 principles**
>
> **Security · Reliability · Performance · Cost-effectiveness · Maintainability**

### 3.1 Security (p. 29)

| Aspect | Recommendation |
|---|---|
| **Auditing and logging** | Store access logs in **OBS** |
| **Node management** | Many nodes = management complexity → **as few** nodes/modes **as possible** |
| **Data security** | Besides security — **data consistency** in a distributed system |
| **Incident response** | **Drills** for node failures |
| **Network resilience** | **VPC** for network security; **only the necessary ports** open |
| **Access control / DMS** | DMS holds **hundreds of millions** of messages → peak traffic **10+ times** higher than normal |

### 3.2 Reliability (p. 30)
- ⭐ **DNS has no health check** → use **website monitoring in Cloud Eye** for automatic switchover (more in the DR chapter)
- Distribution improves reliability, **but** still check for **SPOFs**
- **Stateful servers reduce** reliability

### 3.3 Performance (p. 31)
- **Monitoring** is key to tracking performance
- Load balancing **across regions** is complex and can **worsen UX**
- First improve the performance of **an individual service**
- In a distributed architecture **there is no capacity limit**
- Distributed coordination can **reduce** capabilities → **don't use complex coordination** in a loosely coupled architecture
- **Minimal locking**, especially **pessimistic locks**; **don't turn a parallel system into a sequential one**
- For distributed queues — **sharding**

### 3.4 Cost-effectiveness (p. 32)
- More nodes **≠ more expensive** — what matters is **whether** a node is **doing work**
- **Delete unused load balancers**
- Account for **queue costs**

### 3.5 Maintainability (p. 33)
- As the number of nodes grows, **automation** is needed → less workload and fewer errors
- **Health monitoring**
- **Rehearse the recovery plan**

---

## Quiz
> [!IMPORTANT]
> **(Single-choice) ELB distributes incoming traffic across backend servers based on the listening rules you specify. Which of the following load balancing algorithms is used to distribute requests to different backend servers based on their weights?**
>
> A. Weighted round robin
> B. Weighted least connections
> C. Source IP hash
> D. Connection ID
>
> <details><summary>Answer</summary>
>
> **A — Weighted round robin**. Weighted least connections also takes into account the **number of current connections**; source IP hash pins a client to a server.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) A company needs load balancing across regions. What should be used?**
>
> A. ELB  B. DNS (geographic/weighted routing)  C. NAT Gateway  D. VPC Peering
>
> <details><summary>Answer</summary>
>
> **B — DNS**. ELB works only **within a region**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which DMS engine provides the highest single-node QPS?**
>
> A. RabbitMQ  B. RocketMQ  C. Kafka  D. All equal
>
> <details><summary>Answer</summary>
>
> **C — Kafka (10⁶ QPS)**. RocketMQ and RabbitMQ — 10⁵.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which DMS engine uses three replicas and the Raft protocol for the strongest consistency?**
>
> A. Kafka  B. RabbitMQ  C. RocketMQ  D. Redis
>
> <details><summary>Answer</summary>
>
> **C — RocketMQ**.
>
> </details>

> [!IMPORTANT]
> **(True/False) Enabling sticky sessions on ELB fully solves the problem of stateful backend servers.**
>
>
> <details><summary>Answer</summary>
>
> **False** — **stateless** servers are needed.
>
> </details>

> [!IMPORTANT]
> **(True/False) DNS provides health checks and automatically removes unhealthy endpoints.**
>
>
> <details><summary>Answer</summary>
>
> **False** — DNS has **no health check**; for automatic switchover use **Cloud Eye website monitoring**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) In the SMN pub/sub model, which statement is correct?**
>
> A. Publishers must know all subscribers
> B. Subscribers poll publishers directly
> C. Publishers and subscribers do not know each other
> D. Only email notifications are supported
>
> <details><summary>Answer</summary>
>
> **C**. Notifications: email, SMS, function invocation.
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - Distributed: **fault recovery**, **massive resource pool**, **load balancing**; models — **request distribution, task polling, synchronous coordination**
> - "Everyone to everyone" = distributed, but **tightly coupled**; loose coupling: **EIP** (hides the private IP, moves to another server), **SMN pub/sub** (publisher and subscriber **don't know each other**)
> - **ELB**: eliminates **SPOF**; whitelist/blacklist on the listener; **HTTP → HTTPS redirect**; **mutual auth** + **SNI**; EIP hides backends; **cross-AZ**; **sticky sessions don't solve it** → **stateless**
> - **Health check**: **TCP** (port) or **HTTP** (**2xx**, dedicated page); timeout, interval, N consecutive failures → unhealthy
> - Algorithms: **weighted round robin** (by weight) · **weighted least connections** · **source IP hash** · **connection ID**
> - ELB scenarios: heavy traffic, **zero SPOF**, **cross-AZ**; ELB — **within a region only**
> - **DNS**: public + **private (VPC)** resolution; policies **geographic / weighted / ISP-based**; cross-region and **DR** switchover; **no health check** → **Cloud Eye website monitoring**
> - **DMS**: Kafka / RabbitMQ / RocketMQ, open-source compatible, tens of millions of TPS
>   - **Kafka** — **10⁶ QPS**, streaming, real-time
>   - **RabbitMQ** — **10⁵**, flash sales, **priority / dead letter queues**, routing, broadcast
>   - **RocketMQ** — **10⁵** (> RabbitMQ), **ordered, delayed, retry**, **3 replicas + Raft**
> - 5 principles: **Security, Reliability, Performance, Cost-effectiveness, Maintainability**
> - Security: logs in **OBS**, fewer nodes, **consistency**, drills, **VPC + minimal ports**; DMS — **10×** peaks
> - Performance: monitoring, **minimal (pessimistic) locks**, don't make parallel sequential, **queue sharding**
> - Cost: what matters is **whether a node is working**; delete unneeded LBs; queue costs
> - Maintainability: **automation**, health monitoring, recovery drills

## Acronyms
**ELB** Elastic Load Balance · **EIP** Elastic IP · **DNS** Domain Name Service · **DMS** Distributed Message Service · **SMN** Simple Message Notification · **IMS** Image Management Service · **ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **VPC** Virtual Private Cloud · **OBS** Object Storage Service · **AZ** Availability Zone · **SPOF** Single Point of Failure · **SNI** Server Name Indication · **ISP** Internet Service Provider · **QPS** Queries Per Second · **TPS** Transactions Per Second · **MQ** Message Queue · **DR** Disaster Recovery
