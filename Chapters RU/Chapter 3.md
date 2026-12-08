---
tags: [huawei, cloud, exam, chapter-3, ecs, compute]
source: "3. Cloud Compute Solution Design.pdf"
---

# Chapter 3 — Cloud Compute Solution Design

> [!NOTE]
> **Источник**
>
> [3. Cloud Compute Solution Design.pdf](<../Presentations/3. Cloud Compute Solution Design.pdf>) (41 стр.)

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Знать основные compute-сервисы Huawei Cloud: **ECS, BMS, DeH**
> 2. Выбирать тип/размер инстанса, способ инициализации, тип хранилища
> 3. Оптимизировать compute-архитектуру по **5 принципам** (см. [Chapter 1](<Chapter 1.md#42--пять-принципов-проектирования-five-principles>))

## Содержание
1. [1. Typical Huawei Cloud Compute Services](#1-typical-huawei-cloud-compute-services) — стр. 5–29
   - [1.2 ECS — Elastic Cloud Server](#12-ecs--elastic-cloud-server)
   - [1.3 Выбор Instance Flavor](#13-выбор-instance-flavor)
   - [1.4 Инициализация ECS](#14-инициализация-ecs)
   - [1.5 Выбор хранилища (Storage)](#15-выбор-хранилища-storage)
   - [1.6 DeH — Dedicated Host](#16-deh--dedicated-host)
   - [1.7 BMS — Bare Metal Server](#17-bms--bare-metal-server)
2. [2. Five Principles of Compute Solution Design](#2-five-principles-of-compute-solution-design) — стр. 31–37
3. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Typical Huawei Cloud Compute Services

### 1.1 Обзор compute-сервисов
| Носитель (computing carrier) | Сервисы |
|---|---|
| **VM / Physical server** | **ECS**, **BMS**, **DeH** |
| **Container** | **CCE** (Cloud Container Engine), **CCI** (Cloud Container Instance) |
| **Function** | **FunctionGraph** (serverless) |
| **Compute value-added services** | **IMS** (Image Management Service), **Auto Scaling** |

---

### 1.2 ECS — Elastic Cloud Server
###### Стр. 6

> [!IMPORTANT]
> **Определение**
>
> **ECS** — масштабируемый облачный сервер **по требованию** для безопасных, гибких и эффективных приложений; обеспечивает **стабильную и непрерывную** работу сервисов.

Состав ECS: **CPU, Memory, Disk, NIC, Image, Network**

Позиционирование:
- **Elastic** — разнообразные и гибкие спецификации
- **Computing-focused** — сервер рассматривается как **вычислительный ресурс**

---

### 1.3 Выбор Instance Flavor
###### Стр. 7–12

#### Расшифровка имени флейвора: `c6.8xlarge.4`
| Часть | Значение | Пример |
|---|---|---|
| `c` | **Instance type** (семейство) | **s** = general-purpose, **c** = computing, **m** = memory-optimized |
| `6` | **Generation** (поколение) | s1 = 1-е, c6 = 6-е. **Больше цифра → новее и выгоднее (cost-effective)** |
| `8xlarge` | **Specifications** — число vCPU | small, medium, large, xlarge, 2xlarge, 4xlarge, 8xlarge… |
| `4` | **Memory/vCPU ratio** | 4 → **4 GiB памяти на каждый vCPU** |

> [!NOTE]
> **Посчитать**
>
> `c6.8xlarge.4` → xlarge = 4 vCPU, значит 8xlarge = **32 vCPU**; RAM = 32 × 4 = **128 GiB**
> *(в Huawei Cloud: large = 2 vCPU, xlarge = 4 vCPU, 2xlarge = 8 vCPU и т.д.)*

#### Типы инстансов
General computing · General computing-basic · Large-memory · Disk-intensive · **GPU-accelerated** · **FPGA-accelerated** · Kunpeng memory-optimized · Kunpeng ultra-high I/O · …

#### Советы по выбору типа
1. **Выбирать по характеристикам модуля (компонента)** — оценить потребление ресурсов и подобрать спецификацию
2. **Ошибка не страшна** — тип можно **легко изменить** или купить новый ECS
3. **Оптимизация — непрерывный процесс**:
   - оптимизировать по **метрикам мониторинга**
   - проверять, полностью ли используются ключевые ресурсы
   - менять тип, если ресурсы простаивают
   - продолжать мониторинг

> [!IMPORTANT]
> **Ключевая мысль**
>
> Инстанс выбирают **не по отрасли или приложению**, а **по компонентам**, которые на нём работают.

#### Пример: игровое приложение (разные компоненты → разные инстансы)
| Компонент | Инстанс | Характеристики | Подходит для |
|---|---|---|---|
| **Front-end service** | **C7** — General computing-plus | 2–128 vCPU, до 12 млн PPS, Intel Xeon | Высоконагруженные сайты, корпоративные приложения |
| **Video game streaming** | **G6v / P2vs** — GPU-accelerated | NVIDIA T4, 8.1 TFLOPS FP32 | **G** — 3D-рендеринг; **P** — deep learning, научные вычисления |
| **AI-модуль** (персонализация) | **Ai1** — AI-accelerated | 1–16 **Ascend 310** (Atlas 300I) | Machine vision, распознавание речи, NLP |
| **Database service** | **I7** — Ultra-high I/O | до 8 млн PPS, 40 Gbit/s intranet | Реляционные БД, NoSQL, Elasticsearch |

#### Какой размер выбрать: несколько маленьких или пара больших?
Пример: 2 больших сервера (по 50 пользователей) **vs** 4 маленьких (по 25)
| Критерий | Много маленьких серверов |
|---|---|
| **Blast radius** (радиус поражения) | **Меньше** — при отказе одного теряется меньшая доля |
| **Elasticity cost** | **Дешевле** добавлять мощность маленькими шагами |
| **Минус** | Больше ОС и EVS-дисков для управления (4 OS + 4 EVS vs 2 + 2) |

> Выбирайте спецификации **исходя из масштаба вашего сервиса**.

---

### 1.4 Инициализация ECS
###### Стр. 14–21

#### Этапы покупки ECS (4 шага)
| 1. Basic configuration | 2. Network configuration | 3. Advanced configuration | 4. Confirmation |
|---|---|---|---|
| Billing mode, **Region & AZ**, Instance type, **Boot image**, Disk | **VPC & subnet**, **Security group**, **EIP** & traffic | ECS name, **Server backup**, **Server group**, Advanced options (user data) | Проверка и оплата |

#### Способ 1: Image (IMS)
![Chapter 2-1796107949959](<../assets/Chapter-2-1796107949959.webp>)
**Image** — **шаблон среды ECS**:
- содержит **ограничения на тип ВМ**
- содержит **ОС**
- позволяет создавать **идентичные ECS**
- Huawei Cloud предлагает несколько типов образов

| Тип образа | Особенности |
|---|---|
| **Public images** | Тщательно протестированы; **ОС предустановлена**; Huawei **регулярно обновляет**; стабильная основа для кастомизации |
| **Private images** | Создаются **из вашего ECS**; **вы отвечаете за безопасность**; ECS при создании образа должен быть **остановлен**; можно ставить своё ПО |
| **Shared images** | **Private image**, которым поделились с другим аккаунтом; нужно **настроить права**; за безопасность отвечает **поставщик образа**; использовать только от **доверенного** источника |
| **Marketplace images** | Сторонние образы в **KooGallery**; протестированы; **цену определяет поставщик**; содержат **предустановленные приложения** |

#### Способ 2: Scripts (User data)
- **User data** — данные взаимодействия пользователя и сервера; в определённом формате = **скрипт**
- Форматы: **Bash, PowerShell, Batch** и др.
- Доступно, если **Login Mode = Key pair** или **Set password later** → вводится в **Advanced Options** (текст или файл)

| Свойство | Детали |
|---|---|
| **Execute once** | Выполняется **только при первом запуске** после покупки. **Изменение user data на запущенном сервере не действует** |
| **Size** | **Максимум 32 KB**. Большие скрипты хранить в **OBS**, скачивать и запускать оттуда |
| **Execution time** | Сервер **стартует до завершения** скрипта; **можно залогиниться** до окончания выполнения |

#### Image vs Script — сравнение
| | **Private images** | **Initialization scripts** |
|---|---|---|
| ✅ Плюсы | **Быстрый старт** (нужен только образ); простота | **Гибкость**, обновления почти в реальном времени (через OBS — сразу для новых серверов); **стабильно, контролируемо, изменения отслеживаемы** |
| ❌ Минусы | **Медленное обновление** образа; **платное хранение**; создание образа трудоёмко; нужно **управлять историей образов** | **Медленное выполнение** сложных скриптов; **высокие требования** к навыкам написания |

> [!IMPORTANT]
> **Принцип выбора — **комбинировать (Coordination)****
>
> - **Image** — для компонентов, которые **редко меняются**
> - **Script** — для **динамической** подстановки содержимого

---

### 1.5 Выбор хранилища (Storage)
###### Стр. 22–24

| Тип | Сервис | Особенность |
|---|---|---|
| **Disks (block)** | **EVS** | Стабильные, надёжные, быстрые диски |
| **Disks (block)** | **Local disk** | **Ultra-low latency** локального доступа |
| **File system** | **SFS** | Общий доступ по сети (NFS) |
| **Object storage** | **OBS** | Доступ через **API** |

#### ECS Local Disks
- ✅ **Ultra-low latency**, **super high IOPS**
- ✅ **Бесплатно** — входит в стоимость инстанса
- ⚠️ Только для **некоторых типов** инстансов (напр., **i3, d6**)
- ❌ **Низкая надёжность** данных — нет HA, данные теряются при остановке сервера
- **Сценарий:** неважные или **восстанавливаемые** данные — **swap**, **кэш**

#### ⭐ Сравнение EVS / Local Disk / SFS / OBS (частый вопрос)
| Параметр | **EVS** | **Local Disk** | **SFS** | **OBS** |
|---|---|---|---|---|
| Модель | Block storage (диск) | Block storage (диск) | File storage (сетевая ФС) | Object storage (API) |
| Надёжность | Несколько копий в **одной AZ**; **9 nines** (99.9999999%) | **Нет HA**, данные теряются при остановке | **10 nines** (99.99999999%) | Несколько копий в **нескольких AZ**; **12 nines** (99.9999999999%) |
| Шифрование | EVS encryption | **Шифрование в ОС** | SFS encryption | OBS encryption |
| Производительность | **Миллисекундная** задержка, высокая bandwidth | **Ultra-low latency** | **3–20 ms** | **~10 ms**, высокий параллелизм и throughput |
| Объём | До **32 TB** на диск, покупается заранее | Зависит от типа инстанса | Без лимита (зависит от типа) | **Без лимита**; до **48 TB на объект** |
| Стоимость | **Высокая**, только вместе с сервером | **Бесплатно** (в цене инстанса) | Разные типы ФС | **Низкая**, разные классы хранения |
| Доступ из Интернета | **Нет**, только подключён к серверу | **Нет** | **Нет** — монтируется к серверу по сетевому адресу | **Да** (при наличии прав) |
| Сценарии | Нагрузки на «традиционных» дисках | Swap, кэш | **Общие файлы**, медиа-обработка, контент-менеджмент | **Big data**, архивы, раздача данных в Интернет, большие объёмы |

> [!TIP]
> **Мнемоника надёжности**
>
> **EVS 9 → SFS 10 → OBS 12** девяток; Local disk — без гарантий.

---

### 1.6 DeH — Dedicated Host
###### Стр. 25–26

> [!IMPORTANT]
> **Определение**
>
> **DeH** — **физический сервер, полностью выделенный** под ваши сервисы. Обеспечивает производительность за счёт **изоляции вычислительных ресурсов**. На DeH вы запускаете **свои ECS** (single-tenant), а не делите хост с другими арендаторами (multi-tenant).

- Пользователь **видит использование ресурсов** на DeH и может **динамически распределять ВМ** по хосту

| Свойство | Описание |
|---|---|
| **Exclusive** | Хост только для ваших ECS → высокая и стабильная производительность |
| **Secure** | **Изоляция на уровне хоста** → проще выполнить **compliance** |
| **Flexible** | Масштабирование ECS на DeH по потребностям → выше утилизация |
| **Cost-effective** | **BYOL** — использование **существующих лицензий, привязанных к серверу** (per-socket/per-core) |

---

### 1.7 BMS — Bare Metal Server
###### Стр. 27–29

> [!IMPORTANT]
> **Определение**
>
> **BMS** — выделенный **физический сервер** в single-tenant среде. Сочетает **масштабируемость ECS** и **стабильность физического сервера**. **Нет накладных расходов на виртуализацию** (no virtualization overhead).

#### Функции BMS
| Функция | Детали |
|---|---|
| **Provisioning within 5 minutes** | Самообслуживание в несколько кликов; полный lifecycle: Create, Query, Start, Restart, Shutdown, Delete |
| **Communication with ECSs** | BMS связываются с ECS в **VPC**; **custom network** — высокоскоростная связь между BMS |
| **Shared EVS disks** | Благодаря технологии **SDI** к BMS можно подключать **общие EVS-диски** → кластеры с общим хранилищем, напр. **Oracle RAC** |

#### Сценарии применения BMS
| Сценарий | Примеры |
|---|---|
| **Core databases** | Enterprise dev/test, базы данных, типичный **Oracle** |
| **High-performance computing (HPC)** | Суперкомпьютерные центры, биофарма, генная инженерия |
| **High security** | Ценные бумаги, госфинансы, страхование |
| **Big data** | Массовое хранение, анализ больших данных |

#### ECS vs DeH vs BMS
| | **ECS** | **DeH** | **BMS** |
|---|---|---|---|
| Что это | ВМ | Физ. хост для **ваших ВМ** | Физ. сервер **без ВМ** |
| Tenancy | Multi-tenant | Single-tenant | Single-tenant |
| Виртуализация | Да | Да | **Нет** (нет overhead) |
| Ключевой плюс | Эластичность, цена | Изоляция + **BYOL** | **Макс. производительность**, безопасность |

---

## 2. Five Principles of Compute Solution Design
###### Стр. 31–37

**Базовая архитектура примера:** Internet → **EIP** → **VPC** в регионе → 2 AZ, в каждой: Subnet → Security group → **ECS + EVS**

### 2.1 Security
| Область | Меры |
|---|---|
| **Static data security** (данные в покое) | **EVS encryption**, **шифрование локальных дисков в ОС** |
| **Dynamic data security** (данные в передаче) | **HTTPS** |
| **Network security** | **VPC** контролирует сеть; открывать порты в localhost и firewall ОС; **HSS**, защита от **DDoS** |
| **Access control** | Password ❌ (не рекомендуется) · **Key pair ✅ (рекомендуется)** · Disable login |
| **Audit and tracking** | Сбор логов (**LTS**), управление логами в приложениях |
| **Event response** | Проектирование процесса **восстановления хоста** и учения |

### 2.2 Reliability
> ECS развёрнут **на одном узле** → нужно продумать надёжность решения.
- **ECS group anti-affinity** — ECS размещаются на **разных физических хостах**
- **Cross-AZ deployment** — ECS в разных AZ
- **ELB** — распределение трафика
- **Clustered and distributed deployment** серверов (подробнее в следующих главах)

### 2.3 Performance
- **Тип инстанса соответствует характеру компонента**
- **Monitoring — ключ** к отслеживанию производительности (**Cloud Eye**)
- **Задержка внутри AZ отличается от задержки между AZ**
- **EVS performance**: лимиты **IOPS и bandwidth** обычно **не достигаются одновременно**; чаще всего сервер **ждёт данные**

### 2.4 Cost — 6 факторов
| # | Фактор | Что делать |
|---|---|---|
| 1 | **Instance type** | Выбирать по характеру компонентов на сервере |
| 2 | **Instance scale** | Инстанс, максимально использующий ресурсы хоста |
| 3 | **Billing modes** | **Pay-per-use**, **yearly/monthly**, **spot pricing**. Оплата по трафику: **входящий бесплатен**; **исходящий по private network в тот же регион — бесплатен**. Балансировать трафик и compute |
| 4 | **Scalability** | Прогнозировать изменения трафика, настраивать **политики масштабирования** |
| 5 | **Smart consumption** | **Останавливать ECS**, когда не нужен. ⚠️ **EVS-диски и EIP продолжают тарифицироваться**, если не отключены/не освобождены — останавливается только оплата ECS |
| 6 | **Monitoring** | Постоянно отслеживать использование и оптимизировать |

### 2.5 O&M (Maintainability)
1. ECS O&M
2. **Патчи ОС**
3. Обновления прикладного ПО
4. Обновления самописных приложений
5. **Data backup и host backup**
6. Прочее обслуживание безопасности (см. Security)

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Which statements about using scripts to initialize a server are true?**
>
> A. Various types of scripts can be used, such as Bash and PowerShell.
> B. If the scripts are too big, you can store them in an OBS bucket and inject them as files that can be downloaded and run after a server is created.
> C. To update the scripts, you can modify the scripts on the started server.
> D. Before the execution is complete, you can log in to the server.
>
> <details><summary>Ответ</summary>
>
> **ABD**. C — неверно: user data выполняется **один раз** при первом запуске; изменение на запущенном сервере не действует.
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - **Compute-сервисы**: ECS, BMS, DeH (VM/physical) · CCE, CCI (container) · FunctionGraph (function) · IMS, AS (value-added)
> - **Flavor `c6.8xlarge.4`**: тип · поколение · размер (vCPU) · GiB RAM на vCPU
> - **s** general, **c** compute, **m** memory; **больше поколение → выгоднее**
> - Инстанс выбирают **по компоненту**, а не по отрасли
> - Много маленьких серверов → **меньше blast radius** и **дешевле масштабирование**
> - **4 типа образов**: Public, Private, Shared, Marketplace (KooGallery)
> - Private image: ECS **остановлен** при создании; безопасность — **на вас**
> - **User data**: Bash/PowerShell/Batch; **один раз**; **≤ 32 KB** (больше → OBS); логин возможен **до завершения**
> - **Image** — для редко меняющегося, **Script** — для динамики, **лучше комбинировать**
> - **Надёжность**: EVS **9** nines (1 AZ) · SFS **10** · OBS **12** (multi-AZ) · Local disk — нет HA
> - EVS до **32 TB**/диск; OBS до **48 TB**/объект; только **OBS** доступен из Интернета
> - **Local disk**: i3, d6; бесплатно; для swap/cache
> - **DeH**: Exclusive, Secure, Flexible, Cost-effective (**BYOL**)
> - **BMS**: нет виртуализации; **≤ 5 мин** выдача; **SDI** → shared EVS → **Oracle RAC**
> - **Security**: Key pair вместо пароля; EVS encryption; HTTPS; HSS; LTS
> - **Reliability**: **anti-affinity** server group + cross-AZ + ELB
> - **Cost**: входящий трафик бесплатен; остановленный ECS — **EVS и EIP продолжают тарифицироваться**

## Acronyms
**AZ** Availability Zone · **ECS** Elastic Cloud Server · **BMS** Bare Metal Server · **DeH** Dedicated Host · **BYOL** Bring Your Own License · **EVS** Elastic Volume Service · **OBS** Object Storage Service · **SFS** Scalable File Service · **EIP** Elastic IP · **DDoS** Distributed Denial-of-Service · **HSS** Host Security Service · **LTS** Log Tank Service · **VPC** Virtual Private Cloud · **IMS** Image Management Service · **CCE** Cloud Container Engine · **CCI** Cloud Container Instance · **SDI** Software-Defined Infrastructure (Huawei Qingtian card) · **PPS** Packets Per Second
