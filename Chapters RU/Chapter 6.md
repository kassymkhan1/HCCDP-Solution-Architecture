---
tags: [huawei, cloud, exam, chapter-6, database, rds, gaussdb, geminidb, dds, ddm, drs, dcs, cache]
source: "6. Cloud Database Solution Design.pdf"
---

# Chapter 6 — Cloud Database Solution Design

> [!NOTE]
> **Источник**
>
> [6. Cloud Database Solution Design.pdf](<../Presentations/6. Cloud Database Solution Design.pdf>) (82 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Знать сервисы БД Huawei Cloud: **RDS, GaussDB, DDS, GeminiDB, DDM, DRS, UGO, DCS**
> 2. Выбирать **SQL vs NoSQL** и способ масштабирования (**scale up / out, read replicas, sharding**)
> 3. Проектировать **кэширование** (CDN, Redis, write-through / lazy loading)
> 4. Применять **5 принципов** проектирования к БД (см. [Chapter 1](<Chapter 1.md#42--пять-принципов-проектирования-five-principles>))

## Содержание
1. [1. Database Overview](#1-database-overview) — стр. 5–10
2. [2. Typical Database Services of Huawei Cloud](#2-typical-database-services-of-huawei-cloud) — стр. 12–49
   - [2.1 Портфель БД Huawei Cloud](#21-портфель-бд-huawei-cloud)
   - [2.2 RDS и GaussDB](#22-rds-и-gaussdb)
   - [2.3 HA-архитектура, бэкапы, read replicas](#23-ha-архитектура-бэкапы-read-replicas)
   - [2.4 NoSQL — DDS](#24-nosql--dds)
   - [2.5 GeminiDB](#25-geminidb)
   - [2.6 Масштабирование БД — Scale up vs Scale out](#26-масштабирование-бд--scale-up-vs-scale-out)
   - [2.7 DDM — Distributed Database Middleware](#27-ddm--distributed-database-middleware)
   - [2.8 DRS и UGO — миграция и репликация](#28-drs-и-ugo--миграция-и-репликация)
3. [3. Data Caching](#3-data-caching) — стр. 51–68
4. [4. Database Solution Design Principles](#4-database-solution-design-principles) — стр. 70–76
5. [5. Database Solution Design Cases](#5-database-solution-design-cases) — стр. 78
6. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Database Overview
###### [Стр. 5–10](<../Presentations/6. Cloud Database Solution Design.pdf#page=5>)

### 1.1 Требования клиента и выбор движка (стр. 5–8)
> [!NOTE]
> **Кейс**
>
> «Нужна система управления пользователями (БД для **информации о пользователях**) + сбор **рабочих данных умных устройств**: **очень много записей**, но **каждая маленькая**. **HA серверов не важна**, но **надёжность БД обязательна**».
>
> Разбор: пользователи — **структурированные** данные → **реляционная** БД (MySQL/PostgreSQL → **RDS**). Данные устройств (много мелких записей, полуструктурированные) → **NoSQL** (MongoDB/Cassandra → **DDS / GeminiDB**). Надёжность — бэкапы в **OBS**.

Движки: **Redis, MongoDB, Cassandra** (NoSQL) · **MySQL, PostgreSQL, SQL Server** (SQL).

**Типы данных (стр. 8):**
| Тип | Пример | Где хранить |
|---|---|---|
| **Unstructured** | Документы, пакеты, аудио/видео | **OBS** (или EVS) |
| **Fully structured** | Таблица (Title, Published, Author) | **Реляционная БД** (MySQL, PostgreSQL, SQL Server) |
| **Semi-structured** | JSON `{Year: 2018, Author: {...}}` | **NoSQL** (MongoDB, Cassandra, Redis) |

### 1.2 ⭐ SQL vs NoSQL (стр. 9)

| Параметр | **Relational (SQL)** | **Non-relational (NoSQL)** |
|---|---|---|
| Движки | **MySQL, SQL Server** | **MongoDB, Redis** |
| Структура | **Структурированные таблицы** | **Полуструктурированные** наборы данных |
| Хранение | Проверяет **целостность данных** (движком), но **ограниченная производительность** | Фокус только на **чтении/записи**, целостность почти не проверяется — её обеспечивает **приложение** |
| Масштабирование | **Vertical**; horizontal: **primary + read replicas** | **Vertical**; horizontal: **cluster + read replicas** |
| Консистентность | **Strong** | Зависит от настроек: **strong или eventual** |
| Транзакции | **Хорошо** поддерживаются | **Не поддерживаются** |

### 1.3 Эволюция развёртывания БД (стр. 10)
Уровни ответственности (снизу вверх): здания → питание/охлаждение → обслуживание железа → **OS** → ПО → патчи и конфигурации → **управление движком** → **HA** → **backup & restore** → разработка БД → оптимизация БД.

| Модель | Кто что делает |
|---|---|
| **Traditional DC** | Клиент делает **всё** |
| **Cloud server** (БД на ECS) | Облако берёт **инфраструктуру и железо**; ОС, движок, HA, бэкапы — клиент |
| **Cloud-native** (RDS и т.п.) | Облако берёт всё до **backup & restore** включительно; клиенту остаются **разработка и оптимизация БД** |

---

## 2. Typical Database Services of Huawei Cloud

### 2.1 Портфель БД Huawei Cloud
###### [Стр. 12](<../Presentations/6. Cloud Database Solution Design.pdf#page=12>)

| Категория | Сервисы |
|---|---|
| **Relational** (традиционные нагрузки) | **RDS** (for MySQL, for PostgreSQL, SQL Server, MariaDB), **GaussDB**, **GaussDB(for MySQL)**, **GaussDB(DWS)** — Data Warehouse Service |
| **NoSQL** (быстрорастущие нагрузки) | **DDS** — Document Database Service; **GeminiDB** (Mongo / Cassandra / Influx / Redis API) |
| **Инструменты экосистемы** | **DRS** — Data Replication Service; **UGO** — Database and Application Migration; **DDM** — Distributed Database Middleware; **DAS** — Data Admin Service; **DBSS** — Database Security Service |

---

### 2.2 RDS и GaussDB
###### [Стр. 13–14](<../Presentations/6. Cloud Database Solution Design.pdf#page=13>)

> [!IMPORTANT]
> **RDS — Relational Database Service**
>
> - **Облачный онлайн реляционный** сервис БД
> - Движки: **MySQL, PostgreSQL, SQL Server, MariaDB**
> - Режимы: **single** или **primary/standby**; создание инстанса **за минуты**
> - Даёт: **HA, DR, backup & restore, elastic scaling, мониторинг производительности** → меньше сложность и затраты O&M

> [!IMPORTANT]
> **GaussDB**
>
> - **Enterprise-grade распределённая реляционная** БД Huawei на базе экосистемы **openGauss**
> - **HTAP** (hybrid transactional/analytical processing)
> - **Strong consistency** для распределённых транзакций
> - **Intra-city cross-AZ** развёртывание **без потери данных**
> - До **4 PB** хранения, **> 1000 compute nodes** на инстанс
> - HA, надёжность, безопасность, масштабируемость; быстрый деплой, бэкап, мониторинг, алармы

---

### 2.3 HA-архитектура, бэкапы, read replicas
###### [Стр. 15–19](<../Presentations/6. Cloud Database Solution Design.pdf#page=15>)

#### Простая архитектура (стр. 15)
**ELB → App Servers → RDS (Primary)**, бэкапы в **OBS**.
- RDS — **менеджер ресурсов БД**; приложения работают с БД **как раньше**
- Движок и версия выбираются **при создании**
- ❗ Проблема: **доступность сервиса** (single point of failure)

#### High Availability (стр. 16–17)
| Вариант | Описание |
|---|---|
| **Primary/standby в одной AZ** | Failover внутри AZ |
| **Primary/standby между AZ** ⭐ | Primary в AZ 1, standby в AZ 2 — защита от отказа AZ |

- Переключение **за секунды** (зависит от движка)
- Primary/standby позволяет **избежать простоя при обслуживании**
- При отказе primary → нагрузка **плавно** переходит на standby

#### Бэкапы (стр. 18)
1. **Автоматический binlog-бэкап** и **ручной** бэкап
2. **Binlog** позволяет восстановить на **конкретный момент времени** (PITR)
3. Бэкапы хранятся в **OBS**, их можно восстановить и в **on-premises ЦОД** клиента

#### Read Replicas (стр. 19, 36)
- Добавляются/удаляются **по необходимости**
- Обычно **5–10 read replicas** на инстанс (зависит от движка)
- Репликация **между AZ** в пределах региона
- Снимают нагрузку **чтения** с primary

> [!IMPORTANT]
> **Обсуждение (стр. 20): а если много **конкурентных записей**?**
>
> Read replicas помогают только с чтением. Для записи → **шардинг (DDM)**, **NoSQL**, **кэш (DCS / GeminiDB Redis)**.

---

### 2.4 NoSQL — DDS
###### [Стр. 22–25](<../Presentations/6. Cloud Database Solution Design.pdf#page=22>)

**Характеристики NoSQL (стр. 22):**
1. Каждая запись — **структурированный документ**
2. Данные ищутся **по ключу**, а не сложными запросами
3. **Нет логических связей** между записями коллекции

> [!IMPORTANT]
> **DDS — Document Database Service**
>
> - **100 % совместимость с MongoDB**
> - Разные типы инстансов, гибкое масштабирование
> - Визуальное управление, многоуровневая безопасность, богатые O&M-инструменты

#### ⭐ Типы инстансов DDS (стр. 24)
| Тип | Для чего |
|---|---|
| **Cluster** | Нужны **и HA, и масштабируемость** |
| **Replica set** | **Малые и средние** приложения, которым нужна **HA** |
| **Single node** | **Дешевле**, для **некритичных (non-core)** данных |

#### DDS в Internet-сценариях (стр. 25)
- **Высокопроизводительная асинхронная** запись; иногда сравнима с **in-memory** БД
- Масштабируется под быстрый рост данных (например, **CMS**)
- **Replica set = 3 узла**; primary и secondary обслуживают запросы, у каждого **свой private IP**, драйвер распределяет чтение

---

### 2.5 GeminiDB
###### [Стр. 26–30](<../Presentations/6. Cloud Database Solution Design.pdf#page=26>)

> [!IMPORTANT]
> **GeminiDB**
>
> **Распределённая multi-model NoSQL** БД с **decoupled compute and storage** (разделение вычислений и хранения).
> Совместима с API: **Cassandra, MongoDB, Redis, InfluxDB**.

**Преимущества (стр. 26):**
- **Compatibility with NoSQL APIs**
- **Fast setup** — доступ с ECS **по частной сети** → меньше latency, нет затрат на публичную сеть
- **Network security** — VPC, подсети, security groups, anti-DDoS
- **Easy O&M** — создание/удаление, бэкап, алармы, добавление узлов в пару кликов

**HA (стр. 27):** несколько инстансов кластера **делят общее распределённое хранилище**; возможные отказы — **compute node** и **storage node**.

**Online scaling (стр. 28) ⭐**
- Compute nodes — **stateless** → легко масштабировать
- При добавлении узла инстанс **делится на два**, добавляются виртуальные storage-инстансы
- Узлы **делят файлы данных** → **данные не копируются**
- Новый инстанс строит данные через **compaction**; старый чистит мусор через **compaction / GC**

**GeminiDB Mongo API (стр. 29–30):** 100 % MongoDB-совместимость; **compute nodes добавляются гибко**, **быстрое восстановление**, storage масштабируется плавно; primary + standby; бэкапы в OBS.

---

### 2.6 Масштабирование БД — Scale up vs Scale out
###### [Стр. 33–36](<../Presentations/6. Cloud Database Solution Design.pdf#page=33>)

#### 3 проблемы single-node архитектуры (стр. 33)
| Проблема | Суть |
|---|---|
| **Трудно масштабировать storage** | Ёмкость ограничена SSD/дисками; **ограничен IOPS** |
| **Трудно масштабировать compute** | CPU, память, сеть ограничены одним узлом; операции над большими таблицами резко снижают производительность |
| **Низкая надёжность** | Отказ = полная остановка. **Primary/standby RDS решает лишь часть проблем** |

Single-node подходит только для **малых и средних** систем.

| | **Scale up** (vertical, стр. 34) | **Scale out** (horizontal, стр. 35) |
|---|---|---|
| Как | Больше ресурсов одному узлу: 4 vCPU/8 GB → 64 vCPU/512 GB → midrange | Больше узлов |
| ✅ | **Просто**, масштабируется независимо | Простые устройства, **неограниченная** масштабируемость, **выше доступность** |
| ❌ | **Быстро упирается в storage** | Нужны **технологии координации** |

> [!IMPORTANT]
> **Вопрос (стр. 35): если структура сложная и нужен **database/table sharding** — как упростить работу с БД? → **DDM****
>

---

### 2.7 DDM — Distributed Database Middleware
###### [Стр. 37–44](<../Presentations/6. Cloud Database Solution Design.pdf#page=37>)

> [!IMPORTANT]
> **Определение**
>
> **DDM** — **MySQL-совместимое** middleware для решения проблем **распределённого масштабирования**.
> Использует **RDS как storage engine**; полный lifecycle O&M: **автодеплой, database & table sharding, auto scaling, HA**.

**Архитектура (стр. 38):** приложения → DDM (**route redistribution**) → **Shard 1, 2, 3** (read/write). Через консоль: управление инстансами, **настройка шардов**, schemas, backup/restore, **slow SQL**, управление MySQL.

**Масштабируемость (стр. 39):** DDM SQL engine = **SQL parser → SQL optimizer → SQL executor + distributed transactions**.
- **DDM-узлы stateless** → scale up/out
- **RDS-инстансы** → scale up/out (db_00…db_07 на нескольких RDS for MySQL)

#### ⭐ Vertical vs Horizontal sharding (стр. 40–42)

| | **Vertical sharding** | **Horizontal sharding** |
|---|---|---|
| Принцип | Разделение **по домену/бизнесу** (orders, members → разные шарды) | Разделение **по объёму данных** (одна таблица → много шардов) |
| Когда | **Быстрый рост core-нагрузок** | **Взрывной рост**; делается **после** вертикального |
| Плюс | **Без влияния на бизнес-системы**; отдельное хранилище | **Влияние отказа сильно снижается** (падает только часть шардов) |
| Выгода | Устойчивый рост сервисов | Поддержка **взрывного роста** |

**Пример horizontal sharding (стр. 42):**
- **Order details → по user ID** (Order table_0…_9 на шардах)
- **System logs → по time range** (Log table_202001, _202002…)
- DDM предлагает **14 sharding functions**
- Рекомендуется **сохранять агрегацию данных** (связанные данные — в одном шарде)

#### Read/Write splitting (стр. 43)
- **Read replicas** снимают нагрузку чтения
- Если после horizontal sharding чтение всё ещё тяжёлое → включить **read/write splitting**
- **Изменения бизнес-систем не нужны**
- Запись/чтение на primary — **strong consistency**; чтение с replica — **weak consistency**
- ❗ Подходит для **некритичных ко времени** запросов (задержка — доли секунды)
- Для **read-intensive** сервисов

**Архитектура DDM (стр. 44):** приложение → DDM → **primary + standby + read replicas** (синхронизация данных).

> [!TIP]
> **Когда DDM?**
>
> Большие объёмы данных и высокая конкурентность на **MySQL**, когда одна RDS уже не справляется по storage/compute/записи, а переписывать приложение не хочется.

---

### 2.8 DRS и UGO — миграция и репликация
###### [Стр. 46–49](<../Presentations/6. Cloud Database Solution Design.pdf#page=46>)

> [!IMPORTANT]
> **DRS — Data Replication Service**
>
> Миграция БД в облако **без простоя (no downtime)**. Поддерживает миграцию между **homogeneous, heterogeneous, distributed и sharded** БД. Интеграция данных БД → БД / DWH / big data **за секунды**.

**Как устроено (стр. 46):** DRS instance (VM) — **data extraction** из source DB через **JDBC** → **data replay** в destination DB через JDBC.

| Дизайн | Особенности |
|---|---|
| **Minimum permission** | **JDBC** — не нужно ставить программы на сами БД; задачи на **выделенных VM** (данные тенантов изолированы); доступ к БД только с **IP DRS-инстанса** |
| **Reliability** | **Automatic reconnection** при обрыве/переключении БД; **resumable transfer** — DRS запоминает **позицию в логе**, продолжает без потери данных; при отказе VM — переключение на **новую VM с тем же IP** |

#### ⭐ Real-time migration vs Real-time synchronization (стр. 47–48)

| | **Real-time migration** | **Real-time synchronization** |
|---|---|---|
| Суть | **Переезд всей БД** с одной платформы на другую | **Непрерывный поток** ключевых данных между сервисами |
| Особенности | **Full + incremental** миграция → минимальный простой; переносятся **все объекты БД**; сравнение source/destination для выбора момента переключения | **Many-to-one, one-to-many**, динамическое добавление/удаление таблиц, синхронизация таблиц **с разными именами** |
| После | Source → offline, destination → running | Обе системы продолжают работать |
| Сценарии | Переезд в облако | **Real-time analytics, отчёты, DWH** |

Каналы: **public network / VPN / Direct Connect / VPC**.

> [!IMPORTANT]
> **UGO — Database and Application Migration UGO (стр. 49)**
>
> Для **heterogeneous** миграции: **schema migration** и **конвертация SQL** приложения. Даёт: **оценку БД, миграцию объектов, автоконвертацию синтаксиса**.
>
> Связка: **UGO** — миграция **схемы** (heterogeneous) → **DRS** — миграция и **верификация данных** (логи изменений в real time). Цели: **RDS, GaussDB**.

---

## 3. Data Caching
###### [Стр. 51–68](<../Presentations/6. Cloud Database Solution Design.pdf#page=51>)

### 3.1 Данные по «температуре» (стр. 51–52)

| Данные | Примеры | Сервис |
|---|---|---|
| **Hot** (обрабатываются сейчас) | Контекст активных клиентов, популярные товары, свежие патчи, только что прочитанные данные | **GeminiDB Redis API** (кэш) |
| **Warm** (скоро понадобятся) | Все обычные клиенты, товары в продаже, исторические патчи, данные за месяц | **RDS**, **GaussDB(DWS)** |
| **Cold / historical** | Неактивные клиенты, снятые товары, устаревшие патчи, редко читаемые | **OBS**, **OBS Deep Archive** |

### 3.2 Где применяется кэш (стр. 53–60)
Цепочка: **телефон клиента → web server → app server → RDS**

| Уровень | Что кэшировать | Сервис |
|---|---|---|
| **Мобильный телефон** | Данные на устройстве | Клиентский кэш |
| **Раздача контента** (много контента) | Статика | **CDN** |
| **Session management** | Сессии — **session ID как ключ** | **GeminiDB Mongo API** / Redis |
| **Сложные запросы** | Результаты запросов к БД | **GeminiDB Redis API** / **DCS** |

### 3.3 CDN (стр. 55–58)
- **2800+ PoPs** (points of presence) рядом с пользователями
- Высокая полоса → высокая конкурентность и throughput
- Комплексный контроль безопасности

**Принцип (стр. 56):** клиент запрашивает у **ближайшего PoP** → если нет в кэше, CDN **тянет данные с origin (OBS)** → возвращает клиенту.

**Источники контента (стр. 58):**
- **Static** (jpg, mpg…) — origin: **OBS** или on-premises ЦОД → **длинный TTL**
- **Dynamic** (html, csv…) — origin: **ECS** или on-premises ЦОД → **короткий TTL**

### 3.4 Зачем нужна cache-БД (стр. 61)
- **Ускорение** доступа к данным
- Переход от **вычисления** данных к их **поиску** (data calculation → data locating)
- **Снижение накладных** расходов
- **Меньше потребность в compute**

### 3.5 DCS и GeminiDB Redis API (стр. 62–64)

> [!IMPORTANT]
> **DCS — Distributed Cache Service**
>
> **In-memory** кэш, **совместимый с Redis**; онлайн, распределённый, надёжный, масштабируемый, простой в управлении; для **высокой конкурентности и быстрого доступа**.

> [!IMPORTANT]
> **GeminiDB Redis API**
>
> - **Cloud-native, распределённая** архитектура, **decoupled storage and compute**
> - **Полная совместимость с Redis 5.0** и ниже
> - Enterprise-фичи: **выделенные ресурсы**, **нет traffic limiting для шардов**, масштабирование **за секунды**, единая БД упрощает архитектуру

#### ⭐ GeminiDB Redis API vs Open-source Redis (стр. 64)
| | **GeminiDB Redis API** | **Open-source Redis** |
|---|---|---|
| Хранение | **Всё сбрасывается на диск**, **3 копии** в распределённом пуле → **zero data loss** | Данные **в памяти** отдельных узлов; при отказе пары master/slave — **потеря данных** |
| Запись | **Все compute nodes writable** | **Половина узлов — slave, только чтение** |
| Консистентность | **Strong consistency**, нет dirty reads | **Асинхронная** репликация → **несогласованные** данные |
| Кластер | Большие кластеры; takeover **за секунды**; динамическое распределение запросов | **Gossip protocol** теряет эффективность с ростом кластера |
| Масштабирование | Compute и storage раздельно, **без прерывания** | Добавление физических узлов — **сильное влияние** на сервис |

### 3.6 ⭐ Стратегии кэширования (стр. 65–66)

| | **Write-Through** | **Lazy Loading** (cache-aside) |
|---|---|---|
| Запись | Приложение пишет **в кэш и в БД** | Пишет **только в БД** |
| Чтение | **Только из кэша** | Сначала кэш; при **cache miss** — из БД, затем **запись в кэш** |
| ✅ | Простая логика; **быстрое чтение**; **данные консистентны** | **Нет требований к надёжности кэша**; кэшируются **только нужные** данные |
| ❌ | Повреждённый кэш **трудно восстановить**; **штраф на каждую запись**; **высокие накладные** кэша | **Cache miss → штраф производительности**; возможны **dirty data** |

### 3.7 Dirty data и несогласованность (стр. 67–68)
- Задать **подходящий TTL** → минимизировать dirty data
- Для бизнес-логики **некоторая задержка допустима**
- Логика приложения **терпит dirty data** без исключений
- Даже **TTL = 1 секунда** заметно влияет на стоимость и производительность

---

## 4. Database Solution Design Principles
###### [Стр. 70–76](<../Presentations/6. Cloud Database Solution Design.pdf#page=70>)

Пять принципов: **Security · Reliability · Performance · Cost-effectiveness · Maintainability**

### 4.1 Data Security (стр. 71) — 6 аспектов
| # | Аспект | Меры |
|---|---|---|
| 1 | **Static data security** | Решить, нужно ли шифрование движка, включая **transparent encryption (TDE)** |
| 2 | **Dynamic data security** | Включить **TLS**-соединения |
| 3 | **Network security** | Контроль через **VPC**; открывать **только нужные порты** движка |
| 4 | **Access control** | ❗ **Не хранить пароли БД в plaintext** → **DEW** |
| 5 | **Auditing & logging** | Хранить **access logs CDN в OBS** |
| 6 | **Incident response** | Проводить **DR drill** БД |

### 4.2 Reliability (стр. 72–73)
**Storage reliability:**
1. Выбирать **cluster** или **primary/standby** по требованиям — **cluster** рекомендуется для **низкой стоимости**
2. Правильная **политика бэкапов**:
   - **удалять устаревшие** бэкапы (экономия)
   - помнить **разницу backup vs replication** — непрерывная репликация может **размножить ошибку** (например, удаление данных)
3. Некоторые движки поддерживают **cross-region replication**

**Data reliability (стр. 73) ⭐**
- **Online data** (БД на **EVS** в AZ): **9 девяток**
- **Backup data** (в **OBS**): **12 девяток**

### 4.3 Performance (стр. 74)
1. **Мониторинг** — ключ к отслеживанию производительности
2. Тип БД — **по характеристикам данных**
3. Определить обработку **hot и cold** данных (разные требования к производительности)
4. **Минимизировать блокировки** в реляционных БД — locks превращают параллельную систему в **последовательную**
5. В NoSQL — продумать **ключи**: избегать **hot keys и hot partitions**
6. **Кэш** фундаментально повышает производительность

### 4.4 Cost-effectiveness (стр. 75)
1. Оценить **цену и производительность** разных движков
2. **Shutdown** — остановить **ненужные read replicas**, **сократить кластер**
3. **Purchase** — правильно выбрать **pay-per-use / yearly** биллинг
4. «**Высокая цена ≠ высокие затраты**» — смотреть на итоговые месячные отчёты
5. **Оптимизировать архитектуру** — **добавить кэш**, пересмотреть **дизайн данных**
6. **Мониторинг** — повышать утилизацию ресурсов

### 4.5 Maintainability (стр. 76)
1. **Cloud-native сервисы** снижают сложность обслуживания
2. Управлять бэкапами **на всём жизненном цикле**
3. Оценивать сложность обслуживания и влияние на сервис — **primary/standby** минимизирует простой при обслуживании
4. **Тестировать план восстановления**

---

## 5. Database Solution Design Cases
###### [Стр. 78](<../Presentations/6. Cloud Database Solution Design.pdf#page=78>)

> [!NOTE]
> **Кейс: БД для flash sales (e-commerce)**
>
> Требования:
> - Каждый клиент может купить товар **только один раз** (ограниченный запас)
> - **Огромная конкурентность**, **консистентность и надёжность** данных
> - **Быстрый отклик** и быстрые транзакции
> - После акции — **сводки, анализ, экспорт, просмотр** данных

Ориентир решения (на основе материала главы):
- **CDN + OBS** — статика страниц акции
- **DCS / GeminiDB Redis API** — **кэш остатков** и счётчиков, атомарные операции (защита от повторной покупки), **снятие пиковой нагрузки** с БД
- **RDS (primary/standby, cross-AZ)** или **GaussDB** — **транзакции** заказов, strong consistency
- **DDM** — шардинг заказов **по user ID** при больших объёмах; **read replicas / read-write splitting** для чтения
- **DRS → GaussDB(DWS)** — real-time synchronization для **аналитики и отчётов** после акции
- Бэкапы в **OBS**, пароли в **DEW**, мониторинг

---

## Quiz
> [!IMPORTANT]
> **(Single-choice) When you design a database solution using Huawei Cloud services, which of the following services is recommended for reducing the impact of high-concurrency workloads on databases in a single-service scenario?**
>
> A. GaussDB
> B. DCS
> C. RDS
> D. EVS
>
> <details><summary>Ответ</summary>
>
> **B — DCS** (in-memory кэш, Redis-совместимый). Кэш принимает на себя высокую конкурентную нагрузку и снижает обращения к БД. GaussDB и RDS — сами БД; EVS — блочное хранилище.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which DDS instance type is recommended for small and medium applications that require high availability?**
>
> A. Single node  B. Replica set  C. Cluster  D. Read replica
>
> <details><summary>Ответ</summary>
>
> **B — Replica set**. Cluster — HA + масштабируемость; single node — некритичные данные.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service is used for heterogeneous database schema migration and application SQL conversion?**
>
> A. DRS  B. DDM  C. UGO  D. DAS
>
> <details><summary>Ответ</summary>
>
> **C — UGO**. DRS переносит и верифицирует **данные**; DDM — шардинг.
>
> </details>

> [!IMPORTANT]
> **(True/False) In the lazy loading caching strategy, data is written to both the cache and the database.**
>
>
> <details><summary>Ответ</summary>
>
> **False** — это **write-through**. При lazy loading данные пишутся только в БД, а в кэш попадают при cache miss.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which statements about GeminiDB are correct?**
>
> A. Uses decoupled compute and storage
> B. Compatible with Cassandra, MongoDB, Redis and InfluxDB APIs
> C. Adding compute nodes requires copying all data
> D. Compute nodes are stateless
>
> <details><summary>Ответ</summary>
>
> **ABD**. При добавлении узлов данные **не копируются** — узлы делят общие файлы данных.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What is the reliability of backup data stored in OBS compared with online data on EVS?**
>
> A. 9 nines vs 12 nines  B. 12 nines vs 9 nines  C. Both 12 nines  D. Both 9 nines
>
> <details><summary>Ответ</summary>
>
> **B** — backup в OBS: **12 девяток**, online на EVS: **9 девяток**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Read/write splitting in DDM is most suitable for:**
>
> A. Write-intensive, strongly consistent workloads
> B. Read-intensive, time-insensitive queries
> C. Distributed transactions across shards
> D. Schema migration
>
> <details><summary>Ответ</summary>
>
> **B** — чтение с реплик имеет **weak consistency** (задержка доли секунды).
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - **Unstructured → OBS**, **structured → SQL (RDS)**, **semi-structured → NoSQL (DDS/GeminiDB)**
> - **SQL**: таблицы, целостность движком, **strong consistency**, **транзакции**, scale: primary + read replicas. **NoSQL**: целостность приложением, strong/**eventual**, **нет транзакций**, scale: cluster + read replicas
> - Cloud-native БД: клиенту остаются только **разработка и оптимизация**
> - **RDS**: MySQL, PostgreSQL, SQL Server, MariaDB; single / primary-standby; HA, DR, бэкапы, scaling, мониторинг
> - **GaussDB**: openGauss, **HTAP**, strong consistency, cross-AZ без потерь, **4 PB, 1000+ узлов**
> - HA: primary/standby **в одной AZ или между AZ**; переключение **за секунды**
> - Бэкапы: **auto binlog + manual**, **PITR**, хранятся в **OBS**, можно восстановить on-premises
> - **Read replicas: 5–10** на инстанс, cross-AZ в регионе
> - **DDS** = MongoDB 100 %; **cluster** (HA + scale) / **replica set** (малые/средние + HA, **3 узла**) / **single node** (non-core, дешево)
> - **GeminiDB**: multi-model NoSQL (**Cassandra, Mongo, Redis, Influx**), **decoupled compute/storage**, **stateless compute**, при масштабировании **данные не копируются** (compaction/GC)
> - Single node: проблемы **storage, compute, reliability**. **Scale up** — просто, но упирается в storage. **Scale out** — неограниченно, но нужна координация
> - **DDM**: MySQL-совместимый middleware, storage = **RDS**, **stateless**; **vertical sharding** (по домену, без влияния на бизнес) → **horizontal** (по объёму, взрывной рост); **14 sharding functions**; orders по **user ID**, logs по **time range**
> - **Read/write splitting**: без изменений приложения; replica = **weak consistency** → для **read-intensive, time-insensitive**
> - **DRS**: миграция **без простоя**, homo/heterogeneous; **JDBC** (без агентов на БД); отдельные VM; **auto reconnect, resumable transfer**, VM failover с тем же IP. **Migration** (переезд, full + incremental) vs **Synchronization** (непрерывно, many-to-one/one-to-many, для аналитики/DWH)
> - **UGO**: heterogeneous **схема + SQL-конвертация** → затем **DRS** переносит данные
> - Температура: **hot → GeminiDB Redis**, warm → **RDS / DWS**, cold → **OBS / Deep Archive**
> - **CDN**: **2800+ PoPs**; static (OBS) — длинный TTL, dynamic (ECS) — короткий
> - Кэш: телефон → **CDN** → **сессии** (session ID = key) → **сложные запросы** (Redis)
> - **DCS** = Redis-совместимый in-memory кэш. **GeminiDB Redis API**: Redis 5.0, на диске **3 копии, zero data loss**, **все узлы writable**, strong consistency
> - **Write-through**: пишем в кэш + БД, читаем из кэша; консистентно, но штраф на запись. **Lazy loading**: пишем в БД, кэш при miss; дешёво, но miss-штраф и **dirty data** → решается **TTL**
> - **Security**: TDE, **TLS**, VPC + только нужные порты, пароли в **DEW**, логи CDN в OBS, **DR drill**
> - **Reliability**: cluster (дешевле) / primary-standby; удалять старые бэкапы; **backup ≠ replication**; online **9 девяток** (EVS), backup **12 девяток** (OBS)
> - **Performance**: мониторинг, **минимум locks**, избегать **hot keys/partitions**, кэш
> - **Cost**: стоп лишних read replicas, правильный биллинг, кэш, мониторинг
> - **Maintainability**: cloud-native, lifecycle бэкапов, primary/standby, **тест плана восстановления**

## Acronyms
**RDS** Relational Database Service · **DDS** Document Database Service · **DDM** Distributed Database Middleware · **DRS** Data Replication Service · **UGO** Database and Application Migration UGO · **DCS** Distributed Cache Service · **DAS** Data Admin Service · **DBSS** Database Security Service · **DWS** Data Warehouse Service · **HTAP** Hybrid Transactional/Analytical Processing · **JDBC** Java Database Connectivity · **CDN** Content Delivery Network · **PoP** Point of Presence · **TTL** Time To Live · **GC** Garbage Collection · **TLS** Transport Layer Security · **TDE** Transparent Data Encryption · **DEW** Data Encryption Workshop · **PITR** Point-In-Time Recovery · **CMS** Content Management System · **DWH** Data Warehouse · **AZ** Availability Zone · **ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **OBS** Object Storage Service · **SFS** Scalable File Service · **EIP** Elastic IP · **VPC** Virtual Private Cloud · **ELB** Elastic Load Balance
