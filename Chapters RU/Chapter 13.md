---
tags: [huawei, cloud, exam, chapter-13, containers, cce, cci, swr, serverless, functiongraph, microservices, agile, devops, codearts]
source: "13. Containers and Agility.pdf"
---

# Chapter 13 — Containers and Agility

> [!NOTE]
> **Источник**
>
> [13. Containers and Agility.pdf](<../Presentations/13. Containers and Agility.pdf>) (48 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Знать контейнерные сервисы Huawei Cloud: **CCE, CCI, SWR**, а также **serverless / FunctionGraph**
> 2. Сравнивать архитектуры: **monolithic → SOA → microservice**
> 3. Различать **waterfall** и **agile**, знать **Agile Manifesto**, **DevOps**
> 4. Понимать, как строится agile-система на Huawei Cloud (**CodeArts**, pipeline, gray release)

## Содержание
1. [1. Value and Usage of Containers](#1-value-and-usage-of-containers) — стр. 5–21
   - [1.1 CCE — Cloud Container Engine](#11-cce--cloud-container-engine)
   - [1.2 CCI — Cloud Container Instance](#12-cci--cloud-container-instance)
   - [1.3 SWR — SoftWare Repository for Container](#13-swr--software-repository-for-container)
   - [1.4 Full-stack container services](#14-full-stack-container-services)
   - [1.5 Serverless](#15-serverless)
   - [1.6 FunctionGraph](#16-functiongraph)
2. [2. Container-based Microservice Deployment](#2-container-based-microservice-deployment) — стр. 23–31
3. [3. Building and Using an Agile System](#3-building-and-using-an-agile-system) — стр. 33–43
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Value and Usage of Containers

### 1.1 CCE — Cloud Container Engine
###### [Стр. 5–6](<../Presentations/13. Containers and Agility.pdf#page=5>)

> [!IMPORTANT]
> **Определение**
>
> **CCE** — сервис **оркестрации и планирования контейнеров** Huawei Cloud.

**Возможности (стр. 5):**
- Поддержка **Kubernetes и Docker**
- Контейнерные сети управляются **в VPC**
- **HA master-узлов** — автоматически при создании кластера
- **Probes** на узлах для мониторинга
- Добавление, управление и **автомасштабирование worker-узлов**
- Управление кластерами через **kubectl**

**⭐ 4 свойства кластеров CCE (стр. 6)**

| Свойство | Детали |
|---|---|
| **Heterogeneous compute** | Разные ECS и существующие инстансы; **Kunpeng**; **GPU и Ascend** для AI/big data; гибрид **VM + BMS** |
| **High-performance cloud native network** | **Overlay**: на **30 % быстрее** open source **Flannel**; **Underlay**: потери **≤ 5 %** относительно прямого подключения; network policies, изоляция на уровне контейнера |
| **Comprehensive cloud native security** | **Security-hardened container runtime**; сканирование **образов**; мониторинг runtime в реальном времени |
| **Unified large-scale scheduling** | До **10 000 узлов** в кластере; **Volcano** — эффективность планирования **+30 %** |

- Доступ: **консоль**, **нативный Kubernetes API и CLI**
- O&M: мониторинг, логи, алармы, события; **Cluster Autoscaler** (узлы), **custom HPA** (поды)
- Add-ons: **virtual-kubelet, Volcano, Prometheus, KubeFlow**; service governance, **gray release**
- Иерархия: **кластер → node → pod → container**

### 1.2 CCI — Cloud Container Instance
###### [Стр. 7–9](<../Presentations/13. Containers and Agility.pdf#page=7>)

> [!IMPORTANT]
> **Определение**
>
> **CCI** — **serverless container engine**: запуск контейнеров **без создания и управления кластерами серверов**. Приложения работают на серверах, но **всё управление ими — на CCI**.

- **Billed by second** (посекундная оплата), платите только за ресурсы workload'ов
- **Старт за секунды**, быстрая эластичность
- **Встроенный scheduler**
- Интеграция с **SWR**
- Развёртывание через **консоль, kubectl или Kubernetes API**
- Единый пул: **x86, Arm64, GPU, Ascend**; сценарии — **AI, CI/CD, genomics**, web-приложения, функции

> [!TIP]
> **⭐ CCE vs CCI**
>
> **CCE** — вы управляете **кластером и узлами** (полный контроль, долгоживущие сервисы). **CCI** — **serverless**, узлов нет, **посекундная** оплата (пики, batch, CI/CD).

### 1.3 SWR — SoftWare Repository for Container
###### [Стр. 10–11](<../Presentations/13. Containers and Agility.pdf#page=10>)

> [!IMPORTANT]
> **Определение**
>
> **SWR** — простое, безопасное и надёжное управление **образами контейнеров на всём жизненном цикле**. **Push, pull и управление Docker-образами** через **SWR console, Docker API или Docker CLI**.

- Работает с **CCE и CCI** или как **независимый** реестр образов
- Использование: через **консоль или API**

### 1.4 Full-stack container services
###### [Стр. 12](<../Presentations/13. Containers and Agility.pdf#page=12>)

| Уровень | Состав |
|---|---|
| Container infrastructure | **CCE, CCI**, **CCE@HCS Online** |
| Container O&M | **SWR, RFS, ASM, AOM** |
| ⭐ Cloud native platform (open source) | **Volcano** — batch scheduling · **KubeEdge** — edge-контейнеры · **Karmada** — multi-cloud контейнеры |
| Solutions | Intelligent Edge Computing · High-Performance Batch Computing · Multi & Hybrid Cloud Container |

Свойства: **ease of use** · **easy O&M** · **high performance**.

### 1.5 Serverless
###### [Стр. 13–17](<../Presentations/13. Containers and Agility.pdf#page=13>)

> [!IMPORTANT]
> **Что такое serverless (стр. 13)**
>
> Модель, в которой **платформа** запускает, выполняет и удаляет функции и **сама настраивает** compute, сеть, безопасность и HA. Разработчик пишет **только логику**. Платформа следит за **event source** и выполняет функцию при событии; **автоматически** масштабирует при параллельных событиях и сворачивает после. Оплата — **только за время выполнения**.

**⭐ Классификация (стр. 14)**

| Тип | Суть |
|---|---|
| **BaaS** (Backend-as-a-Service) | **API-сервисы третьих сторон**, заменяющие части функциональности приложения (БД, сообщения, безопасность); автоматически масштабируются |
| **FaaS** (Functions-as-a-Service) | **Event-driven** вычисления: функции запускаются **событиями или HTTP-запросами**; небольшие блоки кода, без управления серверами |

**Почему serverless (стр. 15):** **быстро** (rollout **за секунды** вместо недель/месяцев) · **просто** (масштабирование за **миллисекунды**, HA, **O&M-free**) · **выгодно** (**pay per use**, точный биллинг).

**Решение Huawei (стр. 17):**
- **FaaS**: function computing, **function orchestration**
- **BaaS**: БД, сообщения, безопасность…; **EventBridge** (события), **Service Bridge** (сервисы)
- Инструменты: **CloudIDE, CI/CD, DevStar**; observability: логи, мониторинг, **tracing**
- Применение: web, mobile, big data, AI, видео, офис
- ⭐ Преимущества: **быстрый rollout**, **простое версионирование**, **pay per use**, **auto scaling**, **ниже O&M-затраты**

### 1.6 FunctionGraph
###### [Стр. 18–21](<../Presentations/13. Containers and Agility.pdf#page=18>)

> [!IMPORTANT]
> **Определение**
>
> **FunctionGraph** — **serverless function service** (FaaS Huawei Cloud).

- **Жизненный цикл multi-version** функций
- **Pay only for what you use**; **бесплатная квота каждый месяц**
- **Без обслуживания**
- **Visualized workflow orchestration**

**Почему FunctionGraph (стр. 19):**
- **Simplified development**: загружаете **код или container image**; разработка — **часы**, деплой — **минуты**; serverless application center (шаблоны)
- **Auto scaling**: ресурсы по числу **конкурентных запросов**, CPU/GPU — **за миллисекунды**
- **Extremely low cost**: оплата по **времени и числу вызовов**, экономия **до 90 %**
- Сценарии: **AIGC**, обработка **аудио/видео**, **web backend**

**Пример (стр. 20):** фото со смартфона → **bucket** → **SMN** → workflow: **распознавание** → **сжатие** → thumbnail bucket + **GaussDB(for Mongo)**. Event-driven, почти без обслуживания, легко реализовать микросервисы.

**⭐ Как использовать (стр. 21)**
1. Код на **Node.js, Python, Java, Go, C#, PHP**
2. Загрузить: **inline-редактор, ZIP, JAR** или **ZIP из OBS**
3. **Trigger**: **RESTful API** или **события облачных сервисов**
4. **Auto scaling** — **без настройки**
5. Логи — через **LTS**
6. Графики мониторинга — через **AOM**
7. Оплата — по **числу запросов** и **длительности** выполнения

---

## 2. Container-based Microservice Deployment

### 2.1 ⭐ Эволюция архитектуры
###### [Стр. 23](<../Presentations/13. Containers and Agility.pdf#page=23>)

| | **1st gen: Monolithic** | **2nd gen: SOA** | **3rd gen: Microservice** |
|---|---|---|---|
| Связанность | **Tightly coupled**, одно изменение влияет на всю систему | **Loosely coupled** | **Decoupled** |
| Кто использует | — | **Крупные** предприятия | **SME, стартапы, интернет-компании** |
| Интеграция | Закрытая архитектура; повторные вложения в ОС, БД, middleware | Через **ESB** | Лёгкие API |
| Команды | — | **100–200** человек | **Two-pizza teams** |
| **TTM** | — | **Месяцы** | **Дни или недели** |
| Масштабирование | — | Централизованное, **плановый простой** | **Auto scaling**, **hitless** upgrade, DevOps (**CI/CD**) |

### 2.2 Monolithic
###### [Стр. 24](<../Presentations/13. Containers and Agility.pdf#page=24>)
- **Легко** развёртывать и тестировать; хорошо на **ранней** стадии
- С ростом требований и команды код «раздувается» → **ниже** maintainability и гибкость, **выше** стоимость
- Типичный пример — **MVC** (Model, View, Controller)

### 2.3 ⭐ Microservices
###### [Стр. 25–28](<../Presentations/13. Containers and Agility.pdf#page=25>)

> [!NOTE]
> **James Lewis & Martin Fowler**
>
> Микросервисная архитектура — разработка приложения как **набора небольших сервисов**, каждый в **своём процессе**, общающихся **лёгкими механизмами** (обычно **HTTP resource API**). Сервисы строятся **вокруг бизнес-возможностей** и **независимо развёртываются** автоматизированно.

**⭐ 4 характеристики — должны выполняться все (стр. 26)**

| | Характеристика | Пояснение |
|---|---|---|
| **Small** | Маленький, **одна задача** | Размер — не строки кода, а **2-pizza team** (Amazon) на сервис; **одна чёткая ответственность** |
| **Independent** | **Свой процесс** | В отличие от монолита, где всё в одном большом процессе |
| **Light** | **Лёгкое** взаимодействие (HTTP, REST) | В отличие от **SOA с ESB** и централизованным управлением |
| **Loose** | **Независимое развёртывание** | Независимая **компиляция** (нет зависимости от бинарных API), **развёртывание** (нет порядка деплоя), **запуск** (нет порядка старта) |

**⭐ Преимущества (стр. 28)**
- **Легко разрабатывать и поддерживать** — одна функция, мало кода
- **Быстрый старт** отдельного сервиса
- **Деплой только изменённого** микросервиса (монолит — целиком)
- **Свободный выбор технологий**: MySQL / **Neo4j** (графы), Java / Node.js

> [!IMPORTANT]
> **Обсуждение (стр. 29)**
>
> Подходят ли микросервисы **всем** приложениям? (нет) · Обязательно ли разворачивать их **в контейнерах**? (нет — можно в VM, но контейнеры удобнее)

### 2.4 От VM к serverless
###### [Стр. 31](<../Presentations/13. Containers and Agility.pdf#page=31>)

| Модель | Стек |
|---|---|
| **VM** | BMS → Host OS → **Hypervisor** → **Guest OS** → Bin/Libs → App |
| **Container** | BMS → Host OS → **Container Engine / Orchestrator** → Bin/Libs → App (без guest OS) |
| **Serverless** | Только **код** → **FunctionGraph** |

---

## 3. Building and Using an Agile System

### 3.1 Waterfall
###### [Стр. 33–34](<../Presentations/13. Containers and Agility.pdf#page=33>)

> [!IMPORTANT]
> **Определение**
>
> **Waterfall** — **последовательный** процесс: requirements → design → development → testing → deployment → maintenance. Каждая фаза — **один раз**, после завершения предыдущей. Подходит, когда **требования фиксированы** или изменения **дороги**.

| ✅ Плюсы | ❌ Минусы |
|---|---|
| **Чёткая структура** | **Обратная связь** только по текущей фазе |
| **Чёткие обязанности** | **Клиент не вовлечён** после постановки требований |
| **Точный backtracking** проблем | **Дорого и негибко**: следующие ждут предыдущих; не для срочных проектов |
| Чёткое разделение фаз (не параллельно) | **Жёсткие процессы** |
| Плавная передача информации: **ревью** deliverable на каждой фазе | |

### 3.2 ⭐ Agile Manifesto
###### [Стр. 35](<../Presentations/13. Containers and Agility.pdf#page=35>)

> [!IMPORTANT]
> **4 ценности**
>
> - **Individuals and interactions** over processes and tools
> - **Working software** over comprehensive documentation
> - **Customer collaboration** over contract negotiation
> - **Responding to change** over following a plan
>
> Правое ценно, но **левое ценнее**.

**12 принципов (кратко):**
1. Высший приоритет — **удовлетворить клиента ранней и непрерывной поставкой**
2. **Приветствовать изменения** требований даже поздно
3. Поставлять работающее ПО **часто** (от недель до месяцев, лучше короче)
4. Бизнес и разработчики работают **вместе ежедневно**
5. Мотивированные люди + среда + **доверие**
6. Лучшая коммуникация — **лицом к лицу**
7. **Работающее ПО — главная мера прогресса**
8. **Устойчивый темп** бесконечно
9. Внимание к **техническому совершенству** и дизайну
10. **Простота** — искусство не делать лишнюю работу
11. Лучшие решения — от **самоорганизующихся команд**
12. Регулярная **ретроспектива** и корректировка

### 3.3 ⭐ Agile vs Waterfall
###### [Стр. 36–37](<../Presentations/13. Containers and Agility.pdf#page=36>)

| | **Waterfall** | **Agile** |
|---|---|---|
| Подход | **Plan-driven** | **Value-driven** |
| Фиксировано | **Requirements** | **Resources и Time** |
| Оценивается | Resources, Time | **Features** |
| Ценность | В конце | **Непрерывно**; выше **visibility и adaptability**, риски обнаруживаются **раньше** |

**Методологии (13th State of Agile Report):** **Scrum — 54 %** (лидер), несколько методов — 14 %, **Scrum/XP — 10 %**, **Kanban — 5 %**, iterative — 3 %, Lean startup — 2 %, **XP — 1 %**. Также DSDM, FDD, RAD.

### 3.4 ⭐ DevOps
###### [Стр. 38–39](<../Presentations/13. Containers and Agility.pdf#page=38>)

> [!IMPORTANT]
> **Определение (Wikipedia)**
>
> **DevOps** (Development + Operations) — **культура, движение или практика**: сотрудничество разработчиков и IT-специалистов + **автоматизация поставки ПО и изменений инфраструктуры** → сборка, тестирование и релиз **быстрее, чаще и надёжнее**.

- **Amazon**: расширение agility от разработки до **бизнеса и эксплуатации**; приложения — build, coverage, unit test, packaging, deploy; инфраструктура — provisioning, configuration, orchestration
- **Microsoft**: не технология, а **mindset** и **культурная эволюция**; **путь, а не цель**; внедрять **постепенно**
- Эксперты: оптимизировать **целое**, а не «силосы» (**Theory of Constraints**); быстрее TTM, меньше IT-потерь

**DevOps lifecycle (стр. 39):** Plan → Code → Build → Test → Release → Deploy → Monitor. **CI** (plan–test) + **CD** (до deploy). Основа — **Culture, Automation, Lean, Measurement, Sharing** (CALMS), Agile, **break down barriers**.

### 3.5 CodeArts и pipeline
###### [Стр. 40–43](<../Presentations/13. Containers and Agility.pdf#page=40>)

> [!IMPORTANT]
> **CodeArts**
>
> **One-stop DevSecOps** платформа: out-of-the-box облачные сервисы для **требований, коммита кода, проверки, сборки, верификации, деплоя и релиза** на всём жизненном цикле ПО.

**One-stop microservice change platform (стр. 41):** ориентация на ценность; **срочное — в первую очередь**; **branch development mode** (feature-ветки → master → releases); **delivery by feature**.

**⭐ DevOps pipeline panorama (стр. 42)**

| Этап | Сервис | Суть |
|---|---|---|
| Plan / Design | **Project management** | Multi-project, **agile-итерации** |
| Develop | **Code hosting** | **Git**-хостинг |
| | **Code check** | **Статический** анализ и **security check** (много языков) |
| Test | **CloudTest** | Test management, **API test**, **performance test** |
| Compile | **Build** | **Параллельная** сборка в облаке, много языков |
| Package | **SWR** | Образы контейнеров |
| Deploy | **Deploy** | **One-click**, script и container deployment |
| Run | **CCE** | Enterprise-контейнеры |

**Cloud native gray release (стр. 43):** раскатка по кольцам **Ring 0 → Ring 4** (gray environment → постепенно на всех).

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Compared with the waterfall model, what are the advantages of agile development?**
>
> A. Timely response to changes
> B. Short period
> C. Timely feedback
> D. Customers engagement
>
> <details><summary>Ответ</summary>
>
> **ABCD**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service runs containers without creating or managing server clusters and is billed by second?**
>
> A. CCE  B. CCI  C. SWR  D. ECS
>
> <details><summary>Ответ</summary>
>
> **B — CCI** (serverless containers).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What is the maximum number of nodes in a single CCE cluster?**
>
> A. 1,000  B. 5,000  C. 10,000  D. Unlimited
>
> <details><summary>Ответ</summary>
>
> **C — 10 000**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which of the following is a FaaS service on Huawei Cloud?**
>
> A. CCE  B. FunctionGraph  C. SWR  D. RFS
>
> <details><summary>Ответ</summary>
>
> **B — FunctionGraph**.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which are characteristics of microservices?**
>
> A. Small, single responsibility  B. Run in their own processes  C. Communicate via ESB with centralized governance  D. Independently deployable
>
> <details><summary>Ответ</summary>
>
> **ABD**. ESB и централизованное управление — признак **SOA**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) In the Agile Manifesto, which is valued more?**
>
> A. Following a plan  B. Comprehensive documentation  C. Customer collaboration  D. Processes and tools
>
> <details><summary>Ответ</summary>
>
> **C**. (Также individuals & interactions, working software, responding to change.)
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which open source project from Huawei is a batch scheduling engine?**
>
> A. KubeEdge  B. Karmada  C. Volcano  D. Istio
>
> <details><summary>Ответ</summary>
>
> **C — Volcano**. KubeEdge — edge, Karmada — multi-cloud.
>
> </details>

> [!IMPORTANT]
> **(True/False) Microservices must be deployed using containers.**
>
>
> <details><summary>Ответ</summary>
>
> **False** — контейнеры удобны, но не обязательны.
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - **CCE**: оркестрация, **Kubernetes + Docker**, сети в **VPC**, **HA master** автоматически, **kubectl**; **до 10 000 узлов**; **Volcano +30 %**; overlay **+30 % к Flannel**, underlay **≤ 5 %** потерь; Kunpeng, **GPU/Ascend**, VM + BMS; hardened runtime, сканирование образов
> - **CCI**: **serverless containers**, **посекундная** оплата, старт за секунды, встроенный scheduler, интеграция с **SWR**; kubectl / K8s API
> - **SWR**: реестр **Docker-образов**, push/pull через **console, Docker API, Docker CLI**; с CCE/CCI или самостоятельно
> - Open source: **Volcano** (batch), **KubeEdge** (edge), **Karmada** (multi-cloud)
> - **Serverless**: платформа управляет всем, оплата **только за выполнение**; **BaaS** (API-сервисы) + **FaaS** (event-driven функции)
> - **FunctionGraph**: multi-version, **бесплатная квота**, workflow orchestration; **Node.js, Python, Java, Go, C#, PHP**; код inline / **ZIP / JAR / OBS** / container image; триггеры — **API или события**; логи **LTS**, мониторинг **AOM**; оплата — **число запросов × длительность**; экономия **до 90 %**
> - Архитектуры: **Monolithic** (tightly coupled, **MVC**) → **SOA** (loosely coupled, **ESB**, команды 100–200, TTM месяцы) → **Microservice** (decoupled, **two-pizza**, TTM дни/недели, CI/CD)
> - Микросервисы (Lewis & Fowler): **Small, Independent, Light, Loose** — **все четыре**; плюсы — простота, быстрый старт, деплой только изменённого, **любой tech stack**
> - **Waterfall**: последовательно, **plan-driven**, фиксированы **требования**; минусы — поздняя обратная связь, клиент не вовлечён, дорого, жёстко
> - **Agile**: **value-driven**, фиксированы **ресурсы и время**, оцениваются **features**; 4 ценности манифеста; **Scrum 54 %**
> - **DevOps** = Dev + Ops: культура + **автоматизация**; lifecycle Plan → Code → Build → Test → Release → Deploy → Monitor; **CI/CD**
> - **CodeArts** — **one-stop DevSecOps**: project mgmt → code hosting (Git) → code check → **CloudTest** → build → **SWR** → deploy → **CCE**
> - **Gray release** — кольца **Ring 0–4**

## Acronyms
**CCE** Cloud Container Engine · **CCI** Cloud Container Instance · **SWR** SoftWare Repository for Container · **ASM** Application Service Mesh · **AOM** Application Operations Management · **RFS** Resource Formation Service · **HCS** Huawei Cloud Stack · **HPA** Horizontal Pod Autoscaler · **BaaS** Backend-as-a-Service · **FaaS** Function-as-a-Service · **AIGC** AI-Generated Content · **SOA** Service-Oriented Architecture · **ESB** Enterprise Service Bus · **MVC** Model-View-Controller · **TTM** Time to Market · **SME** Small and Medium-sized Enterprise · **REST** Representational State Transfer · **CI/CD** Continuous Integration / Continuous Delivery · **DevOps** Development + Operations · **DevSecOps** Development, Security, Operations · **XP** Extreme Programming · **DSDM** Dynamic Systems Development Method · **FDD** Feature-Driven Development · **RAD** Rapid Application Development · **BMS** Bare Metal Server · **VM** Virtual Machine · **LTS** Log Tank Service · **SMN** Simple Message Notification
