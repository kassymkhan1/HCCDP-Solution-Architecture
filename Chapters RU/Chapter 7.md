---
tags: [huawei, cloud, exam, chapter-7, security, iam, waf, anti-ddos, hss, dew, cts, secmaster]
source: "7. Cloud Security Solution Design.pdf"
---

# Chapter 7 — Cloud Security Solution Design

> [!NOTE]
> **Источник**
>
> [7. Cloud Security Solution Design.pdf](<../Presentations/7. Cloud Security Solution Design.pdf>) (69 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Перечислить сервисы безопасности Huawei Cloud и **к какому уровню** они относятся
> 2. Понимать **модель безопасности** (Shared Responsibility Model)
> 3. Знать функции и сценарии каждого сервиса: **Security Group, Network ACL, Anti-DDoS, AAD, WAF, HSS, IAM, CBH, DEW, CCM, DBSS, CTS, SecMaster**

## Содержание
1. [1. Huawei Cloud Security Services](#1-huawei-cloud-security-services) — стр. 5
2. [2. Security Model](#2-security-model) — стр. 7–9
3. [3. Access Layer Network Security](#3-access-layer-network-security) — стр. 11–23
   - [3.1 Security Group](#31-security-group)
   - [3.2 Network ACL](#32-network-acl)
   - [3.3 DDoS и Anti-DDoS](#33-ddos-и-anti-ddos)
   - [3.4 AAD — Advanced Anti-DDoS](#34-aad--advanced-anti-ddos)
   - [3.5 WAF — Web Application Firewall](#35-waf--web-application-firewall)
4. [4. Application Security — HSS](#4-application-security--hss) — стр. 25–28
5. [5. Access Control Security](#5-access-control-security) — стр. 30–48
   - [5.1 IAM — основы](#51-iam--основы)
   - [5.2 IAM Policy и авторизация](#52-iam-policy-и-авторизация)
   - [5.3 IAM Agency](#53-iam-agency)
   - [5.4 Identity Federation](#54-identity-federation)
   - [5.5 IAM Best Practices и ограничения](#55-iam-best-practices-и-ограничения)
   - [5.6 CBH — Cloud Bastion Host](#56-cbh--cloud-bastion-host)
6. [6. Data Layer Security](#6-data-layer-security) — стр. 50–57
7. [7. Audit, Tracking, and Incident Response](#7-audit-tracking-and-incident-response) — стр. 59–65
8. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Huawei Cloud Security Services
###### [Стр. 5](<../Presentations/7. Cloud Security Solution Design.pdf#page=5>)

> [!IMPORTANT]
> **⭐ Сервисы безопасности по уровням**
>
> | Уровень | Сервисы | Что защищают |
> |---|---|---|
> | **Access layer network security** | **Anti-DDoS, AAD** (Advanced Anti-DDoS), **WAF** | Трафик из Интернета к сервисам |
> | **Service layer security** | **HSS** (Host Security Service) | Серверы: ECS, BMS, контейнеры |
> | **Data layer security** | **DEW** (Data Encryption Workshop), **DBSS** (Database Security Service), **CCM** (Cloud Certificate Manager) | Данные в EVS, OBS, SFS, RDS |
> | **Access control security** | **IAM** (Identity and Access Management), **CBH** (Cloud Bastion Host) | Доступ пользователей и O&M-персонала |
> | **Audit and tracking** | **CTS** (Cloud Trace Service), **SecMaster** | Аудит операций, security operations |

---

## 2. Security Model
###### [Стр. 7–9](<../Presentations/7. Cloud Security Solution Design.pdf#page=7>)

### 2.1 Systematic Security Design (стр. 7)
7 элементов системного подхода:
1. **Physical infrastructure security**
2. **Network and application security**
3. **Access control**
4. **Data security**
5. **Audit and tracking**
6. **Incident response**
7. **Compliance standards**

### 2.2 ⭐ Shared Responsibility Model (стр. 8)
> [!IMPORTANT]
> **Принцип**
>
> **Huawei Cloud** отвечает за **безопасность ОБЛАКА** (security **of** the cloud) — предоставляет защищённые сервисы.
> **Клиент (tenant)** отвечает за **безопасность В ОБЛАКЕ** (security **in** the cloud) — безопасное использование сервисов.

| Huawei Cloud (зелёное) | Клиент (синее) |
|---|---|
| **Physical infrastructure**: Regions, AZ, Edge locations | **Tenant data** |
| **Infrastructure services**: Compute, Storage, Network, Database | **Client-side encryption** и data integrity authentication |
| **Huawei Cloud platform services** и applications | **Server-side encryption** (file system / data) |
| **Huawei Cloud IAM** | **Network traffic protection** (encryption / integrity / identity) |
| | **Tenant IAM**, **tenant platform services**, **tenant applications** |
| | **Custom configurations**: virtual networks, gateways, advanced protection, platforms, applications, data, identity management, key management |

> [!TIP]
> **Как запомнить**
>
> Всё, что клиент **может настроить сам** (данные, шифрование, IAM-пользователи, security groups, приложения), — **ответственность клиента**. Железо, ЦОД, платформа — **Huawei Cloud**.

### 2.3 Compliance и сертификаты (стр. 9)
**ISO 27001, ISO 20000, ISO 27018, SOC audit, PCI DSS, DJCP (MLPS), CSA-STAR Gold, Trusted Cloud Service, Cybersecurity Review (CAC), International Common Criteria EAL3+**.

| Стандарт | О чём |
|---|---|
| **ISO 27001** | Система управления **информационной безопасностью** |
| **ISO 20000** | Управление **IT-сервисами** |
| **ISO 27018** | Защита **персональных данных** в публичном облаке |
| **PCI DSS** | Безопасность **платёжных карт** |
| **DJCP / MLPS** | Китайская многоуровневая схема защиты (Multi-Level Protection Scheme) |

---

## 3. Access Layer Network Security

### 3.1 Security Group
###### [Стр. 11–12](<../Presentations/7. Cloud Security Solution Design.pdf#page=11>)

> [!IMPORTANT]
> **Определение**
>
> **Security group** — набор правил контроля доступа для **ECS** с **одинаковыми требованиями** безопасности, **доверяющих друг другу**.

**Свойства (стр. 11):**
- **Stateful** (ответный трафик разрешается автоматически)
- **Default security group**: ✅ **весь исходящий** разрешён, ❌ **весь входящий** запрещён; ECS внутри одной группы **доступны друг другу**
- Поддерживаются **Allow и Deny**; при **одинаковом приоритете Deny перекрывает Allow**
- Источник правила: **IP-адрес**, **диапазон IP** или **другая security group**

**Best practices (стр. 12) ⭐**
- **Разные security groups для разных уровней** приложения
- Разрешать **только конкретные протоколы, порты и источники**
- **Ограничивать число правил**

> [!NOTE]
> **Пример трёхуровневой архитектуры**
>
> | Security group | Правило входящего трафика |
> |---|---|
> | **Website SG** | Port **80**, source **0.0.0.0/0** (весь Интернет) |
> | **Application SG** | Port **8080**, source **Website SG** |
> | **Database SG** | Port **3306** (MySQL), source **Application SG** |

---

### 3.2 Network ACL
###### [Стр. 13–14](<../Presentations/7. Cloud Security Solution Design.pdf#page=13>)

> [!IMPORTANT]
> **Определение**
>
> **Network ACL** — **опциональный** уровень защиты **для подсетей**. После связи подсетей с ACL можно контролировать трафик **в и из подсетей**.

**Свойства (стр. 13):**
- **Нет default network ACL** (по умолчанию не создаётся)
- **Подсеть ↔ только одна ACL**, но **одна ACL ↔ много подсетей**
- ACL начинает работать, **когда связана с подсетью**
- **Stateful** (так в материалах курса)
- Правила имеют **приоритеты**
- **Default-правила ACL запрещают весь входящий и исходящий** трафик

#### ⭐ Security Group vs Network ACL (стр. 14)

| Параметр | **Security Group** | **Network ACL** |
|---|---|---|
| Объект защиты | **ECS** (уровень инстанса) | **Подсети** (уровень subnet) |
| Действия | **Allow**; **Deny** — в некоторых регионах | **Allow и Deny** |
| Приоритет | При конфликте — сначала **первая связанная SG**, затем правило с **наивысшим приоритетом** в ней | Действует **только правило с наивысшим приоритетом** |
| Применение | SG **обязательно выбирается при создании ECS** и применяется автоматически | При создании подсети ACL **не выбирается**: создать ACL → связать подсети → добавить правила → включить |
| Фильтрация | **3-tuple**: protocol, port, peer IP | **5-tuple**: protocol, src port, dst port, src IP, dst IP |

> [!TIP]
> **Как запомнить**
>
> **SG** — «охранник у двери каждого сервера» (3 параметра). **ACL** — «шлагбаум на въезде в квартал/подсеть» (5 параметров). Используются **вместе** (defense in depth).

---

### 3.3 DDoS и Anti-DDoS
###### [Стр. 15–17, 19](<../Presentations/7. Cloud Security Solution Design.pdf#page=15>)

> [!IMPORTANT]
> **Определения**
>
> **DoS** (flood-атака) — исчерпание сетевых/системных ресурсов цели → легитимные пользователи не получают сервис.
> **DDoS** — атакующий управляет **множеством скомпрометированных** компьютеров для атаки на цель.

#### ⭐ Типы DDoS-атак (стр. 15)
| Уровень | Что занимает | Примеры |
|---|---|---|
| **Network layer** | **Полосу пропускания** (volumetric traffic) | **NTP flood** |
| **Transport layer** | **Ресурсы соединений** сервера | **SYN flood, ACK flood, ICMP flood** |
| **Session layer** | **SSL-сессии** сервера | **SSL slow connection** |
| **Application layer** | **Ресурсы обработки** приложения | **HTTP GET flood, HTTP POST flood** (CC-атаки) |

#### Рекомендации по защите (стр. 16)
**Со стороны Huawei Cloud:**
- **Blackhole policy** — если атака **превышает защитную ёмкость**, внешний доступ к серверу **блокируется**
- **Cloud Native Anti-DDoS Basic (Anti-DDoS)** — **бесплатно 2 Gbit/s**, максимум **5 Gbit/s**
- Сеть от **нескольких операторов**

**Со стороны клиента:**
- **Минимизировать attack surface**
- Гибкое обнаружение — отличать атаки от нормального поведения
- Использовать **anti-DDoS сервисы** Huawei Cloud
- Иметь **детальные планы реагирования**
- Сообщать об атаках в **органы мониторинга** для сбора доказательств

#### Как работает Anti-DDoS (стр. 17)
Мониторит трафик из Интернета к **публичным IP** → в real time выявляет атаку → **scrubbing** (очистка) по политикам **без прерывания сервиса**.
Схема: **Detection center** → **traffic diversion** в **Scrubbing center** → **traffic injection** чистого трафика обратно в ЦОД.

**Преимущества:** real-time monitoring · качественная полоса · полная **база IP-blacklist** · **per-packet** детекция и реакция **за секунды** · **включается автоматически** · **бесплатно**

#### ⭐ Многоуровневая защита от DDoS (стр. 19)
- **Сервисы-хостинги Huawei Cloud** (DNS, CDN, OBS) — **первая линия обороны**
- **Отодвигать атаку слой за слоем**, лучше всего — **до CDN**
- **Защищать дорогие ресурсы (RDS) дешёвыми (ECS)**
- **«Sandwich»-структура WAF**: ELB → WAF → ELB → web-серверы
- **Security groups** для защиты узлов
- Использовать разные **anti-DDoS** сервисы Huawei Cloud

---

### 3.4 AAD — Advanced Anti-DDoS
###### [Стр. 18](<../Presentations/7. Cloud Security Solution Design.pdf#page=18>)

> [!IMPORTANT]
> **Определение**
>
> **AAD** использует **high-defense IP** (VIP) в качестве **прокси** для origin-серверов. **Весь публичный трафик** идёт на high-defense IP → сервисы на origin защищены от DDoS.

**Как подключается:**
1. Сервис подключается к AAD, получает **VIP**
2. В **DNS** запись меняется: `www.xx.com = IP 1` → `www.xx.com = VIP 1`
3. AAD-узлы делают **Layer-4 и Layer-7 scrubbing** и пересылают чистый трафик на web-серверы

| | **Anti-DDoS** (Basic) | **AAD** |
|---|---|---|
| Цена | **Бесплатно** | Платно |
| Ёмкость | **2 Gbit/s** (макс. 5) | Значительно выше |
| Механизм | Scrubbing трафика к EIP | **Proxy через high-defense IP**, смена DNS |
| Уровни | Сетевой/транспортный | **L4 + L7** |

---

### 3.5 WAF — Web Application Firewall
###### [Стр. 20–23](<../Presentations/7. Cloud Security Solution Design.pdf#page=20>)

> [!IMPORTANT]
> **Определение**
>
> **WAF** анализирует **трафик веб-сайта**, выявляет **вредоносные запросы и неизвестные угрозы**, защищает origin-серверы от атак и вторжений.

**Сценарии (стр. 21):**
| Сценарий | Защита |
|---|---|
| **Standard protection** | **Data breaches** — защита от утечек через **injection**-атаки; **Web shell detection** — защита страниц от подмены |
| **Online promotions** | **CC attack protection** — блокировка массы вредоносных запросов (доступность сайта) |
| **Zero-day vulnerabilities** | **Мгновенное обновление** preset-правил после раскрытия новых уязвимостей |

> ❗ WAF нужно развернуть **до запуска сервиса в эксплуатацию**.

**Как работает (стр. 22):**
- Сайт **подключается к WAF** на консоли → **все запросы сначала идут в WAF** → WAF фильтрует атаки → нормальный трафик идёт на origin
- **Back-to-source** — пересылка трафика от WAF к origin; WAF использует **back-to-source IP**
- Клиент видит **IP WAF** → **IP origin-сервера скрыт**
- Защищает серверы **в Huawei Cloud и вне его**

#### ⭐ WAF + AAD (стр. 23)
| | **AAD** | **WAF** |
|---|---|---|
| Защищает от | **DDoS** (NTP flood, SYN flood) | **Веб-атак**: **SQL injection, XSS, web shells** |

Цепочка: **Browser/App → AAD → WAF → Origin server** — **два слоя защиты**: AAD очищает трафик → WAF блокирует веб-атаки.

---

## 4. Application Security — HSS
###### [Стр. 25–28](<../Presentations/7. Cloud Security Solution Design.pdf#page=25>)

> [!IMPORTANT]
> **Определение**
>
> **HSS (Host Security Service)** защищает **серверные нагрузки** в **гибридных и multi-cloud** ЦОД. Объединяет **server security, container security** и **Web Tamper Protection (WTP)**.

**⭐ Функции HSS (стр. 26–27):**
1. **Обнаружение уязвимостей** в real time
2. Проверка **паролей, политик, конфигураций** на соответствие **DJCP MLPS** (baseline check)
3. **Intrusion detection** и алармы в real time
4. Проверка **образов и репозиториев** контейнеров на уязвимости, вредоносные файлы, риски
5. **Web Tamper Protection** — обнаружение подмены веб-страниц и **автоматический удалённый бэкап** (static и dynamic страницы). Статику рекомендуется хранить в **OBS**
- Также: **asset management** (инвентаризация ПО, портов, процессов, учётных записей)

**Как работает (стр. 28):**
| Компонент | Роль |
|---|---|
| **Console** | Визуальная платформа: централизованная настройка, статус и результаты сканов серверов **в регионе** |
| **HSS cloud protection center** | **AI, ML**, алгоритмы для анализа рисков; несколько **антивирусных движков** |
| **Agent** | Сканирует все серверы **ежедневно в 00:00**; мониторит безопасность; отправляет в центр: небезопасные конфигурации, следы вторжений, список ПО, портов, процессов |

Развёртывание: **Huawei Cloud, гибрид, другие публичные облака, private cloud, ЦОД**.

> [!WARNING]
> **HSS vs WAF**
>
> **HSS** — защита **хоста** (уязвимости, вторжения, baseline, WTP, контейнеры). **WAF** — защита **веб-трафика** (SQL injection, XSS, **CC-атаки**). CC attack protection — это **WAF**, не HSS!

---

## 5. Access Control Security

### 5.1 IAM — основы
###### [Стр. 30–33](<../Presentations/7. Cloud Security Solution Design.pdf#page=30>)

> [!IMPORTANT]
> **Определение**
>
> **IAM (Identity and Access Management)** — управление правами для безопасного контроля доступа к облачным сервисам и ресурсам.

**Функции (стр. 30):**
- **Identity authentication** и **access management**
- **Refined (fine-grained) permissions management**
- **Huawei Cloud service authorization** (делегирование сервисам)
- **Identity federation** с внешними IdP

**Identity credentials (стр. 31):** пароль аккаунта **нельзя делить** с командой → создаются **IAM users** со своими учётными данными. Схема: создать IAM user → выдать credential → пользователь обращается к сервису → IAM проверяет credential → доступ.

#### ⭐ Способы аутентификации (стр. 32)
| Способ | Детали |
|---|---|
| **Password authentication** | Вход на консоль: **имя аккаунта + IAM username + пароль** |
| **Key authentication (AK/SK)** | У каждого IAM user — до **2 пар** access keys; **AK = 20 символов**, **SK = 40 символов**; ❗ **только для API-доступа** |

#### Permissions management (стр. 33)
- **IAM user group** — набор IAM users
- **Пользователь может состоять в нескольких группах**
- Группы упрощают управление правами (права назначаются **группе**)
- Best practice: **Principle of Least Privilege (PoLP)**

---

### 5.2 IAM Policy и авторизация
###### [Стр. 34–35](<../Presentations/7. Cloud Security Solution Design.pdf#page=34>)

- Права описываются в **JSON-документах**; документы можно переиспользовать в политиках
- **System-defined policies** — поддерживает **Huawei Cloud**
- **Custom policies** — поддерживает **пользователь**

```json
{
  "Version": "1.1",
  "Statement": [
    {
      "Action": ["iam:*:get*", "iam:*:list*", "iam:*:check*"],
      "Effect": "Allow"
    }
  ]
}
```

> [!IMPORTANT]
> **Элементы политики**
>
> | Элемент | Вопрос |
> |---|---|
> | **Principal** | **Кому** выдаются права |
> | **Action** | **Какие действия** |
> | **Resource** | **К каким ресурсам** |
> | **Condition** | **Доп. условия** авторизации |
> | **Effect** | **Allow или Deny** |

#### ⭐ Процесс проверки прав (стр. 35)
```
Запрос → фильтр политик → Есть Deny? ──Да──► DENY
                              │Нет
                              ▼
                          Есть Allow? ──Да──► ALLOW
                              │Нет
                              ▼
                            DENY (implicit)
```
> **Explicit Deny всегда побеждает.** Если нет ни Deny, ни Allow → **Deny по умолчанию**.

---

### 5.3 IAM Agency
###### [Стр. 36–39](<../Presentations/7. Cloud Security Solution Design.pdf#page=36>)

> [!IMPORTANT]
> **Agency (делегирование)**
>
> - **Нет статических учётных данных** (static credentials)
> - **Наследует права** от прикреплённых политик
> - Позволяет делегировать права:
>   - **сервисам Huawei Cloud** (например, ECS, GES)
>   - **другим аккаунтам Huawei Cloud**
>   - **внешним identity providers**

#### ⭐ Сценарий: Python-приложение на ECS читает OBS (стр. 37–38)
| Вариант | Оценка |
|---|---|
| Создать IAM user с правами на OBS, **хранить AK/SK на ECS** | ❌ Риск утечки статических ключей |
| Создать **agency** с правами на OBS и **связать с ECS** | ✅ **Рекомендуется** — без хранения ключей |

Шаги: **1)** выдать agency права на вызов API OBS → **2)** связать agency с ECS — приложения на ECS получают права agency.

**Cross-account сценарий (стр. 39):** IAM user A-1 (аккаунт A), группа которого **не имеет** прав на OBS → **switch role** на agency, созданную аккаунтом B → доступ к **OBS аккаунта B**.

---

### 5.4 Identity Federation
###### [Стр. 40–41](<../Presentations/7. Cloud Security Solution Design.pdf#page=40>)

- IAM поддерживает IdP, совместимые с **SAML 2.0** и **OpenID Connect (OIDC)**
- Корпоративные учётные записи входят в Huawei Cloud через **SSO (single sign-on)**
- **Упрощает управление** аккаунтами (не нужно заводить IAM user на каждого)

**Federation через agency (стр. 41):** собственный ЦОД (**LDAP/AD**) → **identity proxy server** проверяет личность и права → запрашивает у IAM → получает **временные AK/SK + token** через agency → доступ к **OBS, SMN, CSMS (DEW)** и др.

---

### 5.5 IAM Best Practices и ограничения
###### [Стр. 42–43](<../Presentations/7. Cloud Security Solution Design.pdf#page=42>)

> [!IMPORTANT]
> **⭐ IAM Security Best Practices (стр. 42)**
>
> ❗ Права **аккаунта (root)** **не управляются IAM**, поэтому:
> - **Не использовать аккаунт** для повседневных задач
> - **Не создавать access key** для аккаунта
> - Включить **login protection** (2FA: **SMS, email, virtual MFA**) для всех
> - Создать **IAM user с правами администратора** и работать под ним
> - Включить **operation protection** для чувствительных операций
> - Задать **сложную парольную политику**
> - Задать **срок действия пароля**

> [!WARNING]
> **Ограничение IAM (стр. 43)**
>
> IAM контролирует доступ **только к сервисам Huawei Cloud**. IAM **НЕ управляет**:
> - **логинами на серверы** (→ **CBH**)
> - **доступом к БД** (→ DBSS, пароли в DEW/CSMS)
> - **учётными данными приложений** (→ **CSMS** в DEW)

---

### 5.6 CBH — Cloud Bastion Host
###### [Стр. 44–48](<../Presentations/7. Cloud Security Solution Design.pdf#page=44>)

> [!IMPORTANT]
> **Определение**
>
> **CBH** — решение для **безопасного входа на серверы**: мониторит O&M-действия по каждому ресурсу, выявляет **подозрительные действия** в real time, защищает от несанкционированного доступа **внешних и внутренних** пользователей, шлёт алармы. Две функции: **Access control** + **Operation audit**.

Пользователи: сотрудники HQ, филиалов, **временный** и **сторонний** O&M-персонал → CBH → серверы, сетевые устройства, облачные серверы, приложения, БД.

| Сценарий | Что даёт |
|---|---|
| **1. Asset management** (стр. 46) | Admin и созданные им пользователи → **role-based** права; **один вход в CBH** — управление всеми активами **без повторных логинов** (SSO) |
| **2. O&M audit** (стр. 47) | **Real-time мониторинг** O&M; выявление нарушений, алерты, **блокировка опасных команд**; логирование, поиск, аудит |
| **3. Security and compliance** (стр. 48) | Соответствие **Cybersecurity Law** и **DJCP (MLPS)**; поддержка основных протоколов; **детальный аудит** операций |

---

## 6. Data Layer Security
###### [Стр. 50–57](<../Presentations/7. Cloud Security Solution Design.pdf#page=50>)

### 6.1 Envelope Encryption (стр. 50) ⭐
- Два типа ключей:
  - **DEK** (Data Encryption Key) — **шифрует данные**
  - **CMK** (Customer Master Key) — **шифрует DEK**
- **Шифротекст и зашифрованный DEK хранятся вместе** → удобно управлять
- Потеря DEK — **ограниченный ущерб**
- Вопрос: как безопасно хранить **CMK**? → **DEW / KMS**

```
Data + DEK → Encrypted data
DEK  + CMK → Encrypted DEK      (CMK никогда не покидает DEW)
```

### 6.2 DEW — Data Encryption Workshop (стр. 51–53) — static data security

| Компонент DEW | Назначение |
|---|---|
| **KMS** — Key Management Service | Управление ключами: **CMK используются только внутри DEW**; генерация, шифрование, расшифровка DEK |
| **CSMS** — Cloud Secret Management Service | **Централизованное хранение паролей** БД и серверов; доступ через **IAM agency** |
| **KPS** — Key Pair Service | Управление **SSH key pairs** для входа на серверы |
| **Dedicated HSM** | **Выделенный аппаратный** модуль безопасности |

**Шифрование больших данных через KMS (стр. 52):** запросить DEK → получить DEK (открытый + зашифрованный CMK) → зашифровать данные → **безопасно сохранить** зашифрованный ключ. DEW умеет: **создать, зашифровать, расшифровать DEK**.

**⭐ Keyless architecture с CSMS (стр. 53):**
- Система **не хранит ни одного секрета**
- **IAM agency** — ядро авторизации
- Приложение через agency получает **пароль БД из CSMS** → подключается к **RDS**; к LTS, OBS, Cloud Eye — по AK/SK, выданным через agency

### 6.3 CCM — Cloud Certificate Manager (стр. 54–55) — dynamic data security
> [!IMPORTANT]
> **Определение**
>
> **CCM** — управление **всем жизненным циклом цифровых сертификатов**. Включает:
> - **SCM** (SSL Certificate Manager) — публичные SSL-сертификаты
> - **PCA** (Private Certificate Authority) — частный CA
>
> Сертификаты развёртываются на **ELB, WAF, website server, CDN** → **HTTPS** для браузеров и мобильных.

#### ⭐ Типы SSL-сертификатов (стр. 55)
| Тип | Уровень | Что проверяет CA | Для кого | Срок проверки |
|---|---|---|---|---|
| **DV** — Domain Validated | Низкий | **Только владение доменом** | **Тестовые** сайты, личные | **Несколько часов** |
| **OV** — Organization Validated | Высокий | **Организация + домен** (стандартный процесс) | Образование, госорганы, интернет-компании, SMB, **e-commerce** | **3–5 рабочих дней** |
| **EV** — Extended Validated | **Наивысший** | **Организация + домен** (строгий процесс) | **Банки, страховые, финансы**, крупные компании | **7–10 рабочих дней** |

CA: DigiCert, GeoTrust, GlobalSign, CFCA, TrustAsia, vTrus.

### 6.4 DBSS — Database Security Service (стр. 56–57)
> [!IMPORTANT]
> **Определение**
>
> **DBSS** — интеллектуальная защита БД на основе **ML и big data**: **аудит** БД, обнаружение **SQL injection**, выявление **опасных операций**.

**Особенности (стр. 56):**
- Требуется **agent** в защищаемой БД
- Аудит в режиме **out-of-path** (не в разрыв, не влияет на трафик)
- DBSS-инстанс и защищаемая БД — **в одной VPC**
- Аудит: **RDS**, **self-built БД** на Huawei Cloud и некоторые **внешние** БД
- Агент потребляет **≤ 5 % CPU** и **≤ 300 MB RAM**

**Функции (стр. 57):** **Anomaly monitoring · Audits · Logs · Real-time alarms**

---

## 7. Audit, Tracking, and Incident Response
###### [Стр. 59–65](<../Presentations/7. Cloud Security Solution Design.pdf#page=59>)

### 7.1 CTS — Cloud Trace Service (стр. 59–61)
> [!IMPORTANT]
> **Определение**
>
> **CTS** записывает **запросы и результаты операций (API calls)** над ресурсами облачных сервисов для **запроса, аудита и отслеживания** (backtrack).

Схема: операции над ECS/VPC/EVS → сервисы **report traces** в CTS → трассы можно смотреть, **передавать в OBS** и **LTS**.

**Сценарии:**
- **Compliance audit / security analysis** — **кто** (пользователь), **с какого IP**, **что сделал**; анализ поведения; **уведомления** о ключевых операциях
- **Resource tracking** — изменения ресурсов и их результаты
- **Fault locating** — найти причину сбоя (например: удаление системного диска → неудачное расширение ECS)

### 7.2 SecMaster (стр. 62–65)
> [!IMPORTANT]
> **Определение**
>
> **SecMaster** — **cloud-native платформа security operations** нового поколения: управление **облачными активами, security situation, security information и инцидентами**, **security orchestration и automatic response** (SOAR).

**5 функций:**
| # | Функция | Суть |
|---|---|---|
| 1 | **Log collection & asset management** | **Codeless**, без слепых зон; автоматическая **инвентаризация активов** и проверка конфигураций сервисов |
| 2 | **Security governance** | Быстрые проверки **security & compliance**; отчёт **в пару кликов** |
| 3 | **Situational awareness** | **Всё на одном экране** (Large Screen): до/во время/после инцидента |
| 4 | **Threat operations** | Корреляция с **сотнями миллионов** threat intelligence в день; меньше false alarms; модели детекции и **playbooks** |
| 5 | **Security orchestration** | Встроенные playbooks автоматически обрабатывают **> 99 % инцидентов за минуты**; **drag-and-drop** оркестрация |

> [!TIP]
> **CTS vs SecMaster**
>
> **CTS** — «чёрный ящик»: **кто и что сделал** с ресурсами (API-аудит). **SecMaster** — «центр управления»: собирает данные со **всех** security-сервисов, анализирует угрозы и **автоматически реагирует**.

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Huawei Cloud provides a wide range of security services, such as HSS and WAF to help defend against risks and threats on websites, servers, and web applications. Which of the following are functions of HSS?**
>
> A. Asset management
> B. Multi-vulnerability detection
> C. CC attack protection
> D. Web tamper protection
>
> <details><summary>Ответ</summary>
>
> **ABD**. HSS: asset management, обнаружение уязвимостей, intrusion detection, baseline check, **WTP**. **CC attack protection — функция WAF**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which statement about the default security group is correct?**
>
> A. Allows all inbound and outbound traffic
> B. Denies all inbound traffic and allows all outbound traffic
> C. Denies all inbound and outbound traffic
> D. Allows all inbound traffic and denies outbound traffic
>
> <details><summary>Ответ</summary>
>
> **B**. (Default-правила **network ACL** — запрещают и входящий, и исходящий → вариант C.)
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service mainly protects against SQL injection, XSS and web shells?**
>
> A. Anti-DDoS  B. AAD  C. WAF  D. HSS
>
> <details><summary>Ответ</summary>
>
> **C — WAF**. AAD/Anti-DDoS — DDoS (NTP/SYN flood).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What is the recommended way for an application on an ECS to access OBS?**
>
> A. Store the account's AK/SK on the ECS
> B. Create an IAM user and store its AK/SK on the ECS
> C. Create an IAM agency with OBS permissions and associate it with the ECS
> D. Make the bucket public
>
> <details><summary>Ответ</summary>
>
> **C** — agency без статических учётных данных.
>
> </details>

> [!IMPORTANT]
> **(True/False) If an IAM policy contains both an explicit Allow and an explicit Deny for the same action, access is allowed.**
>
>
> <details><summary>Ответ</summary>
>
> **False** — **explicit Deny всегда побеждает**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which SSL certificate type is recommended for banks and financial institutions?**
>
> A. DV  B. OV  C. EV  D. Self-signed
>
> <details><summary>Ответ</summary>
>
> **C — EV** (наивысший уровень, 7–10 рабочих дней).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which service records API calls on cloud resources for auditing and fault locating?**
>
> A. SecMaster  B. CTS  C. LTS  D. CBH
>
> <details><summary>Ответ</summary>
>
> **B — CTS**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which IAM statement is correct?**
>
> A. IAM manages server logins and database passwords
> B. AK/SK can be used to log in to the console
> C. Each IAM user can have up to two access key pairs
> D. The account (root) permissions are managed by IAM
>
> <details><summary>Ответ</summary>
>
> **C**. A — IAM управляет только сервисами Huawei Cloud; B — AK/SK **только для API**; D — права аккаунта **не управляются IAM**.
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - Уровни: **Access** (Anti-DDoS, AAD, WAF) · **Service** (HSS) · **Data** (DEW, DBSS, CCM) · **Access control** (IAM, CBH) · **Audit** (CTS, SecMaster)
> - **Shared responsibility**: Huawei — security **OF** the cloud (инфраструктура, платформа); клиент — security **IN** the cloud (данные, шифрование, IAM-пользователи, сеть, приложения, конфигурации)
> - Сертификаты: **ISO 27001/20000/27018, SOC, PCI DSS, DJCP (MLPS), CSA-STAR, EAL3+**
> - **Security group**: для **ECS**, **stateful**, default: **out — allow all, in — deny all**; внутри группы — взаимный доступ; Deny > Allow при равном приоритете; source = IP / диапазон / SG; **3-tuple**; разные SG на уровни (80 → 8080 → 3306)
> - **Network ACL**: для **подсетей**, **опционален**, **нет default ACL**; подсеть ↔ 1 ACL, ACL ↔ много подсетей; default rules — **deny all in & out**; **5-tuple**; Allow + Deny; работает только наивысший приоритет
> - **DDoS-уровни**: network (**NTP flood**) · transport (**SYN/ACK/ICMP flood**) · session (**SSL slow**) · application (**HTTP GET/POST flood**)
> - **Anti-DDoS Basic**: **бесплатно, 2 Gbit/s (max 5)**, автоматически; **blackhole** при превышении; detection → diversion → scrubbing → injection
> - **AAD**: **high-defense IP (VIP)** как прокси, **смена DNS**, L4 + L7 scrubbing
> - Многослойная защита: первая линия — **DNS/CDN/OBS**; давить атаку **до CDN**; **дешёвые ECS защищают дорогие RDS**; **sandwich WAF**
> - **WAF**: SQL injection, **XSS**, **web shells**, **CC attacks**, zero-day; ставить **до запуска**; **back-to-source IP**, IP origin скрыт. **AAD → WAF → origin**
> - **HSS**: уязвимости, baseline (**MLPS**), intrusion detection, **контейнерные образы**, **WTP** (+ remote backup), asset management; agent сканирует в **00:00**; hybrid/multi-cloud
> - **IAM**: password (консоль) / **AK/SK** (только API; **2 пары**, AK **20**, SK **40** символов); группы; **PoLP**; политики JSON — **system-defined / custom**; **Principal, Action, Resource, Condition, Effect**
> - Авторизация: **explicit Deny → Deny**; иначе Allow → Allow; иначе **implicit Deny**
> - **Agency**: **нет статических ключей**, делегирование **сервисам, другим аккаунтам, IdP**; ECS → OBS через **agency**, а не AK/SK
> - **Federation**: **SAML 2.0, OIDC**, **SSO**; через agency — **временные AK/SK + token**
> - Best practices: не работать под **root-аккаунтом**, не создавать ему AK; **MFA** (SMS/email/virtual MFA); admin-IAM user; **operation protection**; сложные пароли и срок действия
> - IAM **не управляет** логинами на серверы, доступом к БД, учётками приложений
> - **CBH**: bastion — **access control + operation audit**; asset management (SSO, роли), **O&M audit** (блокировка команд), **compliance** (Cybersecurity Law, MLPS)
> - **Envelope encryption**: **DEK** шифрует данные, **CMK** шифрует DEK; CMK **не покидает DEW**
> - **DEW** = **KMS** (ключи) + **CSMS** (секреты/пароли) + **KPS** (key pairs) + **Dedicated HSM**; **keyless architecture**: CSMS + IAM agency
> - **CCM** = **SCM** (SSL) + **PCA** (private CA); **DV** (домен, часы, тест) / **OV** (организация, 3–5 дней, e-commerce) / **EV** (строго, 7–10 дней, банки)
> - **DBSS**: агент в БД, **out-of-path**, **та же VPC**, ≤ **5 % CPU**, ≤ **300 MB**; аудит, SQL injection, алармы
> - **CTS**: запись **API-операций** — кто, IP, что; аудит, отслеживание ресурсов, **поиск причин сбоев**; трассы в **OBS/LTS**
> - **SecMaster**: SOC-платформа: активы, governance, **situational awareness**, threat intelligence, **playbooks: > 99 % инцидентов за минуты**

## Acronyms
**IAM** Identity and Access Management · **WAF** Web Application Firewall · **AAD** Advanced Anti-DDoS · **DDoS** Distributed Denial of Service · **HSS** Host Security Service · **WTP** Web Tamper Protection · **DEW** Data Encryption Workshop · **KMS** Key Management Service · **CSMS** Cloud Secret Management Service · **KPS** Key Pair Service · **HSM** Hardware Security Module · **DEK** Data Encryption Key · **CMK** Customer Master Key · **CCM** Cloud Certificate Manager · **SCM** SSL Certificate Manager · **PCA** Private Certificate Authority · **DV/OV/EV** Domain/Organization/Extended Validated · **DBSS** Database Security Service · **CBH** Cloud Bastion Host · **CTS** Cloud Trace Service · **LTS** Log Tank Service · **SG** Security Group · **ACL** Access Control List · **AK/SK** Access Key / Secret Key · **MFA** Multi-Factor Authentication · **SSO** Single Sign-On · **SAML** Security Assertion Markup Language · **OIDC** OpenID Connect · **IdP** Identity Provider · **LDAP/AD** Lightweight Directory Access Protocol / Active Directory · **PoLP** Principle of Least Privilege · **GES** Graph Engine Service · **SMN** Simple Message Notification · **NTP** Network Time Protocol · **SYN** Synchronize · **ICMP** Internet Control Message Protocol · **CC** Challenge Collapsar (HTTP flood) · **XSS** Cross-Site Scripting · **MLPS / DJCP** Multi-Level Protection Scheme · **PCI DSS** Payment Card Industry Data Security Standard · **SOC** System and Organization Controls · **EAL** Evaluation Assurance Level · **CAC** Cyberspace Administration of China · **SOAR** Security Orchestration, Automation and Response
