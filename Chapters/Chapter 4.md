---
tags: [huawei, cloud, exam, chapter-4, storage, obs, evs, sfs]
source: "4. Cloud Storage Solution Design.pdf"
---

# Chapter 4 — Cloud Storage Solution Design

> [!NOTE]
> **Source**
>
> [4. Cloud Storage Solution Design.pdf](<../Presentations/4. Cloud Storage Solution Design.pdf>) (42 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Functions and capabilities of **OBS** (buckets, objects, permissions, versions, storage classes, lifecycle)
> 2. Choose specifications for **EVS** and **SFS / SFS Turbo**
> 3. Apply the **5 design principles** to storage (see [Chapter 1](<../Chapters RU/Chapter 1.md#42--the-five-design-principles>))

## Contents
1. [1. Storage Service Overview](#1-storage-service-overview) — pp. 5–28
   - [1.1 Overview of Huawei Cloud storage services](#11-overview-of-huawei-cloud-storage-services)
   - [1.2 OBS — Object Storage Service](#12-obs--object-storage-service)
   - [1.3 OBS access permissions](#13-obs-access-permissions)
   - [1.4 Versioning](#14-versioning)
   - [1.5 OBS storage classes and Lifecycle](#15-obs-storage-classes-and-lifecycle)
   - [1.6 EVS — Elastic Volume Service](#16-evs--elastic-volume-service)
   - [1.7 SFS — Scalable File Service](#17-sfs--scalable-file-service)
2. [2. Five Principles of Storage Solution Design](#2-five-principles-of-storage-solution-design) — pp. 30–36
3. [3. Cloud Compute and Storage Service Practices](#3-cloud-compute-and-storage-service-practices) — p. 38
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Storage Service Overview

### 1.1 Overview of Huawei Cloud storage services
###### [Page 5](<../Presentations/4. Cloud Storage Solution Design.pdf#page=5>)

| Service | Type | What it does |
|---|---|---|
| **EVS** — Elastic Volume Service | Block | Distributed, scalable **block** storage (disks for ECS/BMS) |
| **SFS** — Scalable File Service | File | Fully managed **shared file** storage for ECS; enhanced version — **SFS Turbo** |
| **OBS** — Object Storage Service | Object | Stores **unstructured data**: documents, images, audio, video |
| **CBR** — Cloud Backup and Recovery | Backup | Backup of **ECSs and EVS disks** |
| **SDRS** — Storage Disaster Recovery Service | DR | **Cross-AZ DR** with **RPO = 0** based on **synchronous** replication |
| **DSS** — Dedicated Distributed Storage Service | Dedicated block | **Dedicated (exclusive) physical** storage resources based on distributed block storage |
| **DES** — Data Express Service | Migration | Moving data to the cloud on **physical media** (external disks) |
| **CSG** — Cloud Storage Gateway | Hybrid | Connects enterprise applications/data centers with OBS (migration, WAN acceleration) |

Access protocols: **SFS → NFS/CIFS**, **OBS → OBS API (REST/HTTP)**, **EVS → attached as a disk** to a server.

> [!TIP]
> **How to remember**
>
> **Block = EVS** (a disk for one server) · **File = SFS** (a shared folder for many servers) · **Object = OBS** (a bucket via API/Internet)

---

### 1.2 OBS — Object Storage Service
###### [Pages 6–11](<../Presentations/4. Cloud Storage Solution Design.pdf#page=6>)

> [!IMPORTANT]
> **Definition**
>
> **OBS** — secure, highly reliable object storage for **low-cost storage of huge volumes** of data.

#### Key characteristics (p. 6)
- **Fully managed**
- **Accessible from the Internet** (REST API, HTTP, Swift…)
- **Unlimited capacity**; a single object — **up to 48 TB**
- **Reliability 99.9999999999%** (**12 nines**)
- **Event notifications**
- A variety of cost-effective solutions

#### Bucket and object (pp. 7–8)
- Access: **console, SDK, API, tools**
- To store objects, **a bucket is created first**
  - **Bucket** — the **management unit** of OBS
  - A bucket can hold **any number of objects**
- **Object** — the **logical storage unit** of OBS
- Recommendation: put objects **with the same attributes / from the same service** in one bucket → assign them **unified management policies**

> [!IMPORTANT]
> **What an object consists of**
>
> | Part | Description |
> |---|---|
> | **Key** | The object's name; **unique within the bucket** — uniquely identifies the object |
> | **Metadata** | System and user metadata as **key-value** pairs |
> | **Data** | The object's content |

#### Reliability and availability (p. 9)
**Reliability 99.9999999999% (12 nines)**, **availability 99.995%**

![Chapter 3-1796190353995](<../assets/Chapter-3-1796190353995.webp>)

| Level | Threat | Protection mechanism |
|---|---|---|
| **L1: Storage media** | Bad sectors, slow disks | **Slow drive detection**, **bad sector detection** |
| **L2: Servers** | FRU (field-replaceable unit) failures | **Erasure code** |
| **L3: Cabinets** | PDU and switch failures | **Redundancy** |
| **L4: Data centers** | Fire, water, power, ventilation | **Multi-AZ deployment** |
| **L5: Regions** | Earthquakes, floods, wars | **Cross-region replication** |

#### Cross-Region Replication (p. 10)
- A replication rule → **automatic, asynchronous** copying of data **between regions** (source bucket → destination bucket)
- Why: **cross-region DR** and **regulatory compliance**
- ❗ **Cross-account replication is NOT supported**

#### Static website hosting (p. 11)
- OBS can host a **static website**
- Site domain: `https://<bucket-name>.obs.<region>.myhuaweicloud.com`
- Object: `https://<bucket-name>.obs.<region>.myhuaweicloud.com/<obj-key>`
- A custom domain (`www.example.com`) is bound via **CNAME**
- ❗ You must **grant permissions** on the bucket and objects (otherwise visitors won't see the content)

#### Storing backups (p. 16)
OBS is used to store backups of **EVS, RDS, DWS** (backup → OBS, restore ← OBS).

---

### 1.3 OBS access permissions
###### [Pages 12–15](<../Presentations/4. Cloud Storage Solution Design.pdf#page=12>)

> [!IMPORTANT]
> **By default**
>
> OBS buckets and objects are **private** — accessible **only to the owner**. Permissions for other users must be **granted explicitly**.

#### Bucket Policies (p. 12)
Define **which operations** a specific user can perform on buckets and objects.

| Standard bucket policies | Standard object policies |
|---|---|
| **Private** | **Read-only** |
| **Public read** | **Read/write** |
| **Public read/write** | |

#### ACL — Access Control Lists (p. 13)
- Grant **account-level** permissions on buckets and objects
- An ACL is created by default when a bucket/object is created; **the owner has full control**
- Permissions **beyond the account level** (for IAM users, etc.) → **IAM permissions or bucket policies**
- Bucket ACL: **Read, Write** · Object ACL: **Read**

#### Bucket policy elements (p. 14) ⭐
| Element | Question |
|---|---|
| **Principals** | **Who** gets access |
| **Actions** | **Which** actions are allowed/denied |
| **Resources** | **To which** resources |
| **Conditions** | **When** the policy applies |
| **Effects** | **Allow or Deny** |

```json
{
  "Statement": [{
    "Sid": "static-site",
    "Effect": "Allow",
    "Principal": { "ID": ["*"] },
    "Action": ["List*", "Get*"],
    "Resource": ["bkt-name", "bkt-name/*"]
  }]
}
```
> This policy makes the bucket **publicly readable** (anyone `*` can List/Get) — typical for a static website.

#### Signed URL — temporary access (p. 15)
- Objects are private, but **temporary** access is needed for specific users → **signed URL**
- Usually generated **in code**
- Has a **validity period**
- Valid **only while the AK/SK** used to sign it remain valid
- The user can perform **the specified operations** only within the validity period

> [!TIP]
> **What to choose**
>
> - Public access for everyone → **bucket policy (public read)**
> - Access for another **account** → **ACL**
> - Access for IAM users / fine-grained conditions → **bucket policy / IAM**
> - **Temporary** access without changing permissions → **signed URL**

---

### 1.4 Versioning
###### [Pages 17–19](<../Presentations/4. Cloud Storage Solution Design.pdf#page=17>)

- By default, versioning is **disabled** for new buckets → a new object **overwrites** the old one
- When enabled → OBS creates a **unique version ID** for each upload
- On deletion, OBS places a **delete marker** instead of the object — the object **can be restored**
- 💰 **Storage of all versions is billed**, excluding delete markers

**How to delete old versions** (p. 18): upload event → **SMN** → triggers **FunctionGraph** → the function deletes historical versions.

**Benefits of versioning** (p. 19):
1. **Release rollback**
2. **Accidental deletion protection**
3. **Multi-version backup**

---

### 1.5 OBS storage classes and Lifecycle
###### [Pages 20–24](<../Presentations/4. Cloud Storage Solution Design.pdf#page=20>)

#### Standard — when it fits and when it doesn't (p. 20)
| ✅ Suitable | ❌ Not suitable |
|---|---|
| Content source for a **CDN** (content distribution) | Data that **changes frequently** |
| **WORM** — Write Once Read Many | Existing code designed for a **file system** (→ SFS) |
| No need to **plan capacity** at purchase | **Ultra-low latency** transfers (→ EVS) |
| **Growing** capacity needs | **Long-term archiving** (→ Archive) |
| **Regulatory / reliability** requirements | |

#### Class comparison (pp. 21–23) ⭐
| Class | Used for | Access | Storage price |
|---|---|---|---|
| **Standard** | Hot data, frequent access | Flexible, instant | **High** |
| **Infrequent Access** | Rare access: **enterprise backups, active archives** | **Real-time**, but **requests cost more** | **Medium** (cheaper than Standard) |
| **Archive** | Almost never read, but **cannot be deleted** | **Must be restored** before reading | **Low** (cheaper than IA) |

- All classes — **high reliability**
- ❗ **"Archive" ≠ "backup"**

**Lifecycle management**: automatic transition of objects **Hot → Cold**: Standard → Infrequent Access → Archive (example: financial data that ages over time).

#### Two ways to retrieve an Archive object (p. 24)
| | **Restore to retrieve** | **Direct reading** |
|---|---|---|
| How | The object is first **restored** → a **Standard copy** is created (**not shown** in the bucket) | If **direct reading** is enabled on the bucket, Archive objects are **downloaded immediately** without a restore |
| Speed | **Expedited 1–5 min** / **Standard 3–5 h** | Expedited 1–5 min / Standard 3–5 h |
| Billing | **By the volume of retrieved data** | **By the number of retrieval requests** |

---

### 1.6 EVS — Elastic Volume Service
###### [Pages 25–26](<../Presentations/4. Cloud Storage Solution Design.pdf#page=25>)

> [!IMPORTANT]
> **Definition**
>
> **EVS** provides disks for ECS (and BMS) — it is a **mandatory** service for a server.

- **Single-AZ, three copies** (three-copy redundancy) → **reliability 99.9999999%** (**9 nines**)
- **Up to 32 TB** per disk
- Many specifications — high performance at a reasonable price
- **Backups are stored in OBS**

#### Performance metrics
- **IOPS** — number of read/write operations per second
- **Throughput** — volume of data read/written per second
- **Latency** — time from sending a request to its completion

#### Choosing a disk type ⭐
| Parameter | **Extreme SSD** | **Ultra-high I/O** | **General Purpose SSD** | **High I/O** |
|---|---|---|---|---|
| Max IOPS | **128,000** | 50,000 | 20,000 | 5,000 |
| Max throughput | **1,000 MB/s** | 350 MB/s | 250 MB/s | 150 MB/s |
| Latency | **200 μs** | 1 ms | 1 ms | 1–3 ms |
| Price | $$$$ | $$$ | $$ | $ |
| Scenarios | **Heavy DBs**, **HPC** file sharing; ultra-high bandwidth and minimal latency | **I/O-intensive** applications, high-performance **system disks**, core file sharing; mission-critical | **Most workloads**; best price/throughput ratio | Entry-level; has **burst** → workloads with fluctuating pressure, **boot disks** |

> [!TIP]
> **How to remember**
>
> The "cooler" the name, the higher the IOPS: **High I/O (5K) < General Purpose SSD (20K) < Ultra-high I/O (50K) < Extreme SSD (128K)**

---

### 1.7 SFS — Scalable File Service
###### [Pages 27–28](<../Presentations/4. Cloud Storage Solution Design.pdf#page=27>)

> [!IMPORTANT]
> **Definition**
>
> **SFS** — reliable, high-performance **shared file storage** on Huawei Cloud; shared access for many **ECSs, BMSs, and CCE / CCI containers**.

- **NFS** and **CIFS** protocols
- **Multi-instance shared storage** — one FS is mounted on many servers (including across different AZs in the same VPC)
- **Automatic capacity scaling**
- **Performance grows linearly** with capacity
- **Authorization-based security isolation**

#### Choosing an SFS Turbo file system type
| Parameter | General: **Standard** (prev. gen) | General: **Performance** (prev. gen) | **Standard** (new) | **Performance** (new) | **HPC** (40 / 250 / 1,000 MB/s/TiB) |
|---|---|---|---|---|---|
| Max bandwidth | 150 MB/s | 350 MB/s | 8 GB/s | 20 GB/s | **up to 200 GB/s** |
| Max IOPS | 5,000 | 20,000 | 250,000 | 1 million | 1 million |
| Latency | 2–5 ms | 1–2 ms | 2–5 ms | **< 1 ms** | **< 1 ms** |
| Capacity | 500 GB – 32 TB | 500 GB – 32 TB | 3.6 TB – 1 PB | 1.2 TB – 1 PB | — |
| Advantage | Large capacity, low price | Low latency, high IOPS | Large capacity, low price | Low latency, cost-effectiveness | High IOPS and performance density |
| Scenarios | Code, logs, file sharing, **enterprise OA** | High-traffic websites, CMS, rendering, AI training, OA | Enterprise OA, **code repositories** | **AI training, EDA, genomics, video rendering** | **Autonomous driving, AIGC, EDA in chip design** |

> [!NOTE]
> The table on the slide is densely laid out; the column assignment was reconstructed by meaning. Key point: **Standard = capacity and low cost**, **Performance = low latency**, **HPC = maximum throughput (up to 200 GB/s)**.

---

## 2. Five Principles of Storage Solution Design
###### [Pages 30–36](<../Presentations/4. Cloud Storage Solution Design.pdf#page=30>)

Five principles (applied across the whole architecture): **Security · Reliability · Performance · Cost-effectiveness · Maintainability**

Example architecture (p. 31): Region → VPC with subnets in **AZ1 and AZ2**, each with ECS + EVS; shared **SFS** and **OBS**.

### 2.1 Security (p. 32)
| Aspect | Measures |
|---|---|
| **Static data security** (data at rest) | Protection against data loss; **server-side encryption** (keys in **DEW**); **client-side encryption** |
| **Dynamic data security** (data in transit) | Encrypted transfer over HTTP(S) from the Internet |
| **Access control** | **ACLs, bucket policies** |
| **Audits & logging** | **Bucket logging** |

### 2.2 Reliability (p. 33)
- Choose **appropriate redundancy options**
- **Availability SLA**:
  - **EVS: 99.95%**
  - **SFS: 99.95%**
  - **OBS: single-AZ 99.99%**, **tri-AZ (3 AZs) 99.995%**
- OBS **cross-region replication** — backups are created automatically; but:
  - consider **data sovereignty**
  - monitor **replication errors**
- **Enable versioning** for buckets
- **Back up EVS and SFS**

> [!WARNING]
> **Don't confuse reliability and availability**
>
> | Service | Reliability (durability) | Availability SLA |
> |---|---|---|
> | EVS | 99.9999999% (9) | 99.95% |
> | OBS | 99.9999999999% (12) | 99.99% (1 AZ) / 99.995% (3 AZ) |
> | SFS | — | 99.95% |

### 2.3 Performance (OBS, p. 34)
- **Latency from 10 ms**, high concurrency and throughput
- ❗ Avoid **hot partitions** — when object names are sequential (by date, etc.)
- ✅ Use **random prefixes** in object names (`268a.WindowsUpdate…`, `a133.waasmedic…`)

### 2.4 Cost-effectiveness (OBS, p. 35) ⭐
**4 OBS billing items:**
1. **Storage** — storage volume (GB)
2. **Traffic** — outbound traffic to the Internet (GB)
3. **Requests** — number of requests
4. **Data retrieval** — volume of retrieved data (GB)

How to save:
- **Decoupled storage and compute** → cheap storage
- Choose the **right storage class**:
  - ❌ don't put **hot** data in Infrequent Access
  - ❌ don't choose Archive if the data is needed **immediately**
- **Inbound traffic** and traffic **within the same region are free**
- **Discounts on OBS → CDN traffic**
- Avoid unnecessary function invocations (FunctionGraph)

### 2.5 Maintainability (OBS, p. 36)
- **Fully managed** services require almost no maintenance
- With versioning you need to **manage historical versions**
- **Access log analysis** and **permission management**

---

## 3. Cloud Compute and Storage Service Practices
###### [Page 38](<../Presentations/4. Cloud Storage Solution Design.pdf#page=38>)

A typical architecture in a region (cn-east-3):
- **DNS → CDN** (static content from **OBS**)
- **VPC**: subnets for external access (**NAT Gateway**) → **front-end** (web servers) → **application** (app servers) → **data** (primary databases), in AZ 1
- Architect's tasks:
  1. **Choose ECS types and specifications** for different components (see [Chapter 3](<../Chapters RU/Chapter 3.md>))
  2. **Choose storage service types and specifications** (EVS / SFS / OBS)

---

## Quiz
> [!IMPORTANT]
> **(Single-choice) A company found in an annual audit that their OBS resources were over-budget. What can the company do to reduce costs?**
>
> A. Disable versioning for buckets.
> B. Optimize access policies to grant only required permissions.
> C. Configure lifecycle policies to transition objects to cost-effective storage classes.
> D. Enable direct reading for buckets.
>
> <details><summary>Answer</summary>
>
> **C**. Lifecycle policies move objects to cheaper classes (IA, Archive).
> A — disabling versioning doesn't delete already stored versions (they keep being billed). B — is about security, not cost. D — direct reading simplifies access to Archive but doesn't reduce costs by itself.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which storage service should be used when multiple ECSs in different AZs need to share the same files via NFS?**
>
> A. EVS  B. OBS  C. SFS  D. DES
>
> <details><summary>Answer</summary>
>
> **C — SFS** (NFS/CIFS, multi-instance shared storage).
>
> </details>

> [!IMPORTANT]
> **(True/False) OBS cross-region replication can copy data to a bucket owned by another account.**
>
>
> <details><summary>Answer</summary>
>
> **False** — cross-account replication is **not supported**.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which elements make up an OBS bucket policy statement?**
>
> A. Principals  B. Actions  C. Resources  D. Conditions  E. Effects
>
> <details><summary>Answer</summary>
>
> **ABCDE** — all five.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which EVS disk type offers the lowest latency (≈200 μs) and up to 128,000 IOPS?**
>
> A. High I/O  B. General Purpose SSD  C. Ultra-high I/O  D. Extreme SSD
>
> <details><summary>Answer</summary>
>
> **D — Extreme SSD**.
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - **Block = EVS**, **File = SFS** (NFS/CIFS), **Object = OBS** (REST API, Internet)
> - **CBR** — ECS/EVS backup · **SDRS** — cross-AZ DR, **RPO = 0**, synchronous replication · **DSS** — dedicated storage · **DES** — transfer on physical disks · **CSG** — gateway for hybrid
> - **OBS**: fully managed, unlimited capacity, object **≤ 48 TB**, reliability **12 nines**, availability **99.995%**
> - **Bucket** = management unit; **object** = key (unique within bucket) + metadata (k-v) + data
> - OBS protection by level: media (slow/bad detection) → servers (**erasure code**) → cabinets (redundancy) → DC (**multi-AZ**) → regions (**cross-region replication**)
> - Cross-region replication: **asynchronous**, for DR and compliance, **no cross-account**
> - Everything is **private by default**; bucket policy: Private / Public read / Public read-write
> - Policy = **Principal, Action, Resource, Condition, Effect**
> - **ACL** — account-level; **signed URL** — temporary access, validity period, lives as long as the **AK/SK** are valid
> - **Versioning**: disabled by default; delete marker → can be restored; **all versions are billed**; cleanup via **SMN + FunctionGraph**
> - Classes: **Standard** (hot) → **Infrequent Access** (backups, real-time, expensive requests) → **Archive** (restore required); **Archive ≠ backup**
> - Restore: **Expedited 1–5 min**, **Standard 3–5 h**; restore — billed **by volume**, direct reading — **by requests**
> - **EVS**: mandatory for ECS; 1 AZ, 3 copies, **9 nines**, **≤ 32 TB**/disk, backups in OBS
> - EVS IOPS: High I/O **5K** · GP SSD **20K** · Ultra-high I/O **50K** · Extreme SSD **128K / 200 μs**
> - **SFS**: NFS/CIFS, shared by ECS/BMS/CCE/CCI, auto-scaling, linear performance; **SFS Turbo HPC up to 200 GB/s**
> - **Availability SLA**: EVS 99.95% · SFS 99.95% · OBS 99.99% (1 AZ) / 99.995% (3 AZ)
> - **Security**: SSE/CSE encryption (**DEW**), HTTPS, ACL/policies, **bucket logging**
> - **Performance**: avoid **hot partitions** → **random name prefixes**
> - **Cost**: 4 items — **storage, traffic, requests, data retrieval**; inbound and intra-region traffic is free; OBS→CDN discounts; **lifecycle**

## Acronyms
**EVS** Elastic Volume Service · **OBS** Object Storage Service · **SFS** Scalable File Service · **CBR** Cloud Backup and Recovery · **SDRS** Storage Disaster Recovery Service · **DSS** Dedicated Distributed Storage Service · **DES** Data Express Service · **CSG** Cloud Storage Gateway · **DEW** Data Encryption Workshop · **SMN** Simple Message Notification · **IOPS** Input/Output Operations per Second · **NAS** Network Attached Storage · **NFS** Network File System · **CIFS** Common Internet File System · **URL** Uniform Resource Locator · **AK/SK** Access Key / Secret Key · **ACL** Access Control List · **WORM** Write Once Read Many · **RPO** Recovery Point Objective · **CCE** Cloud Container Engine · **CCI** Cloud Container Instance · **EDA** Electronic Design Automation · **OA** Office Automation
