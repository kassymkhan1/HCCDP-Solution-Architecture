---
tags: [huawei, cloud, exam, chapter-1]
source: "1. Architecture Design Methodology on Huawei Cloud.pdf"
---

# Chapter 1 — Architecture Design Methodology on Huawei Cloud

> [!NOTE]
> **Источник**
>
> [1. Architecture Design Methodology on Huawei Cloud.pdf](<../Presentations/1. Architecture Design Methodology on Huawei Cloud.pdf>) (42 стр.)

> [!NOTE]
> **Что нужно уметь объяснить после главы**
>
> 1. Базовые понятия облачных вычислений
> 2. Инфраструктуру Huawei Cloud (Region, AZ)
> 3. Движущие силы миграции в облако (3 шт.)
> 4. **Пять принципов** проектирования облачной архитектуры

## Содержание
1. [1. Development and Key Features of Cloud Computing](#1-development-and-key-features-of-cloud-computing) — стр. 5–8
2. [2. Huawei Cloud Infrastructure](#2-huawei-cloud-infrastructure) — стр. 10–13
3. [3. Major Driving Forces for Service Cloud Migration](#3-major-driving-forces-for-service-cloud-migration) — стр. 15–18
4. [4. Cloud Service Architecture Design Principles](#4-cloud-service-architecture-design-principles) — стр. 20–30
5. [5. Typical Scenario Requirements on the Cloud (Vmall)](#5-typical-scenario-requirements-on-the-cloud-vmall) — стр. 32–39
6. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Development and Key Features of Cloud Computing
###### Стр. 5–8

### 1.1 Определение
**Cloud computing** — предоставление вычислительных ресурсов как **on-demand сервиса через Интернет**. Компании **не покупают, не настраивают и не обслуживают** ресурсы сами и **платят только за то, что используют** (pay-as-you-go).

### 1.2 Этапы развития (timeline)
Non-virtualization → **Virtualization** → **Cloud** → **Cloud native**

| Год | Событие | Этап |
|---|---|---|
| 2000 | Non-virtualization | физические серверы |
| 2001 | VMware выпускает GSX и ESX | Virtualization |
| 2006 | Выпуск **KVM** | Virtualization |
| 2006 | AWS выпускает **EC2 и S3** | Cloud |
| 2010 | **OpenStack** (версия A — Austin) | Cloud |
| 2011 | **Cloud Foundry** (PaaS) | Cloud |
| 2013 | **Docker** | Cloud native |
| 2014 | **AWS Lambda** (serverless) | Cloud native |
| 2015 | Основаны **OCI** и **CNCF** | Cloud native |
| 2018 | **Kubernetes (K8s)** «выпустился» из CNCF (graduation) | Cloud native |

![Chapter-1796101490534](<../assets/Chapter-1796101490534.webp>)

### 1.3 Модели развёртывания (Deployment Models)

| Модель | Кто владеет и управляет | Кому доступна |
|---|---|---|
| **Private cloud** | Сама организация | Только этой одной организации (exclusive use) |
| **Public cloud** | Облачный провайдер (Huawei Cloud, AWS, Azure…) | Публике и корпоративным клиентам |
| **Hybrid cloud** | Комбинация public + private | Снаружи выглядит **как одно облако** |

> [!TIP]
> **Ключевые формулировки**
>
> - Private — *owned and managed for exclusive use by a single organization*
> - Public — *the provider owns and operates the infrastructure*
> - Hybrid — *combination of public and private, viewed as a single cloud externally*

### 1.4 Архитектура Huawei Cloud Stack (HCS)
![Chapter-1796102033032](<../assets/Chapter-1796102033032.webp>)

### 1.5 Модели обслуживания (Service Models): IaaS, PaaS, SaaS
Стек из 9 уровней (снизу вверх): **Networking → Storage → Servers → Virtualization → OS → Middleware → Operating environment (Runtime) → Data → Applications**

| Уровень | Traditional IT | IaaS | PaaS | SaaS |
|---|:-:|:-:|:-:|:-:|
| Applications | 👤 | 👤 | 👤 | ☁️ |
| Data | 👤 | 👤 | 👤 | ☁️ |
| Operating environment | 👤 | 👤 | ☁️ | ☁️ |
| Middleware | 👤 | 👤 | ☁️ | ☁️ |
| OS | 👤 | 👤 | ☁️ | ☁️ |
| Virtualization | 👤 | ☁️ | ☁️ | ☁️ |
| Servers | 👤 | ☁️ | ☁️ | ☁️ |
| Storage | 👤 | ☁️ | ☁️ | ☁️ |
| Networking | 👤 | ☁️ | ☁️ | ☁️ |

👤 — управляет пользователь · ☁️ — O&M на стороне облачной платформы

- **IaaS** — даёт **compute и storage** (пример: ECS, EVS). Пользователь отвечает за OS и выше.
- **PaaS** — даёт **среду для разработки и развёртывания** приложений (пример: CCE, RDS). Пользователь — только данные и приложение.
- **SaaS** — **приложение как сервис** (пример: WeLink, почта). Пользователь просто пользуется.

![Chapter-1796102669927](<../assets/Chapter-1796102669927.webp>)

### 1.6 Преимущества облака (Cloud Computing Benefits)
Главная идея: **сосредоточиться на ключевой ценности бизнеса и не делать повторяющуюся работу**.

| # | Преимущество | Суть |
|---|---|---|
| 1 | **Reduced investment into fixed assets** | Меньше CAPEX на старте; основные средства не становятся «гирей» при трансформации бизнеса |
| 2 | **Large-scale resources** | Эффект масштаба (economies of scale) → ниже цены; можно считать, что ресурсы **всегда есть** |
| 3 | **Quick resource acquisition** | Ресурсы за **несколько минут** → динамичные сервисы и быстрые инновации |
| 4 | **No need for capacity guessing** | Не нужно заранее угадывать мощность — берёшь, когда нужно |
| 5 | **Easier O&M** | Больше автоматизации, меньше ручной работы; O&M уровня приложений, а не инфраструктуры |
| 6 | **Operations at different geographical locations** | Одинаковые стандартизованные сервисы в любом регионе; доступ через **API** |
| 7 | **Agile services** | Быстрые ресурсы → гибкость; фундамент для перехода к **cloud native** |

---

## 2. Huawei Cloud Infrastructure
###### Стр. 10–13

### 2.1 Глобальное присутствие
- **29 Regions**, **78 AZs**, **2800+ CDN nodes**
- Три уровня инфраструктуры:

| Уровень | Назначение | Задержка | Примеры |
|---|---|---|---|
| **CloudOcean** | Global center | **< 50 ms** | Guizhou, Inner Mongolia, Anhui, Singapore, Dublin |
| **CloudSea** | Regional center | **< 10 ms** | Beijing, Shanghai, Guangzhou, Hong Kong (China); Thailand, Indonesia, UAE, South Africa, Brazil, Argentina, Mexico… |
| **CloudLake** | Edge access | **< 5 ms** | Edge / CDN-узлы |

### 2.2 Region и AZ — определения (часто на экзамене!)

> [!IMPORTANT]
> **Region**
>
> **Region** — совокупность ресурсов, выделенная **по географическому признаку**.
> - Каждый регион содержит **одну или несколько AZ**
> - Регионы **полностью изолированы** друг от друга
> - AZ внутри одного региона общаются по **private network (LAN)**; AZ в **разных** регионах — **не могут** напрямую
> - Пример имени: `CN East-Shanghai3`, `CN North-Beijing4`, `AF-Johannesburg1`

> [!IMPORTANT]
> **Availability Zone (AZ)**
>
> **AZ** — географическая зона с **независимым электропитанием и сетью** внутри одного региона.
> - Обычно AZ = **отдельный физический машинный зал / ЦОД**
> - В регионе **несколько AZ** (1 to n). Если одна AZ отказала — остальные работают
> - AZ разнесены на расстояние → **нет распространения последствий аварии** (no spillover impacts)
> - **Нет «резервного» ЦОДа** (no standby data center) — все AZ равноправны и активны
> - Пример: регион `CN East-Shanghai3` → AZ `Shanghai3a`, `Shanghai3b`, `Shanghai3c`

### 2.3 Как выбрать Region? (4 критерия, по приоритету)
1. **Compliance is a must** — соответствие законам/регуляторам обязательно (напр., хранение данных в стране)
2. **User experience comes first** — регион ближе к пользователям → меньше задержка
3. **Functions are region-specific** — не все сервисы есть во всех регионах
4. **Cost savings are higher** — цены в регионах различаются

### 2.4 Как выбрать AZ?
- Назначение AZ: **повышение доступности** (availability)
- AZ позволяют строить **active-active и multi-active** приложения
- **Все AZ равнозначны** (AZs are equivalent); решают **требования приложения**

| Ситуация | Рекомендация |
|---|---|
| Нет особых требований | **1 AZ** достаточно |
| Нужна высокая доступность (HA) | **Минимум 2 AZ**. Дополнительная AZ **не увеличивает стоимость** |
| Больше **3 AZ** | Прирост доступности **ограничен**, а **сложность растёт** |

---

## 3. Major Driving Forces for Service Cloud Migration
###### Стр. 15–18

Три движущие силы миграции в облако:

| # | Сила | Суть |
|---|---|---|
| 01 | **Technology-driven** | Облако нужно для **agile-разработки**, обработки **огромных объёмов данных** и **устойчивых (resilient) IT-систем** |
| 02 | **Service-driven** | Провайдеры дают много **PaaS/SaaS** и готовых решений → новые бизнес-возможности и конкурентоспособность |
| 03 | **Policy-driven** | **Государства поддерживают** переход в облако (облако — ключевая отрасль) |

### 3.1 Technology-driven — эволюция IT
| Этап | Инфраструктура | Разработка | Данные |
|---|---|---|---|
| **History: Traditional IT** | PM silos (физ. серверы), virtualization silos | Traditional development, разработка вендорами, O&M | Traditional data management (App + Database) |
| **Phase 1: Resource integration** | Unified resource management, **resource pooling** | — | — |
| **Phase 2: Agile service** | Infrastructure services, **automated resource orchestration** (Compute/Storage/Networking/Container) | **Agile development**: Container, Microservice, DevOps | **Data services**: intelligent data lake, Database / Big data / AI |
| **Результат** | *More efficient, less expensive* | *Service innovation* | *Data intelligence* |

### 3.2 Service-driven — пример: Huawei Cloud Healthcare Intelligent Twins
- **Genome engine** (gene sequencing) — AutoGenome (первый в мире инструмент авто-моделирования генома), AutoOmics (AutoML для мультиомики)
- **Drug R&D engine** — **Pangu drug molecule model** (сотни миллионов параметров)
- **Clinical research engine** — **Pangu medical NLP model** (десятки миллиардов параметров), медицинский knowledge graph
- Эффект: цикл разработки lead compound — **с лет до месяцев**, эффективность диагностики **+30%**, контроль digital sovereignty

### 3.3 Policy-driven — примеры
- **2016 China** — 13th Five-Year Science and Technology Innovation Plan
- **2019 USA** — Federal Cloud Computing Strategy ("Cloud Smart")
- **2020 Europe** — Shaping Europe's Digital Future
- **2021 China** — 14th Five-Year Plan & Long-Range Objectives Through 2035

---

## 4. Cloud Service Architecture Design Principles
###### Стр. 20–30

### 4.1 Требования предприятия к облачной архитектуре
Архитектура должна обеспечивать **high reliability, high security, consistency, compliance** и одновременно **гибкие, быстрые, масштабируемые инновации**.

1. **Performance** — быстрые приложения и аналитика
2. **Cost** — меньше людей на поддержку IT, больше ресурсов на инновации
3. **Security** — безопасность ЦОД (физическая), доступа, сети, хранилища, данных
4. **Availability** — при аварии одного ЦОДа второй продолжает работу в реальном времени
5. **Maintainability** — при сбое сервис восстанавливается/переключается по плану

> [!NOTE]
> **Gartner: "No one size fits all" (Bimodal IT)**
>
> - **Systems of record** — традиционный режим (Mode 1): нужна **надёжность** (ITIL, CMMI, COBIT), сильнее governance
> - **Systems of differentiation** — промежуточный слой
> - **Systems of innovation** — нелинейный режим (Mode 2): **допускается нестабильность** (DevOps, автоматизация, переиспользование), быстрые изменения

### 4.2 ⭐ Пять принципов проектирования (Five Principles)
> [!IMPORTANT]
> **Запомнить: **S-R-P-C-M****
>
> **Security · Reliability · Performance · Cost-effectiveness · Maintainability**
> Эти 5 принципов применяются **на протяжении всего** процесса проектирования решения.

---

### 4.3 Security (Безопасность)

**Требования клиентов к безопасности облака:**
| Continuous services | Controllable O&M | Data confidentiality |
|---|---|---|
| Защита от сетевых атак | Политики безопасности | Защита от внешних утечек |
| Предотвращение вторжений | Выявление и обработка рисков | Невидимость для неавторизованных сотрудников |
| Соответствие законам | Аудит и трассируемость операций | **Невидимость для самого облачного провайдера** |

**4 принципа Security design:**
1. **Systematically plan the system security** — лучшее решение то, что соответствует потребностям клиента; *просто добавлять security-решения — плохая идея*
2. **Implement security at all layers** — действует **«эффект бочки» (bucket effect)**: уровень безопасности = **самая короткая доска**
3. **Set security objectives based on system compliance standards** — анализ слой за слоем по требованиям клиента
4. **Assess risks and prepare contingency plans** — любой выявленный риск — потенциальное слабое место → нужен план реагирования

---

### 4.4 Reliability / High Availability

> [!IMPORTANT]
> **Формула доступности**
>
> $$\text{Availability} = \frac{MTBF}{MTBF + MTTR}$$
> - **MTBF** (Mean Time Between Failures, «средний срок жизни») → отражает **Reliability** (непрерывность сервиса)
> - **MTTR** (Mean Time To Recover) → отражает **Maintainability** (скорость восстановления)
> - Выражается как 0.99999… или **«x девяток»** (x nines)

- **Availability** = доступность = непрерывность сервиса. Складывается из **reliability + maintainability**
- **Instance availability** = (1 − Fault duration / Total service duration) × 100%
- **Пример:** 99.995% → на 100 000 минут (~69 дней) простой **не более 5 минут**
- **Reliability** — вероятность того, что продукт выполнит заданные функции в заданных условиях за заданное время

| Доступность | Простой в год (≈) |
|---|---|
| 99% (2 nines) | 3.65 дня |
| 99.9% (3 nines) | 8.76 часа |
| 99.99% (4 nines) | 52.6 мин |
| 99.999% (5 nines) | 5.26 мин |

**Три уровня HA:**
| Уровень | Что обеспечивает |
|---|---|
| **HA of cloud services** | Надёжная инфраструктура, **автовосстановление** сервисов после восстановления среды |
| **HA of system architecture design** | Удаление single node, **HA-кластер**, **DR** (cross-AZ и cross-region), **резервное копирование**, cloud security, стандартный O&M |
| **HA of service application layer** | Надёжность и устойчивость приложения: **retry, isolation, graceful failure** |

**5 принципов High-Reliability design:**
1. **Set reliability metrics based on service requirements**
2. **Avoid single points of failure (SPOF)**
3. **Predict the fault form and prepare a contingency plan**
4. **Ensure that the design aims to eliminate failures**
5. **Design a loosely coupled architecture**

---

### 4.5 Performance (Производительность)

**4 ключевые метрики** (относятся к Compute, Networking, Storage, Database):
| Метрика | Определение |
|---|---|
| **Latency** (задержка) | Время до начала выполнения операции. **Самая интуитивная** метрика производительности |
| **Throughput** (пропускная способность) | Скорость обработки данных, в **bytes/s или bits/s**. Частое **узкое место** |
| **IOPS** | Число операций ввода/вывода **в секунду** |
| **Concurrency** (параллелизм) | Способность выполнять **несколько программ одновременно** за период времени |

**4 принципа Performance design:**
1. **Determine performance metrics based on service requirements** — *просто наращивать параметры системы — плохая идея*
2. **Understand advanced technologies and select appropriate ones** — новые технологии повышают производительность, но несут **новые риски**
3. **Search for data characteristics and popularity, and design cache** — кэширование по характеру данных (горячие/холодные)
4. **Achieve system elasticity** — кластеры + функции облака для быстрой эластичности

> [!TIP]
> **Ключевая фраза**
>
> *Performance does not need to be extreme. Being slightly higher than the standard requirements is sufficient.*

---

### 4.6 Cost-effectiveness — 6 принципов оптимизации затрат
1. **Balancing supply and demand** — избегать over-provisioning
2. **Using cost-effective resources** — подходящие сервисы и спецификации
3. **Fostering an awareness of expenditure** — отслеживать затраты, оценивать рентабельность по отделам/продуктам
4. **Continuously reducing costs** — распределять затраты по фактической утилизации во времени
5. **Using cloud hosting (managed) services** — платить только за то, что используешь
6. **Optimizing costs at multiple levels** — оптимизация с разных сторон

---

### 4.7 Maintainability — 4 принципа
1. **Reduce manual risks through automation** — автоматизация убирает ошибки и накапливает опыт O&M
2. **Switch to update or replacement instead of simply repairing** — сначала **заменить/обновить** для быстрого восстановления, потом искать причину
3. **Stay well informed of the system status through monitoring** — **мониторинг — основа** эффективного O&M
4. **Focus on applications instead of infrastructure** — использовать возможности облака и сосредоточиться на основном бизнесе

> [!TIP]
> ***A good architecture should be easy to implement and maintain.***
>

### 4.8 Когда применяются принципы?
На **двух этапах**: **Architecture design** (проектирование) и **Architecture acceptance** (приёмка) — по принципам решаются открытые вопросы.

---

## 5. Typical Scenario Requirements on the Cloud (Vmall)
###### Стр. 32–39

**Vmall** — e-commerce платформа Huawei (продажа устройств, праздничные акции, запуски новых устройств), работает на Huawei Cloud.

### 5.1 Целевая сервисная архитектура Vmall
| Слой | Содержимое |
|---|---|
| **Front-end app presentation** | Точки взаимодействия: PC website, WAP website, App |
| **Front end** | **Process services** (5 ключевых процессов продажи: flash sales, reservation, contract phone, internal purchase…); **Function services** (удобство покупки: CPS, invoicing, delivery confirmation) |
| **Middle end** | **Basic services** — ядро: User center, PMS, OMS, MMS, AMS, Inventory; **Fulfillment services** — OFS, WMS |
| **Backend** | **Other systems** (Tax & Invoice, Settlement, ERP) и **Third-party systems** (Payments, Credit, Logistics, Repairing) |
| **Open system** | Внешние участники работают через **API** (open gateway) |
| **Common services** | RPC framework, message bus, monitoring, configuration center |

> [!IMPORTANT]
> **Обмен сообщениями**
>
> - **RPC framework** — **синхронная** связь между приложениями (эффективное управление)
> - **Message bus** — **асинхронные** сообщения (производительность и надёжность)

### 5.2 Бизнес-процесс Vmall
Register/Log in → Browse & Buy → Order & Pay → Manage orders → Sharing/Engagement
(User center → Order center → Settlement system → OFS → Comments)

### 5.3 Сценарий: Holiday Promotion (Double 11) / New Product Launch
| Нагрузка (Performance) | Security & Reliability | User experience |
|---|---|---|
| **Миллионы** одновременных покупателей | Защита от массированных **DDoS** | **Reliable**: стабильный доступ 24/7 |
| **Сотни тысяч заказов/с** | **Scalper bot prevention** — защита от ботов-перекупщиков | **Smooth**: без «зависаний» в ключевые моменты |
| **Десятки тысяч платежей/с** | | |
| Нагрузка **в 5–10 раз** выше обычной (иногда **×100**) | | |

### 5.4 Flash sale: стратегии архитектуры (11 шт.)
| # | Стратегия | Категория |
|---|---|---|
| 1 | **Pressure isolation** — flash sale отделён от основного сайта | Reliability |
| 2 | **Area isolation** — damage / non-damage areas | Reliability |
| 3 | **Cross-region service decoupling** — разделение развёртывания и маршрутизация | Reliability |
| 4 | **Service decoupling** — вертикальное разбиение на центры | Reliability / O&M |
| 5 | **Distributed** — распределённая поддержка и middleware для compute и storage | Performance |
| 6 | **Linear expansion** — распределённое хранение заказов и пользователей | Performance / Cost |
| 7 | **DB design** — вертикальное разбиение по сервисам + горизонтальное шардирование больших БД | Performance |
| 8 | **Performance improvement** — read/write isolation, **CDN**, **caching** | Performance |
| 9 | **Attack defense & traffic control** — SLB traffic limiting, Nginx attack defense | Security |
| 10 | **Risk control** — выявление перекупщиков по правилам | Security |
| 11 | **Activity support** — dual-order mode: развязка flash sales, основной сайт скрыт | Reliability |

### 5.5 Архитектура облачного e-commerce приложения (по слоям)
| Слой | Сервисы Huawei Cloud |
|---|---|
| **Front-end / Access** | **CDN**, **OBS** (статика), **ELB**, домены item/order/cart |
| **Cloud security** | **AAD** (Advanced Anti-DDoS), **WAF** |
| **Service layer** | Home page, Search, Order, Payment, Login, Cart, User/Offering/Order/Search/Evaluation/Payment centers |
| **Middleware** | **Memcached/Redis** (кэш), **RabbitMQ/Kafka** (очереди), **DDM** (Distributed Database Middleware — шардирование) |
| **Data layer** | **RDS** primary/standby по шардам, **DDS**, replica library |
| **Big data / AI** | CDM, DLF, **MRS**, **DWS**, HBase, ELK, **ModelArts** (модель рекомендаций), DLV |
| **Monitoring & O&M** | **Cloud Eye**, **LTS**, **CTS**, **AOM**, **SMN** |

![Chapter-1796104975084](<../assets/Chapter-1796104975084.webp>)

![Chapter-1796104993317](<../assets/Chapter-1796104993317.webp>)

### 5.6 Итоговая эталонная архитектура (стр. 39)
**DNS → CDN → Region (CN East-Shanghai3) → VPC**, развёрнутая в **2 AZ**:
- **ELB** распределяет трафик между AZ
- **NAT Gateway** в подсети для внешнего доступа (в каждой AZ)
- Подсети: **Front-end subnet** (web servers) → **Application subnet** (app servers) → **Data subnet** (DB + cache)
- **Auto Scaling (AS)** для web и app серверов
- БД: **Primary в AZ1, Standby в AZ2**; **Cache** в каждой AZ
- **OBS** доступен через **VPC Endpoint** (без выхода в Интернет)

> [!TIP]
> **Как это связано с 5 принципами**
>
> - **Reliability**: 2 AZ, primary/standby DB, ELB, нет SPOF
> - **Performance**: CDN, cache, Auto Scaling
> - **Security**: разделение подсетей, NAT, VPC Endpoint
> - **Cost**: AS — платим только за реальную нагрузку
> - **Maintainability**: стандартные managed-сервисы, мониторинг

![Chapter-1796105080776](<../assets/Chapter-1796105080776.webp>)

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) After a service system is deployed on Huawei Cloud, in which aspects can we evaluate and optimize it?**
>
> A. Reliability  B. Performance  C. Security  D. Maintainability
>
> <details><summary>Ответ</summary>
>
> **ABCD** — все перечисленные (это 4 из 5 принципов; пятый — Cost-effectiveness).
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - **3 deployment models**: Private / Public / Hybrid (hybrid = выглядит как одно облако)
> - **3 service models**: IaaS (compute+storage) / PaaS (среда разработки) / SaaS (приложение)
> - **Region** — географически изолирован; **AZ** — независимые питание и сеть, связь внутри региона по private network
> - **Region выбор**: Compliance → User experience → Functions → Cost
> - **AZ выбор**: 1 AZ по умолчанию; HA → ≥2 AZ (без доп. затрат); >3 AZ — мало пользы, больше сложности
> - **3 driving forces**: Technology / Service / Policy
> - **5 принципов**: Security, Reliability, Performance, Cost-effectiveness, Maintainability
> - **Availability = MTBF / (MTBF + MTTR)**; MTBF ↔ Reliability, MTTR ↔ Maintainability
> - **99.995%** → ≤ 5 мин простоя на ~69 дней
> - **4 метрики производительности**: Latency, Throughput, IOPS, Concurrency
> - **Bucket effect** — безопасность определяется самым слабым звеном
> - Performance — *не экстремальная*, а чуть выше требований
> - Maintainability — *replace/update instead of repair*
> - **RPC = синхронно**, **Message bus = асинхронно**

## Acronyms
**ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **AZ** Availability Zone · **MTBF** Mean Time Between Failures · **MTTR** Mean Time To Recover · **HA** High Availability · **DR** Disaster Recovery · **SPOF** Single Point of Failure · **ELB** Elastic Load Balance · **AS** Auto Scaling · **CDN** Content Delivery Network · **OBS** Object Storage Service · **RDS** Relational Database Service · **DDM** Distributed Database Middleware · **WAF** Web Application Firewall · **AAD** Advanced Anti-DDoS · **LTS** Log Tank Service · **CTS** Cloud Trace Service · **AOM** Application Operations Management · **SMN** Simple Message Notification
