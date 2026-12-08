---
tags: [huawei, cloud, exam, chapter-7, security, iam, waf, anti-ddos, hss, dew, cts, secmaster]
source: "7. Cloud Security Solution Design.pdf"
---

# Chapter 7 — Cloud Security Solution Design

> [!NOTE]
> **Source**
>
> [7. Cloud Security Solution Design.pdf](<../Presentations/7. Cloud Security Solution Design.pdf>) (69 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. List Huawei Cloud's security services and **which layer** they belong to
> 2. Understand the **security model** (Shared Responsibility Model)
> 3. Know the functions and scenarios of each service: **Security Group, Network ACL, Anti-DDoS, AAD, WAF, HSS, IAM, CBH, DEW, CCM, DBSS, CTS, SecMaster**

## Contents
1. [1. Huawei Cloud Security Services](#1-huawei-cloud-security-services) — p. 5
2. [2. Security Model](#2-security-model) — pp. 7–9
3. [3. Access Layer Network Security](#3-access-layer-network-security) — pp. 11–23
   - [3.1 Security Group](#31-security-group)
   - [3.2 Network ACL](#32-network-acl)
   - [3.3 DDoS and Anti-DDoS](#33-ddos-and-anti-ddos)
   - [3.4 AAD — Advanced Anti-DDoS](#34-aad--advanced-anti-ddos)
   - [3.5 WAF — Web Application Firewall](#35-waf--web-application-firewall)
4. [4. Application Security — HSS](#4-application-security--hss) — pp. 25–28
5. [5. Access Control Security](#5-access-control-security) — pp. 30–48
   - [5.1 IAM — basics](#51-iam--basics)
   - [5.2 IAM Policy and authorization](#52-iam-policy-and-authorization)
   - [5.3 IAM Agency](#53-iam-agency)
   - [5.4 Identity Federation](#54-identity-federation)
   - [5.5 IAM Best Practices and limitations](#55-iam-best-practices-and-limitations)
   - [5.6 CBH — Cloud Bastion Host](#56-cbh--cloud-bastion-host)
6. [6. Data Layer Security](#6-data-layer-security) — pp. 50–57
7. [7. Audit, Tracking, and Incident Response](#7-audit-tracking-and-incident-response) — pp. 59–65
8. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Huawei Cloud Security Services
###### [Page 5](<../Presentations/7. Cloud Security Solution Design.pdf#page=5>)

> [!IMPORTANT]
> **⭐ Security services by layer**
>
> | Layer | Services | What they protect |
> |---|---|---|
> | **Access layer network security** | **Anti-DDoS, AAD** (Advanced Anti-DDoS), **WAF** | Traffic from the Internet to services |
> | **Service layer security** | **HSS** (Host Security Service) | Servers: ECS, BMS, containers |
> | **Data layer security** | **DEW** (Data Encryption Workshop), **DBSS** (Database Security Service), **CCM** (Cloud Certificate Manager) | Data in EVS, OBS, SFS, RDS |
> | **Access control security** | **IAM** (Identity and Access Management), **CBH** (Cloud Bastion Host) | Access by users and O&M staff |
> | **Audit and tracking** | **CTS** (Cloud Trace Service), **SecMaster** | Operation audit, security operations |

---

## 2. Security Model
###### [Pages 7–9](<../Presentations/7. Cloud Security Solution Design.pdf#page=7>)

### 2.1 Systematic Security Design (p. 7)
7 elements of the systematic approach:
1. **Physical infrastructure security**
2. **Network and application security**
3. **Access control**
4. **Data security**
5. **Audit and tracking**
6. **Incident response**
7. **Compliance standards**

### 2.2 ⭐ Shared Responsibility Model (p. 8)
> [!IMPORTANT]
> **Principle**
>
> **Huawei Cloud** is responsible for **security OF the cloud** — providing secure services.
> **The customer (tenant)** is responsible for **security IN the cloud** — using the services securely.

| Huawei Cloud (green) | Customer (blue) |
|---|---|
| **Physical infrastructure**: Regions, AZs, Edge locations | **Tenant data** |
| **Infrastructure services**: Compute, Storage, Network, Database | **Client-side encryption** and data integrity authentication |
| **Huawei Cloud platform services** and applications | **Server-side encryption** (file system / data) |
| **Huawei Cloud IAM** | **Network traffic protection** (encryption / integrity / identity) |
| | **Tenant IAM**, **tenant platform services**, **tenant applications** |
| | **Custom configurations**: virtual networks, gateways, advanced protection, platforms, applications, data, identity management, key management |

> [!TIP]
> **How to remember**
>
> Anything the customer **can configure themselves** (data, encryption, IAM users, security groups, applications) is **the customer's responsibility**. Hardware, data centers, the platform — **Huawei Cloud**.

### 2.3 Compliance and certifications (p. 9)
**ISO 27001, ISO 20000, ISO 27018, SOC audit, PCI DSS, DJCP (MLPS), CSA-STAR Gold, Trusted Cloud Service, Cybersecurity Review (CAC), International Common Criteria EAL3+**.

| Standard | What it covers |
|---|---|
| **ISO 27001** | **Information security** management system |
| **ISO 20000** | **IT service** management |
| **ISO 27018** | Protection of **personal data** in the public cloud |
| **PCI DSS** | **Payment card** security |
| **DJCP / MLPS** | China's Multi-Level Protection Scheme |

---

## 3. Access Layer Network Security

### 3.1 Security Group
###### [Pages 11–12](<../Presentations/7. Cloud Security Solution Design.pdf#page=11>)

> [!IMPORTANT]
> **Definition**
>
> **Security group** — a set of access control rules for **ECSs** with **the same security requirements** that **trust each other**.

**Properties (p. 11):**
- **Stateful** (response traffic is allowed automatically)
- **Default security group**: ✅ **all outbound** allowed, ❌ **all inbound** denied; ECSs within the same group **can reach each other**
- **Allow and Deny** are supported; with **equal priority, Deny overrides Allow**
- Rule source: an **IP address**, an **IP range**, or **another security group**

**Best practices (p. 12) ⭐**
- **Different security groups for different tiers** of the application
- Allow **only specific protocols, ports, and sources**
- **Limit the number of rules**

> [!NOTE]
> **Example of a three-tier architecture**
>
> | Security group | Inbound rule |
> |---|---|
> | **Website SG** | Port **80**, source **0.0.0.0/0** (the whole Internet) |
> | **Application SG** | Port **8080**, source **Website SG** |
> | **Database SG** | Port **3306** (MySQL), source **Application SG** |

---

### 3.2 Network ACL
###### [Pages 13–14](<../Presentations/7. Cloud Security Solution Design.pdf#page=13>)

> [!IMPORTANT]
> **Definition**
>
> **Network ACL** — an **optional** layer of protection **for subnets**. Once subnets are associated with an ACL, you can control traffic **into and out of the subnets**.

**Properties (p. 13):**
- **No default network ACL** (none is created by default)
- **A subnet ↔ only one ACL**, but **one ACL ↔ many subnets**
- An ACL takes effect **once it is associated with a subnet**
- **Stateful** (as stated in the course materials)
- Rules have **priorities**
- **The ACL's default rules deny all inbound and outbound** traffic

#### ⭐ Security Group vs Network ACL (p. 14)

| Parameter | **Security Group** | **Network ACL** |
|---|---|---|
| Protected object | **ECS** (instance level) | **Subnets** (subnet level) |
| Actions | **Allow**; **Deny** — in some regions | **Allow and Deny** |
| Priority | On conflict — first the **first associated SG**, then the rule with the **highest priority** in it | **Only the highest-priority rule** applies |
| Application | An SG **must be selected when creating an ECS** and is applied automatically | An ACL is **not selected** when creating a subnet: create the ACL → associate subnets → add rules → enable |
| Filtering | **3-tuple**: protocol, port, peer IP | **5-tuple**: protocol, src port, dst port, src IP, dst IP |

> [!TIP]
> **How to remember**
>
> **SG** — "a guard at the door of each server" (3 parameters). **ACL** — "a barrier at the entrance to the block/subnet" (5 parameters). They are used **together** (defense in depth).

---

### 3.3 DDoS and Anti-DDoS
###### [Pages 15–17, 19](<../Presentations/7. Cloud Security Solution Design.pdf#page=15>)

> [!IMPORTANT]
> **Definitions**
>
> **DoS** (flood attack) — exhausting the target's network/system resources → legitimate users can't get service.
> **DDoS** — the attacker controls **many compromised** computers to attack the target.

#### ⭐ Types of DDoS attacks (p. 15)
| Layer | What it consumes | Examples |
|---|---|---|
| **Network layer** | **Bandwidth** (volumetric traffic) | **NTP flood** |
| **Transport layer** | Server **connection resources** | **SYN flood, ACK flood, ICMP flood** |
| **Session layer** | Server **SSL sessions** | **SSL slow connection** |
| **Application layer** | Application **processing resources** | **HTTP GET flood, HTTP POST flood** (CC attacks) |

#### Protection recommendations (p. 16)
**On the Huawei Cloud side:**
- **Blackhole policy** — if an attack **exceeds the protection capacity**, external access to the server is **blocked**
- **Cloud Native Anti-DDoS Basic (Anti-DDoS)** — **free 2 Gbit/s**, maximum **5 Gbit/s**
- Network from **multiple carriers**

**On the customer side:**
- **Minimize the attack surface**
- Flexible detection — distinguish attacks from normal behavior
- Use Huawei Cloud **anti-DDoS services**
- Have **detailed response plans**
- Report attacks to **monitoring authorities** for evidence collection

#### How Anti-DDoS works (p. 17)
Monitors traffic from the Internet to **public IPs** → detects attacks in real time → **scrubbing** according to policies **without service interruption**.
Flow: **Detection center** → **traffic diversion** to the **Scrubbing center** → **traffic injection** of clean traffic back to the data center.

**Advantages:** real-time monitoring · high-quality bandwidth · a complete **IP blacklist database** · **per-packet** detection and response **within seconds** · **enabled automatically** · **free**

#### ⭐ Multi-layer DDoS protection (p. 19)
- **Huawei Cloud hosting services** (DNS, CDN, OBS) — the **first line of defense**
- **Push the attack back layer by layer**, ideally **before the CDN**
- **Protect expensive resources (RDS) with cheap ones (ECS)**
- **WAF "sandwich" structure**: ELB → WAF → ELB → web servers
- **Security groups** to protect nodes
- Use Huawei Cloud's various **anti-DDoS** services

---

### 3.4 AAD — Advanced Anti-DDoS
###### [Page 18](<../Presentations/7. Cloud Security Solution Design.pdf#page=18>)

> [!IMPORTANT]
> **Definition**
>
> **AAD** uses a **high-defense IP** (VIP) as a **proxy** for origin servers. **All public traffic** goes to the high-defense IP → services on the origin are protected from DDoS.

**How it's connected:**
1. The service is onboarded to AAD and gets a **VIP**
2. The **DNS** record is changed: `www.xx.com = IP 1` → `www.xx.com = VIP 1`
3. AAD nodes perform **Layer-4 and Layer-7 scrubbing** and forward clean traffic to the web servers

| | **Anti-DDoS** (Basic) | **AAD** |
|---|---|---|
| Price | **Free** | Paid |
| Capacity | **2 Gbit/s** (max 5) | Much higher |
| Mechanism | Scrubbing of traffic to the EIP | **Proxy via a high-defense IP**, DNS change |
| Layers | Network/transport | **L4 + L7** |

---

### 3.5 WAF — Web Application Firewall
###### [Pages 20–23](<../Presentations/7. Cloud Security Solution Design.pdf#page=20>)

> [!IMPORTANT]
> **Definition**
>
> **WAF** analyzes **website traffic**, detects **malicious requests and unknown threats**, and protects origin servers from attacks and intrusions.

**Scenarios (p. 21):**
| Scenario | Protection |
|---|---|
| **Standard protection** | **Data breaches** — protection against leaks via **injection** attacks; **Web shell detection** — protects pages from tampering |
| **Online promotions** | **CC attack protection** — blocks masses of malicious requests (site availability) |
| **Zero-day vulnerabilities** | **Instant update** of preset rules after new vulnerabilities are disclosed |

> ❗ WAF must be deployed **before the service goes live**.

**How it works (p. 22):**
- The website is **onboarded to WAF** in the console → **all requests go to WAF first** → WAF filters attacks → normal traffic goes to the origin
- **Back-to-source** — forwarding traffic from WAF to the origin; WAF uses **back-to-source IPs**
- The client sees **WAF's IP** → **the origin server's IP is hidden**
- Protects servers **both in Huawei Cloud and outside it**

#### ⭐ WAF + AAD (p. 23)
| | **AAD** | **WAF** |
|---|---|---|
| Protects against | **DDoS** (NTP flood, SYN flood) | **Web attacks**: **SQL injection, XSS, web shells** |

Chain: **Browser/App → AAD → WAF → Origin server** — **two layers of protection**: AAD scrubs traffic → WAF blocks web attacks.

---

## 4. Application Security — HSS
###### [Pages 25–28](<../Presentations/7. Cloud Security Solution Design.pdf#page=25>)

> [!IMPORTANT]
> **Definition**
>
> **HSS (Host Security Service)** protects **server workloads** in **hybrid and multi-cloud** data centers. Combines **server security, container security**, and **Web Tamper Protection (WTP)**.

**⭐ HSS functions (pp. 26–27):**
1. Real-time **vulnerability detection**
2. Checking **passwords, policies, configurations** for compliance with **DJCP MLPS** (baseline check)
3. Real-time **intrusion detection** and alarms
4. Scanning container **images and repositories** for vulnerabilities, malicious files, risks
5. **Web Tamper Protection** — detects web page tampering with **automatic remote backup** (static and dynamic pages). It's recommended to store static content in **OBS**
- Also: **asset management** (inventory of software, ports, processes, accounts)

**How it works (p. 28):**
| Component | Role |
|---|---|
| **Console** | Visual platform: centralized configuration, status, and scan results of servers **in the region** |
| **HSS cloud protection center** | **AI, ML**, algorithms for risk analysis; multiple **antivirus engines** |
| **Agent** | Scans all servers **daily at 00:00**; monitors security; reports to the center: insecure configurations, intrusion traces, lists of software, ports, processes |

Deployment: **Huawei Cloud, hybrid, other public clouds, private cloud, data centers**.

> [!WARNING]
> **HSS vs WAF**
>
> **HSS** — **host** protection (vulnerabilities, intrusions, baseline, WTP, containers). **WAF** — **web traffic** protection (SQL injection, XSS, **CC attacks**). CC attack protection is **WAF**, not HSS!

---

## 5. Access Control Security

### 5.1 IAM — basics
###### [Pages 30–33](<../Presentations/7. Cloud Security Solution Design.pdf#page=30>)

> [!IMPORTANT]
> **Definition**
>
> **IAM (Identity and Access Management)** — permission management for secure access control to cloud services and resources.

**Functions (p. 30):**
- **Identity authentication** and **access management**
- **Refined (fine-grained) permissions management**
- **Huawei Cloud service authorization** (delegation to services)
- **Identity federation** with external IdPs

**Identity credentials (p. 31):** the account password **must not be shared** with the team → **IAM users** with their own credentials are created. Flow: create an IAM user → issue a credential → the user calls a service → IAM verifies the credential → access.

#### ⭐ Authentication methods (p. 32)
| Method | Details |
|---|---|
| **Password authentication** | Console login: **account name + IAM username + password** |
| **Key authentication (AK/SK)** | Each IAM user can have up to **2 pairs** of access keys; **AK = 20 characters**, **SK = 40 characters**; ❗ **for API access only** |

#### Permissions management (p. 33)
- **IAM user group** — a set of IAM users
- **A user can belong to multiple groups**
- Groups simplify permission management (permissions are assigned to the **group**)
- Best practice: **Principle of Least Privilege (PoLP)**

---

### 5.2 IAM Policy and authorization
###### [Pages 34–35](<../Presentations/7. Cloud Security Solution Design.pdf#page=34>)

- Permissions are described in **JSON documents**; documents can be reused in policies
- **System-defined policies** — maintained by **Huawei Cloud**
- **Custom policies** — maintained by the **user**

```json
{
  "Version": "1.1",
  "Statement": [
    {
      "Action": ["iam:*:get*", "iam:*:list*", "iam:*:check*"],
      "Effect": "Allow"
    }
  ]
}
```

> [!IMPORTANT]
> **Policy elements**
>
> | Element | Question |
> |---|---|
> | **Principal** | **To whom** permissions are granted |
> | **Action** | **Which actions** |
> | **Resource** | **On which resources** |
> | **Condition** | **Additional conditions** for authorization |
> | **Effect** | **Allow or Deny** |

#### ⭐ Permission evaluation process (p. 35)
```
Request → policy filter → Any Deny? ──Yes──► DENY
                              │No
                              ▼
                          Any Allow? ──Yes──► ALLOW
                              │No
                              ▼
                            DENY (implicit)
```
> **An explicit Deny always wins.** If there is neither a Deny nor an Allow → **Deny by default**.

---

### 5.3 IAM Agency
###### [Pages 36–39](<../Presentations/7. Cloud Security Solution Design.pdf#page=36>)

> [!IMPORTANT]
> **Agency (delegation)**
>
> - **No static credentials**
> - **Inherits permissions** from attached policies
> - Allows delegating permissions to:
>   - **Huawei Cloud services** (e.g. ECS, GES)
>   - **other Huawei Cloud accounts**
>   - **external identity providers**

#### ⭐ Scenario: a Python application on ECS reads OBS (pp. 37–38)
| Option | Assessment |
|---|---|
| Create an IAM user with OBS permissions, **store the AK/SK on the ECS** | ❌ Risk of static key leakage |
| Create an **agency** with OBS permissions and **associate it with the ECS** | ✅ **Recommended** — no keys stored |

Steps: **1)** grant the agency permission to call the OBS API → **2)** associate the agency with the ECS — applications on the ECS get the agency's permissions.

**Cross-account scenario (p. 39):** IAM user A-1 (account A), whose group has **no** OBS permissions → **switch role** to an agency created by account B → access to **account B's OBS**.

---

### 5.4 Identity Federation
###### [Pages 40–41](<../Presentations/7. Cloud Security Solution Design.pdf#page=40>)

- IAM supports IdPs compatible with **SAML 2.0** and **OpenID Connect (OIDC)**
- Enterprise accounts log in to Huawei Cloud via **SSO (single sign-on)**
- **Simplifies account management** (no need to create an IAM user for everyone)

**Federation via an agency (p. 41):** your own data center (**LDAP/AD**) → an **identity proxy server** verifies identity and permissions → requests from IAM → obtains **temporary AK/SK + token** via the agency → access to **OBS, SMN, CSMS (DEW)**, etc.

---

### 5.5 IAM Best Practices and limitations
###### [Pages 42–43](<../Presentations/7. Cloud Security Solution Design.pdf#page=42>)

> [!IMPORTANT]
> **⭐ IAM Security Best Practices (p. 42)**
>
> ❗ **Account (root)** permissions are **not managed by IAM**, therefore:
> - **Don't use the account** for everyday tasks
> - **Don't create an access key** for the account
> - Enable **login protection** (2FA: **SMS, email, virtual MFA**) for everyone
> - Create an **IAM user with administrator permissions** and work as that user
> - Enable **operation protection** for sensitive operations
> - Set a **strong password policy**
> - Set a **password expiration period**

> [!WARNING]
> **IAM limitation (p. 43)**
>
> IAM controls access **only to Huawei Cloud services**. IAM does **NOT manage**:
> - **server logins** (→ **CBH**)
> - **DB access** (→ DBSS, passwords in DEW/CSMS)
> - **application credentials** (→ **CSMS** in DEW)

---

### 5.6 CBH — Cloud Bastion Host
###### [Pages 44–48](<../Presentations/7. Cloud Security Solution Design.pdf#page=44>)

> [!IMPORTANT]
> **Definition**
>
> **CBH** — a solution for **secure server login**: monitors O&M actions on each resource, detects **suspicious actions** in real time, protects against unauthorized access by **external and internal** users, sends alarms. Two functions: **Access control** + **Operation audit**.

Users: HQ and branch employees, **temporary** and **third-party** O&M staff → CBH → servers, network devices, cloud servers, applications, DBs.

| Scenario | What it provides |
|---|---|
| **1. Asset management** (p. 46) | The admin and users they create → **role-based** permissions; **a single login to CBH** — manage all assets **without repeated logins** (SSO) |
| **2. O&M audit** (p. 47) | **Real-time monitoring** of O&M; violation detection, alerts, **blocking of dangerous commands**; logging, search, audit |
| **3. Security and compliance** (p. 48) | Compliance with the **Cybersecurity Law** and **DJCP (MLPS)**; support for major protocols; **detailed audit** of operations |

---

## 6. Data Layer Security
###### [Pages 50–57](<../Presentations/7. Cloud Security Solution Design.pdf#page=50>)

### 6.1 Envelope Encryption (p. 50) ⭐
- Two types of keys:
  - **DEK** (Data Encryption Key) — **encrypts data**
  - **CMK** (Customer Master Key) — **encrypts the DEK**
- **Ciphertext and the encrypted DEK are stored together** → easy to manage
- Losing a DEK — **limited damage**
- Question: how do you store the **CMK** securely? → **DEW / KMS**

```
Data + DEK → Encrypted data
DEK  + CMK → Encrypted DEK      (the CMK never leaves DEW)
```

### 6.2 DEW — Data Encryption Workshop (pp. 51–53) — static data security

| DEW component | Purpose |
|---|---|
| **KMS** — Key Management Service | Key management: **CMKs are used only inside DEW**; generating, encrypting, decrypting DEKs |
| **CSMS** — Cloud Secret Management Service | **Centralized storage of DB and server passwords**; access via an **IAM agency** |
| **KPS** — Key Pair Service | Management of **SSH key pairs** for server login |
| **Dedicated HSM** | A **dedicated hardware** security module |

**Encrypting large data via KMS (p. 52):** request a DEK → receive the DEK (plaintext + encrypted with the CMK) → encrypt the data → **securely store** the encrypted key. DEW can: **create, encrypt, decrypt DEKs**.

**⭐ Keyless architecture with CSMS (p. 53):**
- The system **stores no secrets at all**
- **IAM agency** is the core of authorization
- Via the agency, the application obtains the **DB password from CSMS** → connects to **RDS**; to LTS, OBS, Cloud Eye — using AK/SK issued via the agency

### 6.3 CCM — Cloud Certificate Manager (pp. 54–55) — dynamic data security
> [!IMPORTANT]
> **Definition**
>
> **CCM** — management of the **entire lifecycle of digital certificates**. Includes:
> - **SCM** (SSL Certificate Manager) — public SSL certificates
> - **PCA** (Private Certificate Authority) — a private CA
>
> Certificates are deployed on **ELB, WAF, website servers, CDN** → **HTTPS** for browsers and mobile.

#### ⭐ SSL certificate types (p. 55)
| Type | Level | What the CA verifies | For whom | Verification time |
|---|---|---|---|---|
| **DV** — Domain Validated | Low | **Domain ownership only** | **Test** sites, personal | **A few hours** |
| **OV** — Organization Validated | High | **Organization + domain** (standard process) | Education, government, Internet companies, SMBs, **e-commerce** | **3–5 business days** |
| **EV** — Extended Validated | **Highest** | **Organization + domain** (strict process) | **Banks, insurers, finance**, large companies | **7–10 business days** |

CAs: DigiCert, GeoTrust, GlobalSign, CFCA, TrustAsia, vTrus.

### 6.4 DBSS — Database Security Service (pp. 56–57)
> [!IMPORTANT]
> **Definition**
>
> **DBSS** — intelligent DB protection based on **ML and big data**: DB **auditing**, **SQL injection** detection, identification of **dangerous operations**.

**Features (p. 56):**
- Requires an **agent** in the protected DB
- Audits in **out-of-path** mode (not inline, doesn't affect traffic)
- The DBSS instance and the protected DB are **in the same VPC**
- Audits: **RDS**, **self-built DBs** on Huawei Cloud, and some **external** DBs
- The agent uses **≤ 5% CPU** and **≤ 300 MB RAM**

**Functions (p. 57):** **Anomaly monitoring · Audits · Logs · Real-time alarms**

---

## 7. Audit, Tracking, and Incident Response
###### [Pages 59–65](<../Presentations/7. Cloud Security Solution Design.pdf#page=59>)

### 7.1 CTS — Cloud Trace Service (pp. 59–61)
> [!IMPORTANT]
> **Definition**
>
> **CTS** records **requests and results of operations (API calls)** on cloud service resources for **querying, auditing, and backtracking**.

Flow: operations on ECS/VPC/EVS → services **report traces** to CTS → traces can be viewed, **transferred to OBS** and **LTS**.

**Scenarios:**
- **Compliance audit / security analysis** — **who** (user), **from which IP**, **did what**; behavior analysis; **notifications** about key operations
- **Resource tracking** — resource changes and their results
- **Fault locating** — find the root cause of a failure (e.g. deletion of a system disk → failed ECS expansion)

### 7.2 SecMaster (pp. 62–65)
> [!IMPORTANT]
> **Definition**
>
> **SecMaster** — a next-generation **cloud-native security operations platform**: management of **cloud assets, security situation, security information and incidents**, **security orchestration and automatic response** (SOAR).

**5 functions:**
| # | Function | Essence |
|---|---|---|
| 1 | **Log collection & asset management** | **Codeless**, no blind spots; automatic **asset inventory** and checking of service configurations |
| 2 | **Security governance** | Fast **security & compliance** checks; a report **in a couple of clicks** |
| 3 | **Situational awareness** | **Everything on one screen** (Large Screen): before/during/after an incident |
| 4 | **Threat operations** | Correlation with **hundreds of millions** of threat intelligence items per day; fewer false alarms; detection models and **playbooks** |
| 5 | **Security orchestration** | Built-in playbooks automatically handle **> 99% of incidents within minutes**; **drag-and-drop** orchestration |

> [!TIP]
> **CTS vs SecMaster**
>
> **CTS** — the "black box": **who did what** to resources (API audit). **SecMaster** — the "control center": collects data from **all** security services, analyzes threats, and **responds automatically**.

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Huawei Cloud provides a wide range of security services, such as HSS and WAF to help defend against risks and threats on websites, servers, and web applications. Which of the following are functions of HSS?**
>
> A. Asset management
> B. Multi-vulnerability detection
> C. CC attack protection
> D. Web tamper protection
>
> <details><summary>Answer</summary>
>
> **ABD**. HSS: asset management, vulnerability detection, intrusion detection, baseline check, **WTP**. **CC attack protection is a WAF function**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which statement about the default security group is correct?**
>
> A. Allows all inbound and outbound traffic
> B. Denies all inbound traffic and allows all outbound traffic
> C. Denies all inbound and outbound traffic
> D. Allows all inbound traffic and denies outbound traffic
>
> <details><summary>Answer</summary>
>
> **B**. (The default rules of a **network ACL** deny both inbound and outbound → option C.)
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service mainly protects against SQL injection, XSS and web shells?**
>
> A. Anti-DDoS  B. AAD  C. WAF  D. HSS
>
> <details><summary>Answer</summary>
>
> **C — WAF**. AAD/Anti-DDoS — DDoS (NTP/SYN flood).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What is the recommended way for an application on an ECS to access OBS?**
>
> A. Store the account's AK/SK on the ECS
> B. Create an IAM user and store its AK/SK on the ECS
> C. Create an IAM agency with OBS permissions and associate it with the ECS
> D. Make the bucket public
>
> <details><summary>Answer</summary>
>
> **C** — an agency, with no static credentials.
>
> </details>

> [!IMPORTANT]
> **(True/False) If an IAM policy contains both an explicit Allow and an explicit Deny for the same action, access is allowed.**
>
>
> <details><summary>Answer</summary>
>
> **False** — **an explicit Deny always wins**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which SSL certificate type is recommended for banks and financial institutions?**
>
> A. DV  B. OV  C. EV  D. Self-signed
>
> <details><summary>Answer</summary>
>
> **C — EV** (highest level, 7–10 business days).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service records API calls on cloud resources for auditing and fault locating?**
>
> A. SecMaster  B. CTS  C. LTS  D. CBH
>
> <details><summary>Answer</summary>
>
> **B — CTS**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which IAM statement is correct?**
>
> A. IAM manages server logins and database passwords
> B. AK/SK can be used to log in to the console
> C. Each IAM user can have up to two access key pairs
> D. The account (root) permissions are managed by IAM
>
> <details><summary>Answer</summary>
>
> **C**. A — IAM manages only Huawei Cloud services; B — AK/SK are **for API only**; D — account permissions are **not managed by IAM**.
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - Layers: **Access** (Anti-DDoS, AAD, WAF) · **Service** (HSS) · **Data** (DEW, DBSS, CCM) · **Access control** (IAM, CBH) · **Audit** (CTS, SecMaster)
> - **Shared responsibility**: Huawei — security **OF** the cloud (infrastructure, platform); customer — security **IN** the cloud (data, encryption, IAM users, network, applications, configurations)
> - Certifications: **ISO 27001/20000/27018, SOC, PCI DSS, DJCP (MLPS), CSA-STAR, EAL3+**
> - **Security group**: for **ECS**, **stateful**, default: **out — allow all, in — deny all**; mutual access within the group; Deny > Allow at equal priority; source = IP / range / SG; **3-tuple**; different SGs per tier (80 → 8080 → 3306)
> - **Network ACL**: for **subnets**, **optional**, **no default ACL**; subnet ↔ 1 ACL, ACL ↔ many subnets; default rules — **deny all in & out**; **5-tuple**; Allow + Deny; only the highest priority applies
> - **DDoS layers**: network (**NTP flood**) · transport (**SYN/ACK/ICMP flood**) · session (**SSL slow**) · application (**HTTP GET/POST flood**)
> - **Anti-DDoS Basic**: **free, 2 Gbit/s (max 5)**, automatic; **blackhole** when exceeded; detection → diversion → scrubbing → injection
> - **AAD**: **high-defense IP (VIP)** as a proxy, **DNS change**, L4 + L7 scrubbing
> - Multi-layer protection: first line — **DNS/CDN/OBS**; stop the attack **before the CDN**; **cheap ECSs protect expensive RDS**; **WAF sandwich**
> - **WAF**: SQL injection, **XSS**, **web shells**, **CC attacks**, zero-day; deploy **before going live**; **back-to-source IP**, origin IP hidden. **AAD → WAF → origin**
> - **HSS**: vulnerabilities, baseline (**MLPS**), intrusion detection, **container images**, **WTP** (+ remote backup), asset management; the agent scans at **00:00**; hybrid/multi-cloud
> - **IAM**: password (console) / **AK/SK** (API only; **2 pairs**, AK **20**, SK **40** characters); groups; **PoLP**; JSON policies — **system-defined / custom**; **Principal, Action, Resource, Condition, Effect**
> - Authorization: **explicit Deny → Deny**; otherwise Allow → Allow; otherwise **implicit Deny**
> - **Agency**: **no static keys**, delegation to **services, other accounts, IdPs**; ECS → OBS via an **agency**, not AK/SK
> - **Federation**: **SAML 2.0, OIDC**, **SSO**; via an agency — **temporary AK/SK + token**
> - Best practices: don't work as the **root account**, don't create an AK for it; **MFA** (SMS/email/virtual MFA); an admin IAM user; **operation protection**; strong passwords and expiration
> - IAM **does not manage** server logins, DB access, application credentials
> - **CBH**: bastion — **access control + operation audit**; asset management (SSO, roles), **O&M audit** (command blocking), **compliance** (Cybersecurity Law, MLPS)
> - **Envelope encryption**: the **DEK** encrypts data, the **CMK** encrypts the DEK; the CMK **never leaves DEW**
> - **DEW** = **KMS** (keys) + **CSMS** (secrets/passwords) + **KPS** (key pairs) + **Dedicated HSM**; **keyless architecture**: CSMS + IAM agency
> - **CCM** = **SCM** (SSL) + **PCA** (private CA); **DV** (domain, hours, testing) / **OV** (organization, 3–5 days, e-commerce) / **EV** (strict, 7–10 days, banks)
> - **DBSS**: agent in the DB, **out-of-path**, **same VPC**, ≤ **5% CPU**, ≤ **300 MB**; auditing, SQL injection, alarms
> - **CTS**: records **API operations** — who, IP, what; auditing, resource tracking, **root-cause analysis**; traces to **OBS/LTS**
> - **SecMaster**: SOC platform: assets, governance, **situational awareness**, threat intelligence, **playbooks: > 99% of incidents within minutes**

## Acronyms
**IAM** Identity and Access Management · **WAF** Web Application Firewall · **AAD** Advanced Anti-DDoS · **DDoS** Distributed Denial of Service · **HSS** Host Security Service · **WTP** Web Tamper Protection · **DEW** Data Encryption Workshop · **KMS** Key Management Service · **CSMS** Cloud Secret Management Service · **KPS** Key Pair Service · **HSM** Hardware Security Module · **DEK** Data Encryption Key · **CMK** Customer Master Key · **CCM** Cloud Certificate Manager · **SCM** SSL Certificate Manager · **PCA** Private Certificate Authority · **DV/OV/EV** Domain/Organization/Extended Validated · **DBSS** Database Security Service · **CBH** Cloud Bastion Host · **CTS** Cloud Trace Service · **LTS** Log Tank Service · **SG** Security Group · **ACL** Access Control List · **AK/SK** Access Key / Secret Key · **MFA** Multi-Factor Authentication · **SSO** Single Sign-On · **SAML** Security Assertion Markup Language · **OIDC** OpenID Connect · **IdP** Identity Provider · **LDAP/AD** Lightweight Directory Access Protocol / Active Directory · **PoLP** Principle of Least Privilege · **GES** Graph Engine Service · **SMN** Simple Message Notification · **NTP** Network Time Protocol · **SYN** Synchronize · **ICMP** Internet Control Message Protocol · **CC** Challenge Collapsar (HTTP flood) · **XSS** Cross-Site Scripting · **MLPS / DJCP** Multi-Level Protection Scheme · **PCI DSS** Payment Card Industry Data Security Standard · **SOC** System and Organization Controls · **EAL** Evaluation Assurance Level · **CAC** Cyberspace Administration of China · **SOAR** Security Orchestration, Automation and Response
