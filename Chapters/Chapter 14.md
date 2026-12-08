---
tags: [huawei, cloud, exam, chapter-14, advanced-services, big-data, mrs, dli, dws, dataarts, modelarts, ai, workspace, meeting, live, metastudio]
source: "14. Huawei Cloud Advanced Services.pdf"
---

# Chapter 14 — Huawei Cloud Advanced Services

> [!NOTE]
> **Source**
>
> [14. Huawei Cloud Advanced Services.pdf](<../Presentations/14. Huawei Cloud Advanced Services.pdf>) (35 pages)
> Page numbers below refer to PDF pages (links open the corresponding slide).

> [!NOTE]
> **What you should be able to do after this chapter**
>
> 1. Know the **big data** services: **MRS, DLI, GaussDB(DWS), DataArts Studio**
> 2. Know the **AI** services: the **EI** stack, **ModelArts**
> 3. Know the **media** services: **Workspace**, **Cloud Meeting**, **Live**, **MetaStudio**
> 4. Match a service to a **scenario**

## Contents
1. [1. Big Data Services](#1-big-data-services) — pp. 5–14
   - [1.1 EI — full-stack, all-scenario](#11-ei--full-stack-all-scenario)
   - [1.2 MRS — MapReduce Service](#12-mrs--mapreduce-service)
   - [1.3 DLI — Data Lake Insight](#13-dli--data-lake-insight)
   - [1.4 GaussDB(DWS)](#14-gaussdbdws)
   - [1.5 Case — game data analysis](#15-case--game-data-analysis)
   - [1.6 DataArts Studio](#16-dataarts-studio)
2. [2. AI Services — ModelArts](#2-ai-services--modelarts) — pp. 16–20
3. [3. Media Services](#3-media-services) — pp. 22–31
4. [Quiz](#quiz) · [Exam Cheat Sheet](#exam-cheat-sheet)

---

## 1. Big Data Services

### 1.1 EI — full-stack, all-scenario
###### [Page 5](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=5>)

| Level (top to bottom) | Components |
|---|---|
| Industry | **Intelligent twins**, industry ecosystem + Marketplace (healthcare, finance, meteorology, transportation, city, water…) |
| Enablement kits | **General APIs**: **ASR, TTS, Image, NLP, Face, OCR, Moderation, AIS** |
| AI enablement | **ModelArts** (fundamentals) · **ModelArts Pro** (industry suites: visual, OCR, NLP) · **AI Gallery** (datasets, models, algorithms) |
| | **Pangu models** (CV, NLP, multimodal) · **OptVerse AI Solver** (the first commercial AI solver) · knowledge computing |
| Data enablement | **Intelligent data lake (FusionInsight)**: **DataArts Studio**, **MRS, GaussDB(DWS), DLI, GES, TICS** |
| Frameworks | **MindSpore**, TensorFlow… |
| Compute | **GPU/NPU** (AI), **x86 and Arm** (general) |
| Deployment | Public cloud, hybrid cloud, **IES** (Intelligent EdgeSite), **IEF** (Intelligent EdgeFabric) |

### 1.2 MRS — MapReduce Service
###### [Pages 6–7](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=6>)

> [!IMPORTANT]
> **Definition**
>
> **MRS** provides high-performance **Hadoop** components: **Hudi, ClickHouse, Spark, Flink, Kafka, HBase** — for **data lakes, data warehouses, BI, and AI**. An **all-in-one** big data platform.

**Components (p. 6)**

| Function | Components |
|---|---|
| Data ingestion | **Kafka, Flume, Loader** |
| Batch computing | **MapReduce, Tez, Spark** |
| Batch processing | **Hive** |
| Interactive query | **Spark SQL, Presto** |
| Stream computing | **Flink, Storm, Spark Streaming** (stream query — **StreamCQL**) |
| Data mining | **MLlib** |
| Storage | **HDFS, OBS**, HBase, CarbonData; formats ORC, Parquet, TXT |

**⭐ Scenarios (p. 7)**

| Scenario | Essence | Example |
|---|---|---|
| **Large-scale data analysis** | ETL from several sources → modeled data; storage in **OBS**, loading into **HDFS** for batch | Ecology: **10 TB** of weather data **in 1 hour** |
| **Large-scale data storage** | Indexed **quasi-real-time** queries on structured data, response **within seconds** | **IoV**: a vehicle's service history for 1–3 years by ID via **HBase** |
| **Real-time data processing** | Processing **on arrival**: anomaly/fraud detection, alarms, process monitoring | **IoE**: tens of thousands of elevators → MRS streaming clusters, real-time alarms |

### 1.3 DLI — Data Lake Insight
###### [Page 8](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=8>)

> [!IMPORTANT]
> **Definition**
>
> **DLI** — a **serverless** service for **stream processing, batch processing, and interactive analytics**, fully compatible with **Apache Spark, Apache Flink**, and **openLooKeng** (based on Presto).

**⭐ Features:**
- **SQL queries**: knowing SQL is enough; full compatibility with **ANSI SQL 2003**
- **Serverless Spark/Flink**: moving offline applications to the cloud; the same data for **stream and batch**
- **Cross-source analysis**: analysis **without migration** between DBs; a unified view; sources — object storage, NoSQL, OLAP, OLTP
- **Enterprise multi-tenant**: compute/data permissions **by project or user**; isolated computing
- Resource pool: **on-demand allocation and auto scaling**

### 1.4 GaussDB(DWS)
###### [Pages 9–10](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=9>)

> [!IMPORTANT]
> **Definition**
>
> **GaussDB(DWS)** — an **online data processing** DB (**cloud data warehouse**): a scalable, **fully managed**, out-of-the-box analytics service. Supports **ANSI SQL 99 and SQL 2003**, the **PostgreSQL and Oracle** ecosystems; **petabyte**-scale data analysis.

**How it works:** data is loaded from **OBS, MRS**, or via **CDM**; applications connect via **JDBC/ODBC**.

**⭐ Advantages (p. 9)**

| | |
|---|---|
| **Ease of use** | Visual one-stop management; integration with big data; tools for migrating heterogeneous DBs |
| **High performance** | Distributed architecture; queries over **trillions of records within seconds**; fast loading |
| **Low costs** | **Pay-per-use**, many specifications |
| **Flexible scale-out** | On demand, **without downtime** |
| **High reliability** | **ACID** distributed transactions, HA, security |

**Scenarios (p. 10):** **Data warehouse migration** (in-house DWs don't scale and are expensive) · **Converged big data analysis** (PB scale, real-time access) · **Enhanced ETL + real-time BI** (batch and real-time import, joining **trillions** of records within seconds) · **Real-time data analysis** (mobile Internet, IoT).

> [!TIP]
> **⭐ How to tell them apart**
>
> **MRS** — a Hadoop cluster "construction kit" (you manage the components). **DLI** — **serverless** Spark/Flink/SQL (pay for queries). **DWS** — a **data warehouse** (SQL, OLAP, PB). **DataArts Studio** — **management** of the entire data lifecycle.

### 1.5 Case — game data analysis
###### [Pages 11–12](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=11>)

**Pain points:** many sources, complex access, **T+1** analysis (yesterday's data is computed at night → **resources sit idle during the day**), sensitive data — **role-based** access is needed.

**⭐ Solution (4 steps):**
1. **Ingest** — **DIS** (agent, Flume Plugin, Logstash Plugin; compatible with the **Kafka API**) from game servers, mobile SDK, forums, AppGallery
2. **Store offline** — **OBS** (no silos, cheaper)
3. **Cleanse, convert, converge** — **DLI Spark**: cleansing, joining logs and DBs, **retention and funnel analysis**; **IAM fine-grained** permissions
4. **Store & query** — common data in **RDS**, complex (OLAP) data in **GaussDB(DWS)** → **BI** (revenue, game level, player grouping, retention)

**Benefits:**
- **Lower cost**: **OBS + DLI decouple storage and compute** → data growth **doesn't increase** compute costs
- **Simplicity**: no-code collection (SDK/agents), **standard Spark SQL**
- **Worry-free O&M**: DLI is **serverless**

### 1.6 DataArts Studio
###### [Pages 13–14](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=13>)

> [!IMPORTANT]
> **Definition**
>
> **DataArts Studio** — a **one-stop** development and operations platform with **data lifecycle management**: **data integration, development, governance, services**. Supports intelligent construction of **industry knowledge bases**; includes storage, compute, and analytics engines.

**⭐ Modules (p. 13)**

| Module | Functions |
|---|---|
| **DataArts Migration** | **Offline migration**, **streaming ingestion**, third-party tools |
| **DataArts Architecture** | Business layers, **data standards**, constraints, **data models**, metrics |
| **DataArts Factory** | **Visualized ETL**, hybrid orchestration, **stream + batch**, concurrent scheduling, monitoring |
| **DataArts Quality** | Quality audit, **data reconciliation**, metrics, alarms, reports |
| **DataArts Catalog** | **Metadata collection**, **lineage analysis**, asset management, **data map** |
| **DataArts Security** | Permissions, **sensitive data identification**, privacy, **masking/watermarking**, compliance audit |
| **DataArts DataService** | Service market, development and debugging, review and publishing, **authorization and throttling** |

**Sources:** **GaussDB(DWS), GES, CSS, Flink, CloudTable** (real-time query), **MRS** (batch).

**Value (p. 14):** one-stop data **operations and governance** (collection → design → quality → cleansing → modeling → consumption → analysis) · rapid construction of a data system (on-prem → cloud integration) · rapid construction of a data platform with **industry models** (government, taxation, smart city, transportation, campus).

---

## 2. AI Services — ModelArts

### 2.1 ⭐ ModelArts architecture
###### [Page 16](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=16>)

| Principle | Details |
|---|---|
| **Full-stack, E2E, all-scenario** | Software–hardware synergy; E2E AI development; **device-edge-cloud** |
| **Unified scheduling** | **x86, GPU** + **Kunpeng, Ascend** (910, 310) chips; clusters of **10,000 nodes**; scheduling **within seconds**; training **30% faster** |
| **Zero-cost migration** | **TensorFlow, PyTorch, MXNet, Caffe** engines + Huawei **MindSpore, MoXing**; **custom images** |
| **For all skill levels** | **Beginners**: **ExeML**, pre-trained models, templates · **Experts**: data augmentation, model diagnosis, **federated learning** · **Developers**: **Notebook** in the cloud, **PyCharm ToolKit** |

**Platforms inside:** **data management** (datasets, **online / team / auto labeling**) → **training** (Notebook, job training, multisearch, ML Studio) → **inference** (model management, compression, **real-time / batch / edge** inference). **AI Hub**. **ExeML**: image classification, object detection, sound classification, predictive analytics, text classification. Scheduling — **Batch/Volcano/CCE**.

### 2.2 ModelArts — one-stop AI platform
###### [Page 17](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=17>)

**Cycle:** **Data processing** (filtering, **labeling**, team/auto labeling, augmentation) → **Algorithm development** (CodeLab, **PyCharm / VS Code SDK**, JupyterLab, ML Studio, **Mind Studio**) → **Model training** (auto hyperparameter tuning, distributed, few-shot, **federated**, **reinforcement**, elastic training, **ExeML**) → **Model management** (repository, **lineage**, evaluation, conversion, diagnosis) → **Model deployment** (real-time / batch, device-edge-cloud, **auto hard example mining**) → **AI Gallery** (Notebook, datasets, **Pangu** pre-trained) → **KooGallery** (selling models and APIs). **ModelArts Studio (Workflow)** ties the stages together.

**Evolution:** ModelArts 1.0 (2018, inclusive compute) → 2.0 (2019, algorithms) → **Pro** (2020, domain suites) → 3.0 (2020, enterprise) → **MLOps** (2021).

### 2.3 Case — model training in games
###### [Pages 19–20](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=19>)

**Pain points:** complex AI algorithms are needed (not enough expertise), lots of compute → rising **OpEx**.

**Results of AI in games:** **−80%** art time (AI 3D animation) · **−70%** staff (AI automated tests) · **4×+** cheater detection · **ARPU +50%**, players ×2+ · retention ×1–2 (streaming).

**Solution advantages:** 10+ open AI tutorials · E2E solutions for the main genres · heterogeneous clusters with thousands of cores · **×2 throughput** in distributed training with the **XingTian** RL framework · inference deployment in a couple of clicks.

---

## 3. Media Services

### 3.1 Cloud office and Workspace
###### [Pages 22–25](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=22>)

**Evolution of the office (p. 22):** **PC** (data stored locally, risk of loss/leakage) → **traditional virtual desktops** (centralized, virtualization) → **cloud office** (data **in the cloud**, unified global deployment, fixed + mobile).

**⭐ Benefits of cloud office (p. 23)**

| | |
|---|---|
| **Enhanced data security** | Data is created, used, and stored **in the cloud**; E2E cloud-pipe-device protection; policies for **peripherals/ports** |
| **Efficient collaboration** | Permission-based data sharing between branches and companies, **no silos** |
| **Convenient work** | **Anytime, anywhere**; performance **doesn't depend on the terminal** |
| **Flexible resources** | Various capacities, out-of-the-box, subscribe/unsubscribe on demand |
| **Open ecosystem** | Applications on different OSes, custom workspaces on **Workspace** |
| **Simple management** | Batch management of desktops and applications, O&M-free infrastructure |

**Architecture (p. 24):** **Huawei Cloud Workspace** = **Workspace desktops** + **application streaming**; the **HDP** protocol (Huawei Delivery Protocol); **Kunpeng and x86** processors; **4K/8K, 4K @ 60 FPS**, dual screens; **two-level O&M** (branches + HQ); **1200+** compatible products.

**Scenarios (p. 25):** secure office, **software R&D**, **customer services** (call centers), collaborative office, multi-branch, **media production**, **industrial design**, **game design**, **virtual humans**, **architectural design (BIM)**.

### 3.2 Huawei Cloud Meeting
###### [Pages 26–28](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=26>)

**Scenarios (p. 26):** office and government (administrative, international, routine meetings, training) + industries (**online education, telemedicine, remote emergency command**).

**Requirements by scenario (p. 27):**

| Scenario | Requirements |
|---|---|
| Office meetings | Access from **PC, phone, browser**; simplicity |
| Administrative | Devices, **HD**, reliability, management, **global access** |
| All-hands / event marketing | **Ultra-large capacity**, access **via browser**, Q&A |
| Industry | All device types, **open APIs**, network adaptation, **Ultra HD, AI, AR** |

**Cloud Meeting (p. 28):** **30 years** of Huawei audio/video expertise. **2 solutions** (OneMeeting, SmartRooms) · **5 products** (Cloud meeting, **Webinar**, SmartRooms, **APIs & SDKs**, Professional service) · **N device types** (PC/phone/tablet, **IdeaHub**, partner screens) · **One global media network**.

### 3.3 ⭐ Huawei Cloud Live
###### [Page 29](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=29>)

> [!IMPORTANT]
> **Definition**
>
> **Live** — **ingestion and distribution** of live streams + **media processing** (**transcoding, snapshot capturing, recording**) → **UHD** streaming with **low latency** at **high concurrency**. Example platforms: YouTube Live, Twitch (games), Bigo.

- Streamer (mobile/PC, **Streaming SDK**) → **uplink acceleration** → **Live origin server** (transcoding, **authentication**, recording, snapshots, statistics, **delayed playback**) → **downlink acceleration** → viewers (**Player SDK**)
- Recordings → **OBS**; live and **VOD** distribution; **stream status notifications**

### 3.4 MetaStudio and media trends
###### [Pages 30–31](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=30>)

**Three peaks of media (p. 30):** **Industrial age** (newspapers, film, TV — declining) → **Internet** (long/short videos, **short videos and livestreams overtake long-form**) → **Virtual-physical integration** (digital twin, real-world 3D, **ray tracing**, VR, **metaverse**).

> [!IMPORTANT]
> **MetaStudio (p. 31)**
>
> A **3D digital content production pipeline** platform built together with partners.
> **4 services:** **Modeling** (efficient 3D modeling) · **Asset management** (industry 3D assets) · **Editing** (cloud workstations, Workspace) · **Rendering** (real-time cloud native, device-cloud)
> **4 production pipelines:** **Virtual human** · **Virtual livestreaming** · **3D enterprise space** · **Virtual-physical integration**
> Foundation — **one global media network**: ultra-low latency, ultra-high bandwidth, superb computing.

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Which of the following statements about Huawei Cloud advanced services are true?**
>
> A. MapReduce Service (MRS) provides Hadoop-based high-performance big data components, such as Hudi, ClickHouse, Spark, Flink, Kafka, and HBase for data lakes, data warehouses, business intelligence (BI), and AI.
> B. DataArts Studio is a one-stop development and operations platform providing data lifecycle management. Its functions include data integration, data development, data governance, and data services. It also supports intelligent construction of industrial knowledge bases, and incorporates data foundations such as big data storage, computing, and analytics engines, helping enterprises quickly build data operations capabilities.
> C. ModelArts is a one-stop AI platform geared toward developers and data scientists of all skill levels. It enables you to rapidly build, train, and deploy models anywhere (from the cloud to the edge), and manage full-lifecycle AI workflows. ModelArts accelerates AI development and fosters AI innovation with key capabilities, including data preprocessing and auto labeling, distributed training, automated model building, and one-click workflow executing.
> D. Huawei Cloud Live is the cumulation of years of video expertise. It offers a secure and high-concurrency E2E livestreaming solution while delivering low-latency HD experience.
>
> <details><summary>Answer</summary>
>
> **ABCD**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service provides serverless Spark/Flink with standard SQL and cross-source analysis without data migration?**
>
> A. MRS  B. DLI  C. GaussDB(DWS)  D. DataArts Studio
>
> <details><summary>Answer</summary>
>
> **B — DLI**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) In the game data analysis solution, which pair decouples storage and compute?**
>
> A. RDS + DWS  B. OBS + DLI  C. DIS + MRS  D. HDFS + HBase
>
> <details><summary>Answer</summary>
>
> **B — OBS + DLI**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which MRS component is used for second-level queries of vehicle data by vehicle ID in IoV?**
>
> A. Hive  B. HBase  C. Flink  D. Kafka
>
> <details><summary>Answer</summary>
>
> **B — HBase**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which DataArts Studio module provides metadata collection and lineage analysis?**
>
> A. DataArts Factory  B. DataArts Quality  C. DataArts Catalog  D. DataArts Security
>
> <details><summary>Answer</summary>
>
> **C — DataArts Catalog**.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which AI engines does ModelArts support?**
>
> A. TensorFlow  B. PyTorch  C. MindSpore  D. MoXing
>
> <details><summary>Answer</summary>
>
> **ABCD** (+ MXNet, Caffe, custom images).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which protocol does Huawei Cloud Workspace use for desktop delivery?**
>
> A. RDP  B. HDP  C. PCoIP  D. ICA
>
> <details><summary>Answer</summary>
>
> **B — HDP** (Huawei Delivery Protocol).
>
> </details>

---

## Exam Cheat Sheet
> [!NOTE]
> **Must-know**
>
> - **EI** stack: General APIs (**ASR, TTS, OCR, NLP, Face, Image, Moderation**) · **ModelArts / ModelArts Pro / AI Gallery** · **Pangu** · **OptVerse** · data lake **FusionInsight** (**DataArts Studio, MRS, DWS, DLI, GES**) · **MindSpore** · GPU/NPU, x86/Arm · **IES / IEF**
> - **MRS**: **Hadoop** (Hudi, ClickHouse, **Spark, Flink, Kafka, HBase**, Hive, Presto) for data lake/DW/BI/AI; scenarios — **10 TB in 1 h**, **HBase** for IoV, streaming for IoE
> - **DLI**: **serverless** stream + batch + interactive; **Spark, Flink, openLooKeng (Presto)**; **ANSI SQL 2003**; **cross-source without migration**; multi-tenant
> - **GaussDB(DWS)**: cloud **data warehouse**, **SQL 99/2003**, **PostgreSQL + Oracle**; PB scale; **trillions of records within seconds**; scale-out **without downtime**; **ACID**; loading from OBS/MRS/**CDM**, **JDBC/ODBC**
> - Game case: **DIS → OBS → DLI Spark → RDS + DWS → BI**; **OBS + DLI** = storage/compute decoupling; DLI is **serverless**
> - **DataArts Studio**: one-stop **data lifecycle** — **Migration, Architecture, Factory (ETL), Quality, Catalog (metadata, lineage), Security (masking), DataService**
> - **ModelArts**: one-stop AI; x86/GPU + **Kunpeng/Ascend**; **10,000 nodes**; training **+30%**; TensorFlow/PyTorch/MXNet/Caffe + **MindSpore/MoXing**; **ExeML** for beginners, **federated learning** for experts, **Notebook / PyCharm ToolKit**; **auto labeling**, real-time/batch/**edge** inference; **AI Gallery**, **KooGallery**, **MLOps**
> - Games + AI: **XingTian** RL (throughput ×2)
> - **Workspace**: cloud desktops + **application streaming**, the **HDP** protocol, Kunpeng/x86, **4K@60**, data **in the cloud**
> - **Cloud Meeting**: 30 years of A/V; **2 solutions, 5 products** (Cloud meeting, **Webinar**, SmartRooms, APIs & SDKs, service), **IdeaHub**, global media network
> - **Live**: ingestion + distribution + **transcoding / snapshots / recording**; UHD, **low latency**, **high concurrency**; Streaming/Player SDK, recordings in **OBS**
> - **MetaStudio**: **Modeling, Asset management, Editing, Rendering**; pipelines — **virtual human, virtual livestreaming, 3D enterprise space, virtual-physical integration**

## Acronyms
**EI** Enterprise Intelligence · **MRS** MapReduce Service · **DLI** Data Lake Insight · **DWS** Data Warehouse Service · **GES** Graph Engine Service · **CSS** Cloud Search Service · **TICS** Trusted Intelligent Computing Service · **DIS** Data Ingestion Service · **CDM** Cloud Data Migration · **HDFS** Hadoop Distributed File System · **ETL** Extract, Transform, Load · **BI** Business Intelligence · **OLAP** Online Analytical Processing · **OLTP** Online Transaction Processing · **ACID** Atomicity, Consistency, Isolation, Durability · **JDBC/ODBC** Java / Open Database Connectivity · **ANSI** American National Standards Institute · **IoV** Internet of Vehicles · **IoE** Internet of Elevators · **ASR** Automatic Speech Recognition · **TTS** Text To Speech · **NLP** Natural Language Processing · **OCR** Optical Character Recognition · **AIS** AI Services · **CV** Computer Vision · **NPU** Neural Processing Unit · **IES** Intelligent EdgeSite · **IEF** Intelligent EdgeFabric · **ExeML** Executable Machine Learning · **RL** Reinforcement Learning · **MLOps** Machine Learning Operations · **ARPU** Average Revenue Per User · **OpEx** Operating Expenses · **HDP** Huawei Delivery Protocol · **BIM** Building Information Modeling · **UHD** Ultra High Definition · **VOD** Video on Demand · **AR/VR** Augmented / Virtual Reality
