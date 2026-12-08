---
tags: [huawei, cloud, exam, chapter-4, storage, obs, evs, sfs]
source: "4. Cloud Storage Solution Design.pdf"
---

# Chapter 4 — Cloud Storage Solution Design

> [!NOTE]
> **Источник**
>
> [4. Cloud Storage Solution Design.pdf](<../Presentations/4. Cloud Storage Solution Design.pdf>) (42 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Функции и возможности **OBS** (бакеты, объекты, права, версии, классы хранения, lifecycle)
> 2. Выбирать спецификации **EVS** и **SFS / SFS Turbo**
> 3. Применять **5 принципов** проектирования к хранилищу (см. [Chapter 1](<Chapter 1.md#42--пять-принципов-проектирования-five-principles>))

## Содержание
1. [1. Storage Service Overview](#1-storage-service-overview) — стр. 5–28
   - [1.1 Обзор storage-сервисов Huawei Cloud](#11-обзор-storage-сервисов-huawei-cloud)
   - [1.2 OBS — Object Storage Service](#12-obs--object-storage-service)
   - [1.3 Права доступа в OBS](#13-права-доступа-в-obs)
   - [1.4 Versioning](#14-versioning)
   - [1.5 Классы хранения OBS и Lifecycle](#15-классы-хранения-obs-и-lifecycle)
   - [1.6 EVS — Elastic Volume Service](#16-evs--elastic-volume-service)
   - [1.7 SFS — Scalable File Service](#17-sfs--scalable-file-service)
2. [2. Five Principles of Storage Solution Design](#2-five-principles-of-storage-solution-design) — стр. 30–36
3. [3. Cloud Compute and Storage Service Practices](#3-cloud-compute-and-storage-service-practices) — стр. 38
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Storage Service Overview

### 1.1 Обзор storage-сервисов Huawei Cloud
###### [Стр. 5](<../Presentations/4. Cloud Storage Solution Design.pdf#page=5>)

| Сервис | Тип | Что делает |
|---|---|---|
| **EVS** — Elastic Volume Service | Block | Распределённое масштабируемое **блочное** хранилище (диски для ECS/BMS) |
| **SFS** — Scalable File Service | File | Полностью управляемое **общее файловое** хранилище для ECS; улучшенная версия — **SFS Turbo** |
| **OBS** — Object Storage Service | Object | Хранит **неструктурированные данные**: документы, изображения, аудио, видео |
| **CBR** — Cloud Backup and Recovery | Backup | Резервное копирование **ECS и EVS-дисков** |
| **SDRS** — Storage Disaster Recovery Service | DR | **Cross-AZ DR** с **RPO = 0** на основе **синхронной** репликации |
| **DSS** — Dedicated Distributed Storage Service | Dedicated block | **Выделенные (exclusive) физические** ресурсы хранения на основе распределённого блочного хранилища |
| **DES** — Data Express Service | Миграция | Перенос данных в облако на **физических носителях** (внешние диски) |
| **CSG** — Cloud Storage Gateway | Гибрид | Связь корпоративных приложений/ЦОД с OBS (миграция, WAN-ускорение) |

Протоколы доступа: **SFS → NFS/CIFS**, **OBS → OBS API (REST/HTTP)**, **EVS → подключается как диск** к серверу.

> [!TIP]
> **Как запомнить**
>
> **Block = EVS** (диск одного сервера) · **File = SFS** (общая папка многих серверов) · **Object = OBS** (бакет через API/Интернет)

---

### 1.2 OBS — Object Storage Service
###### [Стр. 6–11](<../Presentations/4. Cloud Storage Solution Design.pdf#page=6>)

> [!IMPORTANT]
> **Определение**
>
> **OBS** — безопасное, высоконадёжное объектное хранилище для **недорогого хранения огромных объёмов** данных.

#### Ключевые характеристики (стр. 6)
- **Fully managed** — полностью управляемый
- **Доступен из Интернета** (REST API, HTTP, Swift…)
- **Неограниченная ёмкость**; один объект — **до 48 TB**
- **Надёжность 99.9999999999 %** (**12 девяток**)
- **Event notifications** (уведомления о событиях)
- Разнообразные экономичные решения

#### Бакет и объект (стр. 7–8)
- Доступ: **консоль, SDK, API, утилиты**
- Чтобы хранить объекты, **сначала создаётся bucket**
  - **Bucket** — **единица управления** (management unit) OBS
  - В бакете может быть **любое число объектов**
- **Object** — **логическая единица хранения** OBS
- Рекомендации: в один бакет класть объекты **с одинаковыми атрибутами / одного сервиса** → назначать им **единые политики управления**

> [!IMPORTANT]
> **Из чего состоит объект**
>
> | Часть | Описание |
> |---|---|
> | **Key** | Имя объекта; **уникально в пределах бакета** — однозначно идентифицирует объект |
> | **Metadata** | Системные и пользовательские метаданные в виде **key-value** пар |
> | **Data** | Содержимое объекта |

#### Надёжность и доступность (стр. 9)
**Reliability 99.9999999999 % (12 nines)**, **availability 99.995 %**

![Chapter 3-1796190353995](<../assets/Chapter-3-1796190353995.webp>)

| Уровень | Угроза | Механизм защиты |
|---|---|---|
| **L1: Storage media** | Bad sectors, медленные диски | **Slow drive detection**, **bad sector detection** |
| **L2: Servers** | Отказы FRU (заменяемых модулей) | **Erasure code** |
| **L3: Cabinets** | Отказы PDU и коммутаторов | **Redundancy** |
| **L4: Data centers** | Пожар, вода, электричество, вентиляция | **Multi-AZ deployment** |
| **L5: Regions** | Землетрясения, наводнения, войны | **Cross-region replication** |

#### Cross-Region Replication (стр. 10)
- Правило репликации → **автоматическое, асинхронное** копирование данных **между регионами** (source bucket → destination bucket)
- Зачем: **cross-region DR** и **regulatory compliance**
- ❗ **Cross-account replication НЕ поддерживается**

#### Хостинг статического сайта (стр. 11)
- OBS может хостить **статический сайт**
- Домен сайта: `https://<bucket-name>.obs.<region>.myhuaweicloud.com`
- Объект: `https://<bucket-name>.obs.<region>.myhuaweicloud.com/<obj-key>`
- Собственный домен (`www.example.com`) привязывается через **CNAME**
- ❗ Нужно **выдать права** на бакет и объекты (иначе посетители не увидят контент)

#### Хранение бэкапов (стр. 16)
OBS используется для хранения резервных копий **EVS, RDS, DWS** (backup → OBS, restore ← OBS).

---

### 1.3 Права доступа в OBS
###### [Стр. 12–15](<../Presentations/4. Cloud Storage Solution Design.pdf#page=12>)

> [!IMPORTANT]
> **По умолчанию**
>
> Бакеты и объекты OBS **private** — доступны **только владельцу**. Другим пользователям права нужно **выдать явно**.

#### Bucket Policies (стр. 12)
Определяют, **какие операции** конкретный пользователь может выполнять над бакетами и объектами.

| Стандартные политики бакета | Стандартные политики объекта |
|---|---|
| **Private** | **Read-only** |
| **Public read** | **Read/write** |
| **Public read/write** | |

#### ACL — Access Control Lists (стр. 13)
- Выдают права **на уровне аккаунта** (account-level) на бакеты и объекты
- ACL создаётся по умолчанию при создании бакета/объекта; **владелец имеет full control**
- Права **за пределами уровня аккаунта** (на IAM-пользователей и т.п.) → **IAM permissions или bucket policies**
- Bucket ACL: **Read, Write** · Object ACL: **Read**

#### Элементы bucket policy (стр. 14) ⭐
| Элемент | Вопрос |
|---|---|
| **Principals** | **Кто** получает доступ |
| **Actions** | **Какие** действия разрешены/запрещены |
| **Resources** | **К каким** ресурсам |
| **Conditions** | **Когда** политика применяется |
| **Effects** | **Allow или Deny** |

```json
{
  "Statement": [{
    "Sid": "static-site",
    "Effect": "Allow",
    "Principal": { "ID": ["*"] },
    "Action": ["List*", "Get*"],
    "Resource": ["bkt-name", "bkt-name/*"]
  }]
}
```
> Эта политика делает бакет **публично читаемым** (любой `*` может List/Get) — типично для статического сайта.

#### Signed URL — временный доступ (стр. 15)
- Объекты private, а нужен **временный** доступ конкретным пользователям → **подписанный URL**
- Обычно генерируется **в коде**
- Имеет **срок действия** (validity period)
- Действителен, **только пока валидны AK/SK**, которыми он подписан
- Пользователь выполняет **указанные операции** только в течение срока действия

> [!TIP]
> **Что выбрать**
>
> - Публичный доступ всем → **bucket policy (public read)**
> - Доступ другому **аккаунту** → **ACL**
> - Доступ IAM-пользователям / тонкие условия → **bucket policy / IAM**
> - **Временный** доступ без изменения прав → **signed URL**

---

### 1.4 Versioning
###### [Стр. 17–19](<../Presentations/4. Cloud Storage Solution Design.pdf#page=17>)

- По умолчанию в новых бакетах versioning **выключен** → новый объект **перезаписывает** старый
- Если включён → OBS создаёт **уникальный version ID** для каждой загрузки
- При удалении OBS ставит **delete marker** вместо объекта — объект **можно восстановить**
- 💰 **Тарифицируется хранение всех версий** без delete marker

**Как удалять старые версии** (стр. 18): событие загрузки → **SMN** → триггерит **FunctionGraph** → функция удаляет исторические версии.

**Преимущества versioning** (стр. 19):
1. **Release rollback** — откат релиза
2. **Accidental deletion protection** — защита от случайного удаления
3. **Multi-version backup** — многоверсионный бэкап

---

### 1.5 Классы хранения OBS и Lifecycle
###### [Стр. 20–24](<../Presentations/4. Cloud Storage Solution Design.pdf#page=20>)

#### Standard — когда подходит, а когда нет (стр. 20)
| ✅ Подходит | ❌ Не подходит |
|---|---|
| Источник контента для **CDN** (content distribution) | Данные, которые **часто изменяются** |
| **WORM** — Write Once Read Many | Существующий код, рассчитанный на **файловую систему** (→ SFS) |
| Не нужно **планировать ёмкость** при покупке | Передача с **ультранизкой задержкой** (→ EVS) |
| **Растущие** потребности в ёмкости | **Долгосрочное архивирование** (→ Archive) |
| Требования **регуляторов / надёжности** | |

#### Сравнение классов (стр. 21–23) ⭐
| Класс | Для чего | Доступ | Цена хранения |
|---|---|---|---|
| **Standard** | Горячие данные, частый доступ | Гибкий, мгновенный | **Высокая** |
| **Infrequent Access** | Редкий доступ: **корп. бэкапы, active archives** | **Real-time**, но **дороже запросы** | **Средняя** (дешевле Standard) |
| **Archive** | Почти не читаются, но **нельзя удалить** | **Нужно восстановить (restore)** перед чтением | **Низкая** (дешевле IA) |

- Все классы — **высокая надёжность**
- ❗ **«Archive» ≠ «backup»**

**Lifecycle management**: автоматический перевод объектов **Hot → Cold**: Standard → Infrequent Access → Archive (пример: финансовые данные, стареющие со временем).

#### Два способа получить Archive-объект (стр. 24)
| | **Restore to retrieve** | **Direct reading** |
|---|---|---|
| Как | Объект сначала **восстанавливается** → создаётся **Standard-копия** (в бакете **не отображается**) | Если на бакете **включён direct reading**, Archive-объекты **скачиваются сразу** без restore |
| Скорость | **Expedited 1–5 мин** / **Standard 3–5 ч** | Expedited 1–5 мин / Standard 3–5 ч |
| Оплата | **По объёму извлечённых данных** | **По числу запросов на извлечение** |

---

### 1.6 EVS — Elastic Volume Service
###### [Стр. 25–26](<../Presentations/4. Cloud Storage Solution Design.pdf#page=25>)

> [!IMPORTANT]
> **Определение**
>
> **EVS** предоставляет диски для ECS (и BMS) — это **обязательный** (mandatory) сервис для сервера.

- **Single-AZ, три копии** (three-copy redundancy) → **надёжность 99.9999999 %** (**9 девяток**)
- **До 32 TB** на один диск
- Много спецификаций — высокая производительность по разумной цене
- **Бэкапы хранятся в OBS**

#### Метрики производительности
- **IOPS** — число операций чтения/записи в секунду
- **Throughput** — объём данных, читаемых/записываемых в секунду
- **Latency** — время от отправки запроса до его завершения

#### Выбор типа диска ⭐
| Параметр | **Extreme SSD** | **Ultra-high I/O** | **General Purpose SSD** | **High I/O** |
|---|---|---|---|---|
| Max IOPS | **128 000** | 50 000 | 20 000 | 5 000 |
| Max throughput | **1 000 MB/s** | 350 MB/s | 250 MB/s | 150 MB/s |
| Latency | **200 μs** | 1 ms | 1 ms | 1–3 ms |
| Цена | $$$$ | $$$ | $$ | $ |
| Сценарии | **Тяжёлые БД**, **HPC** file sharing; ультра-высокая полоса и минимальная задержка | **I/O-intensive** приложения, высокопроизводительные **системные диски**, core file sharing; mission-critical | **Большинство нагрузок**; лучшее соотношение цена/throughput | Entry-level; есть **burst** → нагрузки с нестабильным давлением, **boot disks** |

> [!TIP]
> **Как запомнить**
>
> Чем «круче» имя, тем выше IOPS: **High I/O (5K) < General Purpose SSD (20K) < Ultra-high I/O (50K) < Extreme SSD (128K)**

---

### 1.7 SFS — Scalable File Service
###### [Стр. 27–28](<../Presentations/4. Cloud Storage Solution Design.pdf#page=27>)

> [!IMPORTANT]
> **Определение**
>
> **SFS** — надёжное высокопроизводительное **общее файловое хранилище** в Huawei Cloud; общий доступ для множества **ECS, BMS и контейнеров CCE / CCI**.

- Протоколы **NFS** и **CIFS**
- **Multi-instance shared storage** — один FS монтируется на многие серверы (в т.ч. в разных AZ одного VPC)
- **Автоматическое масштабирование ёмкости**
- **Линейный рост производительности** с ёмкостью
- **Authorization-based security isolation**

#### Выбор типа файловой системы SFS Turbo
| Параметр | General: **Standard** (пред. поколение) | General: **Performance** (пред. поколение) | **Standard** (новое) | **Performance** (новое) | **HPC** (40 / 250 / 1 000 MB/s/TiB) |
|---|---|---|---|---|---|
| Max bandwidth | 150 MB/s | 350 MB/s | 8 GB/s | 20 GB/s | **до 200 GB/s** |
| Max IOPS | 5 000 | 20 000 | 250 000 | 1 млн | 1 млн |
| Latency | 2–5 ms | 1–2 ms | 2–5 ms | **< 1 ms** | **< 1 ms** |
| Ёмкость | 500 GB – 32 TB | 500 GB – 32 TB | 3.6 TB – 1 PB | 1.2 TB – 1 PB | — |
| Преимущество | Большая ёмкость, низкая цена | Низкая задержка, высокие IOPS | Большая ёмкость, низкая цена | Низкая задержка, выгодность | Высокие IOPS и плотность производительности |
| Сценарии | Код, логи, file sharing, **enterprise OA** | Нагруженные сайты, CMS, рендеринг, AI training, OA | Enterprise OA, **репозитории кода** | **AI training, EDA, генетика, видеорендеринг** | **Автопилот (autonomous driving), AIGC, EDA в дизайне чипов** |

> [!NOTE]
> Таблица на слайде свёрстана плотно; распределение колонок восстановлено по смыслу. Главное: **Standard = ёмкость и дешевизна**, **Performance = низкая задержка**, **HPC = максимальная пропускная способность (до 200 GB/s)**.

---

## 2. Five Principles of Storage Solution Design
###### [Стр. 30–36](<../Presentations/4. Cloud Storage Solution Design.pdf#page=30>)

Пять принципов (используются во всей архитектуре): **Security · Reliability · Performance · Cost-effectiveness · Maintainability**

Пример архитектуры (стр. 31): Region → VPC с подсетями в **AZ1 и AZ2**, в каждой ECS + EVS; общие **SFS** и **OBS**.

### 2.1 Security (стр. 32)
| Аспект | Меры |
|---|---|
| **Static data security** (данные в покое) | Защита от потери данных; **server-side encryption** (ключи в **DEW**); **client-side encryption** |
| **Dynamic data security** (данные в передаче) | Шифрованная передача по HTTP(S) из Интернета |
| **Access control** | **ACLs, bucket policies** |
| **Audits & logging** | **Bucket logging** |

### 2.2 Reliability (стр. 33)
- Выбирать **подходящие опции избыточности**
- **Availability SLA**:
  - **EVS: 99.95 %**
  - **SFS: 99.95 %**
  - **OBS: single-AZ 99.99 %**, **tri-AZ (3 AZ) 99.995 %**
- **Cross-region replication** OBS — бэкапы создаются автоматически; но:
  - учитывать **data sovereignty** (суверенитет данных)
  - следить за **ошибками репликации**
- **Включать versioning** для бакетов
- **Делать бэкапы EVS и SFS**

> [!WARNING]
> **Не путать reliability и availability**
>
> | Сервис | Reliability (durability) | Availability SLA |
> |---|---|---|
> | EVS | 99.9999999 % (9) | 99.95 % |
> | OBS | 99.9999999999 % (12) | 99.99 % (1 AZ) / 99.995 % (3 AZ) |
> | SFS | — | 99.95 % |

### 2.3 Performance (OBS, стр. 34)
- **Latency от 10 ms**, высокая конкурентность и пропускная способность
- ❗ Избегать **hot partitions** (горячих разделов) — когда имена объектов идут последовательно (по дате и т.п.)
- ✅ Использовать **случайные префиксы** в именах объектов (`268a.WindowsUpdate…`, `a133.waasmedic…`)

### 2.4 Cost-effectiveness (OBS, стр. 35) ⭐
**4 статьи оплаты OBS:**
1. **Storage** — объём хранения (GB)
2. **Traffic** — исходящий трафик в Интернет (GB)
3. **Requests** — количество запросов
4. **Data retrieval** — объём извлечённых данных (GB)

Как экономить:
- **Decoupled storage and compute** → дешёвое хранение
- Выбирать **правильный класс хранения**:
  - ❌ не класть **горячие** данные в Infrequent Access
  - ❌ не выбирать Archive, если данные нужны **немедленно**
- **Входящий трафик** и трафик **в пределах того же региона — бесплатно**
- **Скидки на трафик OBS → CDN**
- Избегать лишних вызовов функций (FunctionGraph)

### 2.5 Maintainability (OBS, стр. 36)
- **Fully managed** сервисы почти не требуют обслуживания
- При versioning нужно **управлять историческими версиями**
- **Анализ логов доступа** и **управление правами**

---

## 3. Cloud Compute and Storage Service Practices
###### [Стр. 38](<../Presentations/4. Cloud Storage Solution Design.pdf#page=38>)

Типовая архитектура в регионе (cn-east-3):
- **DNS → CDN** (статика из **OBS**)
- **VPC**: подсети external access (**NAT Gateway**) → **front-end** (web-серверы) → **application** (app-серверы) → **data** (primary databases), в AZ 1
- Задачи архитектора:
  1. **Выбрать типы и спецификации ECS** для разных компонентов (см. [Chapter 3](<Chapter 3.md>))
  2. **Выбрать типы и спецификации storage-сервисов** (EVS / SFS / OBS)

---

## Quiz
> [!IMPORTANT]
> **(Single-choice) A company found in an annual audit that their OBS resources were over-budget. What can the company do to reduce costs?**
>
> A. Disable versioning for buckets.
> B. Optimize access policies to grant only required permissions.
> C. Configure lifecycle policies to transition objects to cost-effective storage classes.
> D. Enable direct reading for buckets.
>
> <details><summary>Ответ</summary>
>
> **C**. Lifecycle-политики переводят объекты в более дешёвые классы (IA, Archive).
> A — отключение versioning не удаляет уже сохранённые версии (они продолжают тарифицироваться). B — про безопасность, не про стоимость. D — direct reading упрощает доступ к Archive, но сам по себе не снижает затраты.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which storage service should be used when multiple ECSs in different AZs need to share the same files via NFS?**
>
> A. EVS  B. OBS  C. SFS  D. DES
>
> <details><summary>Ответ</summary>
>
> **C — SFS** (NFS/CIFS, multi-instance shared storage).
>
> </details>

> [!IMPORTANT]
> **(True/False) OBS cross-region replication can copy data to a bucket owned by another account.**
>
>
> <details><summary>Ответ</summary>
>
> **False** — cross-account replication **не поддерживается**.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which elements make up an OBS bucket policy statement?**
>
> A. Principals  B. Actions  C. Resources  D. Conditions  E. Effects
>
> <details><summary>Ответ</summary>
>
> **ABCDE** — все пять.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which EVS disk type offers the lowest latency (≈200 μs) and up to 128,000 IOPS?**
>
> A. High I/O  B. General Purpose SSD  C. Ultra-high I/O  D. Extreme SSD
>
> <details><summary>Ответ</summary>
>
> **D — Extreme SSD**.
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - **Block = EVS**, **File = SFS** (NFS/CIFS), **Object = OBS** (REST API, Интернет)
> - **CBR** — бэкап ECS/EVS · **SDRS** — cross-AZ DR, **RPO = 0**, синхронная репликация · **DSS** — выделенное хранилище · **DES** — перенос на физических дисках · **CSG** — шлюз для гибрида
> - **OBS**: fully managed, неограниченная ёмкость, объект **≤ 48 TB**, reliability **12 девяток**, availability **99.995 %**
> - **Bucket** = единица управления; **object** = key (уникален в бакете) + metadata (k-v) + data
> - Защита OBS по уровням: media (детекция slow/bad) → servers (**erasure code**) → cabinets (redundancy) → DC (**multi-AZ**) → regions (**cross-region replication**)
> - Cross-region replication: **асинхронная**, для DR и compliance, **без cross-account**
> - Всё **private по умолчанию**; bucket policy: Private / Public read / Public read-write
> - Policy = **Principal, Action, Resource, Condition, Effect**
> - **ACL** — account-level; **signed URL** — временный доступ, срок действия, живёт пока валидны **AK/SK**
> - **Versioning**: выключен по умолчанию; delete marker → можно восстановить; **все версии платные**; чистка через **SMN + FunctionGraph**
> - Классы: **Standard** (горячие) → **Infrequent Access** (бэкапы, real-time, дорогие запросы) → **Archive** (нужен restore); **Archive ≠ backup**
> - Restore: **Expedited 1–5 мин**, **Standard 3–5 ч**; restore — оплата **по объёму**, direct reading — **по запросам**
> - **EVS**: обязателен для ECS; 1 AZ, 3 копии, **9 девяток**, **≤ 32 TB**/диск, бэкапы в OBS
> - EVS IOPS: High I/O **5K** · GP SSD **20K** · Ultra-high I/O **50K** · Extreme SSD **128K / 200 μs**
> - **SFS**: NFS/CIFS, общий для ECS/BMS/CCE/CCI, авто-масштаб, линейная производительность; **SFS Turbo HPC до 200 GB/s**
> - **Availability SLA**: EVS 99.95 % · SFS 99.95 % · OBS 99.99 % (1 AZ) / 99.995 % (3 AZ)
> - **Security**: SSE/CSE шифрование (**DEW**), HTTPS, ACL/policies, **bucket logging**
> - **Performance**: избегать **hot partitions** → **случайные префиксы** имён
> - **Cost**: 4 статьи — **storage, traffic, requests, data retrieval**; входящий и внутрирегиональный трафик бесплатен; скидки OBS→CDN; **lifecycle**

## Acronyms
**EVS** Elastic Volume Service · **OBS** Object Storage Service · **SFS** Scalable File Service · **CBR** Cloud Backup and Recovery · **SDRS** Storage Disaster Recovery Service · **DSS** Dedicated Distributed Storage Service · **DES** Data Express Service · **CSG** Cloud Storage Gateway · **DEW** Data Encryption Workshop · **SMN** Simple Message Notification · **IOPS** Input/Output Operations per Second · **NAS** Network Attached Storage · **NFS** Network File System · **CIFS** Common Internet File System · **URL** Uniform Resource Locator · **AK/SK** Access Key / Secret Key · **ACL** Access Control List · **WORM** Write Once Read Many · **RPO** Recovery Point Objective · **CCE** Cloud Container Engine · **CCI** Cloud Container Instance · **EDA** Electronic Design Automation · **OA** Office Automation
