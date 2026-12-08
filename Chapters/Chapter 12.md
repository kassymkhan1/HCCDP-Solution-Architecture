---
tags: [huawei, cloud, exam, chapter-12, automation, iac, rfs, terraform, hcl, visual-designer]
source: "12. Automated Deployment.pdf"
---

# Chapter 12 — Automated Deployment

> [!NOTE]
> **Source**
>
> [12. Automated Deployment.pdf](<../Presentations/12. Automated Deployment.pdf>) (28 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Explain the **background** of automated deployment and **IaC**
> 2. Know the capabilities of **RFS** (Resource Formation Service) and how it works
> 3. Know the **template formats** (TF, TF.JSON, ZIP) and **key fields** (provider, resource, data, variable/output/locals)
> 4. Be able to create a **stack** via **Visual Designer** and via a **TF script**

## Contents
1. [1. About Automated Deployment](#1-about-automated-deployment) — pp. 5–8
2. [2. About RFS](#2-about-rfs) — pp. 10–19
   - [2.1 RFS — overview](#21-rfs--overview)
   - [2.2 Template formats](#22-template-formats)
   - [2.3 ⭐ Key template fields](#23--key-template-fields)
   - [2.4 Visual Designer](#24-visual-designer)
3. [3. Automated Deployment Demo](#3-automated-deployment-demo) — pp. 21–24
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. About Automated Deployment

### 1.1 How cloud services are deployed
###### [Page 5](<../Presentations/12. Automated Deployment.pdf#page=5>)
All roads lead to the **cloud service APIs**:
- **Huawei Cloud console**
- **Multi-language SDKs**
- **Command line tools — KooCLI**
- **Third-party or in-house applications**

### 1.2 Problems with manual deployment
###### [Pages 6–7](<../Presentations/12. Automated Deployment.pdf#page=6>)

| Problem | |
|---|---|
| **Exhausting repetition** | Tedious repetition |
| **Uncertain reliability** | Unreliable results |
| **Inconsistent documentation** | Documentation diverges from reality |
| **Complex version control** | Complicated versioning |
| **Vague auditing** | Unclear auditing |
| **Difficult standardization** | Hard to standardize |

With every change: carefully **prepare** → execute **carefully** → **verify repeatedly**.

**Automated environments (p. 7):** automation of environment **configuration, change, and deletion**.
- Manual: failure → **manual** notification → manual deployment → recovery
- Automated: failure → **alarm from the AS health check** → **automatic replacement** → recovery → **automatic notification**

### 1.3 ⭐ Infrastructure as Code (IaC)
###### [Page 8](<../Presentations/12. Automated Deployment.pdf#page=8>)

> [!IMPORTANT]
> **Definition**
>
> **IaC** (programmable infrastructure) — building, managing, and configuring infrastructure **with code** rather than manual operations → automation, **DevOps**, efficient collaboration.

**Analogy:** Software: **source code → interpreter → application**. Cloud: **descriptive text (JSON or YAML) → Huawei Cloud / third-party tools → the expected application**.

**⭐ Benefits of IaC:**
- **Fewer human errors**
- **Lower costs**
- **Rapid deployment**
- **Traceability**
- **Consistency**
- **Repeatability**

---

## 2. About RFS

### 2.1 RFS — overview
###### [Pages 10–11](<../Presentations/12. Automated Deployment.pdf#page=10>)

> [!IMPORTANT]
> **Definition**
>
> **RFS** — a **final-state IaC engine** (declarative: you describe the **final state**).
> - **Fully supports Terraform** — the de facto industry standard (**HCL and Provider**)
> - Manages system and service resources — **any physical or logical** entities that can be found and described (**DBs, VPCs, pipelines, IAM roles**)

**Process:**
1. **Template** (TF / TF.JSON / ZIP, **HCL** syntax) — parameters, description of applications and services
2. Upload the template to RFS → a **stack** is created
3. RFS **configures** the specified cloud resources for the new stack

**⭐ How it works (p. 11):** RFS launches components **in the order of dependencies** specified in the template (VPC → subnets → NAT Gateway, web server, DB, cache).

> [!TIP]
> **Terms**
>
> **Template** — the "blueprint" (code). **Stack** — the "constructed building" (a set of actually created resources managed together).

### 2.2 Template formats
###### [Pages 12–13](<../Presentations/12. Automated Deployment.pdf#page=12>)

**RFS template** — a text file in **HCL** describing cloud resources: **.tf, .tf.json, or .zip**.

| | **TF** (HCL) | **TF.JSON** |
|---|---|---|
| Example | `provider "huaweicloud" { region = "cn-north-4" }` | `"provider": { "huaweicloud": { "region": "cn-north-4" } }` |
| Differences | **Field format**, use of **quotes**, **colon vs equals sign**, **curly braces**, line breaks | |

**⭐ How to get a template (p. 13)**

| Method | Essence |
|---|---|
| **Manual writing** | In any editor, but **inefficient**; tip — refine based on examples or visual edits |
| **Visual Designer** | An online environment: **design, develop, and deploy** the architecture at the same time |
| **From others** | Use **shared templates** directly |

### 2.3 ⭐ Key template fields
###### [Pages 14–16](<../Presentations/12. Automated Deployment.pdf#page=14>)

| Field | Purpose | Declaration | Reference |
|---|---|---|---|
| **provider** | The service provider; Terraform talks to providers via **plugins** | `provider "huaweicloud" {...}` | — |
| **resource** | The **most important** element; each provider service = one or more resources (`huaweicloud_compute_instance` = **ECS**, `huaweicloud_vpc` = **VPC**) | `resource "type" "name"` | `<Type>.<Name>.<Attribute>` |
| **data** | A special resource for **querying attributes of existing** resources | `data "type" "name"` | `data.<Type>.<Name>.<Attribute>` |
| **variable** | **Input** — like module arguments | `variable "name"` | `var.<name>` |
| **output** | **Output** — like module return values | `output "name"` | — |
| **locals** | **Local** — temporary variables, scoped to the module | `locals {...}` | `local.<name>` |
| **Metadata** | Terraform's built-in **meta-arguments**; in provider, resource, data blocks | — | — |

> [!NOTE]
> **Terraform configuration**
>
> The file ends in **.tf** or **.tf.json** and consists of **providers, resources, data sources, and variables**.

**TF example (pp. 14–15) — ECS in a VPC:**
```hcl
terraform {
  required_providers {
    huaweicloud = { source = "huawei.com/provider/huaweicloud", version = "1.46.0" }
  }
}
provider "huaweicloud" { region = "cn-north-4" }           # who provides the resources
data "huaweicloud_availability_zones" "myaz" {}             # query existing data
variable "vpc_name" { type = string, default = "rf_teststack_vpc", sensitive = true }
variable "ecs_admin_passwd" { type = string }               # no default → entered when creating the stack
resource "huaweicloud_vpc" "rf_doc_vpc" {
  name = var.vpc_name
  cidr = "172.16.0.0/16"
}
resource "huaweicloud_vpc_subnet" "rf_doc_subnet" {
  vpc_id     = huaweicloud_vpc.rf_doc_vpc.id                # reference → dependency
  cidr       = "172.16.0.0/24"
  gateway_ip = "172.16.0.1"
}
resource "huaweicloud_compute_instance" "rf_doc_ecs" {
  flavor_name      = "s6.medium.4"
  admin_pass       = var.ecs_admin_passwd
  network { uuid = huaweicloud_vpc_subnet.rf_doc_subnet.id }
  system_disk_type = "SAS"
  system_disk_size = 100
  charging_mode    = "postPaid"
}
output "ecs_address" { value = huaweicloud_compute_instance.rf_doc_ecs.access_ip_v4 }
```

### 2.4 Visual Designer
###### [Pages 17–19](<../Presentations/12. Automated Deployment.pdf#page=17>)

> [!IMPORTANT]
> **Definition**
>
> A **graphical** tool for **creating, displaying, and modifying** templates: drag elements onto the canvas, connect them, configure them in the **attribute panel**.

**Interface (p. 17):** **resource pane** · **design console** (canvas) · **control pane** · **attribute panel** · **template area** (code) · **log area**

**Deploying a single resource — EVS (p. 18):**
1. Drag **EVS** from the resource pane onto the design console
2. Configure it in the **attribute panel**
3. **Code is generated automatically** in the template area
4. Save to **My Templates** (e.g. `test-ecs`) or **create a stack**

**Multiple resources (p. 19):**
1. Drag a **VPC** onto the canvas
2. Drag a **subnet** into the VPC
3. Drag an **ECS** into the subnet, configure it
4. Drag an **EVS**, configure it
5. **Attach the EVS to the ECS**: select the ECS → gray dots → drag an arrow to the EVS → the dashed line becomes **solid** = attachment successful

---

## 3. Automated Deployment Demo
###### [Pages 21–24](<../Presentations/12. Automated Deployment.pdf#page=21>)

**⭐ Stack via Visual Designer (pp. 21–22) — 5 steps:**
1. Open **Visual Designer**
2. Create a template (**import a JSON script**)
3. Modify the key parameters
4. Save the template
5. **Create the stack**

> In JSON, references are written as interpolation: `"vpc_id": "${huaweicloud_vpc.vpc-2jmoy.id}"`

**⭐ Stack via a TF script (pp. 23–24) — 4 steps:**
1. Open the **RFS console**
2. **Import the TF script** as a template
3. Save the template
4. **Create the stack**

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Which of the following statements about RFS functions are true?**
>
> A. Templates are mandatory when you use RFS to deploy resources.
> B. RFS templates are compatible with HCL format.
> C. Templates exported from RFS Visual Designer are in JSON format.
> D. TF templates downloaded from other cloud platforms can directly deploy Huawei Cloud resources without any modification.
>
> <details><summary>Answer</summary>
>
> **ABC**. D is false: resources and providers **differ** between clouds (`huaweicloud_*`), so the template must be adapted.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which keyword is used to query attributes of an existing resource in a Terraform template?**
>
> A. resource  B. data  C. variable  D. output
>
> <details><summary>Answer</summary>
>
> **B — data**. Reference: `data.<Type>.<Name>.<Attribute>`.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) How do you reference an input variable named `ecs_name`?**
>
> A. `variable.ecs_name`  B. `var.ecs_name`  C. `local.ecs_name`  D. `${ecs_name}`
>
> <details><summary>Answer</summary>
>
> **B — var.ecs_name**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What does RFS create from a template?**
>
> A. Image  B. Stack  C. Pipeline  D. Snapshot
>
> <details><summary>Answer</summary>
>
> **B — Stack**.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which are benefits of IaC?**
>
> A. Less human error  B. Traceability  C. Repeatability  D. Requires no testing
>
> <details><summary>Answer</summary>
>
> **ABC** (+ lower costs, rapid deployment, consistency).
>
> </details>

> [!IMPORTANT]
> **(True/False) RFS creates resources in the order of dependencies specified in the template.**
>
>
> <details><summary>Answer</summary>
>
> **True**.
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - Deployment methods: **console, SDK, KooCLI, third-party applications** → API
> - Problems with manual deployment: repetition, unreliability, documentation drift, versioning, auditing, standardization
> - Automation: **AS health check → alarm → automatic replacement → automatic notification**
> - **IaC** = infrastructure as code (**JSON/YAML**); benefits: **fewer errors, cheaper, faster, traceability, consistency, repeatability**
> - **RFS** = **final-state IaC engine**, **full Terraform support (HCL + Provider)**; manages DBs, VPCs, pipelines, IAM roles
> - **Template → RFS → Stack**; creation **in dependency order**
> - Formats: **.tf, .tf.json, .zip** (HCL); TF vs JSON — quotes, `:` vs `=`, braces, line breaks
> - Getting a template: **manually** (inefficient), **Visual Designer**, **shared templates**
> - Fields: **provider** (plugins) · **resource** (main; `Type.Name.Attr`) · **data** (existing; `data.Type.Name.Attr`) · **variable** (input, `var.x`) · **output** (return) · **locals** (temp) · **metadata** (meta-arguments)
> - `huaweicloud_compute_instance` = ECS · `huaweicloud_vpc` = VPC · `huaweicloud_vpc_subnet` = subnet
> - **Visual Designer**: resource pane, design console, attribute panel, template area (**auto-generated code**), log area; export — **JSON**; drag & drop + linking (EVS → ECS)
> - Stack via **Visual Designer**: 5 steps (import JSON → parameters → save → stack)
> - Stack via **TF**: 4 steps (RFS console → import TF → save → stack)
> - TF templates from **other clouds** **don't work** directly

## Acronyms
**RFS** Resource Formation Service · **IaC** Infrastructure as Code · **HCL** HashiCorp Configuration Language · **TF** Terraform · **JSON** JavaScript Object Notation · **YAML** YAML Ain't Markup Language · **SDK** Software Development Kit · **CLI** Command Line Interface (KooCLI) · **API** Application Programming Interface · **ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **VPC** Virtual Private Cloud · **IAM** Identity and Access Management · **AS** Auto Scaling · **SAS** Serial Attached SCSI · **DevOps** Development and Operations
