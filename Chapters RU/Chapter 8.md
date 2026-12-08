---
tags: [huawei, cloud, exam, chapter-8, om, cloud-eye, apm, lts, aom, rfs]
source: "8. Cloud O&M Solution Design.pdf"
---

# Chapter 8 — Cloud O&M Solution Design

> [!NOTE]
> **Источник**
>
> [8. Cloud O&M Solution Design.pdf](<../Presentations/8. Cloud O&M Solution Design.pdf>) (47 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Понимать **многоуровневое O&M-решение** Huawei Cloud
> 2. Знать функции, архитектуру и сценарии **Cloud Eye, APM, AOM, LTS**
> 3. Понимать **automated O&M** (скрипты, задания, **RFS**)
> 4. Уметь **различать** четыре O&M-сервиса и выбирать нужный

## Содержание
1. [1. Huawei Cloud Multi-Dimensional O&M](#1-huawei-cloud-multi-dimensional-om) — стр. 5–10
2. [2. Key O&M Services](#2-key-om-services) — стр. 12–38
   - [2.1 Cloud Eye](#21-cloud-eye)
   - [2.2 APM — Application Performance Management](#22-apm--application-performance-management)
   - [2.3 LTS — Log Tank Service](#23-lts--log-tank-service)
   - [2.4 AOM — Application Operations Management](#24-aom--application-operations-management)
   - [2.5 ⭐ Сравнение AOM, Cloud Eye, LTS, APM](#25--сравнение-aom-cloud-eye-lts-apm)
3. [3. O&M Solution Design and Practice](#3-om-solution-design-and-practice) — стр. 40–43
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Huawei Cloud Multi-Dimensional O&M

### 1.1 Pain points облачного O&M
###### [Стр. 5](<../Presentations/8. Cloud O&M Solution Design.pdf#page=5>)

| Проблема | Суть |
|---|---|
| **Complex service systems, insufficient automation** | Растёт сложность → нужно больше персонала; поиск сбоев, инспекции, обработка алармов, аудит логов — **вручную** |
| **Low observability, slow response** | Решение проблем зависит от **опыта** инженеров; много платформ и инструментов; зависимости, топология и логи **не управляются централизованно** |

### 1.2 ⭐ O&M Panorama — кто за что отвечает
###### [Стр. 7–8](<../Presentations/8. Cloud O&M Solution Design.pdf#page=7>)

> [!IMPORTANT]
> **Уровни мониторинга**
>
> | Вопрос | Уровень | Сервис |
> |---|---|---|
> | Как мониторить **бизнес-уровень**? (API, трейсы) | Application performance | **APM** — API performance monitoring, trace monitoring |
> | Как мониторить **исключения приложений** в реальном времени? | Application O&M | **AOM** — fault analysis, alarm management, metric threshold alarms |
> | Как мониторить **процессы и ресурсы**? | Infrastructure O&M | **AOM / Cloud Eye / CTS** — IaaS resources, middleware |
> | Как получить **логи ошибок**? | Log analysis | **LTS** (и AOM: log monitoring & analysis) |

- Решение мониторит не только инфраструктуру (CPU), но и **связи вызовов приложений** и даже **поведение пользователей / бизнес-данные**.
- Пример: **ride-hailing** компании через **Cloud Eye** фиксируют поведение пользователей (отмены заказов, время отклика) в реальном времени благодаря **time series databases**.
- **One-stop O&M**: **AOM + LTS + APM** — мониторинг ресурсов и производительности на всех уровнях: infrastructure (VM, диски, сети, контейнеры, кластеры) → platform software (ОС, БД, middleware, процессы) → application (микросервисы, производительность). Модель **IaaS/PaaS/SaaS**.

### 1.3 Сценарии
###### [Стр. 9–10](<../Presentations/8. Cloud O&M Solution Design.pdf#page=9>)

**Scenario 1 — APM: ассоциативный анализ и поиск сбоев (стр. 9)**
- **Application-centric**: связь сервисов, инстансов, хостов и middleware (модель Application → Component → Instance → Host)
- **200+ метрик**
- Association analysis метрик и алармов приложений, сервисов, инстансов, хостов, транзакций

**Scenario 2 — анализ логов и security events (стр. 10)**
- **Exploration of log value**: problem analysis (запросы + real-time), service analysis (отчёты, BI), **intelligent clustering** (автогруппировка связанных логов)
- **Management of many logs**: **ELK** (Elasticsearch, Logstash, Kibana) + big data engine → **full-text index**, быстрый фильтр по приложению, узлу, файлу, инстансу
- Backend: log cleaning, real-time analysis, SQL engines, intelligent clustering
- Возможности: отчёты (графики), **алармы по порогам**, **поиск по ключевому слову или SQL**, **context** для точной локализации, **log dumping** (экспорт на ПК, хранение в **OBS**)
- **Security events**: обнаружение событий безопасности, рекомендации

---

## 2. Key O&M Services

### 2.1 Cloud Eye
###### [Стр. 12–14](<../Presentations/8. Cloud O&M Solution Design.pdf#page=12>)

> [!IMPORTANT]
> **Определение**
>
> **Cloud Eye** — **multi-dimensional resource monitoring** service: мониторинг ресурсов, правила алармов, обнаружение исключений, быстрая реакция на изменения.

**Функции (стр. 12):** data collection → processing → storage → alarm notification → display

| Свойство | Детали |
|---|---|
| **Automatic provisioning** ⭐ | Включён **автоматически для всех** пользователей |
| Хранение метрик ⭐ | Несколько методов агрегации; метрики хранятся **до 5 лет**; в консоли — **последние 6 месяцев** |
| **Reliable real-time monitoring** | Сырые данные → Cloud Eye; алармы и уведомления в реальном времени |
| **Multiple notification types** | **Email, SMS, HTTP/HTTPS** |
| **Visualized monitoring** | Дашборды, графики для сравнения метрик, автообновление |

**Архитектура (стр. 13) ⭐**
- После создания ресурса Cloud Eye **автоматически** собирает метрики и **агрегирует каждые 5 минут**
- **Agent** на ECS — для метрик ОС: **CPU, memory, disk usage**
- Алармы на метрики Cloud Eye **или custom metrics** → уведомление через **SMN** (email/SMS) → решение о масштабировании / **Auto Scaling**
- Данные сверх срока хранения → **OBS**

**Сценарии (стр. 14)**

| Сценарий | Что делает |
|---|---|
| **Server monitoring** | Метрики **ECS/BMS**, предотвращение перегрузки |
| **Cloud service monitoring** | Статус и метрики облачных сервисов, правила алармов |
| **Performance issues** | Поиск root cause по алармам |
| **Capacity expansion** | Аларм при росте нагрузки → ручное расширение или **AS-политики** |
| **Website monitoring** | Здоровье сайта по **HTTP, HTTPS, TCP, UDP, PING** |
| **Custom monitoring** | Дополнение к стандартному: свои метрики, графики, алармы |
| **Log monitoring** | Вместе с **LTS** — мониторинг логов в реальном времени |
| **Event monitoring** | **System events** (автоматически) + **custom events** (через **API**); алармы на события |

---

### 2.2 APM — Application Performance Management
###### [Стр. 16–21](<../Presentations/8. Cloud O&M Solution Design.pdf#page=16>)

> [!IMPORTANT]
> **Определение**
>
> **APM** обнаруживает и диагностирует проблемы live-сети в **distributed microservice architecture** для лучшего user experience.

**Вызовы O&M (стр. 16):** много сервисов · сложные связи вызовов и скрытые проблемы производительности · плохой опыт → **высокий churn rate**

**4 функции мониторинга (стр. 17)**

| Функция | Суть |
|---|---|
| **Device-side analysis** | Опыт и производительность по регионам — от **web/mobile клиента до сервера** |
| **Tracing** | Время отклика, число вызовов и ошибок; восстановление трасс → поиск bottleneck'ов |
| **Full-link topology** | Связи вызовов и зависимостей; оценка через **Apdex** (Application Performance Index) |
| **Transaction analysis** | KPI транзакций: **throughput, error rate, latency**; алармы на аномальные транзакции |

**⭐ Six capabilities (стр. 18)**
1. **Non-intrusive data collection** — поставить **Agent** на сервер и изменить параметры запуска, **без изменения кода**
2. **Metric drill-down analysis** — по приложению, компоненту, окружению, БД, middleware
3. **Metric monitoring** — **JVM, JavaMethod, URL, Exception, Tomcat, HttpClient, MySQL, Redis, Kafka**
4. **Error/slow transaction detection** — автосвязь с **SQL, MQ** и другими API
5. **Auto tracing** — сэмплирование запросов, сбор связей вызовов и здоровья промежуточных вызовов
6. **Auto application discovery** — построение связей на основе анализа **RPC**

**Архитектура (стр. 19)**
- **Agents**: **Java, PHP, .NET, Istio**
- Данные: application / infrastructure / experience → transmission & storage → topology, trace, transaction, device-side analysis
- Интеграции: **IAM**, **AOM** (метрики в реальном времени), **CodeArts PerfTest** (отчёты производительности), **MLS** (извлечение признаков, автообнаружение сбоев)

**Сценарии (стр. 20–21)**

| Сценарий | Pain point | Решение APM |
|---|---|---|
| **Application exception diagnosis** | Медленная загрузка/фризы — сеть, ресурсы или код? Нужно воспроизвести и найти в коде | **No code modification** + **full-link tracing** (distributed tracing находит bottleneck в коде) |
| **Application experience management** | Нет обратной связи от пользователей, сложно воспроизвести → churn | **KPI analysis** (throughput, latency, call success rate) + full-link tracing (web, кеши, БД) |

---

### 2.3 LTS — Log Tank Service
###### [Стр. 23–29](<../Presentations/8. Cloud O&M Solution Design.pdf#page=23>)

> [!IMPORTANT]
> **Определение**
>
> **LTS** собирает логи с **хостов и облачных сервисов**, анализирует большие объёмы в реальном времени → оптимизация доступности и производительности, решения в реальном времени, O&M, анализ трендов.

**Функции (стр. 23):** источники — **ELB, ECS, container, open source** logs → log cleaning, real-time analysis, intelligent clustering, SQL engine →
- **Log search** — по **ключевому слову и SQL**
- **Quick analysis** — статистика
- **Report display** — графики
- **Alarms** — пороги по отчётам
- **AI capabilities** — анализ offline/online признаков
- **Data analysis** — интеграция с **big data**-платформой
- Full-text indexing по приложению, узлу, имени файла, инстансу

**⭐ 3 способа сбора логов (стр. 24)**
1. **API** — запись данных через API
2. **Ingest из облачных сервисов**
3. **Сбор локальных логов** через **ICAgent** (установка/обновление/удаление) — если **не хотите менять код**, используйте агент

**Log search / real-time analysis (стр. 25–26):** логи **мгновенно доступны** для поиска по ключевому слову или **fuzzy match**; context для локализации; security-диагностика; статистика (визиты, клики).

**⭐ Log transfer (стр. 27)**

| Куда | Зачем |
|---|---|
| **OBS** | **Долгосрочное холодное** хранение |
| **DIS** | Подключение к **EI** (аналитика) |
| **DMS** (Kafka) | **Real-time consumption** |

**Сценарии (стр. 28)**
- **Сбор и анализ**: логи **централизованно**; разработчики видят логи **без входа на сбойный сервер**
- **Service optimization**: события и алармы (визиты, клики) → поиск bottleneck'ов → расширение или **downgrade** трафика

> [!WARNING]
> **⭐ LTS vs CTS**
>
> | | **LTS** | **CTS** |
> |---|---|---|
> | Фокус | Централизованное **управление, анализ и поиск логов** | **Аудит и compliance операций** с облачными ресурсами |
> | Для чего | **Анализ производительности и troubleshooting** | **Security management и compliance supervision** |

**Типовой workflow Cloud Eye + LTS (стр. 29)**
- ECS → **built-in метрики** и **user-defined метрики** → **Cloud Eye** → дашборды, алармы → **SMN** (email, SMS)
- Логи приложений → **LTS** → **log conversion metrics** (метрики из логов) → Cloud Eye; плюс **LTS dashboards и алармы**

---

### 2.4 AOM — Application Operations Management
###### [Стр. 31–38](<../Presentations/8. Cloud O&M Solution Design.pdf#page=31>)

> [!IMPORTANT]
> **Определение**
>
> **AOM** мониторит **сотни метрик** облачных сервисов в реальном времени, обнаруживает алармы **хостов и процессов**, поддерживает **association analysis** и поиск по логам. Обслуживает ресурсы, приложения и user experience — для IT-менеджеров, O&M и разработчиков.

**Функции (стр. 31):** application monitoring · host monitoring · **auto application discovery** · dashboard · alarm management · log management

**Application monitoring (стр. 33)**
- Сценарии: high concurrency → нужны стабильные ресурсы; пиковый трафик → **быстрое расширение**
- Особенности: точные метрики (ECS **memory, CPU, NIC**); ключевые метрики связаны с **alarm center**
- Мониторинг ресурсов/сети, приложений, **middleware**, интеграция с **Auto Scaling**, ELB, БД (облачные и self-built)

**⭐ Log management в AOM (стр. 34)**
- **Quick log search**
- **Log dump** — долгосрочное хранение
- **Log statistics rules** — периодический подсчёт **ключевых слов → метрики** для мониторинга
- **Log structuring** — **extraction rules**: извлечение похожих/фиксированного формата логов, фильтрация лишнего
- **Log subscription** — передача логов на O&M-платформы клиента в реальном времени

**Сценарии (стр. 37–38)**

| Сценарий | Возможности |
|---|---|
| **Inspection and problem demarcation** | **Application discovery** (коллекторы сами находят приложения), мониторинг распределённых приложений на нескольких сервисах, много политик обнаружения ошибок и **API** для алармов |
| **Multi-dimensional O&M** | **Experience assurance** (ключевые метрики, root cause), **fault diagnosis** (distributed tracing), **resource running assurance** (сотни метрик контейнеров, дисков, сети; связь кластеров, VM, приложений, контейнеров) |

---

### 2.5 ⭐ Сравнение AOM, Cloud Eye, LTS, APM
###### [Стр. 35–36](<../Presentations/8. Cloud O&M Solution Design.pdf#page=35>)

**Общее:** все четыре **мониторят производительность приложений** (response time, throughput, error rate) и **отправляют алармы** по порогам.

> [!IMPORTANT]
> **Различия**
>
> | Сервис | Фокус | Какие данные |
> |---|---|---|
> | **AOM** | Мониторинг приложений, **comprehensive operations management**, **automated O&M** | Метрики производительности **приложений** |
> | **APM** | **Глубокий анализ и оптимизация** производительности приложений (трейсы, топология) | Метрики производительности **приложений** |
> | **LTS** | **Единое управление и анализ логов** | **Логи** приложений (сбор, хранение, поиск, анализ) |
> | **Cloud Eye** | Производительность и алармы **облачных ресурсов** | Метрики **облачных ресурсов** |

> [!TIP]
> **Как запомнить**
>
> **Cloud Eye** — «глаз» на ресурсы (ECS, EVS, VPC). **AOM** — «диспетчер» приложений и O&M. **APM** — «микроскоп» трейсов и кода. **LTS** — «архив» логов. **CTS** — «журнал аудита» операций.

---

## 3. O&M Solution Design and Practice
###### [Стр. 40–43](<../Presentations/8. Cloud O&M Solution Design.pdf#page=40>)

### 3.1 Game App Monitoring (стр. 40)
> [!NOTE]
> **AOM + APM для игр**
>
> **Pain points:** как собирать **50+ метрик на узел за секунды**? как настроить алармы на ключевые метрики (сеть, **packet loss**)? как быстро найти сбой при аларме?
> **Решение AOM + APM:** анализ алармов, логов, производительности, **full-link tracing**; мониторинг **200+ метрик за секунды**; связь хостов, приложений и middleware (**Redis, MySQL, MongoDB**); **пакетная** настройка правил порогов
> **Benefits:** one-stop готовая платформа мониторинга/алармов · метрики ресурсов, приложений, middleware за секунды · real-time пороги и уведомления · association analysis

### 3.2 Automated O&M (стр. 41)
- Ручной O&M дорог и неэффективен → автоматизация: **пакетная смена паролей, установка патчей, обновления, инспекции**
- **Script management** — создание/выполнение/изменение скриптов на целевых хостах
- **Job management** — создание/выполнение/изменение заданий на хостах

### 3.3 ⭐ RFS — Resource Formation Service (стр. 42)
> [!IMPORTANT]
> **Определение**
>
> **RFS** автоматически создаёт облачные ресурсы **пакетами** — эффективно, безопасно, **согласованно** (Infrastructure as Code).

1. Описать параметры в шаблоне **HCL** (Terraform): **.tf, .tf.json или .zip**
2. Загрузить шаблон в RFS → создаётся **resource stack**
3. RFS автоматически настраивает ресурсы из шаблона

### 3.4 Что такое отличный O&M? (стр. 43)
Хорошая архитектура — **стабильная, эффективная, легко обслуживаемая**:
- **Visualized monitoring**
- **Automated O&M**
- Фокус на **приложениях, а не на инфраструктуре**
- **Стабильная** архитектура и **меньше изменений**

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) A customer deploys their service system on Huawei Cloud and now plans to deploy an O&M system. Which of the following services are recommended?**
>
> A. Application Operations Management (AOM)
> B. Application Performance Management (APM)
> C. Log Tank Service (LTS)
> D. Data Encryption Workshop (DEW)
>
> <details><summary>Ответ</summary>
>
> **ABC**. DEW — сервис **шифрования** (безопасность данных), не O&M.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) How long can Cloud Eye retain metric data, and for what period can it be viewed on the console?**
>
> A. 1 year / 1 month  B. 5 years / 6 months  C. 6 months / 5 years  D. Forever / 1 year
>
> <details><summary>Ответ</summary>
>
> **B** — хранение **до 5 лет**, в консоли — **последние 6 месяцев**. Агрегация — каждые **5 минут**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service is designed for audit and compliance of cloud resource operations?**
>
> A. LTS  B. AOM  C. CTS  D. APM
>
> <details><summary>Ответ</summary>
>
> **C — CTS**. LTS — анализ логов и troubleshooting.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) A developer needs to locate a performance bottleneck in code across microservices without modifying code. Which service?**
>
> A. Cloud Eye  B. APM  C. LTS  D. RFS
>
> <details><summary>Ответ</summary>
>
> **B — APM**: non-intrusive агенты + **full-link (distributed) tracing**.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Where can LTS transfer logs?**
>
> A. OBS  B. DIS  C. DMS (Kafka)  D. EVS
>
> <details><summary>Ответ</summary>
>
> **ABC**. OBS — холодное хранение, DIS — к EI, DMS — real-time consumption.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which template formats does RFS accept?**
>
> A. .yaml only  B. .tf, .tf.json, .zip (HCL)  C. .json (CloudFormation)  D. .sh scripts
>
> <details><summary>Ответ</summary>
>
> **B**.
>
> </details>

> [!IMPORTANT]
> **(True/False) Cloud Eye must be manually enabled before it starts monitoring ECS metrics.**
>
>
> <details><summary>Ответ</summary>
>
> **False** — Cloud Eye **автоматически** включён для всех пользователей. (Для метрик ОС — memory, disk — ставится **agent**.)
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - Pain points: сложные инструменты, **мало автоматизации**, **низкая observability**
> - Panorama: **APM** — бизнес/API/трейсы · **AOM** — приложения, алармы, ресурсы, middleware · **Cloud Eye / CTS** — инфраструктура · **LTS** — логи
> - **One-stop O&M = AOM + LTS + APM**
> - **Cloud Eye**: **авто-включён**, агрегация **каждые 5 мин**, хранение **5 лет**, консоль **6 месяцев**, сверх — в **OBS**; уведомления **email/SMS/HTTP(S)** через **SMN**; **agent** для CPU/memory/disk; **custom metrics**; **website monitoring** (HTTP, HTTPS, TCP, UDP, PING); **event monitoring** (system + custom через API); интеграция с **Auto Scaling** и **LTS**
> - **APM**: distributed microservices; **device-side, tracing, full-link topology (Apdex), transaction analysis**; **non-intrusive** (agent + параметры запуска, **без изменения кода**); метрики **JVM, Tomcat, MySQL, Redis, Kafka**; агенты **Java/PHP/.NET/Istio**; связь с AOM, **CodeArts PerfTest**, MLS
> - **LTS**: логи ELB/ECS/контейнеров; поиск **по ключевому слову / SQL / fuzzy**; **intelligent clustering**; сбор: **API / облачные сервисы / ICAgent**; transfer: **OBS** (холодное), **DIS** (EI), **DMS Kafka** (real-time)
> - **LTS ≠ CTS**: LTS — анализ и troubleshooting; CTS — **аудит и compliance**
> - **AOM**: сотни метрик, алармы хостов/процессов, **auto application discovery**, association analysis; логи: search, dump, **statistics rules** (ключевые слова → метрики), **structuring** (extraction rules), **subscription**
> - Различия: **AOM** — управление и автоматизация · **APM** — глубокий анализ · **LTS** — логи · **Cloud Eye** — облачные ресурсы
> - Game app: **AOM + APM**, **200+ метрик за секунды**, Redis/MySQL/MongoDB
> - Automated O&M: **script management + job management** (пароли, патчи, инспекции)
> - **RFS** — IaC: шаблоны **HCL (.tf/.tf.json/.zip)** → **resource stack**
> - Отличный O&M: визуализация, автоматизация, фокус на приложениях, стабильность

## Acronyms
**O&M** Operations and Maintenance · **AOM** Application Operations Management · **APM** Application Performance Management · **LTS** Log Tank Service · **CTS** Cloud Trace Service · **RFS** Resource Formation Service · **HCL** HashiCorp Configuration Language · **SMN** Simple Message Notification · **OBS** Object Storage Service · **ECS** Elastic Cloud Server · **BMS** Bare Metal Server · **EVS** Elastic Volume Service · **VPC** Virtual Private Cloud · **ELB** Elastic Load Balance · **AS** Auto Scaling · **DIS** Data Ingestion Service · **DMS** Distributed Message Service · **EI** Enterprise Intelligence · **MLS** Machine Learning Service · **ELK** Elasticsearch, Logstash, Kibana · **Apdex** Application Performance Index · **RPC** Remote Procedure Call · **JVM** Java Virtual Machine · **MQ** Message Queue · **KPI** Key Performance Indicator · **DEW** Data Encryption Workshop
