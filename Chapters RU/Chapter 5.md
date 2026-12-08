---
tags: [huawei, cloud, exam, chapter-5, network, vpc, vpn, direct-connect, nat, eip, dns]
source: "5. Cloud Network Solution Design.pdf"
---

# Chapter 5 — Cloud Network Solution Design

> [!NOTE]
> **Источник**
>
> [5. Cloud Network Solution Design.pdf](<../Presentations/5. Cloud Network Solution Design.pdf>) (73 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Знать сетевые сервисы Huawei Cloud
> 2. Понимать функции, архитектуру и сценарии **VPC, Security Group, Network ACL, EIP, NAT Gateway, Enterprise Router**
> 3. Выбирать нужный сетевой сервис под **5 сценариев связности** (см. таблицу ниже)
> 4. Применять **5 принципов** проектирования к сети (см. [Chapter 1](<Chapter 1.md#42--пять-принципов-проектирования-five-principles>))

## Содержание
1. [1. Huawei Cloud Network Service Overview](#1-huawei-cloud-network-service-overview) — стр. 5–6
2. [2. Cloud Network Solution Design](#2-cloud-network-solution-design) — стр. 8–57
   - [2.1 VPC — что это и сколько их нужно](#21-vpc--что-это-и-сколько-их-нужно)
   - [2.2 Выбор CIDR VPC](#22-выбор-cidr-vpc)
   - [2.3 Подсети и таблицы маршрутов](#23-подсети-и-таблицы-маршрутов)
   - [2.4 Cloud ↔ On-premises: VPN](#24-cloud--on-premises-vpn)
   - [2.5 Cloud ↔ On-premises: Direct Connect](#25-cloud--on-premises-direct-connect)
   - [2.6 VPC ↔ VPC в одном регионе: VPC Peering](#26-vpc--vpc-в-одном-регионе-vpc-peering)
   - [2.7 Enterprise Router](#27-enterprise-router)
   - [2.8 VPC Endpoint (VPCEP)](#28-vpc-endpoint-vpcep)
   - [2.9 Между регионами: Cloud Connect](#29-между-регионами-cloud-connect)
   - [2.10 Cloud ↔ Internet: EIP](#210-cloud--internet-eip)
   - [2.11 NAT Gateway (SNAT / DNAT)](#211-nat-gateway-snat--dnat)
   - [2.12 Elastic Network Interface и Virtual IP](#212-elastic-network-interface-и-virtual-ip)
   - [2.13 DNS — Domain Name Service](#213-dns--domain-name-service)
3. [3. Five Principles of Network Architecture](#3-five-principles-of-network-architecture) — стр. 59–65
4. [4. Design Cases and Practices](#4-design-cases-and-practices) — стр. 67
5. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Huawei Cloud Network Service Overview
###### [Стр. 5–6](<../Presentations/5. Cloud Network Solution Design.pdf#page=5>)

Сетевые сервисы делятся на **3 группы**:

| Группа | Сервисы | Назначение |
|---|---|---|
| **Cloud access network** (доступ из Интернета) | **ELB, EIP, NAT Gateway**, IPv4/IPv6 | Связь облака с **Интернетом** |
| **Cloud network** (сеть внутри облака) | **VPC, DNS, VPCEP** (+ Security Group, Network ACL, Peering) | Изолированная сеть ресурсов в облаке |
| **Hybrid cloud network** (гибрид) | **VPN, Direct Connect, Cloud Connect** | Связь с **on-premises ЦОД** и между регионами |

Общая топология (стр. 6): в **регионе** несколько **VPC**; внутри VPC — **подсети** (subnet), на подсеть вешается **Network ACL**, на ECS — **Security group**. VPC соединяются через **Peering**, с ЦОД — через **VPN / Direct Connect**, между регионами — **Cloud Connect**, в Интернет — **EIP / SNAT / ELB**, к сервисам — **VPC Endpoint**.

> [!IMPORTANT]
> **⭐ 5 сценариев связности → какой сервис выбрать**
>
> | Сценарий | Сервисы |
> |---|---|
> | **Внутри одной VPC** в одном регионе | **VPC и Subnet** (маршруты, Security group, Network ACL) |
> | **Между VPC в одном регионе** | **VPC Peering, Enterprise Router, VPC Endpoint** |
> | **Облако ↔ on-premises** | **Direct Connect, VPN** |
> | **Между регионами** | **Cloud Connect** (также VPN, Enterprise Router + Cloud Connect) |
> | **Облако ↔ Интернет** | **EIP, NAT Gateway, DNS** (+ ELB) |

---

## 2. Cloud Network Solution Design

### 2.1 VPC — что это и сколько их нужно
###### [Стр. 9–15](<../Presentations/5. Cloud Network Solution Design.pdf#page=9>)

> [!IMPORTANT]
> **Определение**
>
> **VPC (Virtual Private Cloud)** — **логически изолированные**, настраиваемые и управляемые **виртуальные сети** для облачных серверов, контейнеров и БД. Повышает compliance и упрощает развёртывание сети.

**Свойства VPC (стр. 10):**
- **Изолированная** и внутренне связанная сеть в Huawei Cloud
- Можно настраивать **диапазоны IP, подсети, маршруты, firewall**
- В Интернет выходит через **EIP**
- Это **software-defined network** (SDN)

**4 вопроса при планировании VPC (стр. 9):**
| Вопрос | Ответ |
|---|---|
| Что такое VPC? | Private virtual cloud |
| **В каком регионе** создавать? | В регионе, **ближайшем к пользователям** |
| **Сколько VPC** нужно? | Single VPC или Multiple VPCs — см. ниже |
| Какой **CIDR** выбрать? | С запасом на рост; **без конфликтов IP** при связи с ЦОД или другими VPC |

#### Single VPC vs Multiple VPCs (стр. 11–14) ⭐

| Вариант                                                                    | Когда использовать                                                                                                                                        | Когда НЕ подходит                                                                                |
| -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Single VPC** (стр. 11)                                                   | Нужна **связность, а не изоляция**: мало приложений, малый объём, **маленькая команда**; **low latency / HPC**; **упрощённое управление** (security, O&M) | —                                                                                                |
| **Multiple VPCs, одна команда** (стр. 12)                                  | **В большинстве случаев** — для изоляции: разные сервисы надо изолировать; разные назначения (**production / test**)                                      | Изоляция ресурсов и **разделение прав внутри аккаунта**                                          |
| **Multiple VPCs + несколько IAM Projects / Enterprise Projects** (стр. 13) | **MSP**; группировка и изоляция ресурсов в средних/крупных командах; **точный учёт затрат по проектам**                                                   | Сервисы, требующие изоляции; крупные организации с высокими требованиями к стандартам управления |
| **Multiple VPCs + несколько аккаунтов** (стр. 14)                          | **Крупные организации** с множеством сервисов и **независимыми IT-командами**; **независимые сервисы, права и расчёты**                                   | —                                                                                                |

#### На что обратить внимание при создании VPC (стр. 15)
- **Region selection** — ближайший к пользователям. ❗ **VPC привязана к региону**; по умолчанию **VPC не связаны друг с другом** по частной сети, **даже в одном регионе**
- **VPC isolation** — сервису, требующему изоляции, — **отдельная VPC**
- **Resource allocation** — **не все ресурсы зависят от VPC**
- **VPC quota** — при необходимости **заранее запросить увеличение квоты**
- Каждая VPC может иметь своё назначение: dev, test, pre-production (quasi-production), production

---

### 2.2 Выбор CIDR VPC
###### [Стр. 16–17](<../Presentations/5. Cloud Network Solution Design.pdf#page=16>)

- **Subnet** — диапазон IP внутри VPC. ❗ **Все ресурсы VPC должны находиться в подсетях**
- Диапазон IP VPC задаётся в нотации **CIDR** (Classless Inter-Domain Routing)

> [!IMPORTANT]
> **Рекомендуемые CIDR для VPC**
>
> - **10.0.0.0/8–24**
> - **172.16.0.0/12–24**
> - **192.168.0.0/16–24**
>
> Пример: `172.16.0.0/16` = адреса от `172.16.0.0` до `172.16.255.255` (65 536 адресов).

**Как выбрать размер CIDR (стр. 17):**
1. **Estimated servers** — оценить число серверов, чтобы хватило IP
2. **Subnet allocation in different AZs** — выделять подсети в разных AZ из CIDR VPC под ожидаемое число подсетей и серверов
3. **Future requirements** — оставить **запас под рост**, чтобы не перепроектировать сеть
4. **IP address usage** — не брать **слишком большой** (трата адресов) и **слишком маленький** (не хватит) диапазон

---

### 2.3 Подсети и таблицы маршрутов
###### [Стр. 18–20](<../Presentations/5. Cloud Network Solution Design.pdf#page=18>)

#### Зарезервированные адреса (стр. 18) ⭐
Пример: VPC `192.168.0.0/22` = **1024 адреса** → 4 подсети `/24`, в каждой доступно **251** адрес (256 − 5).

> [!IMPORTANT]
> **5 зарезервированных адресов в каждой подсети (на примере 192.168.0.0/24)**
>
> | Адрес | Назначение |
> |---|---|
> | `192.168.0.0` | **Network address** (адрес сети, не назначается устройствам) |
> | `192.168.0.1` | **Gateway** (шлюз) |
> | `192.168.0.253` | **System interface** — для внешней связи VPC |
> | `192.168.0.254` | **DHCP** |
> | `192.168.0.255` | **Broadcast** |
>
> Резерв 5 адресов не мешает хорошо спроектированной сети. Подсеть **не обязана** охватывать все адреса VPC.

#### Принципы использования подсетей (стр. 19)
- Подсеть должна иметь **достаточно IP**
- IP подсети **принадлежат её VPC**, но **не обязаны покрывать весь** CIDR VPC
- ❗ CIDR подсетей в одной VPC **не могут пересекаться**
- IP подсети **могут использоваться ресурсами из другой AZ** (подсеть не ограничена одной AZ)

#### Принципы проектирования подсетей (стр. 19)
- **Одна подсеть ↔ один тип узлов** (one-to-one mapping)
- В одной подсети — узлы **одной функции**
- Подсети — **логическое** понятие, не ограничены физикой
- Типовое разбиение: **Subnet for external access → Front-end subnet (ECS) → Data subnet (RDS)**, растянуты на AZ a и AZ b

#### Route tables (стр. 20)
- У каждой подсети **ровно одна** связанная route table (обязательно)
- Route table — набор маршрутов, определяющих, **куда направляется трафик** из подсетей
- У каждой VPC есть **default route table** — связывается с подсетями без своей таблицы
- Route table управляет трафиком **между VPC**
- ❗ **Default routes нельзя изменить или удалить**
- Одна route table может быть связана с **несколькими подсетями**
- Можно создать **несколько custom route tables** (в пределах квоты)

---

### 2.4 Cloud ↔ On-premises: VPN
###### [Стр. 22–26](<../Presentations/5. Cloud Network Solution Design.pdf#page=22>)

> [!IMPORTANT]
> **Определение**
>
> **VPN (Virtual Private Network)** — сквозные приватные каналы связи. **IPsec VPN** создаёт **зашифрованные туннели** между удалёнными пользователями и VPC **через публичную сеть (Интернет)**.

**Сценарии:**
- **Site-to-cloud** — ЦОД ↔ VPC
- **Interconnection между VPC в разных регионах**

**Ключевые компоненты (стр. 22):**
| Компонент | Описание |
|---|---|
| **VPN gateway** | Egress-шлюз в VPC; привязывается к VPC; **один VPN gateway ↔ один remote gateway** |
| **Remote gateway** | Транзитное устройство на удалённой стороне: передача, **шифрование, аутентификация**, управление трафиком |
| **VPN connection** | **IPsec-шифрованный** туннель через Интернет |

**Ограничения VPN (стр. 23) ⭐**
- **Local subnet** (откуда начинается VPN) и **remote subnet** (куда) **не должны пересекаться**
- VPN gateway даёт доступ к **нескольким подсетям** связанной VPC
- Remote subnets всех VPN-соединений одного VPN gateway **не пересекаются**
- Remote subnets одного соединения **не пересекаются**
- Local subnets всех соединений одного gateway **не пересекаются**
- ❗ **VPN gateway связан только с одной VPC**

**Сценарии применения (стр. 24–26):**
1. **Hybrid cloud, одна площадка** — ЦОД ↔ VPC: доступ к ECS и блочным дискам, миграция, наращивание мощностей, снижение O&M-затрат
2. **Hybrid cloud, несколько площадок** — ЦОД в городе 1 и городе 2 ↔ одна VPC
3. **Cross-region VPC interconnection** — туннель между VPC в регионе 1 и регионе 2

---

### 2.5 Cloud ↔ On-premises: Direct Connect
###### [Стр. 27–31](<../Presentations/5. Cloud Network Solution Design.pdf#page=27>)

> [!IMPORTANT]
> **Определение**
>
> **Direct Connect** — **стабильное, надёжное выделенное** (dedicated) соединение между on-premises ЦОД и Huawei Cloud. Быстро, безопасно, **low latency**. Обычно — **по оптоволокну** через оператора.

Когда выбирать: **строгие требования к качеству передачи и security compliance**.

**Ключевые компоненты (стр. 27):**
| Компонент | Описание |
|---|---|
| **Connection** | **Арендованная физическая линия** оператора от ЦОД до **точки доступа** Direct Connect; на ней можно создать **несколько virtual interfaces** |
| **Virtual gateway** | **Логический шлюз** для доступа к VPC через Direct Connect. **Несколько VPC могут делить один virtual gateway**; при нескольких connections можно одним virtual gateway ходить в одну VPC |
| **Virtual interface** | Связывает connection с **одним или несколькими virtual gateways** (каждый — со своей VPC) → ЦОД видит все эти VPC |

**Преимущества (стр. 28):**
- **Local compliance** — соответствие отраслевым стандартам/регуляциям
- **Lower traffic costs** — используется меньше полосы, чем через EIP
- **Stable performance** — выделенный канал стабильнее Интернета → для **больших объёмов данных, высокой нагрузки, real-time** приложений

**Сценарии (стр. 30–31):** ЦОД → **одна VPC**; ЦОД → **несколько VPC в разных регионах** (hybrid computing).

#### ⭐ VPN vs Direct Connect (стр. 29)

| Параметр | **VPN** | **Direct Connect** |
|---|---|---|
| Доступ к VPC | ✅ | ✅ |
| Канал | **Публичная сеть** (Интернет, шифрованный туннель) | **Частная сеть** (выделенная линия) |
| Compliance | Хуже | **Лучше** |
| Bandwidth | Зависит от **публичной сети** | Зависит от **возможностей линии** |
| Latency | **Выше** | **Ниже**, малый jitter |
| Время подключения | **Out of the box** (сразу) | Зависит от **скорости стройки оператора** |
| Стоимость | Дешевле | Дороже |

> [!TIP]
> **Как запомнить**
>
> **VPN** — быстро, дёшево, через Интернет. **Direct Connect** — своя «труба»: стабильно, compliant, но долго и дорого. Для HA можно **комбинировать VPN + Direct Connect** (VPN как резерв).

---

### 2.6 VPC ↔ VPC в одном регионе: VPC Peering
###### [Стр. 33–34](<../Presentations/5. Cloud Network Solution Design.pdf#page=33>)

> [!IMPORTANT]
> **Определение**
>
> **VPC peering connection** — сетевое соединение двух VPC для связи по **частным IP-адресам**.

**Характеристики (стр. 33):**
- После создания нужно **добавить маршруты** в route tables **обеих** VPC
- **Бесплатно** и просто настраивается
- Связь по **частной сети**, не через Интернет

**Ограничения (стр. 34) ⭐**
- Только **в одном регионе** ❗ (**cross-region — нельзя**)
- VPC могут быть из **разных аккаунтов** и **проектов**; запрос в чужой аккаунт должен быть **принят** этим аккаунтом
- Для связи других подсетей — просто **добавить маршруты**, новый peering не нужен
- Между двумя VPC — **только один** peering одновременно
- ❗ **CIDR не должны пересекаться**
- Обе стороны получают доступ к ресурсам друг друга (ECS, БД, балансировщики)

---

### 2.7 Enterprise Router
###### [Стр. 35–36](<../Presentations/5. Cloud Network Solution Design.pdf#page=35>)

> [!IMPORTANT]
> **Определение**
>
> **Enterprise Router (ER)** — **облачный маршрутизатор**, соединяющий VPC и on-premises сети. Использует **BGP** для изучения маршрутов и **динамического выбора/переключения** соединений → масштабируемость, эффективность O&M, непрерывность сервиса.

**Сценарии:**
- Связь on-premises ↔ облако и **между облаками**
- **Несколько VPC** ходят в ЦОД через **одно Direct Connect**, даже если VPC не связаны между собой
- Несколько линий — **load sharing** или **active/standby**
- **Несколько аккаунтов** делят один enterprise router

**Характеристики:**
- **High performance** — кластерное развёртывание, выделенные ресурсы
- **High availability** — load sharing / active-standby, автоматический failover
- **Easier connectivity** — к ER подключаются **VPC, VPN gateways, Direct Connect virtual gateways** → простая топология
- **High reliability** — **BGP**: гибкое переключение; балансировка между Direct Connect; **VPN как backup для Direct Connect**

#### ⭐ Без ER vs с ER (стр. 36)

| Сценарий | Без Enterprise Router | С Enterprise Router |
|---|---|---|
| **VPC в одном регионе** | 4 VPC → **6 peering**, по 3 маршрута в каждой VPC = **12 маршрутов** (full mesh: n(n−1)/2) | Все VPC подключены к ER; **ER сам изучает CIDR VPC**; в VPC — только маршрут на ER |
| **VPC в разных регионах** | Все VPC подключаются к cloud connection | Через cloud connection соединяются **только ER каждого региона**; route learning |
| **ЦОД ↔ несколько VPC** | Нужен **отдельный** Direct Connect/VPN на каждую VPC | **Несколько VPC делят** один Direct Connect / VPN через ER |

> [!TIP]
> **Формула full mesh**
>
> Для **n** VPC нужно **n(n−1)/2** peering-соединений: 4 VPC → 6, 10 VPC → 45. ER превращает mesh в «звезду» (hub-and-spoke).

---

### 2.8 VPC Endpoint (VPCEP)
###### [Стр. 37–38](<../Presentations/5. Cloud Network Solution Design.pdf#page=37>)

> [!IMPORTANT]
> **Определение**
>
> **VPC Endpoint (VPCEP)** — расширяет возможности VPC: **безопасные приватные каналы** от VPC к **endpoint services** **без EIP**.

**Два типа ресурсов:**
- **VPC endpoint service** — создаёт **провайдер** сервиса
- **VPC endpoint** — создаёт **потребитель** (пользователь) сервиса

**Сценарии:**
- Не хотите выходить в Интернет / раскрывать все ресурсы, но нужна **хотя бы одна точка доступа**
- **Cross-VPC** соединение
- Доступ к сервисам Huawei Cloud **через intranet**
- Доступ из on-premises ЦОД (hybrid) к сервисам Huawei Cloud через intranet

**Преимущества:**
- **Excellent performance** — каждый gateway-узел держит **миллионы** одновременных соединений
- **Ready to use** — endpoint готов **через несколько секунд**
- **High compliance** — **не нужен EIP**

#### ⭐ VPC Peering vs VPC Endpoint (стр. 38)

| Параметр | **VPC Peering** | **VPC Endpoint** |
|---|---|---|
| Security | Доступны **все ресурсы** VPC | Доступен **только конкретный сервис/приложение** |
| **Пересечение CIDR** | ❌ Не поддерживается | ✅ **Поддерживается** |
| Направление | **Двустороннее** | **Односторонне**: только endpoint → endpoint service |
| Маршруты | **Нужно** добавлять в обе VPC | **Не нужны** (как обращение к внутреннему IP своей VPC) |
| Через VPN/Direct Connect | ✅ | ✅ |
| Сценарий | **Network-wide** связь | Раскрываются **только порты**, intranet не раскрыт |

> Peering (как и ER) — сетевая связь «всё со всем». **VPCEP раскрывает порты**.

---

### 2.9 Между регионами: Cloud Connect
###### [Стр. 40–41](<../Presentations/5. Cloud Network Solution Design.pdf#page=40>)

> [!IMPORTANT]
> **Определение**
>
> **Cloud Connect** — быстро строит **стабильные, высокоскоростные** сети между **VPC в разных регионах** (и в одном). Сетевые экземпляры — свои или **других аккаунтов** (с их разрешения).

**Сценарии:**
- **Cross-region multi-VPC communication** по compliant частной сети
- **ЦОД ↔ VPC в разных регионах**: Direct Connect подводит ЦОД к VPC, а **Cloud Connect соединяет все VPC**

**Характеристики:**
- **Full connectivity** — любые два узла связаны напрямую (без транзита через другие)
- **Ease of use** — несколько простых шагов
- **Excellent performance** — глобальная сеть Huawei, **кратчайший путь**, ultra-low latency, гибкая полоса
- **Global compliance** — соответствует местным законам
- **Multi-account support**

**Ограничения (стр. 41) ⭐**
| Лимит (по умолчанию) | Значение |
|---|---|
| Сетевых экземпляров **в одном регионе** на cloud connection | **6** |
| **Регионов** на cloud connection | **6** |
| Cloud connections на **одну VPC** | **1** (VPC загружается только в одно cloud connection) |
| CIDR на сетевой экземпляр | до **50** |
| Подсети | Нужно **указать одну или несколько** подсетей VPC |

---

### 2.10 Cloud ↔ Internet: EIP
###### [Стр. 43–45, 50](<../Presentations/5. Cloud Network Solution Design.pdf#page=43>)

> [!IMPORTANT]
> **Определение**
>
> **EIP (Elastic IP)** — **публичный IPv4-адрес**. Привязывается/отвязывается от ECS; для выхода в Интернет использует **публичную полосу (bandwidth)**.

**Биллинг (стр. 43):**
- **Pay-per-use**: **by bandwidth** или **by traffic**
- **Yearly/Monthly**
- **Shared data package** и **bandwidth add-on package**

**Функции (стр. 44):**
| Функция | Описание |
|---|---|
| **EIP binding** | Привязка к ECS; bind/unbind действует **немедленно** |
| **Bandwidth limit** | Можно задать размер полосы |
| **Individual EIP purchase** | Покупается **отдельно**, не привязан намертво к ресурсу |
| **Custom and automatic assignment** | Конкретный EIP (если свободен) или **случайный** |
| **Required duration** | Срок — от дней до **без ограничения** |

**Сценарии (стр. 45) — «любой выход в Интернет требует EIP»:**
1. **EIP → ECS** — сервер общается с Интернетом
2. **EIP → load balancer (ELB)** — ELB раздаёт запросы из Интернета на backend-серверы
3. **EIP → NAT gateway** — **несколько серверов** (ECS, BMS, desktops) **делят один EIP**

---

### 2.11 NAT Gateway (SNAT / DNAT)
###### [Стр. 46–49, 51](<../Presentations/5. Cloud Network Solution Design.pdf#page=46>)

> [!IMPORTANT]
> **Определение**
>
> **NAT Gateway** — сервис трансляции адресов для серверов в VPC: **несколько серверов делят один EIP**, чтобы **выходить в Интернет** или **предоставлять сервисы** из Интернета.

> [!WARNING]
> **Правило**
>
> - Нужно **предоставлять сервис** в Интернет → можно привязать EIP к серверу
> - Нужно только **выходить в Интернет** → **не рекомендуется** привязывать EIP к серверу
> - Нужно выходить в Интернет и **чтобы к серверам нельзя было подключиться напрямую** → **NAT Gateway**

| Тип | Направление | Как работает |
|---|---|---|
| **SNAT** (Source NAT, стр. 47) | **Изнутри → в Интернет** (outbound) | Public NAT gateway + **SNAT rule** (EIP + подсеть); в route table подсети — маршрут на шлюз |
| **DNAT** (Destination NAT, стр. 48) | **Из Интернета → внутрь** (inbound) | Серверы в одной/разных AZ VPC **используют один EIP** для сервисов; **IP mapping и port mapping** |

**Преимущества public NAT gateway:**
- **Security** — **частные IP серверов не раскрываются**
- **Ease-of-use** — управляется Huawei Cloud → HA и throughput гарантированы

- SNAT и DNAT могут использовать **один и тот же EIP**, ❗ кроме DNAT-правила с **Port Type = All ports**

**Рекомендации (стр. 49):**
- Для безопасности **не привязывать EIP напрямую к VM** → использовать NAT Gateway
- **DNAT** позволяет полностью использовать порты EIP; в большинстве случаев **DNAT можно заменить ELB**

---

### 2.12 Elastic Network Interface и Virtual IP
###### [Стр. 52–53](<../Presentations/5. Cloud Network Solution Design.pdf#page=52>)

#### Elastic Network Interface (стр. 52)
- Подключается к ECS для сетевого взаимодействия
- Можно **переносить между ECS в одной VPC**; не обязан быть в той же подсети, что ECS
- ❗ **Primary network interface** ECS **нельзя отсоединить**
- Связан с: **private IP, EIP, security group, MAC address**
- Extended network interfaces нужны для: **security isolation, failover, license transfer**

#### Virtual IP (стр. 53) ⭐
- Bind/unbind к ECS
- Назначается **из подсети**; привязывается **только к ресурсам той же подсети**
- Привязывается к **primary network interface** ECS
- Сценарий: **active/standby ECS switchover** — при отказе active VIP переносится на standby (например, VIP `10.10.1.10`, active `10.10.1.11`, standby `10.10.1.12`)

---

### 2.13 DNS — Domain Name Service
###### [Стр. 54–57](<../Presentations/5. Cloud Network Solution Design.pdf#page=54>)

> [!IMPORTANT]
> **Определение**
>
> **DNS** — высокодоступный, масштабируемый **авторитативный** DNS-сервис: переводит доменные имена в IP-адреса.

**Характеристики (стр. 54):**
- **High performance** — один узел обрабатывает **миллионы** запросов одновременно
- **Robust security** — встроенная **DDoS mitigation**, работает с **Anti-DDoS**
- **Private DNS resolution** — свои авторитативные DNS в VPC, записи **не видны в Интернете**; быстрее, меньше latency, защита от **DNS spoofing**
- **Reverse resolution** — **PTR-записи** (IP → имя) для борьбы со **спамом**

**Сценарии private DNS (стр. 55):**
- Управление **hostname** серверов (dev, test, prod)
- **Cloud server switchover** (web-приложения)
- Доступ к облачным сервисам (**SMN, OBS**)
- **DR** — active/standby переключение через доменные имена
- **Nearby access** — DNS-разрешение приоритетнее локального

| | **Public DNS** (стр. 56) | **Private DNS** (стр. 57) |
|---|---|---|
| Что резолвит | `www.example.com` → публичный IP (`1.2.3.4`) | `ecs.com` → частный IP (`192.168.1.1`) **внутри одной или нескольких VPC** |
| Для чего | Маршрутизация трафика **через Интернет** | Связь ECS между собой **без Интернета** |
| Особенности | Без **real-name authentication** и **лицензии** сайт недоступен | При смене IP меняются **только record sets**; легко перейти на кластер |

---

## 3. Five Principles of Network Architecture
###### [Стр. 59–65](<../Presentations/5. Cloud Network Solution Design.pdf#page=59>)

Пять принципов: **Security · Reliability · Performance · Cost-effectiveness · Maintainability**

### 3.1 Security (стр. 61)
| Аспект | Меры |
|---|---|
| **Data security** | **Static** — шифрование ключами и управление ключами; **Dynamic** — передача **не контролируется VPC**, шифрование через **TLS, HTTPS, IPsec, VPN** |
| **Network & application security** | VPC **не даёт identity-based** связности — VPC для внутренней связи и **изоляции**; **минимальные права**, изоляция по умолчанию, **минимальная открытость сети**; **OS firewall** на ECS; **Network ACL** — трафик между подсетями; **EIP** — интернет-трафик; **route tables** — доступ между VPC; **Security groups** — частичная замена identity-контроля на сетевом уровне |
| **Event response** | **Identification** (автоматическое выявление рисков); **Response** (по contingency plans, корректировка планов); **Drills** (учения для проверки планов) |
| **Auditing & logging** | **LTS** централизованно собирает **VPC flow logs**; **CTS** логирует **изменения VPC** |

### 3.2 Reliability (стр. 62)
- Основные компоненты VPC — **распределённое ПО**, **нет single point of failure**
- Некоторые компоненты соответствуют реальным устройствам — HA встроена или требует проектирования
- **VPN gateway** — HA **встроена**
- **NAT gateway** — можно развернуть **в нескольких AZ** или использовать **несколько NAT gateways**
- **BGP** — прозрачное переключение линий при отказе
- **VPN + Direct Connect** для HA (если допустимо по стандартам); если **не compliant** → **два Direct Connect**
- Нужен **баланс** между доступностью и стоимостью

### 3.3 Performance (стр. 63)
- **Мониторинг** — ключ к контролю производительности
- Понимать производительность приложений → выбирать компоненты
- Два главных фактора: **latency и bandwidth**
- ❗ **VPC — SDN, она НЕ является узким местом**
- Ограничения производительности есть у **VPN gateways, NAT gateways, VPC endpoints**

### 3.4 Cost-effectiveness (стр. 64) ⭐
- Основные компоненты VPC — **бесплатны**
- **Платные**: **VPN gateways, NAT gateways, VPC endpoints**
- **NAT gateway тарифицируется посуточно** → нет смысла останавливать/запускать его в течение дня
- Тщательно оценивать **расходы на bandwidth**
- Понимать модели трафика; **CDN** и оптимизация обмена данными снижают затраты
- Использовать **traffic packages, bandwidth packages, enhanced 95th percentile billing** для колеблющейся нагрузки
- Direct Connect: если **1 Gbit/s** сразу не нужен → **shared bandwidth**; максимально использовать купленную полосу

### 3.5 Maintainability (стр. 65)
- **Планирование адресов**: конфликты IP мешают связности; по IP можно определять product line / prod / test; не хватает IP → **secondary CIDR** для VPC или **несколько подсетей**
- **Связность и открытость** — по требованиям приложений: связность **увеличивает стоимость** и сложность, проверять необходимость; открывать порты по принципу **minimum network openness**
- **Эксплуатация**:
  - Консоль + **автоматизация O&M скриптами** (full SDN)
  - Открывать **порт 22** в security group скриптом bastion host и **закрывать после работы**
  - **Инструменты автодеплоя** уменьшают ошибки
  - Скрипты для проверки конфигураций и **CTS-логов** на изменения
  - **VPC flow logs** для отслеживания доступа

---

## 4. Design Cases and Practices
###### [Стр. 67](<../Presentations/5. Cloud Network Solution Design.pdf#page=67>)

**Кейс:** в сложной среде **одна VPC = одна независимая система** (изоляция). VPC: Production, R&D, Test, **IoV**, **Public VPC** (DNS/NTP, **bastion host**), VPC for financial services.

Вопросы для обсуждения и ориентиры для ответа:
- **A.** Связь между VPC в одном регионе? → **VPC Peering** (мало VPC) или **Enterprise Router** (много VPC, проще маршруты)
- **B.** Public VPC — O&M security safeguard. Кого с ней связать? → Практически **все VPC**, которым нужны DNS/NTP и доступ через **bastion host**; связь только с нужными подсетями, ограничения через **security groups / network ACL** (минимальная открытость)
- **C.** Нужно ли связывать все VPC между собой? → **Нет**: связывать только по **реальной бизнес-необходимости** (например, prod ↔ финансовые сервисы), а **test/R&D изолировать от production**. Связность = стоимость и сложность

---

## Quiz
> [!IMPORTANT]
> **(Single-choice) Which of the following network services allows resources in different VPCs to communicate with each other over a private network and allows a cloud service to access the specified port when accessing backend resources in the peer VPC?**
>
> A. VPC Peering
> B. VPCEP
> C. Cloud Connect
> D. ELB
>
> <details><summary>Ответ</summary>
>
> **B — VPCEP**. Ключевая фраза — «**specified port**»: VPC Endpoint раскрывает **только порты конкретного сервиса**. Peering открывает доступ ко **всем** ресурсам VPC; Cloud Connect — cross-region сеть; ELB — балансировка.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Two VPCs in different regions need to communicate over a high-quality, compliant private network. Which service is the best choice?**
>
> A. VPC Peering  B. Cloud Connect  C. NAT Gateway  D. EIP
>
> <details><summary>Ответ</summary>
>
> **B — Cloud Connect**. VPC Peering работает **только в одном регионе**.
>
> </details>

> [!IMPORTANT]
> **(True/False) Two VPCs with overlapping CIDR blocks can be connected using a VPC peering connection.**
>
>
> <details><summary>Ответ</summary>
>
> **False** — CIDR не должны пересекаться. Пересечение допускает **VPC Endpoint**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Multiple ECSs without EIPs need to access the Internet, and must not be directly reachable from the Internet. What should be used?**
>
> A. Bind an EIP to each ECS  B. NAT Gateway with an SNAT rule  C. NAT Gateway with a DNAT rule  D. VPC Endpoint
>
> <details><summary>Ответ</summary>
>
> **B — SNAT**. DNAT — для входящего трафика.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) How many reserved IP addresses does each VPC subnet have?**
>
> A. 2  B. 3  C. 5  D. 8
>
> <details><summary>Ответ</summary>
>
> **C — 5**: network, gateway (.1), system interface (.253), DHCP (.254), broadcast (.255).
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which VPC-related components are charged?**
>
> A. VPC  B. VPN gateway  C. NAT gateway  D. VPC endpoint  E. Subnet
>
> <details><summary>Ответ</summary>
>
> **BCD**. Основные компоненты VPC (VPC, subnet, route table, security group) — бесплатны.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Compared with VPN, which is an advantage of Direct Connect?**
>
> A. Can be used out of the box  B. Lower cost  C. Lower latency and better compliance  D. Uses the Internet
>
> <details><summary>Ответ</summary>
>
> **C**. A, B, D — характеристики VPN.
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - 3 группы: **access** (ELB, EIP, NAT) · **cloud** (VPC, DNS, VPCEP) · **hybrid** (VPN, Direct Connect, Cloud Connect)
> - 5 сценариев: внутри VPC → **subnet/route**; VPC↔VPC в регионе → **Peering / ER / VPCEP**; ЦОД → **VPN / Direct Connect**; между регионами → **Cloud Connect**; Интернет → **EIP / NAT / DNS**
> - **VPC** — изолированная SDN, **регион-специфична**; по умолчанию VPC **не связаны** даже в одном регионе; регион — ближе к пользователям
> - **Single VPC** — связность важнее изоляции, малая команда, HPC/low latency. **Multiple VPCs** — в большинстве случаев (prod/test). **Projects** — MSP, учёт затрат. **Accounts** — крупные организации с независимыми IT
> - CIDR: **10.0.0.0/8–24, 172.16.0.0/12–24, 192.168.0.0/16–24**; не слишком большой, не слишком маленький, с запасом
> - Подсеть: **5 зарезервированных IP** (.0, .1, .253 system, .254 DHCP, .255); /24 → **251**; подсети не пересекаются; подсеть может использоваться **из разных AZ**; 1 подсеть = 1 тип узлов
> - Route table: у подсети **ровно одна**; default route table есть всегда; **default routes не изменить/удалить**
> - **VPN**: IPsec через **Интернет**; **1 VPN gateway ↔ 1 VPC**, 1 VPN gateway ↔ 1 remote gateway; local/remote subnets **не пересекаются**
> - **Direct Connect**: выделенная линия; **connection** (физика) → **virtual interface** → **virtual gateway** (несколько VPC на один VGW); compliance, стабильность, меньше трафик-затрат; долго подключать
> - **Peering**: бесплатно, **только один регион**, можно **cross-account** (принять запрос), **CIDR не пересекаются**, 1 peering на пару VPC, нужны маршруты в обе стороны
> - **ER**: облачный роутер, **BGP**, route learning, hub-and-spoke; 4 VPC без ER = 6 peering / 12 маршрутов; несколько VPC делят **один Direct Connect/VPN**; VPN — backup для DC
> - **VPCEP**: endpoint service (провайдер) + endpoint (потребитель); **без EIP**; **CIDR могут пересекаться**; **одностороннее**; маршруты не нужны; раскрывает **только порты**; готов за секунды
> - **Cloud Connect**: cross-region; по умолчанию **6 экземпляров/регион, 6 регионов, 1 VPC → 1 cloud connection, 50 CIDR**
> - **EIP**: публичный IPv4; bind/unbind мгновенно; оплата **by bandwidth / by traffic / yearly-monthly / пакеты**; к ECS, ELB, NAT
> - **NAT**: **SNAT** = наружу (серверы не видны), **DNAT** = внутрь (port mapping); SNAT+DNAT могут делить EIP, кроме DNAT «All ports»; **DNAT обычно заменяется ELB**; не вешать EIP прямо на VM
> - **Virtual IP**: из подсети, на primary NIC, для **active/standby** переключения. Primary NIC **не отсоединить**
> - **DNS**: public (через Интернет, нужна лицензия) / **private** (внутри VPC, защита от spoofing); **PTR** — reverse resolution против спама
> - **Security**: LTS ← **VPC flow logs**, CTS ← изменения VPC; TLS/HTTPS/IPsec; минимальная открытость
> - **Reliability**: VPN gateway — HA встроена; NAT — multi-AZ; **BGP**; VPN + DC или **2 × DC**
> - **Performance**: **VPC не bottleneck**; лимиты у VPN/NAT/VPCEP; latency + bandwidth
> - **Cost**: платны **VPN, NAT, VPCEP**; **NAT — посуточно**; пакеты, **95th percentile**; shared bandwidth для DC
> - **Maintainability**: secondary CIDR, порт 22 открыть и **закрыть**, автодеплой, CTS, flow logs

## Acronyms
**VPC** Virtual Private Cloud · **VPCEP** VPC Endpoint · **VPN** Virtual Private Network · **IPsec** Internet Protocol Security · **ER** Enterprise Router · **BGP** Border Gateway Protocol · **EIP** Elastic IP · **ELB** Elastic Load Balance · **NAT** Network Address Translation · **SNAT** Source NAT · **DNAT** Destination NAT · **DNS** Domain Name Service · **PTR** Pointer Record · **CIDR** Classless Inter-Domain Routing · **DHCP** Dynamic Host Configuration Protocol · **ACL** Access Control List · **AZ** Availability Zone · **ECS** Elastic Cloud Server · **BMS** Bare Metal Server · **EVS** Elastic Volume Service · **OBS** Object Storage Service · **SMN** Simple Message Notification · **LTS** Log Tank Service · **CTS** Cloud Trace Service · **CDN** Content Delivery Network · **MSP** Managed Service Provider · **TLS** Transport Layer Security · **HPC** High-Performance Computing · **O&M** Operations and Maintenance · **IoV** Internet of Vehicles · **NTP** Network Time Protocol
