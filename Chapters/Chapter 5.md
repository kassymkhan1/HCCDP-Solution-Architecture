---
tags: [huawei, cloud, exam, chapter-5, network, vpc, vpn, direct-connect, nat, eip, dns]
source: "5. Cloud Network Solution Design.pdf"
---

# Chapter 5 — Cloud Network Solution Design

> [!NOTE]
> **Source**
>
> [5. Cloud Network Solution Design.pdf](<../Presentations/5. Cloud Network Solution Design.pdf>) (73 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Know Huawei Cloud's network services
> 2. Understand the functions, architecture, and scenarios of **VPC, Security Group, Network ACL, EIP, NAT Gateway, Enterprise Router**
> 3. Choose the right network service for the **5 connectivity scenarios** (see the table below)
> 4. Apply the **5 design principles** to networking (see [Chapter 1](<../Chapters RU/Chapter 1.md#42--the-five-design-principles>))

## Contents
1. [1. Huawei Cloud Network Service Overview](#1-huawei-cloud-network-service-overview) — pp. 5–6
2. [2. Cloud Network Solution Design](#2-cloud-network-solution-design) — pp. 8–57
   - [2.1 VPC — what it is and how many you need](#21-vpc--what-it-is-and-how-many-you-need)
   - [2.2 Choosing a VPC CIDR](#22-choosing-a-vpc-cidr)
   - [2.3 Subnets and route tables](#23-subnets-and-route-tables)
   - [2.4 Cloud ↔ On-premises: VPN](#24-cloud--on-premises-vpn)
   - [2.5 Cloud ↔ On-premises: Direct Connect](#25-cloud--on-premises-direct-connect)
   - [2.6 VPC ↔ VPC in the same region: VPC Peering](#26-vpc--vpc-in-the-same-region-vpc-peering)
   - [2.7 Enterprise Router](#27-enterprise-router)
   - [2.8 VPC Endpoint (VPCEP)](#28-vpc-endpoint-vpcep)
   - [2.9 Between regions: Cloud Connect](#29-between-regions-cloud-connect)
   - [2.10 Cloud ↔ Internet: EIP](#210-cloud--internet-eip)
   - [2.11 NAT Gateway (SNAT / DNAT)](#211-nat-gateway-snat--dnat)
   - [2.12 Elastic Network Interface and Virtual IP](#212-elastic-network-interface-and-virtual-ip)
   - [2.13 DNS — Domain Name Service](#213-dns--domain-name-service)
3. [3. Five Principles of Network Architecture](#3-five-principles-of-network-architecture) — pp. 59–65
4. [4. Design Cases and Practices](#4-design-cases-and-practices) — p. 67
5. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Huawei Cloud Network Service Overview
###### [Pages 5–6](<../Presentations/5. Cloud Network Solution Design.pdf#page=5>)

Network services fall into **3 groups**:

| Group | Services | Purpose |
|---|---|---|
| **Cloud access network** (access from the Internet) | **ELB, EIP, NAT Gateway**, IPv4/IPv6 | Connecting the cloud to the **Internet** |
| **Cloud network** (network inside the cloud) | **VPC, DNS, VPCEP** (+ Security Group, Network ACL, Peering) | An isolated network for resources in the cloud |
| **Hybrid cloud network** | **VPN, Direct Connect, Cloud Connect** | Connecting to an **on-premises data center** and between regions |

Overall topology (p. 6): a **region** contains several **VPCs**; inside a VPC are **subnets**; a **Network ACL** is attached to a subnet, a **Security group** to an ECS. VPCs connect via **Peering**, to a data center via **VPN / Direct Connect**, between regions via **Cloud Connect**, to the Internet via **EIP / SNAT / ELB**, and to services via **VPC Endpoint**.

> [!IMPORTANT]
> **⭐ 5 connectivity scenarios → which service to choose**
>
> | Scenario | Services |
> |---|---|
> | **Within one VPC** in one region | **VPC and Subnet** (routes, Security group, Network ACL) |
> | **Between VPCs in one region** | **VPC Peering, Enterprise Router, VPC Endpoint** |
> | **Cloud ↔ on-premises** | **Direct Connect, VPN** |
> | **Between regions** | **Cloud Connect** (also VPN, Enterprise Router + Cloud Connect) |
> | **Cloud ↔ Internet** | **EIP, NAT Gateway, DNS** (+ ELB) |

---

## 2. Cloud Network Solution Design

### 2.1 VPC — what it is and how many you need
###### [Pages 9–15](<../Presentations/5. Cloud Network Solution Design.pdf#page=9>)

> [!IMPORTANT]
> **Definition**
>
> **VPC (Virtual Private Cloud)** — **logically isolated**, configurable, and manageable **virtual networks** for cloud servers, containers, and databases. Improves compliance and simplifies network deployment.

**VPC properties (p. 10):**
- An **isolated** and internally connected network in Huawei Cloud
- You can configure **IP ranges, subnets, routes, firewalls**
- Reaches the Internet via **EIP**
- It is a **software-defined network** (SDN)

**4 questions when planning a VPC (p. 9):**
| Question | Answer |
|---|---|
| What is a VPC? | Private virtual cloud |
| **In which region** to create it? | In the region **closest to users** |
| **How many VPCs** are needed? | Single VPC or Multiple VPCs — see below |
| Which **CIDR** to choose? | With room for growth; **no IP conflicts** when connecting to a data center or other VPCs |

#### Single VPC vs Multiple VPCs (pp. 11–14) ⭐

| Option | When to use | When it does NOT fit |
| --- | --- | --- |
| **Single VPC** (p. 11) | **Connectivity rather than isolation** is needed: few applications, small scale, **small team**; **low latency / HPC**; **simplified management** (security, O&M) | — |
| **Multiple VPCs, one team** (p. 12) | **In most cases** — for isolation: different services must be isolated; different purposes (**production / test**) | Resource isolation and **separation of permissions within an account** |
| **Multiple VPCs + several IAM Projects / Enterprise Projects** (p. 13) | **MSP**; grouping and isolating resources in medium/large teams; **precise cost accounting per project** | Services requiring isolation; large organizations with high governance standards |
| **Multiple VPCs + several accounts** (p. 14) | **Large organizations** with many services and **independent IT teams**; **independent services, permissions, and billing** | — |

#### Things to keep in mind when creating a VPC (p. 15)
- **Region selection** — closest to users. ❗ **A VPC is bound to a region**; by default **VPCs are not connected to each other** over the private network, **even within the same region**
- **VPC isolation** — a service that requires isolation gets **its own VPC**
- **Resource allocation** — **not all resources depend on a VPC**
- **VPC quota** — if needed, **request a quota increase in advance**
- Each VPC can have its own purpose: dev, test, pre-production (quasi-production), production

---

### 2.2 Choosing a VPC CIDR
###### [Pages 16–17](<../Presentations/5. Cloud Network Solution Design.pdf#page=16>)

- **Subnet** — an IP range within a VPC. ❗ **All VPC resources must be in subnets**
- The VPC's IP range is specified in **CIDR** (Classless Inter-Domain Routing) notation

> [!IMPORTANT]
> **Recommended VPC CIDRs**
>
> - **10.0.0.0/8–24**
> - **172.16.0.0/12–24**
> - **192.168.0.0/16–24**
>
> Example: `172.16.0.0/16` = addresses from `172.16.0.0` to `172.16.255.255` (65,536 addresses).

**How to choose the CIDR size (p. 17):**
1. **Estimated servers** — estimate the number of servers so there are enough IPs
2. **Subnet allocation in different AZs** — allocate subnets in different AZs from the VPC CIDR for the expected number of subnets and servers
3. **Future requirements** — leave **room for growth** to avoid redesigning the network
4. **IP address usage** — don't choose a range that is **too large** (wasted addresses) or **too small** (not enough)

---

### 2.3 Subnets and route tables
###### [Pages 18–20](<../Presentations/5. Cloud Network Solution Design.pdf#page=18>)

#### Reserved addresses (p. 18) ⭐
Example: VPC `192.168.0.0/22` = **1024 addresses** → 4 `/24` subnets, each with **251** usable addresses (256 − 5).

> [!IMPORTANT]
> **5 reserved addresses in every subnet (using 192.168.0.0/24 as an example)**
>
> | Address | Purpose |
> |---|---|
> | `192.168.0.0` | **Network address** (not assigned to devices) |
> | `192.168.0.1` | **Gateway** |
> | `192.168.0.253` | **System interface** — for the VPC's external communication |
> | `192.168.0.254` | **DHCP** |
> | `192.168.0.255` | **Broadcast** |
>
> Reserving 5 addresses doesn't hurt a well-designed network. A subnet **does not have to** cover all VPC addresses.

#### Subnet usage principles (p. 19)
- A subnet must have **enough IPs**
- Subnet IPs **belong to its VPC** but **do not have to cover the entire** VPC CIDR
- ❗ Subnet CIDRs within one VPC **cannot overlap**
- Subnet IPs **can be used by resources in another AZ** (a subnet is not limited to one AZ)

#### Subnet design principles (p. 19)
- **One subnet ↔ one node type** (one-to-one mapping)
- One subnet contains nodes with **the same function**
- Subnets are a **logical** concept, not bound by physical limits
- Typical split: **Subnet for external access → Front-end subnet (ECS) → Data subnet (RDS)**, spanning AZ a and AZ b

#### Route tables (p. 20)
- Each subnet has **exactly one** associated route table (mandatory)
- A route table is a set of routes that determine **where traffic** from subnets is directed
- Each VPC has a **default route table** — associated with subnets that don't have their own table
- A route table controls traffic **between VPCs**
- ❗ **Default routes cannot be modified or deleted**
- One route table can be associated with **multiple subnets**
- You can create **multiple custom route tables** (within the quota)

---

### 2.4 Cloud ↔ On-premises: VPN
###### [Pages 22–26](<../Presentations/5. Cloud Network Solution Design.pdf#page=22>)

> [!IMPORTANT]
> **Definition**
>
> **VPN (Virtual Private Network)** — end-to-end private communication channels. **IPsec VPN** creates **encrypted tunnels** between remote users and a VPC **over the public network (Internet)**.

**Scenarios:**
- **Site-to-cloud** — data center ↔ VPC
- **Interconnection between VPCs in different regions**

**Key components (p. 22):**
| Component | Description |
|---|---|
| **VPN gateway** | An egress gateway in the VPC; bound to a VPC; **one VPN gateway ↔ one remote gateway** |
| **Remote gateway** | A transit device on the remote side: forwarding, **encryption, authentication**, traffic management |
| **VPN connection** | An **IPsec-encrypted** tunnel over the Internet |

**VPN constraints (p. 23) ⭐**
- The **local subnet** (where the VPN starts) and the **remote subnet** (destination) **must not overlap**
- A VPN gateway provides access to **multiple subnets** of the associated VPC
- Remote subnets of all VPN connections of one VPN gateway **do not overlap**
- Remote subnets of one connection **do not overlap**
- Local subnets of all connections of one gateway **do not overlap**
- ❗ **A VPN gateway is associated with only one VPC**

**Use cases (pp. 24–26):**
1. **Hybrid cloud, single site** — data center ↔ VPC: access to ECSs and block disks, migration, capacity expansion, reduced O&M costs
2. **Hybrid cloud, multiple sites** — data centers in city 1 and city 2 ↔ one VPC
3. **Cross-region VPC interconnection** — a tunnel between VPCs in region 1 and region 2

---

### 2.5 Cloud ↔ On-premises: Direct Connect
###### [Pages 27–31](<../Presentations/5. Cloud Network Solution Design.pdf#page=27>)

> [!IMPORTANT]
> **Definition**
>
> **Direct Connect** — a **stable, reliable dedicated** connection between an on-premises data center and Huawei Cloud. Fast, secure, **low latency**. Usually **over optical fiber** through a carrier.

When to choose: **strict requirements for transmission quality and security compliance**.

**Key components (p. 27):**
| Component | Description |
|---|---|
| **Connection** | A **leased physical line** from a carrier from the data center to a Direct Connect **access point**; **multiple virtual interfaces** can be created on it |
| **Virtual gateway** | A **logical gateway** for accessing a VPC via Direct Connect. **Multiple VPCs can share one virtual gateway**; with multiple connections, one virtual gateway can be used to reach one VPC |
| **Virtual interface** | Links a connection with **one or more virtual gateways** (each with its own VPC) → the data center sees all those VPCs |

**Advantages (p. 28):**
- **Local compliance** — meets industry standards/regulations
- **Lower traffic costs** — uses less bandwidth than via EIP
- **Stable performance** — a dedicated channel is more stable than the Internet → for **large data volumes, heavy load, real-time** applications

**Scenarios (pp. 30–31):** data center → **one VPC**; data center → **multiple VPCs in different regions** (hybrid computing).

#### ⭐ VPN vs Direct Connect (p. 29)

| Parameter | **VPN** | **Direct Connect** |
|---|---|---|
| Access to VPC | ✅ | ✅ |
| Channel | **Public network** (Internet, encrypted tunnel) | **Private network** (dedicated line) |
| Compliance | Weaker | **Better** |
| Bandwidth | Depends on the **public network** | Depends on the **line's capacity** |
| Latency | **Higher** | **Lower**, low jitter |
| Time to connect | **Out of the box** (immediate) | Depends on **the carrier's construction speed** |
| Cost | Cheaper | More expensive |

> [!TIP]
> **How to remember**
>
> **VPN** — fast, cheap, over the Internet. **Direct Connect** — your own "pipe": stable, compliant, but slow to set up and expensive. For HA you can **combine VPN + Direct Connect** (VPN as backup).

---

### 2.6 VPC ↔ VPC in the same region: VPC Peering
###### [Pages 33–34](<../Presentations/5. Cloud Network Solution Design.pdf#page=33>)

> [!IMPORTANT]
> **Definition**
>
> **VPC peering connection** — a network connection between two VPCs for communication over **private IP addresses**.

**Characteristics (p. 33):**
- After creation you must **add routes** to the route tables of **both** VPCs
- **Free** and easy to set up
- Communication over the **private network**, not the Internet

**Constraints (p. 34) ⭐**
- Only **within one region** ❗ (**cross-region is not possible**)
- VPCs can belong to **different accounts** and **projects**; a request to another account must be **accepted** by that account
- To connect other subnets — just **add routes**, no new peering is needed
- Only **one** peering between two VPCs at a time
- ❗ **CIDRs must not overlap**
- Both sides get access to each other's resources (ECSs, DBs, load balancers)

---

### 2.7 Enterprise Router
###### [Pages 35–36](<../Presentations/5. Cloud Network Solution Design.pdf#page=35>)

> [!IMPORTANT]
> **Definition**
>
> **Enterprise Router (ER)** — a **cloud router** that connects VPCs and on-premises networks. Uses **BGP** to learn routes and **dynamically select/switch** connections → scalability, O&M efficiency, service continuity.

**Scenarios:**
- On-premises ↔ cloud and **cloud-to-cloud** connectivity
- **Multiple VPCs** reach the data center through **a single Direct Connect**, even if the VPCs are not connected to each other
- Multiple lines — **load sharing** or **active/standby**
- **Multiple accounts** share one enterprise router

**Characteristics:**
- **High performance** — cluster deployment, dedicated resources
- **High availability** — load sharing / active-standby, automatic failover
- **Easier connectivity** — **VPCs, VPN gateways, Direct Connect virtual gateways** attach to the ER → simple topology
- **High reliability** — **BGP**: flexible switchover; load balancing between Direct Connects; **VPN as backup for Direct Connect**

#### ⭐ Without ER vs with ER (p. 36)

| Scenario | Without Enterprise Router | With Enterprise Router |
|---|---|---|
| **VPCs in one region** | 4 VPCs → **6 peerings**, 3 routes in each VPC = **12 routes** (full mesh: n(n−1)/2) | All VPCs attach to the ER; **the ER learns VPC CIDRs itself**; VPCs only need a route to the ER |
| **VPCs in different regions** | All VPCs attach to the cloud connection | Only **each region's ER** connects via the cloud connection; route learning |
| **Data center ↔ multiple VPCs** | A **separate** Direct Connect/VPN is needed for each VPC | **Multiple VPCs share** one Direct Connect / VPN via the ER |

> [!TIP]
> **Full mesh formula**
>
> For **n** VPCs you need **n(n−1)/2** peering connections: 4 VPCs → 6, 10 VPCs → 45. The ER turns the mesh into a "star" (hub-and-spoke).

---

### 2.8 VPC Endpoint (VPCEP)
###### [Pages 37–38](<../Presentations/5. Cloud Network Solution Design.pdf#page=37>)

> [!IMPORTANT]
> **Definition**
>
> **VPC Endpoint (VPCEP)** — extends VPC capabilities: **secure private channels** from a VPC to **endpoint services** **without an EIP**.

**Two resource types:**
- **VPC endpoint service** — created by the service **provider**
- **VPC endpoint** — created by the service **consumer** (user)

**Scenarios:**
- You don't want to go to the Internet / expose all resources, but need **at least one access point**
- **Cross-VPC** connection
- Access to Huawei Cloud services **via intranet**
- Access from an on-premises data center (hybrid) to Huawei Cloud services via intranet

**Advantages:**
- **Excellent performance** — each gateway node handles **millions** of concurrent connections
- **Ready to use** — an endpoint is ready **within seconds**
- **High compliance** — **no EIP needed**

#### ⭐ VPC Peering vs VPC Endpoint (p. 38)

| Parameter | **VPC Peering** | **VPC Endpoint** |
|---|---|---|
| Security | **All resources** of the VPC are accessible | **Only a specific service/application** is accessible |
| **Overlapping CIDRs** | ❌ Not supported | ✅ **Supported** |
| Direction | **Bidirectional** | **Unidirectional**: only endpoint → endpoint service |
| Routes | **Must** be added to both VPCs | **Not needed** (like accessing an internal IP of your own VPC) |
| Via VPN/Direct Connect | ✅ | ✅ |
| Scenario | **Network-wide** connectivity | **Only ports** are exposed, the intranet is not exposed |

> Peering (like ER) is "everything-to-everything" network connectivity. **VPCEP exposes ports**.

---

### 2.9 Between regions: Cloud Connect
###### [Pages 40–41](<../Presentations/5. Cloud Network Solution Design.pdf#page=40>)

> [!IMPORTANT]
> **Definition**
>
> **Cloud Connect** — quickly builds **stable, high-speed** networks between **VPCs in different regions** (and in the same region). Network instances can be your own or **from other accounts** (with their permission).

**Scenarios:**
- **Cross-region multi-VPC communication** over a compliant private network
- **Data center ↔ VPCs in different regions**: Direct Connect brings the data center to a VPC, and **Cloud Connect links all the VPCs**

**Characteristics:**
- **Full connectivity** — any two nodes are connected directly (no transit through others)
- **Ease of use** — a few simple steps
- **Excellent performance** — Huawei's global network, **shortest path**, ultra-low latency, flexible bandwidth
- **Global compliance** — complies with local laws
- **Multi-account support**

**Constraints (p. 41) ⭐**
| Limit (default) | Value |
|---|---|
| Network instances **in one region** per cloud connection | **6** |
| **Regions** per cloud connection | **6** |
| Cloud connections per **VPC** | **1** (a VPC can be loaded into only one cloud connection) |
| CIDRs per network instance | up to **50** |
| Subnets | You must **specify one or more** VPC subnets |

---

### 2.10 Cloud ↔ Internet: EIP
###### [Pages 43–45, 50](<../Presentations/5. Cloud Network Solution Design.pdf#page=43>)

> [!IMPORTANT]
> **Definition**
>
> **EIP (Elastic IP)** — a **public IPv4 address**. Bound to/unbound from an ECS; uses **public bandwidth** to access the Internet.

**Billing (p. 43):**
- **Pay-per-use**: **by bandwidth** or **by traffic**
- **Yearly/Monthly**
- **Shared data package** and **bandwidth add-on package**

**Functions (p. 44):**
| Function | Description |
|---|---|
| **EIP binding** | Binding to an ECS; bind/unbind takes effect **immediately** |
| **Bandwidth limit** | You can set the bandwidth size |
| **Individual EIP purchase** | Purchased **separately**, not permanently tied to a resource |
| **Custom and automatic assignment** | A specific EIP (if available) or a **random** one |
| **Required duration** | Duration — from days to **unlimited** |

**Scenarios (p. 45) — "any Internet access requires an EIP":**
1. **EIP → ECS** — the server communicates with the Internet
2. **EIP → load balancer (ELB)** — the ELB distributes requests from the Internet to backend servers
3. **EIP → NAT gateway** — **multiple servers** (ECS, BMS, desktops) **share one EIP**

---

### 2.11 NAT Gateway (SNAT / DNAT)
###### [Pages 46–49, 51](<../Presentations/5. Cloud Network Solution Design.pdf#page=46>)

> [!IMPORTANT]
> **Definition**
>
> **NAT Gateway** — an address translation service for servers in a VPC: **multiple servers share one EIP** to **access the Internet** or **provide services** to the Internet.

> [!WARNING]
> **Rule**
>
> - Need to **provide a service** to the Internet → you can bind an EIP to the server
> - Only need to **access the Internet** → binding an EIP to the server is **not recommended**
> - Need to access the Internet **without the servers being directly reachable** → **NAT Gateway**

| Type | Direction | How it works |
|---|---|---|
| **SNAT** (Source NAT, p. 47) | **Inside → Internet** (outbound) | Public NAT gateway + **SNAT rule** (EIP + subnet); the subnet's route table has a route to the gateway |
| **DNAT** (Destination NAT, p. 48) | **Internet → inside** (inbound) | Servers in one/different AZs of a VPC **use one EIP** to provide services; **IP mapping and port mapping** |

**Advantages of a public NAT gateway:**
- **Security** — **the servers' private IPs are not exposed**
- **Ease-of-use** — managed by Huawei Cloud → HA and throughput are guaranteed

- SNAT and DNAT can use **the same EIP**, ❗ except for a DNAT rule with **Port Type = All ports**

**Recommendations (p. 49):**
- For security, **don't bind an EIP directly to a VM** → use a NAT Gateway
- **DNAT** lets you fully use EIP ports; in most cases **DNAT can be replaced by ELB**

---

### 2.12 Elastic Network Interface and Virtual IP
###### [Pages 52–53](<../Presentations/5. Cloud Network Solution Design.pdf#page=52>)

#### Elastic Network Interface (p. 52)
- Attached to an ECS for network communication
- Can be **moved between ECSs in the same VPC**; does not have to be in the same subnet as the ECS
- ❗ The ECS's **primary network interface cannot be detached**
- Associated with: **private IP, EIP, security group, MAC address**
- Extended network interfaces are used for: **security isolation, failover, license transfer**

#### Virtual IP (p. 53) ⭐
- Bind/unbind to an ECS
- Assigned **from a subnet**; bound **only to resources in the same subnet**
- Bound to the ECS's **primary network interface**
- Scenario: **active/standby ECS switchover** — if the active fails, the VIP moves to the standby (e.g. VIP `10.10.1.10`, active `10.10.1.11`, standby `10.10.1.12`)

---

### 2.13 DNS — Domain Name Service
###### [Pages 54–57](<../Presentations/5. Cloud Network Solution Design.pdf#page=54>)

> [!IMPORTANT]
> **Definition**
>
> **DNS** — a highly available, scalable **authoritative** DNS service: translates domain names into IP addresses.

**Characteristics (p. 54):**
- **High performance** — a single node handles **millions** of queries simultaneously
- **Robust security** — built-in **DDoS mitigation**, works with **Anti-DDoS**
- **Private DNS resolution** — your own authoritative DNS in a VPC, records **not visible on the Internet**; faster, lower latency, protection against **DNS spoofing**
- **Reverse resolution** — **PTR records** (IP → name) to fight **spam**

**Private DNS scenarios (p. 55):**
- Managing server **hostnames** (dev, test, prod)
- **Cloud server switchover** (web applications)
- Access to cloud services (**SMN, OBS**)
- **DR** — active/standby switchover via domain names
- **Nearby access** — DNS resolution takes priority over local

| | **Public DNS** (p. 56) | **Private DNS** (p. 57) |
|---|---|---|
| What it resolves | `www.example.com` → public IP (`1.2.3.4`) | `ecs.com` → private IP (`192.168.1.1`) **within one or more VPCs** |
| Purpose | Routing traffic **over the Internet** | ECS-to-ECS communication **without the Internet** |
| Features | Without **real-name authentication** and a **license**, the site is inaccessible | When an IP changes, **only the record sets** change; easy to move to a cluster |

---

## 3. Five Principles of Network Architecture
###### [Pages 59–65](<../Presentations/5. Cloud Network Solution Design.pdf#page=59>)

Five principles: **Security · Reliability · Performance · Cost-effectiveness · Maintainability**

### 3.1 Security (p. 61)
| Aspect | Measures |
|---|---|
| **Data security** | **Static** — encryption with keys and key management; **Dynamic** — transmission is **not controlled by the VPC**, encrypt via **TLS, HTTPS, IPsec, VPN** |
| **Network & application security** | A VPC **does not provide identity-based** connectivity — the VPC is for internal communication and **isolation**; **least privilege**, isolation by default, **minimum network openness**; **OS firewall** on ECS; **Network ACL** — traffic between subnets; **EIP** — Internet traffic; **route tables** — access between VPCs; **Security groups** — partially replace identity-based control at the network level |
| **Event response** | **Identification** (automatic risk detection); **Response** (according to contingency plans, plan adjustment); **Drills** (exercises to validate the plans) |
| **Auditing & logging** | **LTS** centrally collects **VPC flow logs**; **CTS** logs **VPC changes** |

### 3.2 Reliability (p. 62)
- The core VPC components are **distributed software**, **no single point of failure**
- Some components correspond to real devices — HA is either built in or needs to be designed
- **VPN gateway** — HA is **built in**
- **NAT gateway** — can be deployed **across multiple AZs**, or use **multiple NAT gateways**
- **BGP** — transparent line switchover on failure
- **VPN + Direct Connect** for HA (if allowed by standards); if **not compliant** → **two Direct Connects**
- A **balance** between availability and cost is needed

### 3.3 Performance (p. 63)
- **Monitoring** is key to performance control
- Understand application performance → choose components
- Two main factors: **latency and bandwidth**
- ❗ **A VPC is SDN; it is NOT a bottleneck**
- **VPN gateways, NAT gateways, VPC endpoints** have performance limits

### 3.4 Cost-effectiveness (p. 64) ⭐
- The core VPC components are **free**
- **Charged**: **VPN gateways, NAT gateways, VPC endpoints**
- **A NAT gateway is billed per day** → there's no point stopping/starting it during the day
- Carefully estimate **bandwidth costs**
- Understand traffic patterns; **CDN** and optimizing data exchange reduce costs
- Use **traffic packages, bandwidth packages, enhanced 95th percentile billing** for fluctuating loads
- Direct Connect: if **1 Gbit/s** isn't needed right away → **shared bandwidth**; make the most of purchased bandwidth

### 3.5 Maintainability (p. 65)
- **Address planning**: IP conflicts break connectivity; IPs can identify product line / prod / test; running out of IPs → **secondary CIDR** for the VPC or **multiple subnets**
- **Connectivity and openness** — according to application requirements: connectivity **increases cost** and complexity, verify it's necessary; open ports following the principle of **minimum network openness**
- **Operations**:
  - Console + **O&M automation with scripts** (full SDN)
  - Open **port 22** in the security group via a bastion host script and **close it after work**
  - **Automated deployment tools** reduce errors
  - Scripts to check configurations and **CTS logs** for changes
  - **VPC flow logs** to track access

---

## 4. Design Cases and Practices
###### [Page 67](<../Presentations/5. Cloud Network Solution Design.pdf#page=67>)

**Case:** in a complex environment, **one VPC = one independent system** (isolation). VPCs: Production, R&D, Test, **IoV**, **Public VPC** (DNS/NTP, **bastion host**), VPC for financial services.

Discussion questions and answer guidelines:
- **A.** Connectivity between VPCs in one region? → **VPC Peering** (few VPCs) or **Enterprise Router** (many VPCs, simpler routing)
- **B.** Public VPC — O&M security safeguard. What should it connect to? → Practically **all VPCs** that need DNS/NTP and access via the **bastion host**; connect only the necessary subnets, with restrictions via **security groups / network ACLs** (minimum openness)
- **C.** Should all VPCs be connected to each other? → **No**: connect only where there's a **real business need** (e.g. prod ↔ financial services), and **isolate test/R&D from production**. Connectivity = cost and complexity

---

## Quiz
> [!IMPORTANT]
> **(Single-choice) Which of the following network services allows resources in different VPCs to communicate with each other over a private network and allows a cloud service to access the specified port when accessing backend resources in the peer VPC?**
>
> A. VPC Peering
> B. VPCEP
> C. Cloud Connect
> D. ELB
>
> <details><summary>Answer</summary>
>
> **B — VPCEP**. The key phrase is "**specified port**": VPC Endpoint exposes **only the ports of a specific service**. Peering opens access to **all** VPC resources; Cloud Connect is a cross-region network; ELB is load balancing.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Two VPCs in different regions need to communicate over a high-quality, compliant private network. Which service is the best choice?**
>
> A. VPC Peering  B. Cloud Connect  C. NAT Gateway  D. EIP
>
> <details><summary>Answer</summary>
>
> **B — Cloud Connect**. VPC Peering works **only within one region**.
>
> </details>

> [!IMPORTANT]
> **(True/False) Two VPCs with overlapping CIDR blocks can be connected using a VPC peering connection.**
>
>
> <details><summary>Answer</summary>
>
> **False** — CIDRs must not overlap. Overlap is allowed by **VPC Endpoint**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Multiple ECSs without EIPs need to access the Internet, and must not be directly reachable from the Internet. What should be used?**
>
> A. Bind an EIP to each ECS  B. NAT Gateway with an SNAT rule  C. NAT Gateway with a DNAT rule  D. VPC Endpoint
>
> <details><summary>Answer</summary>
>
> **B — SNAT**. DNAT is for inbound traffic.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) How many reserved IP addresses does each VPC subnet have?**
>
> A. 2  B. 3  C. 5  D. 8
>
> <details><summary>Answer</summary>
>
> **C — 5**: network, gateway (.1), system interface (.253), DHCP (.254), broadcast (.255).
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which VPC-related components are charged?**
>
> A. VPC  B. VPN gateway  C. NAT gateway  D. VPC endpoint  E. Subnet
>
> <details><summary>Answer</summary>
>
> **BCD**. The core VPC components (VPC, subnet, route table, security group) are free.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Compared with VPN, which is an advantage of Direct Connect?**
>
> A. Can be used out of the box  B. Lower cost  C. Lower latency and better compliance  D. Uses the Internet
>
> <details><summary>Answer</summary>
>
> **C**. A, B, D are characteristics of VPN.
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - 3 groups: **access** (ELB, EIP, NAT) · **cloud** (VPC, DNS, VPCEP) · **hybrid** (VPN, Direct Connect, Cloud Connect)
> - 5 scenarios: within a VPC → **subnet/route**; VPC↔VPC in a region → **Peering / ER / VPCEP**; data center → **VPN / Direct Connect**; between regions → **Cloud Connect**; Internet → **EIP / NAT / DNS**
> - **VPC** — isolated SDN, **region-specific**; by default VPCs are **not connected** even within one region; region — closer to users
> - **Single VPC** — connectivity over isolation, small team, HPC/low latency. **Multiple VPCs** — in most cases (prod/test). **Projects** — MSP, cost accounting. **Accounts** — large organizations with independent IT
> - CIDR: **10.0.0.0/8–24, 172.16.0.0/12–24, 192.168.0.0/16–24**; not too large, not too small, with headroom
> - Subnet: **5 reserved IPs** (.0, .1, .253 system, .254 DHCP, .255); /24 → **251**; subnets don't overlap; a subnet can be used **from different AZs**; 1 subnet = 1 node type
> - Route table: a subnet has **exactly one**; a default route table always exists; **default routes can't be modified/deleted**
> - **VPN**: IPsec over the **Internet**; **1 VPN gateway ↔ 1 VPC**, 1 VPN gateway ↔ 1 remote gateway; local/remote subnets **don't overlap**
> - **Direct Connect**: dedicated line; **connection** (physical) → **virtual interface** → **virtual gateway** (multiple VPCs per VGW); compliance, stability, lower traffic costs; slow to set up
> - **Peering**: free, **one region only**, **cross-account** possible (accept the request), **CIDRs don't overlap**, 1 peering per VPC pair, routes needed in both directions
> - **ER**: cloud router, **BGP**, route learning, hub-and-spoke; 4 VPCs without ER = 6 peerings / 12 routes; multiple VPCs share **one Direct Connect/VPN**; VPN as backup for DC
> - **VPCEP**: endpoint service (provider) + endpoint (consumer); **no EIP**; **CIDRs can overlap**; **unidirectional**; no routes needed; exposes **only ports**; ready in seconds
> - **Cloud Connect**: cross-region; defaults **6 instances/region, 6 regions, 1 VPC → 1 cloud connection, 50 CIDRs**
> - **EIP**: public IPv4; bind/unbind is instant; billing **by bandwidth / by traffic / yearly-monthly / packages**; to ECS, ELB, NAT
> - **NAT**: **SNAT** = outbound (servers hidden), **DNAT** = inbound (port mapping); SNAT+DNAT can share an EIP, except DNAT "All ports"; **DNAT is usually replaced by ELB**; don't attach an EIP directly to a VM
> - **Virtual IP**: from a subnet, on the primary NIC, for **active/standby** switchover. The primary NIC **can't be detached**
> - **DNS**: public (over the Internet, license required) / **private** (within a VPC, spoofing protection); **PTR** — reverse resolution against spam
> - **Security**: LTS ← **VPC flow logs**, CTS ← VPC changes; TLS/HTTPS/IPsec; minimum openness
> - **Reliability**: VPN gateway — HA built in; NAT — multi-AZ; **BGP**; VPN + DC or **2 × DC**
> - **Performance**: **VPC is not a bottleneck**; limits on VPN/NAT/VPCEP; latency + bandwidth
> - **Cost**: **VPN, NAT, VPCEP** are charged; **NAT — per day**; packages, **95th percentile**; shared bandwidth for DC
> - **Maintainability**: secondary CIDR, open port 22 and **close it**, automated deployment, CTS, flow logs

## Acronyms
**VPC** Virtual Private Cloud · **VPCEP** VPC Endpoint · **VPN** Virtual Private Network · **IPsec** Internet Protocol Security · **ER** Enterprise Router · **BGP** Border Gateway Protocol · **EIP** Elastic IP · **ELB** Elastic Load Balance · **NAT** Network Address Translation · **SNAT** Source NAT · **DNAT** Destination NAT · **DNS** Domain Name Service · **PTR** Pointer Record · **CIDR** Classless Inter-Domain Routing · **DHCP** Dynamic Host Configuration Protocol · **ACL** Access Control List · **AZ** Availability Zone · **ECS** Elastic Cloud Server · **BMS** Bare Metal Server · **EVS** Elastic Volume Service · **OBS** Object Storage Service · **SMN** Simple Message Notification · **LTS** Log Tank Service · **CTS** Cloud Trace Service · **CDN** Content Delivery Network · **MSP** Managed Service Provider · **TLS** Transport Layer Security · **HPC** High-Performance Computing · **O&M** Operations and Maintenance · **IoV** Internet of Vehicles · **NTP** Network Time Protocol
