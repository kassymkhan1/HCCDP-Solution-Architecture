---
tags: [huawei, cloud, exam, chapter-9, distributed, elb, dns, dms, kafka, rabbitmq, rocketmq, loose-coupling]
source: "9. Distributed Architecture Design.pdf"
---

# Chapter 9 — Distributed Architecture Design

> [!NOTE]
> **Источник**
>
> [9. Distributed Architecture Design.pdf](<../Presentations/9. Distributed Architecture Design.pdf>) (37 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Понимать, зачем нужна **распределённая** и **слабосвязанная (loosely coupled)** архитектура
> 2. Знать сервисы Huawei Cloud для неё: **ELB, DNS, DMS** (Kafka / RabbitMQ / RocketMQ), EIP, SMN
> 3. Применять **5 принципов** проектирования к распределённой архитектуре

## Содержание
1. [1. Distributed Architecture Design](#1-distributed-architecture-design) — стр. 5–10
2. [2. Huawei Cloud Distributed Architecture Design and Implementation](#2-huawei-cloud-distributed-architecture-design-and-implementation) — стр. 12–26
   - [2.1 ELB — Elastic Load Balance](#21-elb--elastic-load-balance)
   - [2.2 DNS](#22-dns)
   - [2.3 DMS — Distributed Message Service](#23-dms--distributed-message-service)
3. [3. Five Principles of Solution Design](#3-five-principles-of-solution-design) — стр. 28–33
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Distributed Architecture Design

### 1.1 Требования клиентов
###### [Стр. 5](<../Presentations/9. Distributed Architecture Design.pdf#page=5>)

> [!NOTE]
> **Customer feedback**
>
> При росте трафика **одного сервера недостаточно** → нужна распределённая архитектура, где ресурсы работают **вместе**, а **зависимости между компонентами снижены**: изменения в одном компоненте **не влияют** на другие.

### 1.2 Преимущества и модели
###### [Стр. 6–7](<../Presentations/9. Distributed Architecture Design.pdf#page=6>)

**⭐ Benefits of distributed deployment:**
- **Better fault recovery** при ошибках
- **Massive resource pool** → массовая производительность
- **Robust load balancing** → стабильная производительность

**Common distributed models:**
- **Request distribution** (распределение запросов)
- **Task polling** (опрос задач / очереди)
- **Synchronous communication and coordination**

### 1.3 ⭐ Зачем слабая связанность (loose coupling)
###### [Стр. 8–10](<../Presentations/9. Distributed Architecture Design.pdf#page=8>)

> [!WARNING]
> **Distributed ≠ loosely coupled**
>
> Если **каждый frontend** подключён **ко всем backend**, и наоборот — это распределённая, но **сильно связанная** модель: все серверы зависят друг от друга.

**Примеры слабосвязанных моделей:**

| Модель | Как работает |
|---|---|
| **EIP** (стр. 9) | EIP **скрывает приватный IP** бэкенда; запросы не привязаны к конкретному серверу; при сбое/обновлении — **перепривязать EIP** к другому серверу (сервер из **IMS**-образа) |
| **SMN pub/sub** (стр. 10) | **Publisher** публикует **topic**, **subscriber** подписывается и получает уведомление (email, SMS, вызов функции); **издатели и подписчики не знают друг о друге** |

---

## 2. Huawei Cloud Distributed Architecture Design and Implementation

### 2.1 ELB — Elastic Load Balance
###### [Стр. 12–18](<../Presentations/9. Distributed Architecture Design.pdf#page=12>)

> [!IMPORTANT]
> **Определение**
>
> **ELB** автоматически распределяет входящий трафик по **нескольким backend-серверам** согласно **listening rules**. Расширяет возможности приложения и повышает доступность, **устраняя SPOF**.

**Security considerations (стр. 13)**
- **Whitelist / blacklist** для контроля доступа к **listener**
- **Redirect HTTP → HTTPS** listener
- **Mutual authentication**: server + client certificate; **SNI** при добавлении HTTPS listener
- **EIP** на load balancer → **приватные IP бэкендов не видны** из Интернета

**Принципы работы (стр. 14) ⭐**
- Load balancer работает **across AZs**; бэкенды тоже можно разносить по AZ
- **Sticky session** можно включить, **но это не решает проблему** → нужны **stateless-серверы**

**⭐ Health check (стр. 15–16)**
- Цель: **не отправлять запросы на неисправные** бэкенды
- Как проверяет:
  - **TCP** — подключение к порту бэкенда (соединение установлено = OK)
  - **HTTP** — запрос к странице (обычно корень) → ожидается **2xx**
- Рекомендация: **выделенная страница** для health check
- Параметры: **timeout**, **interval**, check path; **200 → healthy**, другие коды / timeout → unhealthy
- После **максимального числа подряд неудачных** проверок сервер объявляется **unhealthy**; результаты в **кеше с timestamp**, постоянно обновляются

**⭐ Алгоритмы балансировки (стр. 17)**

| Алгоритм | Как работает |
|---|---|
| **Weighted round robin** | По кругу **с учётом весов** серверов |
| **Weighted least connections** | Новые запросы — серверу с **наименьшим числом соединений** относительно веса (пример: 50 vs 100 соединений при весе 100 → идёт на первый) |
| **Source IP hash** | Хеш IP клиента → **один клиент всегда на одном сервере** |
| **Connection ID** | По ID соединения (QUIC) |

**Сценарии (стр. 18)**

| Сценарий | Суть |
|---|---|
| **Heavy-traffic applications** | Веб-порталы, app store — равномерное распределение |
| **Zero SPOFs** | Health check → трафик только на здоровые серверы |
| **Cross-AZ load balancing** | Сбой AZ → трафик в **другие AZ** |

> [!TIP]
> **⭐ Ограничение ELB**
>
> ELB распределяет трафик **в пределах одного региона**. Для балансировки **между регионами** → **DNS** (стр. 19).

---

### 2.2 DNS
###### [Стр. 20–22](<../Presentations/9. Distributed Architecture Design.pdf#page=20>)

**Возможности DNS (стр. 20):**
- Регистрация доменов и **public DNS resolution**
- **Private resolution внутри VPC**
- **Десятки миллионов** одновременных соединений
- Несколько **политик разрешения**

**⭐ Политики разрешения (стр. 21)**

| Политика | Как работает | Выгода |
|---|---|---|
| **Geographic routing** | По **региону пользователя** (China North → 4.5.6.7, Brazil → 5.6.7.8, UK → 6.7.8.9) | **Nearby access**, ниже latency |
| **Weighted routing** | По **весам** записей (2 : 4 : 5) | **Hybrid deployment**, точное распределение |
| **ISP-based routing** | По **оператору** (Carrier A/B/C) | Лучше UX, ниже latency |

**Geographic routing (стр. 22):** пользователи идут к **ближайшей** точке доступа; возможен **DR-дизайн** — переключение сайтов через DNS.

---

### 2.3 DMS — Distributed Message Service
###### [Стр. 23–26](<../Presentations/9. Distributed Architecture Design.pdf#page=23>)

**DMS (стр. 23):** высокая пропускная способность и доступность · быстрое развёртывание, **open-source совместимость с Kafka, RocketMQ, RabbitMQ** · **десятки миллионов TPS** · **24/7 O&M**, мониторинг, автообнаружение сбоев

**⭐ Ветки DMS (стр. 24–26)**

| | **DMS for Kafka** | **DMS for RabbitMQ** | **DMS for RocketMQ** |
|---|---|---|---|
| Сценарии | **Real-time data transmission, stream processing**, decoupling, traffic balancing | **Flash sales**, flow control, decoupling | Бизнес-сообщения с порядком и транзакциями |
| Особенности | Fully managed, high reliability, concurrency, scalability | **Broadcast**, transactional messages, **routing**, **dead letter queues**, **priority queues** | **Ordered delivery**, **delayed delivery**, **retry**, transactional, dead letter, session messages |
| QPS (один узел) | **10⁶** — самый быстрый | **10⁵** | **10⁵** (выше RabbitMQ, ниже Kafka) |
| Надёжность | Multiple replicas | Multiple replicas | **3 реплики, протокол Raft** — **наиболее консистентный** |

> [!TIP]
> **Как запомнить**
>
> **Kafka** — «скорость» (потоки, логи, big data). **RabbitMQ** — «гибкая маршрутизация» (priority, broadcast). **RocketMQ** — «порядок и консистентность» (ordered, delay, Raft).

---

## 3. Five Principles of Solution Design
###### [Стр. 28–33](<../Presentations/9. Distributed Architecture Design.pdf#page=28>)

> [!IMPORTANT]
> **5 принципов**
>
> **Security · Reliability · Performance · Cost-effectiveness · Maintainability**

### 3.1 Security (стр. 29)

| Аспект | Рекомендация |
|---|---|
| **Auditing and logging** | Access logs хранить в **OBS** |
| **Node management** | Много узлов = сложность управления → **как можно меньше** узлов/режимов |
| **Data security** | Кроме безопасности — **консистентность данных** в распределённой системе |
| **Incident response** | **Учения** по сбоям узлов |
| **Network resilience** | **VPC** для сетевой безопасности; открыты **только нужные порты** |
| **Access control / DMS** | DMS держит **сотни миллионов** сообщений → пиковый трафик **в 10+ раз** выше обычного |

### 3.2 Reliability (стр. 30)
- ⭐ **У DNS нет health check** → использовать **website monitoring в Cloud Eye** для автопереключения (подробнее — в главе про DR)
- Распределённость повышает надёжность, **но** всё равно проверяйте **SPOF**
- **Stateful-серверы снижают** надёжность

### 3.3 Performance (стр. 31)
- **Мониторинг** — ключ к отслеживанию производительности
- Балансировка **между регионами** сложна и может **ухудшить UX**
- Сначала улучшать производительность **отдельного сервиса**
- В распределённой архитектуре **нет ограничения ёмкости**
- Распределённая координация может **снижать** возможности → **не использовать сложную координацию** в слабосвязанной архитектуре
- **Минимум блокировок**, особенно **pessimistic locks**; **не превращать параллельную систему в последовательную**
- Для распределённых очередей — **sharding**

### 3.4 Cost-effectiveness (стр. 32)
- Больше узлов **≠ дороже** — важно, **работает ли** узел
- **Удалять неиспользуемые load balancers**
- Учитывать **стоимость очередей**

### 3.5 Maintainability (стр. 33)
- С ростом числа узлов нужна **автоматизация** → меньше нагрузки и ошибок
- **Мониторинг здоровья**
- **Отрабатывать план восстановления**

---

## Quiz
> [!IMPORTANT]
> **(Single-choice) ELB distributes incoming traffic across backend servers based on the listening rules you specify. Which of the following load balancing algorithms is used to distribute requests to different backend servers based on their weights?**
>
> A. Weighted round robin
> B. Weighted least connections
> C. Source IP hash
> D. Connection ID
>
> <details><summary>Ответ</summary>
>
> **A — Weighted round robin**. Weighted least connections учитывает ещё и **число текущих соединений**; source IP hash — привязку клиента к серверу.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) A company needs load balancing across regions. What should be used?**
>
> A. ELB  B. DNS (geographic/weighted routing)  C. NAT Gateway  D. VPC Peering
>
> <details><summary>Ответ</summary>
>
> **B — DNS**. ELB работает только **внутри региона**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which DMS engine provides the highest single-node QPS?**
>
> A. RabbitMQ  B. RocketMQ  C. Kafka  D. All equal
>
> <details><summary>Ответ</summary>
>
> **C — Kafka (10⁶ QPS)**. RocketMQ и RabbitMQ — 10⁵.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which DMS engine uses three replicas and the Raft protocol for the strongest consistency?**
>
> A. Kafka  B. RabbitMQ  C. RocketMQ  D. Redis
>
> <details><summary>Ответ</summary>
>
> **C — RocketMQ**.
>
> </details>

> [!IMPORTANT]
> **(True/False) Enabling sticky sessions on ELB fully solves the problem of stateful backend servers.**
>
>
> <details><summary>Ответ</summary>
>
> **False** — нужны **stateless**-серверы.
>
> </details>

> [!IMPORTANT]
> **(True/False) DNS provides health checks and automatically removes unhealthy endpoints.**
>
>
> <details><summary>Ответ</summary>
>
> **False** — у DNS **нет health check**; для автопереключения — **Cloud Eye website monitoring**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) In the SMN pub/sub model, which statement is correct?**
>
> A. Publishers must know all subscribers
> B. Subscribers poll publishers directly
> C. Publishers and subscribers do not know each other
> D. Only email notifications are supported
>
> <details><summary>Ответ</summary>
>
> **C**. Уведомления: email, SMS, вызов функции.
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - Distributed: **fault recovery**, **massive resource pool**, **load balancing**; модели — **request distribution, task polling, synchronous coordination**
> - «Все со всеми» = distributed, но **tightly coupled**; loose coupling: **EIP** (скрывает private IP, переносится на другой сервер), **SMN pub/sub** (publisher и subscriber **не знают друг друга**)
> - **ELB**: устраняет **SPOF**; whitelist/blacklist на listener; **HTTP → HTTPS redirect**; **mutual auth** + **SNI**; EIP скрывает бэкенды; **cross-AZ**; **sticky session не решает** → **stateless**
> - **Health check**: **TCP** (порт) или **HTTP** (**2xx**, выделенная страница); timeout, interval, N неудач подряд → unhealthy
> - Алгоритмы: **weighted round robin** (по весам) · **weighted least connections** · **source IP hash** · **connection ID**
> - Сценарии ELB: heavy traffic, **zero SPOF**, **cross-AZ**; ELB — **только внутри региона**
> - **DNS**: public + **private (VPC)** resolution; политики **geographic / weighted / ISP-based**; cross-region и **DR**-переключение; **нет health check** → **Cloud Eye website monitoring**
> - **DMS**: Kafka / RabbitMQ / RocketMQ, open-source совместимость, десятки млн TPS
>   - **Kafka** — **10⁶ QPS**, streaming, real-time
>   - **RabbitMQ** — **10⁵**, flash sales, **priority / dead letter queues**, routing, broadcast
>   - **RocketMQ** — **10⁵** (> RabbitMQ), **ordered, delayed, retry**, **3 реплики + Raft**
> - 5 принципов: **Security, Reliability, Performance, Cost-effectiveness, Maintainability**
> - Security: логи в **OBS**, меньше узлов, **консистентность**, учения, **VPC + минимум портов**; DMS — пики **10×**
> - Performance: мониторинг, **минимум (pessimistic) locks**, не делать параллельное последовательным, **sharding очередей**
> - Cost: важно, **работает ли** узел; удалять ненужные LB; цена очередей
> - Maintainability: **автоматизация**, мониторинг здоровья, учения по восстановлению

## Acronyms
**ELB** Elastic Load Balance · **EIP** Elastic IP · **DNS** Domain Name Service · **DMS** Distributed Message Service · **SMN** Simple Message Notification · **IMS** Image Management Service · **ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **VPC** Virtual Private Cloud · **OBS** Object Storage Service · **AZ** Availability Zone · **SPOF** Single Point of Failure · **SNI** Server Name Indication · **ISP** Internet Service Provider · **QPS** Queries Per Second · **TPS** Transactions Per Second · **MQ** Message Queue · **DR** Disaster Recovery
