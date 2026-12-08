---
tags: [huawei, cloud, exam, chapter-14, advanced-services, big-data, mrs, dli, dws, dataarts, modelarts, ai, workspace, meeting, live, metastudio]
source: "14. Huawei Cloud Advanced Services.pdf"
---

# Chapter 14 — Huawei Cloud Advanced Services

> [!NOTE]
> **Источник**
>
> [14. Huawei Cloud Advanced Services.pdf](<../Presentations/14. Huawei Cloud Advanced Services.pdf>) (35 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Знать **big data** сервисы: **MRS, DLI, GaussDB(DWS), DataArts Studio**
> 2. Знать **AI**-сервисы: стек **EI**, **ModelArts**
> 3. Знать **media**-сервисы: **Workspace**, **Cloud Meeting**, **Live**, **MetaStudio**
> 4. Сопоставлять сервис со **сценарием**

## Содержание
1. [1. Big Data Services](#1-big-data-services) — стр. 5–14
   - [1.1 EI — full-stack, all-scenario](#11-ei--full-stack-all-scenario)
   - [1.2 MRS — MapReduce Service](#12-mrs--mapreduce-service)
   - [1.3 DLI — Data Lake Insight](#13-dli--data-lake-insight)
   - [1.4 GaussDB(DWS)](#14-gaussdbdws)
   - [1.5 Кейс — анализ игровых данных](#15-кейс--анализ-игровых-данных)
   - [1.6 DataArts Studio](#16-dataarts-studio)
2. [2. AI Services — ModelArts](#2-ai-services--modelarts) — стр. 16–20
3. [3. Media Services](#3-media-services) — стр. 22–31
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Big Data Services

### 1.1 EI — full-stack, all-scenario
###### [Стр. 5](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=5>)

| Уровень (сверху вниз) | Состав |
|---|---|
| Industry | **Intelligent twins**, отраслевая экосистема + Marketplace (здравоохранение, финансы, метео, транспорт, город, вода…) |
| Enablement kits | **General APIs**: **ASR, TTS, Image, NLP, Face, OCR, Moderation, AIS** |
| AI enablement | **ModelArts** (fundamentals) · **ModelArts Pro** (отраслевые suites: visual, OCR, NLP) · **AI Gallery** (датасеты, модели, алгоритмы) |
| | **Pangu models** (CV, NLP, multimodal) · **OptVerse AI Solver** (первый коммерческий AI-solver) · knowledge computing |
| Data enablement | **Intelligent data lake (FusionInsight)**: **DataArts Studio**, **MRS, GaussDB(DWS), DLI, GES, TICS** |
| Frameworks | **MindSpore**, TensorFlow… |
| Compute | **GPU/NPU** (AI), **x86 и Arm** (general) |
| Deployment | Public cloud, hybrid cloud, **IES** (Intelligent EdgeSite), **IEF** (Intelligent EdgeFabric) |

### 1.2 MRS — MapReduce Service
###### [Стр. 6–7](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=6>)

> [!IMPORTANT]
> **Определение**
>
> **MRS** предоставляет высокопроизводительные **Hadoop**-компоненты: **Hudi, ClickHouse, Spark, Flink, Kafka, HBase** — для **data lakes, data warehouses, BI и AI**. **All-in-one** big data платформа.

**Компоненты (стр. 6)**

| Функция | Компоненты |
|---|---|
| Data ingestion | **Kafka, Flume, Loader** |
| Batch computing | **MapReduce, Tez, Spark** |
| Batch processing | **Hive** |
| Interactive query | **Spark SQL, Presto** |
| Stream computing | **Flink, Storm, Spark Streaming** (stream query — **StreamCQL**) |
| Data mining | **MLlib** |
| Storage | **HDFS, OBS**, HBase, CarbonData; форматы ORC, Parquet, TXT |

**⭐ Сценарии (стр. 7)**

| Сценарий | Суть | Пример |
|---|---|---|
| **Large-scale data analysis** | ETL из нескольких источников → моделированные данные; хранение в **OBS**, выгрузка в **HDFS** для batch | Экология: **10 TB** погодных данных **за 1 час** |
| **Large-scale data storage** | Индексированные **quasi-real-time** запросы по структурированным данным, ответ **за секунды** | **IoV**: история обслуживания авто за 1–3 года по ID через **HBase** |
| **Real-time data processing** | Обработка **при поступлении**: anomaly/fraud detection, алармы, мониторинг процессов | **IoE**: десятки тысяч лифтов → streaming-кластеры MRS, алармы в реальном времени |

### 1.3 DLI — Data Lake Insight
###### [Стр. 8](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=8>)

> [!IMPORTANT]
> **Определение**
>
> **DLI** — **serverless** сервис **stream processing, batch processing и интерактивного анализа**, полностью совместимый с **Apache Spark, Apache Flink** и **openLooKeng** (на базе Presto).

**⭐ Особенности:**
- **SQL queries**: достаточно знать SQL; полная совместимость с **ANSI SQL 2003**
- **Serverless Spark/Flink**: перенос offline-приложений в облако; одни и те же данные для **stream и batch**
- **Cross-source analysis**: анализ **без миграции** между БД; единый взгляд; источники — object storage, NoSQL, OLAP, OLTP
- **Enterprise multi-tenant**: права на compute/данные **по проектам или пользователям**; изолированные вычисления
- Ресурсный пул: **выделение по требованию и auto scaling**

### 1.4 GaussDB(DWS)
###### [Стр. 9–10](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=9>)

> [!IMPORTANT]
> **Определение**
>
> **GaussDB(DWS)** — **online data processing** БД (**облачный data warehouse**): масштабируемый, **fully managed**, out-of-the-box аналитический сервис. Поддерживает **ANSI SQL 99 и SQL 2003**, экосистемы **PostgreSQL и Oracle**; анализ данных **петабайтного** масштаба.

**Работа:** данные загружаются из **OBS, MRS** или через **CDM**; приложения подключаются через **JDBC/ODBC**.

**⭐ Преимущества (стр. 9)**

| | |
|---|---|
| **Ease of use** | Визуальное one-stop управление; интеграция с big data; инструменты миграции гетерогенных БД |
| **High performance** | Распределённая архитектура; запрос по **триллионам записей за секунды**; быстрая загрузка |
| **Low costs** | **Pay-per-use**, много спецификаций |
| **Flexible scale-out** | По требованию, **без простоя** |
| **High reliability** | **ACID** распределённых транзакций, HA, безопасность |

**Сценарии (стр. 10):** **Data warehouse migration** (собственные DW не масштабируются и дороги) · **Converged big data analysis** (PB-масштаб, real-time доступ) · **Enhanced ETL + real-time BI** (batch и real-time импорт, связь **триллионов** записей за секунды) · **Real-time data analysis** (mobile Internet, IoT).

> [!TIP]
> **⭐ Как различать**
>
> **MRS** — «конструктор» Hadoop-кластера (вы управляете компонентами). **DLI** — **serverless** Spark/Flink/SQL (платите за запросы). **DWS** — **хранилище данных** (SQL, OLAP, PB). **DataArts Studio** — **управление** всем жизненным циклом данных.

### 1.5 Кейс — анализ игровых данных
###### [Стр. 11–12](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=11>)

**Pain points:** много источников, сложный доступ, анализ **T+1** (ночью считают вчерашнее → **днём ресурсы простаивают**), чувствительные данные — нужен доступ **по ролям**.

**⭐ Решение (4 шага):**
1. **Ingest** — **DIS** (agent, Flume Plugin, Logstash Plugin; совместим с **Kafka API**) из game servers, mobile SDK, форумов, AppGallery
2. **Store offline** — **OBS** (нет silos, дешевле)
3. **Cleanse, convert, converge** — **DLI Spark**: очистка, связь логов и БД, **retention и funnel analysis**; **IAM fine-grained** права
4. **Store & query** — общие данные в **RDS**, сложные (OLAP) — в **GaussDB(DWS)** → **BI** (revenue, game level, player grouping, retention)

**Benefits:**
- **Ниже стоимость**: **OBS + DLI разделяют storage и compute** → рост данных **не увеличивает** расходы на вычисления
- **Простота**: сбор без программирования (SDK/agents), **стандартный Spark SQL**
- **Worry-free O&M**: DLI — **serverless**

### 1.6 DataArts Studio
###### [Стр. 13–14](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=13>)

> [!IMPORTANT]
> **Определение**
>
> **DataArts Studio** — **one-stop** платформа разработки и эксплуатации с **управлением жизненным циклом данных**: **data integration, development, governance, services**. Поддерживает интеллектуальное построение **отраслевых баз знаний**; включает движки хранения, вычислений и аналитики.

**⭐ Модули (стр. 13)**

| Модуль | Функции |
|---|---|
| **DataArts Migration** | **Offline migration**, **streaming ingestion**, сторонние инструменты |
| **DataArts Architecture** | Business layers, **data standards**, constraints, **data models**, metrics |
| **DataArts Factory** | **Visualized ETL**, hybrid orchestration, **stream + batch**, concurrent scheduling, мониторинг |
| **DataArts Quality** | Quality audit, **data reconciliation**, метрики, алармы, отчёты |
| **DataArts Catalog** | **Metadata collection**, **lineage analysis**, asset management, **data map** |
| **DataArts Security** | Права, **sensitive data identification**, privacy, **masking/watermarking**, compliance audit |
| **DataArts DataService** | Service market, разработка и отладка, ревью и публикация, **авторизация и throttling** |

**Источники:** **GaussDB(DWS), GES, CSS, Flink, CloudTable** (real-time query), **MRS** (batch).

**Ценность (стр. 14):** one-stop **операции и governance** данных (сбор → дизайн → качество → очистка → моделирование → потребление → анализ) · быстрое построение data-системы (интеграция on-prem → облако) · быстрое построение data-платформы с **отраслевыми моделями** (госсектор, налоги, smart city, транспорт, кампус).

---

## 2. AI Services — ModelArts

### 2.1 ⭐ Архитектура ModelArts
###### [Стр. 16](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=16>)

| Принцип | Детали |
|---|---|
| **Full-stack, E2E, all-scenario** | Синергия ПО и железа; E2E-разработка AI; **device-edge-cloud** |
| **Unified scheduling** | Чипы **x86, GPU** + **Kunpeng, Ascend** (910, 310); кластеры **10 000 узлов**; планирование **за секунды**; обучение **на 30 % быстрее** |
| **Zero-cost migration** | Движки **TensorFlow, PyTorch, MXNet, Caffe** + Huawei **MindSpore, MoXing**; **custom images** |
| **Для всех уровней** | **Новички**: **ExeML**, pre-trained, шаблоны · **Эксперты**: data augmentation, model diagnosis, **federated learning** · **Разработчики**: **Notebook** в облаке, **PyCharm ToolKit** |

**Платформы внутри:** **data management** (datasets, **online / team / auto labeling**) → **training** (Notebook, job training, multisearch, ML Studio) → **inference** (model management, compression, **real-time / batch / edge** inference). **AI Hub**. **ExeML**: image classification, object detection, sound classification, predictive analytics, text classification. Планирование — **Batch/Volcano/CCE**.

### 2.2 ModelArts — one-stop AI platform
###### [Стр. 17](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=17>)

**Цикл:** **Data processing** (filtering, **labeling**, team/auto labeling, augmentation) → **Algorithm development** (CodeLab, **PyCharm / VS Code SDK**, JupyterLab, ML Studio, **Mind Studio**) → **Model training** (auto hyperparameter tuning, distributed, few-shot, **federated**, **reinforcement**, elastic training, **ExeML**) → **Model management** (repository, **lineage**, evaluation, conversion, diagnosis) → **Model deployment** (real-time / batch, device-edge-cloud, **auto hard example mining**) → **AI Gallery** (Notebook, datasets, **Pangu** pre-trained) → **KooGallery** (продажа моделей и API). **ModelArts Studio (Workflow)** связывает этапы.

**Эволюция:** ModelArts 1.0 (2018, inclusive compute) → 2.0 (2019, алгоритмы) → **Pro** (2020, domain suites) → 3.0 (2020, enterprise) → **MLOps** (2021).

### 2.3 Кейс — обучение моделей в играх
###### [Стр. 19–20](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=19>)

**Pain points:** нужны сложные AI-алгоритмы (не хватает экспертизы), много compute → рост **OpEx**.

**Результаты AI в играх:** **−80 %** времени на арт (AI 3D-анимация) · **−70 %** людей (автотесты AI) · **4×+** выявление читеров · **ARPU +50 %**, игроков ×2+ · retention ×1–2 (стриминг).

**Преимущества решения:** 10+ open AI-туториалов · E2E-решения для основных жанров · гетерогенные кластеры на тысячи ядер · **×2 throughput** распределённого обучения с RL-фреймворком **XingTian** · деплой inference в пару кликов.

---

## 3. Media Services

### 3.1 Cloud office и Workspace
###### [Стр. 22–25](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=22>)

**Эволюция офиса (стр. 22):** **PC** (данные локально, риск потери/утечки) → **традиционные виртуальные десктопы** (централизованно, виртуализация) → **cloud office** (данные **в облаке**, единое глобальное развёртывание, fixed + mobile).

**⭐ Преимущества cloud office (стр. 23)**

| | |
|---|---|
| **Enhanced data security** | Данные создаются, используются и хранятся **в облаке**; E2E-защита cloud-pipe-device; политики на **периферию/порты** |
| **Efficient collaboration** | Обмен данными по правам между филиалами и компаниями, **нет silos** |
| **Convenient work** | **Anytime, anywhere**; производительность **не зависит от терминала** |
| **Flexible resources** | Разная мощность, out-of-the-box, подписка/отписка по требованию |
| **Open ecosystem** | Приложения на разных ОС, кастомные пространства на **Workspace** |
| **Simple management** | Пакетное управление десктопами и приложениями, O&M-free инфраструктура |

**Архитектура (стр. 24):** **Huawei Cloud Workspace** = **Workspace desktops** + **application streaming**; протокол **HDP** (Huawei Delivery Protocol); процессоры **Kunpeng и x86**; **4K/8K, 4K @ 60 FPS**, два экрана; **two-level O&M** (филиалы + HQ); **1200+** совместимых продуктов.

**Сценарии (стр. 25):** secure office, **software R&D**, **customer services** (call-центры), collaborative office, multi-branch, **media production**, **industrial design**, **game design**, **virtual humans**, **architectural design (BIM)**.

### 3.2 Huawei Cloud Meeting
###### [Стр. 26–28](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=26>)

**Сценарии (стр. 26):** офис и госсектор (административные, международные, рутинные встречи, тренинги) + отрасли (**online education, telemedicine, remote emergency command**).

**Требования по сценариям (стр. 27):**

| Сценарий | Требования |
|---|---|
| Office meetings | Доступ с **PC, телефона, браузера**; простота |
| Administrative | Устройства, **HD**, надёжность, управление, **global access** |
| All-hands / event marketing | **Ultra-large capacity**, доступ **через браузер**, Q&A |
| Industry | Все типы устройств, **открытые API**, адаптация к сети, **Ultra HD, AI, AR** |

**Cloud Meeting (стр. 28):** **30 лет** экспертизы Huawei в аудио/видео. **2 решения** (OneMeeting, SmartRooms) · **5 продуктов** (Cloud meeting, **Webinar**, SmartRooms, **APIs & SDKs**, Professional service) · **N типов устройств** (PC/телефон/планшет, **IdeaHub**, экраны партнёров) · **One global media network**.

### 3.3 ⭐ Huawei Cloud Live
###### [Стр. 29](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=29>)

> [!IMPORTANT]
> **Определение**
>
> **Live** — **ingestion и distribution** живых трансляций + **media processing** (**transcoding, snapshot capturing, recording**) → **UHD**-стриминг с **низкой задержкой** при **высокой конкурентности**. Примеры платформ: YouTube Live, Twitch (игры), Bigo.

- Streamer (mobile/PC, **Streaming SDK**) → **uplink acceleration** → **Live origin server** (transcoding, **authentication**, recording, snapshots, statistics, **delayed playback**) → **downlink acceleration** → viewers (**Player SDK**)
- Записи → **OBS**; live и **VOD** distribution; **stream status notifications**

### 3.4 MetaStudio и тренды медиа
###### [Стр. 30–31](<../Presentations/14. Huawei Cloud Advanced Services.pdf#page=30>)

**Три пика медиа (стр. 30):** **Industrial age** (газеты, кино, ТВ — падают) → **Internet** (длинные/короткие видео, **короткие видео и стримы обгоняют длинные**) → **Virtual-physical integration** (digital twin, real-world 3D, **ray tracing**, VR, **metaverse**).

> [!IMPORTANT]
> **MetaStudio (стр. 31)**
>
> Платформа **3D digital content production pipeline** вместе с партнёрами.
> **4 сервиса:** **Modeling** (эффективное 3D-моделирование) · **Asset management** (отраслевые 3D-ассеты) · **Editing** (облачные рабочие станции, Workspace) · **Rendering** (real-time cloud native, device-cloud)
> **4 production pipelines:** **Virtual human** · **Virtual livestreaming** · **3D enterprise space** · **Virtual-physical integration**
> Основа — **one global media network**: ultra-low latency, ultra-high bandwidth, superb computing.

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
> <details><summary>Ответ</summary>
>
> **ABCD**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service provides serverless Spark/Flink with standard SQL and cross-source analysis without data migration?**
>
> A. MRS  B. DLI  C. GaussDB(DWS)  D. DataArts Studio
>
> <details><summary>Ответ</summary>
>
> **B — DLI**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) In the game data analysis solution, which pair decouples storage and compute?**
>
> A. RDS + DWS  B. OBS + DLI  C. DIS + MRS  D. HDFS + HBase
>
> <details><summary>Ответ</summary>
>
> **B — OBS + DLI**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which MRS component is used for second-level queries of vehicle data by vehicle ID in IoV?**
>
> A. Hive  B. HBase  C. Flink  D. Kafka
>
> <details><summary>Ответ</summary>
>
> **B — HBase**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which DataArts Studio module provides metadata collection and lineage analysis?**
>
> A. DataArts Factory  B. DataArts Quality  C. DataArts Catalog  D. DataArts Security
>
> <details><summary>Ответ</summary>
>
> **C — DataArts Catalog**.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which AI engines does ModelArts support?**
>
> A. TensorFlow  B. PyTorch  C. MindSpore  D. MoXing
>
> <details><summary>Ответ</summary>
>
> **ABCD** (+ MXNet, Caffe, custom images).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which protocol does Huawei Cloud Workspace use for desktop delivery?**
>
> A. RDP  B. HDP  C. PCoIP  D. ICA
>
> <details><summary>Ответ</summary>
>
> **B — HDP** (Huawei Delivery Protocol).
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - **EI** стек: General APIs (**ASR, TTS, OCR, NLP, Face, Image, Moderation**) · **ModelArts / ModelArts Pro / AI Gallery** · **Pangu** · **OptVerse** · data lake **FusionInsight** (**DataArts Studio, MRS, DWS, DLI, GES**) · **MindSpore** · GPU/NPU, x86/Arm · **IES / IEF**
> - **MRS**: **Hadoop** (Hudi, ClickHouse, **Spark, Flink, Kafka, HBase**, Hive, Presto) для data lake/DW/BI/AI; сценарии — **10 TB за 1 ч**, **HBase** для IoV, streaming для IoE
> - **DLI**: **serverless** stream + batch + interactive; **Spark, Flink, openLooKeng (Presto)**; **ANSI SQL 2003**; **cross-source без миграции**; multi-tenant
> - **GaussDB(DWS)**: облачный **data warehouse**, **SQL 99/2003**, **PostgreSQL + Oracle**; PB-масштаб; **триллионы записей за секунды**; scale-out **без простоя**; **ACID**; загрузка из OBS/MRS/**CDM**, **JDBC/ODBC**
> - Игровой кейс: **DIS → OBS → DLI Spark → RDS + DWS → BI**; **OBS + DLI** = разделение storage/compute; DLI **serverless**
> - **DataArts Studio**: one-stop **жизненный цикл данных** — **Migration, Architecture, Factory (ETL), Quality, Catalog (metadata, lineage), Security (masking), DataService**
> - **ModelArts**: one-stop AI; x86/GPU + **Kunpeng/Ascend**; **10 000 узлов**; обучение **+30 %**; TensorFlow/PyTorch/MXNet/Caffe + **MindSpore/MoXing**; **ExeML** для новичков, **federated learning** для экспертов, **Notebook / PyCharm ToolKit**; **auto labeling**, real-time/batch/**edge** inference; **AI Gallery**, **KooGallery**, **MLOps**
> - Игры + AI: **XingTian** RL (throughput ×2)
> - **Workspace**: cloud desktops + **application streaming**, протокол **HDP**, Kunpeng/x86, **4K@60**, данные **в облаке**
> - **Cloud Meeting**: 30 лет A/V; **2 решения, 5 продуктов** (Cloud meeting, **Webinar**, SmartRooms, APIs & SDKs, service), **IdeaHub**, global media network
> - **Live**: ingestion + distribution + **transcoding / snapshots / recording**; UHD, **low latency**, **high concurrency**; Streaming/Player SDK, записи в **OBS**
> - **MetaStudio**: **Modeling, Asset management, Editing, Rendering**; пайплайны — **virtual human, virtual livestreaming, 3D enterprise space, virtual-physical integration**

## Acronyms
**EI** Enterprise Intelligence · **MRS** MapReduce Service · **DLI** Data Lake Insight · **DWS** Data Warehouse Service · **GES** Graph Engine Service · **CSS** Cloud Search Service · **TICS** Trusted Intelligent Computing Service · **DIS** Data Ingestion Service · **CDM** Cloud Data Migration · **HDFS** Hadoop Distributed File System · **ETL** Extract, Transform, Load · **BI** Business Intelligence · **OLAP** Online Analytical Processing · **OLTP** Online Transaction Processing · **ACID** Atomicity, Consistency, Isolation, Durability · **JDBC/ODBC** Java / Open Database Connectivity · **ANSI** American National Standards Institute · **IoV** Internet of Vehicles · **IoE** Internet of Elevators · **ASR** Automatic Speech Recognition · **TTS** Text To Speech · **NLP** Natural Language Processing · **OCR** Optical Character Recognition · **AIS** AI Services · **CV** Computer Vision · **NPU** Neural Processing Unit · **IES** Intelligent EdgeSite · **IEF** Intelligent EdgeFabric · **ExeML** Executable Machine Learning · **RL** Reinforcement Learning · **MLOps** Machine Learning Operations · **ARPU** Average Revenue Per User · **OpEx** Operating Expenses · **HDP** Huawei Delivery Protocol · **BIM** Building Information Modeling · **UHD** Ultra High Definition · **VOD** Video on Demand · **AR/VR** Augmented / Virtual Reality
