---
tags: [huawei, cloud, exam, chapter-2, architecture, ha, evolution]
source: "2. Typical Service Implementation Solutions on the Cloud.pdf"
---

# Chapter 2 — Typical Service Implementation Solutions on the Cloud

> [!NOTE]
> **Источник**
>
> [2. Typical Service Implementation Solutions on the Cloud.pdf](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf>) (38 стр.)
> Номера страниц — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Объяснить **распространённые архитектуры приложений**: 3-layer, 4-layer, MVC, microservices
> 2. Знать **базовые инфраструктурные сервисы** Huawei Cloud (ECS, VPC, Security Group, Subnet, Network ACL, EIP, RDS, OBS, CTS, CES, IAM)
> 3. Знать **12 шагов эволюции HA-архитектуры** и какой сервис Huawei Cloud закрывает каждый шаг

> [!TIP]
> **Главная мысль главы**
>
> **Application instance** — **минимальная единица** развёртывания и миграции сервиса в облако. Архитектура развивается постепенно: от одного сервера до микросервисов, и каждый шаг решает проблему предыдущего.

## Содержание
1. [1. Typical Service System Construction on the Cloud](#1-typical-service-system-construction-on-the-cloud) — стр. 5–13
   - [1.1 Application и Application Instance](#11-application-и-application-instance)
   - [1.2 Слои приложения (Application Layering)](#12-слои-приложения-application-layering)
   - [1.3 Пример: интернет-магазин в облаке](#13-пример-интернет-магазин-в-облаке)
   - [1.4 Список базовых сервисов](#14-список-базовых-сервисов)
2. [2. Discussion on Cloud-based HA Architecture Design](#2-discussion-on-cloud-based-ha-architecture-design) — стр. 15–34
   - [2.1 Проблемы базовой архитектуры](#21-проблемы-базовой-архитектуры)
   - [2.2 ⭐ 12 шагов эволюции архитектуры](#22--12-шагов-эволюции-архитектуры)
   - [2.3 Подробно по шагам](#23-подробно-по-шагам)
3. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Typical Service System Construction on the Cloud

### 1.1 Application и Application Instance
###### [Стр. 5–6](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=5>)

#### Определения (стр. 5)
| Понятие | Определение |
|---|---|
| **Application** | Логический набор **одной или нескольких независимых и завершённых функций**, тесно связанных между собой и имеющих конкретные бизнес-особенности. **Application services** дают возможности внешним системам через **переиспользуемые API** |
| **Business** | Способ, которым представляется **ценность бизнес-возможностей**. **Business services** — товары/услуги, предоставляемые организацией через **явные API** и явно ею управляемые |

Иерархия (capability framework): **Business domain → Business sub-domain → Business capability → Business service** ↔ **Application domain/group → Application → Application system module → Application service**; данные: **Conceptual → Logical → Physical model**.

#### Application vs Application Instance (стр. 6) ⭐
> [!IMPORTANT]
> **Application**
>
> **Наименьшая единица ПО**, которая может **самостоятельно выполнить сервисный процесс** для клиента. Обязательно два элемента:
> - **Only one vendor** — один поставщик, отвечает за **любые изменения кода**
> - **Only one owner** — один владелец со стороны заказчика, отвечает за **жизненный цикл** (upgrade, update, replacement, elimination), решает **когда делать cutover** и **принимает** приложение
>
> Application = набор программных систем с уникальными vendor и owner, **без привязки к среде выполнения**.

> [!IMPORTANT]
> **Application Instance**
>
> **Независимая среда выполнения** приложения. Имеет **атрибуты окружения**: учётную запись и пароль, адрес доступа, переменные окружения.

| Факт | Значение |
|---|---|
| Соотношение application : instance | **1 : N** |
| Минимальная единица миграции в облако | **Application instance** |

---

### 1.2 Слои приложения (Application Layering)
###### [Стр. 7–10](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=7>)

#### Трёхуровневая архитектура (3-layer) (стр. 7)
Сверху вниз:

| Слой | Другие названия | Что делает |
|---|---|---|
| **UIL** — User Interface Layer | **Web layer** | Интерфейс пользователя |
| **BLL** — Business Logic Layer | **Domain / Service layer** | Обрабатывает сервисную (бизнес-) логику |
| **DAL** — Data Access Layer | **DAO** (Data Access Object) pattern | Напрямую работает с БД: add, delete, modify, update, query |

#### Четырёхуровневая архитектура (4-layer) (стр. 8)
Проблема 3-layer: **реализация простая, но BLL «раздувается»** — вся логика скапливается там. Решение — добавить **Manager layer** (general processing layer).

| Слой | Функции |
|---|---|
| **Web** (request processing) | Пересылка контроля доступа, **проверка базовых параметров**, обработка не переиспользуемых сервисов |
| **Service** | Конкретная бизнес-логика |
| **Manager** ⭐ (general processing) | 1) **Предобработка результатов** и преобразование исключений от **сторонних платформ**; 2) **общие возможности** для Service: **кэш**, **middleware**; 3) работает с DAO, **комбинирует и переиспользует несколько DAO** |
| **DAO** (persistence) | Обмен данными с **MySQL, Oracle, HBase** |

#### MVC — Model-View-Controller (стр. 9)
Разделяет приложение на 3 логических компонента; бизнес-логика собрана в одном месте → UI можно менять, **не переписывая логику**.

| Компонент | Роль |
|---|---|
| **View** | **GUI**, отображает данные Model, принимает запросы пользователя |
| **Model** | **Данные и бизнес-логика**: меняет состояние, сохраняет/удаляет/запрашивает данные (доступ к БД) |
| **Controller** | **Принимает запрос** → передаёт Model → **выбирает View** и отдаёт ей данные Model |

Поток: User → **Controller** → **Model** → Controller → **View** → User

#### Microservice-архитектура (стр. 10)
- Приложение разбивается на группу **маленьких сервисов (microservices)**, которые вместе дают бизнес-возможности
- Каждый микросервис **проектирует, разрабатывает и тестирует независимая команда**; **деплоится отдельно**
- У каждого — **своя функция** и **свой data persistence layer** (пример: Payment, User information, Recommendation, Product catalogs)

> [!TIP]
> **Как запомнить эволюцию**
>
> **3-layer** (просто, но раздувается) → **4-layer** (+Manager для общих вещей) → **MVC** (отделить UI от логики) → **Microservices** (независимые сервисы, команды и деплой)

---

### 1.3 Пример: интернет-магазин в облаке
###### [Стр. 11–12](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=12>)

Типовая 3-layer архитектура в регионе **cn-east-3**:

| Зона | Компоненты |
|---|---|
| Пользователи | → **CDN** (статика из **OBS**) → **ELB** |
| **Service VPC** | **Front-end subnet** (web server) → **Application subnet** (application server, order management) → **Data subnet** (database) |
| **O&M VPC** | **O&M subnet** с **Jump server** (бастион); доступ из **IDC / офиса** клиента через **VPN** |
| Management services | **CTS** (аудит), **Cloud Eye** (мониторинг), **IAM** (права) |

---

### 1.4 Список базовых сервисов
###### [Стр. 13](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=13>) ⭐

| Сервис | Суть (для экзамена) |
|---|---|
| **ECS** | Базовый вычислительный компонент: **vCPU, память, ОС, EVS-диски**; используется как обычный компьютер/физический сервер |
| **VPC** | **Логически изолированная** приватная виртуальная сеть для серверов, контейнеров, БД. Настраиваются subnets, security groups, network ACL, EIP и bandwidth. Связь с on-prem ЦОД — **Direct Connect** или **VPN** |
| **Security Group** | Набор **правил контроля доступа** для ресурсов с **одинаковыми требованиями безопасности** и **взаимным доверием**; правила применяются ко **всем ресурсам группы** (уровень **инстанса**) |
| **Subnet** | Уникальный **CIDR-блок** внутри VPC; **все ресурсы VPC должны быть в подсетях** |
| **Network ACL** | **Опциональный** уровень защиты для **подсетей**; контролирует трафик **в/из подсети** |
| **EIP** | Независимый **публичный IP + bandwidth**. Без EIP (только private IP) ресурс **не выходит в Интернет напрямую**. Привязывается к **ECS, BMS, virtual IP, load balancer, NAT gateway** |
| **RDS** | Облачная **реляционная БД**: надёжная, масштабируемая, простая в управлении, готова к работе сразу |
| **OBS** | Объектное хранилище для **массивных данных**: неограниченное, безопасное, надёжное, дешёвое |
| **CTS** | **Записывает операции** над облачными ресурсами аккаунта → **security analysis, отслеживание изменений, compliance-аудит, поиск неисправностей** |
| **CES (Cloud Eye)** | **Многомерный мониторинг** (ECS, bandwidth…): метрики, **alarm rules**, выявление аномалий |
| **IAM** | **Управление правами доступа** к облачным сервисам и ресурсам |

> [!WARNING]
> **Security Group vs Network ACL**
>
> | | Security Group | Network ACL |
> |---|---|---|
> | Уровень | **Инстанс** (ECS, контейнер, БД) | **Подсеть** |
> | Обязателен? | Да, ресурс всегда в SG | **Опционален** |

> [!WARNING]
> **CTS vs Cloud Eye**
>
> **CTS** = **кто и что сделал** (аудит операций) · **Cloud Eye (CES)** = **как работают ресурсы** (метрики и алармы)

---

## 2. Discussion on Cloud-based HA Architecture Design

### 2.1 Проблемы базовой архитектуры
###### [Стр. 15–16](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=15>)
Архитектура из п. 1.3 реализует **базовые функции** сайта, но имеет много проблем. Их анализируют по **5 принципам**: **Security · Reliability · Performance · Cost-effectiveness · Maintainability** (см. [Chapter 1](<Chapter 1.md#42--пять-принципов-проектирования-five-principles>)).

---

### 2.2 ⭐ 12 шагов эволюции архитектуры
###### [Стр. 17](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=17>)

> [!NOTE]
> **Важно**
>
> 12 шагов **не обязательно выполнять по порядку**, и **не каждый шаг обязателен** — применять **гибко, по необходимости**.

| # | Шаг | Сервисы Huawei Cloud | Решает | Новая проблема |
|---|---|---|---|---|
| 1 | **Single-node deployment** | ECS | Старт: всё на одной машине | Конкуренция за ресурсы app и БД |
| 2 | **Separation of applications and data** | ECS + ECS (self-managed DB) **или ECS + RDS** | Нагрузка + DR | Один app-сервер, **SPOF** |
| 3a | **App cluster: primary/standby** | ECS + RDS (+ **keepalived**, **virtual IP**) | Убирает SPOF | **Нет балансировки**, мощность одного сервера |
| 3b | **App cluster: load balancing** | ECS + RDS + **ELB (L7)** | Доступность и масштабируемость | **Сессии**; нагрузка на БД |
| 4 | **Isolating read & write databases** | ECS + **RDS (primary/standby)** + ELB | Чтение уходит на standby | Приложение само выбирает источник данных |
| 5 | **Reducing DB read pressure with cache** | … + **DCS** | Горячие данные из кэша | **Неэффективный fuzzy-поиск** |
| 6 | **Improving read efficiency with a search engine** | … + **Elasticsearch (ES)** | Быстрый и точный поиск | Высокая **нагрузка на запись** |
| 7 | **Database sharding** (vertical / horizontal) | … + **DDM** | Узкое место по объёму данных | Консистентность, cross-DB join, SQL routing; **далёкие пользователи — высокая задержка** |
| 8 | **Introducing NoSQL** | **MRS** (big data) + **DWS** + **DDS** | Отчёты, full-text, гибкие структуры | Много компонентов, сложно обновлять |
| 9 | **Async decoupling with message middleware** | **DMS** | Связанность подсистем | — |
| 10 | **Nearby access & content decoupling (CDN)** | **CDN** | Статика ближе к пользователю | Обновление кэша статики |
| 11 | **Multi-site & multi-active DR** | ELB (L4+L7) + **CBR** + RDS (P/S); 3rd-party: **intelligent DNS, GSLB** | Нагрузка одного сайта, доступность | Растут требования к поиску/аналитике |
| 12 | **Microservice** | **FusionStage**, **CCE / CCI** + **SWR**, **ASM** (service mesh) | Скорость итераций, CD | Сложность распределённой системы |

> [!TIP]
> **Как запомнить порядок**
>
> **Один сервер → разделить app/DB → кластер app → разделить read/write → кэш → поиск → шардинг → NoSQL → очередь → CDN → multi-site → микросервисы**
> Логика: каждый шаг снимает «узкое место», которое было «недостатком» предыдущего.

---

### 2.3 Подробно по шагам

#### Step 1: Single-Node Deployment
###### [Стр. 18](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=18>)
- Всё ПО на **одном компьютере**: JVM-контейнер (**Tomcat, Jetty, JBoss**), фреймворки (JSP/Servlet, Maven + Spring + Struts + Hibernate / Spring MVC + MyBatis), СУБД (**MySQL, SQL Server, Oracle**) через **JDBC**
- Сервис: **ECS**
- ❌ **Resource contention** между приложением и БД; один узел не тянет нагрузку

#### Step 2: Separation of Applications and Data
###### [Стр. 19](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=19>)
- **БД-сервер отдельно от web-сервера** → растут **нагрузочная способность** и **DR**
- Сервисы: **ECS + ECS (self-managed DB)** или **ECS + RDS**
- ❌ Один app-сервер не справляется с ростом трафика; **SPOF**

#### Step 3: Application Server Clusters
###### [Стр. 20–21](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=20>)
| | **Primary/Standby** (стр. 20) | **Load Balancing** (стр. 21) |
|---|---|---|
| Как | ≥ 2 app-сервера, общая БД; переключение через **keepalived**; оба связаны с одним **virtual IP** | ≥ 2 app-сервера, общая БД; **ELB** распределяет трафик по алгоритму |
| Сервисы | ECS + RDS | ECS + RDS + **ELB (Layer 7)** |
| ✅ | Убирает SPOF | **Сильно повышает доступность и масштабируемость** |
| ❌ | **Нет балансировки** — работает только один; ограничена мощность одного сервера | Нужно обрабатывать **сессии** (cookie carrying sessions); **нагрузка на БД всё ещё высокая** |

#### Step 4: Isolating Read & Write Databases
###### [Стр. 22](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=22>)
- Просто разделить БД на две части нельзя → **данные станут неконсистентными**
- Решение: **read/write isolation** + **primary/standby replication**: **запись → primary**, **чтение → standby** (синхронизация)
- Сервисы: ECS + **RDS (primary/standby)** + ELB
- ✅ Снижает нагрузку на primary
- ❌ **Приложение само должно выбирать источник данных** среди нескольких standby

#### Step 5: Reducing the Database Read Pressure with Cache
###### [Стр. 23](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=23>)
- **Правило 80/20**: малая часть **редко изменяемых, но часто читаемых** данных → кэш
- **Local cache** — быстрый, но **без совместного доступа и HA**; **cache cluster** — **HA, shared, большая ёмкость**
- Сервисы: ECS + RDS (P/S) + ELB + **DCS** (Distributed Cache Service, Redis)
- ✅ Горячие данные из DCS → меньше чтений БД → лучше UX
- ❌ **Неэффективный fuzzy keyword search**

#### Step 6: Improving Read Efficiency Through a Search Engine
###### [Стр. 24](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=24>)
- Поиск товаров по названию через **SQL `LIKE`** — **дорого и неточно**
- Решение: **inverted index** поискового движка
- Сервисы: … + **Elasticsearch (ES)**
- ✅ Скорость и точность поиска
- ❌ **Высокая нагрузка на запись** в БД

#### Step 7: Database Sharding
###### [Стр. 25–27](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=25>)
Сервисы: ECS + RDS (P/S) + ELB + DCS + ES + **DDM** (Distributed Database Middleware)

| | **Vertical partitioning** | **Horizontal partitioning** |
|---|---|---|
| Как | Делить данные **по функциям**: transactions, products, users → **разные БД** | Когда объём данных/обновлений достиг **предела одной БД/таблицы** → **одна таблица** делится на **2+ БД** (без создания отдельных таблиц) |
| ✅ | Не нужно хранить всё в одной БД; оптимизация по сервисам | Отлично для **быстро растущего объёма записи** |
| Проблемы | **Консистентность и синхронизация** между БД; **cross-service транзакции** и **cross-DB join** | **SQL routing** (где лежат данные?); **первичные ключи** (auto-increment больше не работает); **пагинация** |

Общая архитектура (стр. 27): **vertical partitioning БД записи** + **horizontal partitioning БД чтения**.
❌ Все пользователи ходят на **центральный сайт** → **высокая задержка** для удалённых.

#### Step 8: Introducing the NoSQL Database
###### [Стр. 28](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=28>)
- Проблемы реляционной БД: сбор отчётов падает на больших данных, сложные запросы тормозят остальные; **не подходит для full-text** и **переменных структур данных**
- Решения по сценариям:
  - **MRS HDFS** — хранение огромного числа файлов
  - **MRS HBase**, **Redis** — key-value
  - **OLAP** — многомерный анализ
  - NoSQL: **HBase, MongoDB, Neo4j**; поиск: **Lucene, Elasticsearch, Solr**
- Сервисы: **MRS** (MapReduce Service) + **DWS** (Data Warehouse Service) + **DDS** (Document Database Service)
- ✅ Совместимость с экосистемой, безопасность, удобство, HA
- ❌ Больше компонентов → **обновления и итерации сложнее** (слишком много кода в каждом приложении)

#### Step 9: Asynchronous Decoupling with Message-oriented Middleware
###### [Стр. 29](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=29>)
- Проблема: подсистемы **сложные и сильно связаны** → трудно разрабатывать и поддерживать
- **DMS** (Distributed Message Service) — fully managed очередь сообщений; **HTTP API, TCP SDK, Kafka SDK**
- 3 сценария:
  1. **Asynchronous decoupling**
  2. **Parallel and scheduled processing**
  3. **Multi-system integration** (с third-party приложениями)
- Система делится на центры: **Product center, User center, Transaction center**, связанные через message middleware

#### Step 10: Nearby Access and Content Decoupling (CDN)
###### [Стр. 30](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=30>)
- **Dynamic/static content decoupling**: статика отделяется от backend; кэшируется на **CDN** у провайдеров → пользователь берёт её из **ближайшего узла**
- Как работает CDN (8 шагов):
  1. Пользователь открывает `www.example.com` → запрос в **Local DNS**
  2. Local DNS → **Authoritative DNS**
  3. Authoritative DNS возвращает **CNAME** (`www.example.com.c.cdnhwc1.com`)
  4. Запрос к **DNS CDN**
  5. CDN выбирает **оптимальный PoP** (например, Beijing, IP = A)
  6. Возвращается IP A
  7. `GET` к PoP
  8. PoP возвращает ресурс (при промахе — **central PoP (level-2 cache)** → **origin server**)
- ✅ Backend становится сервис-ориентированным — **отдаёт только API**; frontend может использовать лучшие технологии
- ❌ **Обновление кэша статики**, стоимость обновления front/back

#### Step 11: Multi-site and Multi-active for Improved DR
###### [Стр. 31](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=31>)
- Один сайт не выдерживает большой нагрузки → **DR-сайт**, **active-active** повышает конкурентность и доступность
- Пример: on-prem production DC (80 % трафика) + Huawei Cloud (20 %), связь **private line**; **DRS** — real-time DR базы; **Auto Scaling** web/app серверов
- Сервисы: **ELB (L4 и L7)** + **CBR** + **RDS (P/S)**; third-party: **intelligent DNS, GSLB**, application-level DR
- ✅ Меньше нагрузка на один сайт, выше доступность
- ❌ Растут требования к поиску и аналитике — одной реляционной БД мало

#### Step 12: Microservice
###### [Стр. 32–34](<../Presentations/2. Typical Service Implementation Solutions on the Cloud.pdf#page=32>)
| Часть | Суть | Сервис Huawei Cloud |
|---|---|---|
| **Architecture** (стр. 32) | Сервисы → компоненты, быстро собираются в систему, деплоятся независимо. Проблемы распределённости: **registration & discovery, unified access & permissions, LB, конфигурация, circuit breaker, monitoring**. Ответ: компоненты **registration/discovery, gateway, LB, tracing, centralized configuration, circuit breaker** | **FusionStage** |
| **Containerization** (стр. 33) | Нужен инструмент автодеплоя → **контейнеры (Docker)**: образ с ОС и приложением → запуск на хосте; масштаб деплоя ×10, ×100, ×1000 | **CCE, CCI**, образы в **SWR** |
| **Service Mesh** (стр. 34) | Библиотеки (**Hystrix, Eureka**) **интрузивны** — разработчик думает о сетевых функциях. **Service mesh** — инфраструктурный слой: **sidecar-прокси** берут на себя discovery, LB, circuit breaking, timeouts; **прозрачен** для сервисов | **ASM** (на базе **Istio**) — решает проблемы **ServiceComb** (SDK-based) |

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Which of the following statements about Huawei Cloud infrastructure service features are **false**?**
>
> A. A VPC is a logically isolated network. By default, VPCs can interconnect with each other, and subnets in a VPC are isolated from each other.
> B. SFS provides file storage services on the cloud and has good cross-region read and write performance.
> C. RDS is a one-stop data service provided by Huawei Cloud and has good cross-AZ HA capabilities.
> D. IAM is a permissions management service provided by Huawei Cloud to authorize cross-account access.
>
> <details><summary>Ответ</summary>
>
> **AB**.
> A — наоборот: **VPC по умолчанию изолированы друг от друга**, а **подсети внутри одного VPC по умолчанию связаны**.
> B — SFS работает **внутри региона** (в пределах VPC); хорошей cross-region производительности нет.
> C — верно: RDS primary/standby может разворачиваться **в разных AZ**.
> D — верно: IAM управляет правами, а через **agency (делегирование)** даёт доступ другим аккаунтам.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What is the minimum unit for migrating an application to the cloud?**
>
> A. Application  B. Application instance  C. Business service  D. Application group
>
> <details><summary>Ответ</summary>
>
> **B — application instance** (application : instance = 1 : N).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which layer is added in the four-layer architecture compared with the three-layer architecture?**
>
> A. Web  B. Service  C. Manager  D. DAO
>
> <details><summary>Ответ</summary>
>
> **C — Manager** (general processing layer: кэш, middleware, комбинирование DAO, обработка ответов сторонних платформ).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Product search via SQL LIKE is slow and inaccurate. Which step of the architecture evolution solves this?**
>
> A. Cache (DCS)  B. Search engine (Elasticsearch)  C. Database sharding (DDM)  D. CDN
>
> <details><summary>Ответ</summary>
>
> **B** — inverted index поискового движка.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which are problems of horizontal database partitioning?**
>
> A. SQL routing  B. Auto-increment primary keys cannot be used directly  C. Pagination queries become harder  D. Session data must be shared
>
> <details><summary>Ответ</summary>
>
> **ABC**. D — проблема шага 3 (load balancing).
>
> </details>

> [!NOTE]
> Первый вопрос — со слайда 35; остальные составлены для самопроверки по материалу главы.

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - **Application** = 1 vendor + 1 owner, без среды выполнения · **Application instance** = среда (account/password, адрес, env vars) · **1 : N** · **instance = минимальная единица миграции**
> - **3-layer**: UIL (Web) → BLL (Service/Domain) → DAL (DAO) · недостаток: **BLL раздувается**
> - **4-layer**: Web → Service → **Manager** → DAO (MySQL, Oracle, HBase)
> - **MVC**: Controller принимает запрос → Model (данные, логика) → View (GUI)
> - **Microservices**: независимые команды, отдельный деплой, своя persistence
> - **Security Group** — инстанс; **Network ACL** — подсеть, опционально; **Subnet** — CIDR, все ресурсы VPC в подсетях
> - **EIP** → ECS, BMS, virtual IP, LB, NAT GW · VPC ↔ on-prem: **Direct Connect / VPN**
> - **CTS** — аудит операций · **Cloud Eye** — мониторинг и алармы · **IAM** — права
> - **12 шагов**: single node → app/data split → cluster (**keepalived + VIP** или **ELB L7**) → read/write split (**RDS P/S**) → cache (**DCS**, 80/20) → search (**ES**, inverted index) → sharding (**DDM**, vertical/horizontal) → NoSQL (**MRS, DWS, DDS**) → MQ (**DMS**: HTTP / TCP / Kafka SDK) → **CDN** (CNAME, nearest PoP) → multi-site (**ELB L4+L7, CBR, RDS**, GSLB, DRS) → microservices (**FusionStage, CCE/CCI + SWR, ASM/Istio**)
> - Шаги **не обязательно по порядку** и **не все обязательны**
> - Vertical = **по функциям** в разные БД; Horizontal = **одна таблица** по нескольким БД (SQL routing, PK, пагинация)
> - Service mesh = **sidecar**, неинтрузивно, в отличие от Hystrix/Eureka
> - VPC **изолированы** друг от друга по умолчанию; подсети в одном VPC **связаны**

## Acronyms
**ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **VPC** Virtual Private Cloud · **ACL** Access Control List · **CIDR** Classless Inter-Domain Routing · **EIP** Elastic IP · **RDS** Relational Database Service · **OBS** Object Storage Service · **CTS** Cloud Trace Service · **CES** Cloud Eye Service · **IAM** Identity and Access Management · **ELB** Elastic Load Balance · **VPN** Virtual Private Network · **CDN** Content Delivery Network · **PoP** Point of Presence · **DCS** Distributed Cache Service · **ES** Elasticsearch · **DDM** Distributed Database Middleware · **MRS** MapReduce Service · **DWS** Data Warehouse Service · **DDS** Document Database Service · **DMS** Distributed Message Service · **CBR** Cloud Backup and Recovery · **DRS** Data Replication Service · **GSLB** Global Server Load Balancing · **SLB** Server Load Balancing · **CCE** Cloud Container Engine · **CCI** Cloud Container Instance · **SWR** SoftWare Repository for Container · **ASM** Application Service Mesh · **SPOF** Single Point of Failure · **UIL** User Interface Layer · **BLL** Business Logic Layer · **DAL** Data Access Layer · **DAO** Data Access Object · **MVC** Model-View-Controller · **OLAP** Online Analytical Processing · **HDFS** Hadoop Distributed File System · **JDBC** Java Database Connectivity
