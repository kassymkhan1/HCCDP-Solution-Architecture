---
tags: [huawei, cloud, exam, chapter-10, scalability, auto-scaling, akf, cloud-eye, elb]
source: "10. Highly Scalable System Design.pdf"
---

# Chapter 10 — Highly Scalable System Design

> [!NOTE]
> **Источник**
>
> [10. Highly Scalable System Design.pdf](<../Presentations/10. Highly Scalable System Design.pdf>) (50 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Понимать, что такое **масштабируемая система** и зачем она нужна
> 2. Знать **AKF Scale Cube** (X / Y / Z) и **scale-up vs scale-out**
> 3. Знать **Auto Scaling**: группы, конфигурации, политики, удаление инстансов, защиту, bandwidth scaling
> 4. Оценивать масштабируемую архитектуру по **5 аспектам**
> 5. Разобрать пример **e-commerce (VMALL)**

## Содержание
1. [1. What Is a Scalable System?](#1-what-is-a-scalable-system) — стр. 5–19
2. [2. Scalable System Design and Implementation on Huawei Cloud](#2-scalable-system-design-and-implementation-on-huawei-cloud) — стр. 21–35
3. [3. Five Aspects of Scalable System Design](#3-five-aspects-of-scalable-system-design) — стр. 37–42
4. [4. Scalable System Design and Practices](#4-scalable-system-design-and-practices) — стр. 44–46
5. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. What Is a Scalable System?

### 1.1 Требования и зачем масштабируемость
###### [Стр. 5–9](<../Presentations/10. Highly Scalable System Design.pdf#page=5>)

> [!NOTE]
> **Customer requirements**
>
> Весь кластер работает и **ждёт пиков** — расточительно. Сколько серверов реально нужно? Можно ли **автоматически добавлять/удалять** серверы? Как быстро заменить **сбойный** сервер?

**⭐ Зачем масштабируемость (стр. 6):**
- **Подстройка ресурсов под спрос → снижение затрат**
- **Замена сбойных серверов новыми → высокая надёжность**

**Пример e-commerce (стр. 7):** поведение пользователей **периодично** (просмотр, избранное, корзина, покупка): минимум **4:00–5:00**, рост до **10:00**, сильный рост после **18:00**, **пик в 22:00**, затем спад.

**Акции типа 11.11 (стр. 8–9):**
- Немасштабируемая система: **> 70 % ресурсов простаивает** большую часть времени
- Фиксированные ресурсы **не адаптируются** к ошибкам в прогнозе
- Во время акций число запросов растёт **в сотни раз** → перегрузка серверов, исчерпание полосы, падение БД, **крах системы** или большая latency

### 1.2 ⭐ AKF Scale Cube
###### [Стр. 10–12](<../Presentations/10. Highly Scalable System Design.pdf#page=10>)

| Ось | Что означает | Когда применять | Аналогия (Ford) |
|---|---|---|---|
| **X — horizontal duplication** | **Клонирование** инстансов, равное распределение трафика | **Начальная стадия** продукта | Построить **ещё такие же** цеха, каждый делает машину целиком |
| **Y — function decoupling** | Разбиение на **микросервисы** по типу данных/транзакций, масштабирование отдельных сервисов (service-/resource-oriented) | Сложная логика, данные слабо связаны, **большие команды и код** | **Конвейер Генри Форда**: каждая линия — свой этап (двигатель, покраска, окна) |
| **Z — data partitioning** | **Партиционирование** сервисов и данных (напр. **по региону**, по запросам) | Крупные распределённые системы под нагрузкой, где X и Y уже не хватает | **Завод Ford в Китае** — изолированный, но полный |

**⭐ Две технологии X-axis scaling (стр. 12)**

| | **Load balancing** | **Data replication** |
|---|---|---|
| Суть | Распределение запросов по кластеру реплик; при сбое — на другие | Равное копирование данных → нет I/O-bottleneck и проблем доступности хранилища |
| Технологии | Reverse proxy, **DNS polling**, **consistent hashing**, dynamic LB (по CPU, I/O) | **Primary/secondary** (read/write isolation), **dual-active**; sync / async |
| Сложность | Реплики **ничего не разделяют** → должны быть **stateless** | Хранилище **stateful** → **консистентность данных** (алгоритмы вроде **Paxos**) |

### 1.3 ⭐ Scale-up vs Scale-out
###### [Стр. 13](<../Presentations/10. Highly Scalable System Design.pdf#page=13>)

| | **Scale-up** (vertical) | **Scale-out** (horizontal) |
|---|---|---|
| Как | Добавить **CPU, память**, улучшить диски (**SAS → SSD**) | Добавить **узлы** (узел держит 1000 TPS → добавить ещё) |

### 1.4 Отказоустойчивость и доступность
###### [Стр. 15–16](<../Presentations/10. Highly Scalable System Design.pdf#page=15>)

- **Fault tolerance**: Auto Scaling следит за серверами и **заменяет неисправные** новыми → производительность стабильна
- **Availability (cross-AZ)**: если AZ недоступна — трафик туда **перестаёт идти**, новые серверы создаются в **здоровой AZ**. После восстановления AZ можно **вручную удалить** добавленные серверы → система **перебалансирует** серверы между AZ

### 1.5 Факторы масштабируемости
###### [Стр. 17–19](<../Presentations/10. Highly Scalable System Design.pdf#page=17>)

**1. Robust network architecture (стр. 17)**
- Cloud access: **ELB, EIP, NAT Gateway, IPv4/IPv6, DNS**
- Cloud network: **VPC, VPCEP**, **Cloud Connect**
- Hybrid cloud: **VPN, Direct Connect** к IDC

**2. Appropriate application architecture (стр. 18–19)**
- Варианты: **monolithic, SOA, microservice**; проектировать **по слоям**
- Пример: 3-уровневый монолит в акцию — нагрузка растёт на **UI**, а бизнес-логика и доступ к данным в норме → **расширять только UI-слой**
- **Модульность**: high cohesion, **low coupling**, high reusability; изменения затрагивают мало модулей → меньше риска
- Технические средства:
  - **Event-driven architecture** — **message queues**, producers и consumers разделены → **низкая связанность**
  - **Distributed services** — бизнес разбит на сервисы в distributed service framework → **низкая сложность изменений**, независимое масштабирование

---

## 2. Scalable System Design and Implementation on Huawei Cloud

### 2.1 Ключевые элементы
###### [Стр. 21–23](<../Presentations/10. Highly Scalable System Design.pdf#page=21>)

> [!IMPORTANT]
> **Два шага к масштабируемости**
>
> 1. **Perceivable** — знать, **когда** добавлять/убирать ресурсы → **Cloud Eye**
> 2. **Scalable** — **сразу** масштабировать → **Auto Scaling**

### 2.2 Auto Scaling — обзор
###### [Стр. 24–27](<../Presentations/10. Highly Scalable System Design.pdf#page=24>)

**Возможности (стр. 24):**
- **Запускает и останавливает ECS**; ECS группы могут быть в **нескольких AZ**
- Разные условия и **политики**
- **Обнаруживает и заменяет** нездоровые ECS
- Работает с **ELB** — трафик на здоровые ECS

**⭐ Типы масштабирования (стр. 25)**

| | **Dynamic scaling** | **Scheduled scaling** |
|---|---|---|
| Основа | Производительность и нагрузка | **Предсказуемые** изменения нагрузки |
| Характер | Real-time мониторинг, автоматически, **reactive** | Регулярные изменения, по расписанию, **proactive** |

**Архитектура (стр. 26) ⭐**
- AS добавляет/удаляет **ECS** или меняет **bandwidth** (EIP), когда **Cloud Eye** генерирует аларм (напр. CPU)
- **Политики:**
  - **Alarm-based** — при достижении порогов **CPU, memory, disk usage**
  - **Scheduled** — в **конкретное время**
  - **Periodic** — с интервалом, в определённое время или в диапазоне времени
- **Scaling control** проверяет политики и запускает действия

**Масштабируемый сайт (стр. 27):** объекты — **ECS и EIP bandwidth**; alarm-based (CPU, память, сеть) для **колеблющегося** трафика; scheduled/periodic для **предсказуемого**; гибкое управление: **lifecycle hooks, instance protection, standby instances**.

### 2.3 ⭐ Базовые понятия Auto Scaling
###### [Стр. 28](<../Presentations/10. Highly Scalable System Design.pdf#page=28>)

| Понятие | Содержит |
|---|---|
| **Scaling group** | Region, scaling configuration, **число инстансов** (min/expected/max), **instance removal policy**, **health check** |
| **Scaling configuration** | Region, **шаблон** (новый или на основе существующего ECS) |
| **Scaling policy** | Тип (**alarm / scheduled / periodic**), условия, действия |
| **Scaling action** | Действие AS по политике |
| **Cooldown period** | **Интервал** выполнения alarm-based политик (защита от «дёрганья») |
| **Bandwidth scaling** | Масштабирование **EIP bandwidth** по политикам |

### 2.4 ⭐ Меры предосторожности
###### [Стр. 29–30](<../Presentations/10. Highly Scalable System Design.pdf#page=29>)

- **Proper scaling configuration**: **образ + скрипт инициализации** = инстанс работает сразу после старта
- **Proper health check**: **ELB health check > ECS health check > без проверок** (предпочтительность)
- **Proper scaling limits**: **Maximum** — держит в бюджете; **Expected** — желаемое число; **Minimum** — нижняя граница

**Scaling configuration (стр. 30):**
- **Create new template** — при особых требованиях указать нужные спецификации
- **Use existing ECS** — скопировать **vCPU, память, образ, диск, тип** существующего ECS

### 2.5 ⭐ Удаление и защита инстансов
###### [Стр. 32–33](<../Presentations/10. Highly Scalable System Design.pdf#page=32>)

**Порядок удаления:**
1. **AZ balancing**: сначала инстансы **не из AZ группы**, затем из AZ, где инстансов **больше**, чем в других
2. **Instance removal policy** — одна из четырёх:
   - **Oldest instance**
   - **Newest instance**
   - **Oldest instance created from oldest AS configuration**
   - **Newest instance created from oldest AS configuration**
3. **Manually added instances** удаляются **только после** удаления всех инстансов, добавленных AS; **FIFO**; ручные инстансы — **removal, but not deletion** (выводятся из группы, но не удаляются)

> [!WARNING]
> **Instance protection (стр. 33)**
>
> Защищает выбранные инстансы от **авто-удаления** при scale-in. **Не защищает** инстансы, **не прошедшие health check**, и **удалённые вручную**.

### 2.6 Bandwidth scaling policy
###### [Стр. 34](<../Presentations/10. Highly Scalable System Design.pdf#page=34>)
- Базовая информация: имя, тип ресурса, тип политики, условия
- Типы: **Alarm, Scheduled, Periodic**
- Метрики: **inbound/outbound bandwidth**, **inbound/outbound traffic**, **outbound bandwidth usage**

### 2.7 Ограничения Auto Scaling
###### [Стр. 35](<../Presentations/10. Highly Scalable System Design.pdf#page=35>)
- У AS есть **«наклон» (slope)** — ресурсы догоняют нагрузку с задержкой
- В **экстремальных** случаях помогает **ручное масштабирование**
- **Тюнинг** настроек AS → идеальная масштабируемость

---

## 3. Five Aspects of Scalable System Design

### 3.1 Типовая архитектура (стр. 37)
###### [Стр. 37](<../Presentations/10. Highly Scalable System Design.pdf#page=37>)
Регион (напр. **cn-east-3**), **2 AZ**, VPC с подсетями: **external access** (NAT Gateway, ELB) → **front-end** (web-серверы + **AS**) → **application** (app-серверы + **AS**, ELB) → **data** (primary/standby DB, **cache**). Снаружи: **DNS, CDN, OBS**, **VPC Endpoint**.

### 3.2 Пять аспектов
###### [Стр. 38–42](<../Presentations/10. Highly Scalable System Design.pdf#page=38>)

| Аспект | Ключевые моменты |
|---|---|
| **Security** (стр. 38) | Управление ресурсами — **от статического к динамическому** (объекты могут исчезнуть) · **Security group — «вторая идентичность»** приложения · **Не логиниться** на узлы для управления · **Access logs** — порой единственный способ отследить изменения · **Situational awareness** — понимать норму, быстро видеть аномалии |
| **Reliability** (стр. 39) | **Cross-AZ** при необходимости · правильный **health check** (быстро находить нездоровые узлы) · правильные политики scale-out/in: **чувствительный мониторинг**, **увеличенные квоты** (ECS, EVS, EIP) |
| **Performance** (стр. 40) | **Мониторинг** · настройки масштабирования под требования · **не всё масштабируется** — нужна хорошая архитектура |
| **Cost-effectiveness** (стр. 41) | Разумный **максимум** инстансов · Cloud Eye для нездоровых · **не раздувают ли затраты DDoS-атаки** · следить за **лишними добавлениями/удалениями** · выбирать **правильные типы** (большие vs маленькие flavor) |
| **Maintainability** (стр. 42) | **Автоматизировать** обслуживание узлов · узлы **stateless** · обновлять узлы через **AS** · отрабатывать **recovery plan** |

---

## 4. Scalable System Design and Practices
###### [Стр. 44–46](<../Presentations/10. Highly Scalable System Design.pdf#page=44>)

**E-commerce сценарии (стр. 44):** front-end (PC, WAP, apps, booking, flash sale) → middle-end (**OMS**, PMS, user center, promotion, inventory; RPC framework, message bus, monitoring, config center) → back-end (**OFS, WMS**, invoicing, settlement, ERP) + third-party (payment, credit, logistics).

**⭐ Core scalability requirements (стр. 45):**
- **Огромное число одновременных сессий**
- **Простаивающие ресурсы** после акций
- **Атаки и скальперы**

> [!NOTE]
> **Highly scalable e-commerce architecture (стр. 46)**
>
> - **Dual-AZ** — высокая доступность и надёжность
> - **ELB + Auto Scaling** — быстрый ответ на внезапные и прогнозируемые всплески
> - **Горизонтальное и вертикальное** масштабирование узлов **GaussDB**
> - GaussDB — **P999 latency < 10 ms**
> - Результаты: **2,4 млн** одновременных пользователей · **1625** отражённых атак · пики **457 %**

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Which of the following are key services in elastic system design on Huawei Cloud?**
>
> A. Auto Scaling
> B. ELB
> C. Cloud Eye
> D. CDN
>
> <details><summary>Ответ</summary>
>
> **ABC**. Cloud Eye — **perceivable** (когда), Auto Scaling — **scalable** (масштабировать), ELB — распределение на здоровые ECS. CDN ускоряет контент, но не является ключевым элементом эластичности.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Splitting a monolith into microservices and scaling specific microservices corresponds to which AKF axis?**
>
> A. X  B. Y  C. Z  D. None
>
> <details><summary>Ответ</summary>
>
> **B — Y-axis** (function decoupling). X — клонирование, Z — партиционирование данных (напр. по региону).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Replacing a SAS disk with an SSD and adding memory is an example of:**
>
> A. Scale-out  B. Scale-up  C. Z-axis scaling  D. Data replication
>
> <details><summary>Ответ</summary>
>
> **B — Scale-up** (vertical).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) A website has predictable traffic peaks every evening at 22:00. Which AS policy is most suitable?**
>
> A. Alarm-based  B. Scheduled / Periodic  C. Manual only  D. Bandwidth only
>
> <details><summary>Ответ</summary>
>
> **B** — proactive scaling для предсказуемой нагрузки.
>
> </details>

> [!IMPORTANT]
> **(True/False) Instance protection prevents an instance from being removed even if it fails a health check.**
>
>
> <details><summary>Ответ</summary>
>
> **False** — защита **не действует** на инстансы, не прошедшие health check, и удалённые вручную.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which health check is preferred for an AS group?**
>
> A. No health check  B. ECS health check  C. ELB health check  D. DNS health check
>
> <details><summary>Ответ</summary>
>
> **C — ELB health check** (> ECS > none).
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which are AS instance removal policies?**
>
> A. Oldest instance  B. Newest instance  C. Oldest instance created from oldest AS configuration  D. Instance with highest CPU
>
> <details><summary>Ответ</summary>
>
> **ABC** (+ **Newest instance created from oldest AS configuration**).
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - Зачем масштабируемость: **меньше затрат** + **замена сбойных серверов**; немасштабируемый e-commerce тратит **> 70 %** впустую; в акции нагрузка ×**сотни**
> - **AKF Scale Cube**: **X** — клонирование (старт продукта) · **Y** — функциональная декомпозиция/микросервисы (сложная логика, большие команды) · **Z** — партиционирование данных (регион, большие системы)
> - X-axis: **load balancing** (stateless реплики; reverse proxy, DNS polling, consistent hashing) и **data replication** (primary/secondary, dual-active; консистентность — **Paxos**)
> - **Scale-up** = мощнее узел (CPU, RAM, SSD) · **Scale-out** = больше узлов
> - Сбой AZ → AS создаёт серверы в здоровой AZ; после восстановления — ручное удаление, ребалансировка
> - Факторы: **сетевая архитектура** (ELB, EIP, NAT, VPCEP, Cloud Connect, VPN, DC) + **архитектура приложения** (monolith/SOA/microservices, **event-driven**, distributed services)
> - Шаги: **Perceivable (Cloud Eye)** → **Scalable (Auto Scaling)**
> - **AS**: ECS + **EIP bandwidth**; multi-AZ; заменяет нездоровые; работает с **ELB**
> - Политики: **alarm-based** (CPU/memory/disk, **reactive**) · **scheduled** (в момент времени) · **periodic** (интервал/диапазон) — scheduled/periodic = **proactive**
> - Понятия: **scaling group** (min/expected/max, removal policy, health check) · **configuration** (новый шаблон или **из существующего ECS**) · **policy** · **action** · **cooldown** · **bandwidth scaling**
> - Предосторожности: **образ + init-скрипт**; health check **ELB > ECS > нет**; **max** = бюджет, **min** = нижняя граница
> - Удаление: **AZ balancing** → **removal policy** (oldest / newest / oldest-from-oldest-config / newest-from-oldest-config) → ручные инстансы последними, **выводятся, но не удаляются**
> - **Instance protection** не спасает от **failed health check** и ручного удаления
> - Bandwidth policy: метрики inbound/outbound bandwidth и traffic, **outbound bandwidth usage**
> - AS имеет **slope** — в экстремальных случаях **ручное** масштабирование
> - 5 аспектов: security (SG — вторая идентичность, **без логинов**, логи) · reliability (cross-AZ, health check, **квоты**) · performance (не всё масштабируется) · cost (max инстансов, **DDoS-затраты**, правильные flavor) · maintainability (**stateless**, автоматизация, учения)
> - E-commerce: **dual-AZ + ELB + AS + GaussDB** (P999 < 10 ms); 2,4 млн пользователей

## Acronyms
**AS** Auto Scaling · **AKF** Abbott, Keeven, Fisher (Scale Cube) · **ELB** Elastic Load Balance · **ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **EIP** Elastic IP · **NAT** Network Address Translation · **VPC** Virtual Private Cloud · **VPCEP** VPC Endpoint · **VPN** Virtual Private Network · **IDC** Internet Data Center · **CDN** Content Delivery Network · **OBS** Object Storage Service · **SMN** Simple Message Notification · **LTS** Log Tank Service · **SOA** Service-Oriented Architecture · **SAS** Serial Attached SCSI · **SSD** Solid State Drive · **TPS** Transactions Per Second · **FIFO** First In, First Out · **OMS** Order Management System · **PMS** Product Management System · **OFS** Order Fulfillment System · **WMS** Warehouse Management System · **ERP** Enterprise Resource Planning · **RPC** Remote Procedure Call · **P999** 99.9th percentile latency
