---
tags: [huawei, cloud, exam, chapter-3, ecs, compute]
source: "3. Cloud Compute Solution Design.pdf"
---

# Chapter 3 — Cloud Compute Solution Design

> [!NOTE]
> **Source**
>
> [3. Cloud Compute Solution Design.pdf](<../Presentations/3. Cloud Compute Solution Design.pdf>) (41 pages)

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Know the main Huawei Cloud compute services: **ECS, BMS, DeH**
> 2. Choose the instance type/size, initialization method, and storage type
> 3. Optimize the compute architecture according to the **5 principles** (see [Chapter 1](<../Chapters RU/Chapter 1.md#42--the-five-design-principles>))

## Contents
1. [1. Typical Huawei Cloud Compute Services](#1-typical-huawei-cloud-compute-services) — pp. 5–29
   - [1.2 ECS — Elastic Cloud Server](#12-ecs--elastic-cloud-server)
   - [1.3 Choosing an Instance Flavor](#13-choosing-an-instance-flavor)
   - [1.4 ECS Initialization](#14-ecs-initialization)
   - [1.5 Choosing Storage](#15-choosing-storage)
   - [1.6 DeH — Dedicated Host](#16-deh--dedicated-host)
   - [1.7 BMS — Bare Metal Server](#17-bms--bare-metal-server)
2. [2. Five Principles of Compute Solution Design](#2-five-principles-of-compute-solution-design) — pp. 31–37
3. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Typical Huawei Cloud Compute Services

### 1.1 Overview of compute services
| Computing carrier | Services |
|---|---|
| **VM / Physical server** | **ECS**, **BMS**, **DeH** |
| **Container** | **CCE** (Cloud Container Engine), **CCI** (Cloud Container Instance) |
| **Function** | **FunctionGraph** (serverless) |
| **Compute value-added services** | **IMS** (Image Management Service), **Auto Scaling** |

---

### 1.2 ECS — Elastic Cloud Server
###### Page 6

> [!IMPORTANT]
> **Definition**
>
> **ECS** — a scalable, **on-demand** cloud server for secure, flexible, and efficient applications; ensures **stable and continuous** service operation.

ECS components: **CPU, Memory, Disk, NIC, Image, Network**

Positioning:
- **Elastic** — diverse and flexible specifications
- **Computing-focused** — the server is treated as a **compute resource**

---

### 1.3 Choosing an Instance Flavor
###### Pages 7–12

#### Decoding a flavor name: `c6.8xlarge.4`
| Part | Meaning | Example |
|---|---|---|
| `c` | **Instance type** (family) | **s** = general-purpose, **c** = computing, **m** = memory-optimized |
| `6` | **Generation** | s1 = 1st, c6 = 6th. **Higher number → newer and more cost-effective** |
| `8xlarge` | **Specifications** — number of vCPUs | small, medium, large, xlarge, 2xlarge, 4xlarge, 8xlarge… |
| `4` | **Memory/vCPU ratio** | 4 → **4 GiB of memory per vCPU** |

> [!NOTE]
> **Calculation**
>
> `c6.8xlarge.4` → xlarge = 4 vCPUs, so 8xlarge = **32 vCPUs**; RAM = 32 × 4 = **128 GiB**
> *(in Huawei Cloud: large = 2 vCPUs, xlarge = 4 vCPUs, 2xlarge = 8 vCPUs, etc.)*

#### Instance types
General computing · General computing-basic · Large-memory · Disk-intensive · **GPU-accelerated** · **FPGA-accelerated** · Kunpeng memory-optimized · Kunpeng ultra-high I/O · …

#### Tips for choosing a type
1. **Choose based on the characteristics of the module (component)** — estimate resource consumption and pick a matching specification
2. **Mistakes are not a big deal** — the type can be **easily changed**, or you can buy a new ECS
3. **Optimization is a continuous process**:
   - optimize based on **monitoring metrics**
   - check whether key resources are fully utilized
   - change the type if resources sit idle
   - keep monitoring

> [!IMPORTANT]
> **Key idea**
>
> An instance is chosen **not by industry or application**, but **by the components** that run on it.

#### Example: a gaming application (different components → different instances)
| Component | Instance | Characteristics | Suitable for |
|---|---|---|---|
| **Front-end service** | **C7** — General computing-plus | 2–128 vCPUs, up to 12 million PPS, Intel Xeon | High-traffic websites, enterprise applications |
| **Video game streaming** | **G6v / P2vs** — GPU-accelerated | NVIDIA T4, 8.1 TFLOPS FP32 | **G** — 3D rendering; **P** — deep learning, scientific computing |
| **AI module** (personalization) | **Ai1** — AI-accelerated | 1–16 **Ascend 310** (Atlas 300I) | Machine vision, speech recognition, NLP |
| **Database service** | **I7** — Ultra-high I/O | up to 8 million PPS, 40 Gbit/s intranet | Relational DBs, NoSQL, Elasticsearch |

#### Which size: several small servers or a couple of large ones?
Example: 2 large servers (50 users each) **vs** 4 small ones (25 each)
| Criterion | Many small servers |
|---|---|
| **Blast radius** | **Smaller** — if one fails, a smaller share is lost |
| **Elasticity cost** | **Cheaper** to add capacity in small increments |
| **Downside** | More OSes and EVS disks to manage (4 OS + 4 EVS vs 2 + 2) |

> Choose specifications **based on the scale of your service**.

---

### 1.4 ECS Initialization
###### Pages 14–21

#### ECS purchase stages (4 steps)
| 1. Basic configuration | 2. Network configuration | 3. Advanced configuration | 4. Confirmation |
|---|---|---|---|
| Billing mode, **Region & AZ**, Instance type, **Boot image**, Disk | **VPC & subnet**, **Security group**, **EIP** & traffic | ECS name, **Server backup**, **Server group**, Advanced options (user data) | Review and payment |

#### Method 1: Image (IMS)
![Chapter 2-1796107949959](<../assets/Chapter-2-1796107949959.webp>)
**Image** — a **template of the ECS environment**:
- contains **VM type restrictions**
- contains the **OS**
- allows creating **identical ECSs**
- Huawei Cloud offers several image types

| Image type | Features |
|---|---|
| **Public images** | Thoroughly tested; **OS preinstalled**; Huawei **updates them regularly**; a stable base for customization |
| **Private images** | Created **from your ECS**; **you are responsible for security**; the ECS must be **stopped** when creating the image; you can install your own software |
| **Shared images** | A **private image** shared with another account; **permissions must be configured**; the **image provider** is responsible for security; use only from a **trusted** source |
| **Marketplace images** | Third-party images in **KooGallery**; tested; **the price is set by the provider**; contain **preinstalled applications** |

#### Method 2: Scripts (User data)
- **User data** — data for interaction between the user and the server; in a specific format = a **script**
- Formats: **Bash, PowerShell, Batch**, etc.
- Available if **Login Mode = Key pair** or **Set password later** → entered in **Advanced Options** (text or file)

| Property | Details |
|---|---|
| **Execute once** | Runs **only on the first boot** after purchase. **Changing user data on a running server has no effect** |
| **Size** | **Maximum 32 KB**. Store large scripts in **OBS**, download and run them from there |
| **Execution time** | The server **starts before the script finishes**; **you can log in** before execution completes |

#### Image vs Script — comparison
| | **Private images** | **Initialization scripts** |
|---|---|---|
| ✅ Pros | **Fast startup** (only the image is needed); simplicity | **Flexibility**, near-real-time updates (via OBS — immediately for new servers); **stable, controllable, changes are traceable** |
| ❌ Cons | **Slow image updates**; **paid storage**; creating images is laborious; you must **manage image history** | **Slow execution** of complex scripts; **high skill requirements** for writing them |

> [!IMPORTANT]
> **Selection principle — **combine them (Coordination)****
>
> - **Image** — for components that **rarely change**
> - **Script** — for **dynamic** content injection

---

### 1.5 Choosing Storage
###### Pages 22–24

| Type | Service | Feature |
|---|---|---|
| **Disks (block)** | **EVS** | Stable, reliable, fast disks |
| **Disks (block)** | **Local disk** | **Ultra-low latency** of local access |
| **File system** | **SFS** | Shared access over the network (NFS) |
| **Object storage** | **OBS** | Access via **API** |

#### ECS Local Disks
- ✅ **Ultra-low latency**, **super high IOPS**
- ✅ **Free** — included in the instance price
- ⚠️ Only for **certain instance types** (e.g. **i3, d6**)
- ❌ **Low data reliability** — no HA, data is lost when the server stops
- **Scenario:** unimportant or **recoverable** data — **swap**, **cache**

#### ⭐ Comparison of EVS / Local Disk / SFS / OBS (frequent question)
| Parameter | **EVS** | **Local Disk** | **SFS** | **OBS** |
|---|---|---|---|---|
| Model | Block storage (disk) | Block storage (disk) | File storage (network FS) | Object storage (API) |
| Reliability | Multiple copies within **one AZ**; **9 nines** (99.9999999%) | **No HA**, data lost when stopped | **10 nines** (99.99999999%) | Multiple copies across **multiple AZs**; **12 nines** (99.9999999999%) |
| Encryption | EVS encryption | **Encryption in the OS** | SFS encryption | OBS encryption |
| Performance | **Millisecond** latency, high bandwidth | **Ultra-low latency** | **3–20 ms** | **~10 ms**, high concurrency and throughput |
| Capacity | Up to **32 TB** per disk, purchased in advance | Depends on instance type | Unlimited (depends on type) | **Unlimited**; up to **48 TB per object** |
| Cost | **High**, only together with a server | **Free** (included in instance price) | Different FS types | **Low**, different storage classes |
| Internet access | **No**, only attached to a server | **No** | **No** — mounted to a server via a network address | **Yes** (with permissions) |
| Scenarios | Workloads on "traditional" disks | Swap, cache | **Shared files**, media processing, content management | **Big data**, archives, serving data to the Internet, large volumes |

> [!TIP]
> **Reliability mnemonic**
>
> **EVS 9 → SFS 10 → OBS 12** nines; Local disk — no guarantees.

---

### 1.6 DeH — Dedicated Host
###### Pages 25–26

> [!IMPORTANT]
> **Definition**
>
> **DeH** — a **physical server fully dedicated** to your services. Delivers performance through **isolation of compute resources**. On a DeH you run **your own ECSs** (single-tenant) instead of sharing the host with other tenants (multi-tenant).

- The user **can see resource usage** on the DeH and can **dynamically place VMs** on the host

| Property | Description |
|---|---|
| **Exclusive** | The host serves only your ECSs → high and stable performance |
| **Secure** | **Host-level isolation** → easier to meet **compliance** |
| **Flexible** | Scale ECSs on the DeH as needed → higher utilization |
| **Cost-effective** | **BYOL** — use **existing server-bound licenses** (per-socket/per-core) |

---

### 1.7 BMS — Bare Metal Server
###### Pages 27–29

> [!IMPORTANT]
> **Definition**
>
> **BMS** — a dedicated **physical server** in a single-tenant environment. Combines the **scalability of ECS** with the **stability of a physical server**. **No virtualization overhead**.

#### BMS features
| Feature | Details |
|---|---|
| **Provisioning within 5 minutes** | Self-service in a few clicks; full lifecycle: Create, Query, Start, Restart, Shutdown, Delete |
| **Communication with ECSs** | BMSs communicate with ECSs in a **VPC**; **custom network** — high-speed communication between BMSs |
| **Shared EVS disks** | Thanks to **SDI** technology, **shared EVS disks** can be attached to BMSs → clusters with shared storage, e.g. **Oracle RAC** |

#### BMS use cases
| Scenario | Examples |
|---|---|
| **Core databases** | Enterprise dev/test, databases, typically **Oracle** |
| **High-performance computing (HPC)** | Supercomputing centers, biopharma, genetic engineering |
| **High security** | Securities, government finance, insurance |
| **Big data** | Mass storage, big data analytics |

#### ECS vs DeH vs BMS
| | **ECS** | **DeH** | **BMS** |
|---|---|---|---|
| What it is | VM | Physical host for **your VMs** | Physical server **without VMs** |
| Tenancy | Multi-tenant | Single-tenant | Single-tenant |
| Virtualization | Yes | Yes | **No** (no overhead) |
| Key advantage | Elasticity, price | Isolation + **BYOL** | **Max performance**, security |

---

## 2. Five Principles of Compute Solution Design
###### Pages 31–37

**Basic example architecture:** Internet → **EIP** → **VPC** in a region → 2 AZs, each with: Subnet → Security group → **ECS + EVS**

### 2.1 Security
| Area | Measures |
|---|---|
| **Static data security** (data at rest) | **EVS encryption**, **local disk encryption in the OS** |
| **Dynamic data security** (data in transit) | **HTTPS** |
| **Network security** | **VPC** controls the network; open ports in localhost and the OS firewall; **HSS**, **DDoS** protection |
| **Access control** | Password ❌ (not recommended) · **Key pair ✅ (recommended)** · Disable login |
| **Audit and tracking** | Log collection (**LTS**), log management in applications |
| **Event response** | Designing the **host recovery** process and drills |

### 2.2 Reliability
> An ECS is deployed **on a single node** → the solution's reliability must be designed.
- **ECS group anti-affinity** — ECSs are placed on **different physical hosts**
- **Cross-AZ deployment** — ECSs in different AZs
- **ELB** — traffic distribution
- **Clustered and distributed deployment** of servers (more in later chapters)

### 2.3 Performance
- **The instance type matches the nature of the component**
- **Monitoring is key** to tracking performance (**Cloud Eye**)
- **Latency within an AZ differs from latency between AZs**
- **EVS performance**: **IOPS and bandwidth** limits are usually **not reached at the same time**; most often the server is **waiting for data**

### 2.4 Cost — 6 factors
| # | Factor | What to do |
|---|---|---|
| 1 | **Instance type** | Choose according to the nature of the components on the server |
| 2 | **Instance scale** | An instance that makes the most of the host's resources |
| 3 | **Billing modes** | **Pay-per-use**, **yearly/monthly**, **spot pricing**. Traffic billing: **inbound is free**; **outbound over the private network within the same region is free**. Balance traffic and compute |
| 4 | **Scalability** | Forecast traffic changes, configure **scaling policies** |
| 5 | **Smart consumption** | **Stop the ECS** when it's not needed. ⚠️ **EVS disks and EIPs continue to be billed** unless detached/released — only ECS billing stops |
| 6 | **Monitoring** | Continuously track usage and optimize |

### 2.5 O&M (Maintainability)
1. ECS O&M
2. **OS patches**
3. Application software updates
4. Updates of in-house applications
5. **Data backup and host backup**
6. Other security maintenance (see Security)

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Which statements about using scripts to initialize a server are true?**
>
> A. Various types of scripts can be used, such as Bash and PowerShell.
> B. If the scripts are too big, you can store them in an OBS bucket and inject them as files that can be downloaded and run after a server is created.
> C. To update the scripts, you can modify the scripts on the started server.
> D. Before the execution is complete, you can log in to the server.
>
> <details><summary>Answer</summary>
>
> **ABD**. C is false: user data runs **once** on first boot; changing it on a running server has no effect.
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - **Compute services**: ECS, BMS, DeH (VM/physical) · CCE, CCI (container) · FunctionGraph (function) · IMS, AS (value-added)
> - **Flavor `c6.8xlarge.4`**: type · generation · size (vCPU) · GiB RAM per vCPU
> - **s** general, **c** compute, **m** memory; **newer generation → more cost-effective**
> - An instance is chosen **by component**, not by industry
> - Many small servers → **smaller blast radius** and **cheaper scaling**
> - **4 image types**: Public, Private, Shared, Marketplace (KooGallery)
> - Private image: the ECS is **stopped** during creation; security is **on you**
> - **User data**: Bash/PowerShell/Batch; **once**; **≤ 32 KB** (larger → OBS); login possible **before completion**
> - **Image** — for rarely changing things, **Script** — for dynamic content, **best to combine**
> - **Reliability**: EVS **9** nines (1 AZ) · SFS **10** · OBS **12** (multi-AZ) · Local disk — no HA
> - EVS up to **32 TB**/disk; OBS up to **48 TB**/object; only **OBS** is accessible from the Internet
> - **Local disk**: i3, d6; free; for swap/cache
> - **DeH**: Exclusive, Secure, Flexible, Cost-effective (**BYOL**)
> - **BMS**: no virtualization; provisioned in **≤ 5 min**; **SDI** → shared EVS → **Oracle RAC**
> - **Security**: Key pair instead of password; EVS encryption; HTTPS; HSS; LTS
> - **Reliability**: **anti-affinity** server group + cross-AZ + ELB
> - **Cost**: inbound traffic is free; stopped ECS — **EVS and EIP continue to be billed**

## Acronyms
**AZ** Availability Zone · **ECS** Elastic Cloud Server · **BMS** Bare Metal Server · **DeH** Dedicated Host · **BYOL** Bring Your Own License · **EVS** Elastic Volume Service · **OBS** Object Storage Service · **SFS** Scalable File Service · **EIP** Elastic IP · **DDoS** Distributed Denial-of-Service · **HSS** Host Security Service · **LTS** Log Tank Service · **VPC** Virtual Private Cloud · **IMS** Image Management Service · **CCE** Cloud Container Engine · **CCI** Cloud Container Instance · **SDI** Software-Defined Infrastructure (Huawei Qingtian card) · **PPS** Packets Per Second
