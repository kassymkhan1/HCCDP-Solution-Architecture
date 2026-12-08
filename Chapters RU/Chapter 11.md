---
tags: [huawei, cloud, exam, chapter-11, dr, ha, rto, rpo, sla, chaos-engineering, two-city-three-center]
source: "11. Disaster Recovery System Design.pdf"
---

# Chapter 11 — Disaster Recovery System Design

> [!NOTE]
> **Источник**
>
> [11. Disaster Recovery System Design.pdf](<../Presentations/11. Disaster Recovery System Design.pdf>) (50 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд). В PDF номер на слайде местами не совпадает с номером страницы — ориентируйтесь на ссылки.

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Объяснить важность **backup и DR**, понятия **RTO / RPO**
> 2. Различать **HA** и **fault tolerance**, считать **availability** (MTBF / MTTR), знать таблицу **SLA**
> 3. Понимать **chaos engineering** и **blast radius**
> 4. Знать **5 DR-решений** (cold standby, hot standby, active-active, intra-region active-active, two-city three-center) и их RPO/RTO
> 5. Оценивать DR-архитектуру по **5 аспектам**; разобрать **VMALL**

## Содержание
1. [1. Importance of Backup and DR](#1-importance-of-backup-and-dr) — стр. 5
2. [2. Definition of Service HA](#2-definition-of-service-ha) — стр. 7–20
3. [3. ⭐ DR-решения — cross-AZ и cross-region HA](#3--dr-решения--cross-az-и-cross-region-ha) — стр. 22–33
4. [4. Review of DR Architecture from Five Aspects](#4-review-of-dr-architecture-from-five-aspects) — стр. 35–40
5. [5. DR Solution Design and Practices — VMALL](#5-dr-solution-design-and-practices--vmall) — стр. 42–46
6. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. Importance of Backup and DR
###### [Стр. 5](<../Presentations/11. Disaster Recovery System Design.pdf#page=5>)

> [!NOTE]
> **Customer requirements**
>
> Система растёт и работает хорошо, но если что-то случится — пострадает **непрерывность бизнеса**. Нужно построить **DR-систему с нуля**.

---

## 2. Definition of Service HA

### 2.1 ⭐ RTO и RPO
###### [Стр. 8](<../Presentations/11. Disaster Recovery System Design.pdf#page=8>)

> [!IMPORTANT]
> **Объективные критерии «хорошего» DR**
>
> | Метрика | Вопрос | Смысл |
> |---|---|---|
> | **RTO** — Recovery Time Objective | Сколько времени **восстанавливаться**? | **Скорость** восстановления (от сбоя до восстановления приложения) |
> | **RPO** — Recovery Point Objective | К какому **моменту** восстанавливаемся? | **Сколько данных потеряно** (от последнего бэкапа до сбоя) |

> [!TIP]
> **Как запомнить**
>
> **RP**O — **P**oint → «точка» в прошлом, **данные**. **RT**O — **T**ime → «время» в будущем, **простой**.

### 2.2 HA vs Fault tolerance
###### [Стр. 9](<../Presentations/11. Disaster Recovery System Design.pdf#page=9>)

| | Определение |
|---|---|
| **Fault tolerance** | При отказе компонента пользователи **продолжают работать, не замечая** сбоя |
| **HA** | При катастрофе система **восстанавливается за определённое время без ручного вмешательства** |

### 2.3 ⭐ SLA — таблица простоев
###### [Стр. 11](<../Presentations/11. Disaster Recovery System Design.pdf#page=11>)

| Availability | В год | В месяц | В день |
|---|---|---|---|
| 90 % | 36,5 дней | 3,04 дня | 2,4 ч |
| 99 % | 3,65 дня | 7,3 ч | 14,4 мин |
| **99,9 %** | **8,76 ч** | 43,8 мин | 1,44 мин |
| **99,99 %** | **52,56 мин** | 4,38 мин | 8,64 с |
| **99,999 %** | **5,26 мин** | 26,28 с | 0,86 с |

### 2.4 ⭐ Формула доступности
###### [Стр. 12](<../Presentations/11. Disaster Recovery System Design.pdf#page=12>)

> [!IMPORTANT]
> **Availability = MTBF / (MTBF + MTTR)**
>
> - **MTBF** (Mean Time Between Failures, «средняя жизнь») → **Reliability**
> - **MTTR** (Mean Time To Recover) → **Maintainability**
> - Выражается как 0,999… или «**x nines**»

- **High reliability + High maintainability = High availability**
- **High reliability ≠ High availability**: продукт может редко ломаться (высокий MTBF), но долго чиниться (высокий MTTR) → доступность низкая
- Пример: SLA **OBS = 99,995 %** → за **100 000 минут (~69 дней)** недоступность **< 5 минут**

### 2.5 Цель DR-дизайна и меры
###### [Стр. 13–14](<../Presentations/11. Disaster Recovery System Design.pdf#page=13>)

> [!WARNING]
> **HA = высокая стоимость**
>
> Цель — **автоматическое восстановление за приемлемое время при приемлемой стоимости**. Это определяет **бизнес**.

| Направление | Меры |
|---|---|
| **HA design** (redundancy) | **Multi-active**, **Active/Standby** |
| **Fault tolerance design** (сужение зоны сбоя) | **Service splitting**, **physical isolation** |
| **Safety measures** (быстрая реакция) | **Gray release**, full-process monitoring |
| **Improved security capabilities** | **Automated testing**, **DR drills** |

### 2.6 ⭐ Chaos Engineering
###### [Стр. 15–19](<../Presentations/11. Disaster Recovery System Design.pdf#page=15>)

> [!IMPORTANT]
> **Определение**
>
> **Chaos Engineering** — дисциплина **экспериментов над системой** для уверенности в её способности выдерживать **турбулентные условия в production**. Лучше следить в реальном времени, чем реагировать постфактум.

**Online acceptance (стр. 16):** availability = **low fault rate** + **fast fault recovery** → анализ сценариев сбоев, отказоустойчивая архитектура, планы восстановления, **fault simulations**, детерминированное восстановление.

**⭐ 3 организационные формы (стр. 17)**

| Форма | Суть | Что проверяет |
|---|---|---|
| **Reliability test** | Регулярные тесты по сценариям сбоев, рост покрытия | **Надёжность продукта** |
| **Red/Blue testing** | **Blue** — **создаёт** сбои, **Red** — **устраняет**; регулярно | **Планы и точность алармов** |
| **Production raids** | Blue team проводит учения **без предупреждения** | Комплексно: мониторинг, реакция людей, локализация, восстановление, **public opinion** |

Цикл: fault scenario mining → **fault injection** → observation → fault recovery → **fault rollback**. Примеры сбоев: отключение сети, питания, высокая конкурентность.

**⭐ Blast radius control (стр. 18–19)**
- **Blast radius** — область, где может возникнуть ущерб (в деплое — зона потенциального влияния)
- **Уменьшать blast radius в production**; учения **нельзя проводить в любое время**
- Правила:
  - Учитывать **change window**
  - Метод fault injection — **с возможностью отката**
  - **Время отката контролируемо**
  - По порядку: **tests → attack & defense → raids**
- Примеры операций: изменить SG хоста, переключить primary/standby БД, удалить хост, удалить LB / изменить health check
- Многие **боятся** chaos-тестов в production, т.к. blast radius трудно контролировать

### 2.7 HA Architecture Design
###### [Стр. 20](<../Presentations/11. Disaster Recovery System Design.pdf#page=20>)

HA **не независим** — реализуется вместе с: scalability design · software update & rollback · **blast radius reduction** · **tipping point test** · architecture redundancy · **AZ-level fault design** · **flow control** · incorrect content management · dependency management · fault test · **queue design** · pressure test.

---

## 3. ⭐ DR-решения — cross-AZ и cross-region HA

### 3.1 Solution 1: Cold Standby DR
###### [Стр. 22–24](<../Presentations/11. Disaster Recovery System Design.pdf#page=22>)

**Схема:** production — **свой ЦОД**; DR — Huawei Cloud.
- Standby-**серверы созданы, но не запущены**; standby-**БД запущены**, данные синхронизируются
- Весь трафик → свой ЦОД; состояние БД — через **heartbeat**
- DR-сайт **стартует только при сбое** production; **DNS** переключает трафик (100 % / 0 % → 0 % / 100 %)
- Web/App — **stateless**: при обновлениях создаются **образы**, **AS с min = 0**
- БД: primary on-prem, standby в облаке, репликация **DRS** (или восстановление из бэкапов)
- Переключение и учения — вручную, скриптами или сторонним ПО

**Cloud Eye website monitoring для переключения (стр. 23):** Cloud Eye проверяет production-сайт → **аларм → SMN topic → FunctionGraph** → изменение **DNS** на DR-сайт.

| | |
|---|---|
| **RPO** | **Минуты** (зависит от метода синхронизации) |
| **RTO** | **Минуты** (обнаружение + DNS + **запуск серверов**) |
| Плюсы | Относительно низкие RPO и RTO |
| Минусы | Относительно высокая стоимость (серверы созданы, но не используются) |
| Особенность | **Экономичный** DR уровня приложения; автоматизация через **Cloud Eye** или сторонние инструменты |
| Кому | Нужен DR приложения, **не требуется очень низкий RTO**, **чувствительны к TCO** |

### 3.2 Solution 2: Hot Standby DR
###### [Стр. 25–26](<../Presentations/11. Disaster Recovery System Design.pdf#page=25>)

- Standby-серверы **запущены, но не обслуживают** трафик
- БД синхронизируются (**DRS** или сторонние инструменты)
- Автопереключение через **Cloud Eye website monitoring**; при катастрофе AS **наращивает ECS**

| | |
|---|---|
| **RPO** | **Минуты** |
| **RTO** | **Минуты** (обнаружение + DNS); серверы уже работают → **почти 0** |
| Плюсы | **Низкие** RPO и RTO |
| Минусы | **Высокая** стоимость (серверы работают постоянно без нагрузки) |
| Кому | Нужен DR приложения с **высокими требованиями к RTO** |

### 3.3 Solution 3: Application Active-Active DR
###### [Стр. 27–28](<../Presentations/11. Disaster Recovery System Design.pdf#page=27>)

- Standby-серверы **запущены и обслуживают** трафик
- **Intelligent DNS** делит трафик по политике (напр. **80 % / 20 %**); при катастрофе (по **health check домена**) — 100 % на DR
- БД primary on-prem / standby в облаке (DRS)

| | |
|---|---|
| **RPO** | **Минуты** |
| **RTO** | **Почти 0** |
| Плюсы | Низкие RPO и RTO, **высокая утилизация** ресурсов |
| Минусы | Синхронизация БД предъявляет **высокие требования к сети** (качественный канал между сайтами) |
| Кому | DR приложений с **высокой надёжностью** |

### 3.4 Solution 4: On-Cloud Intra-Region Active-Active DR
###### [Стр. 29–30](<../Presentations/11. Disaster Recovery System Design.pdf#page=29>)

- Одинаковые серверы в **двух AZ**, трафик поровну через **ELB**; **health check** исключает нездоровые
- **Cross-AZ backbone** + **RDS multi-AZ** (primary/standby в разных AZ)
- Образы обновляются на всех сайтах одновременно

| | |
|---|---|
| **RPO** | **0** (RDS синхронизирует в реальном времени) |
| **RTO** | **Секунды** (ELB health check) — почти 0 |
| Плюсы | **RPO = 0**, RTO ≈ 0, **низкая стоимость**, высокая утилизация |
| Минусы | Приложение должно **само уметь обрабатывать исключения и переключаться** |
| Особенность | Автопереключение по **ELB health check** сильно упрощает DR |
| Кому | DR **в облаке, intra-city**, **zero RPO** |

### 3.5 Solution 5: On-Cloud Two-City Three-Center DR
###### [Стр. 31–32](<../Presentations/11. Disaster Recovery System Design.pdf#page=31>)

- На базе active-active (2 AZ в Region 1) + **standby-центр в другом регионе**
- **DNS** маршрутизирует трафик (100 % production → при катастрофе 100 % DR)
- RDS primary/standby **между AZ** одного региона + **DRS** для репликации **между регионами**

| | |
|---|---|
| **RPO** | Active-active: **0**; удалённый: зависит от типа репликации |
| **RTO** | Active-active: health check (минуты); удалённый: обнаружение + DNS + запуск (минуты) |
| Плюсы | Высокая доступность, **cross-region DR** |
| Минусы | **Высокая стоимость** (зависит от того, работает ли standby) |
| Особенность | **Максимальная непрерывность**, защита даже от **региональных катастроф**; время переключения зависит от **обновления DNS-кеша** (минуты), быстрее с **GSLB** |
| Кому | **Mission-critical**: работает даже при отказе **любых двух** из трёх центров |

### 3.6 ⭐ Сводная таблица

| Решение | Standby-серверы | RPO | RTO | Стоимость | Переключение |
|---|---|---|---|---|---|
| **Cold standby** | Созданы, **выключены** | Минуты | Минуты | Ниже | DNS + запуск |
| **Hot standby** | **Работают**, без трафика | Минуты | ≈ 0 / минуты | Высокая | DNS (Cloud Eye) |
| **App active-active** | Работают **с трафиком** | Минуты | ≈ 0 | Высокая утилизация | Intelligent DNS |
| **Intra-region active-active** | 2 AZ, ELB | **0** | **Секунды** | **Низкая** | **ELB health check** |
| **Two-city three-center** | 2 AZ + другой регион | 0 / зависит | ≈ 0 / минуты | **Самая высокая** | ELB + DNS |

### 3.7 Рекомендации по DR (стр. 33)
###### [Стр. 33](<../Presentations/11. Disaster Recovery System Design.pdf#page=33>)
1. **Начать планирование DR** — с простого
2. Определить направление оптимизации **по бизнес-целям**
3. Спроектировать и внедрить; **регулярные DR-учения** обязательны

---

## 4. Review of DR Architecture from Five Aspects

### 4.1 Huawei Cloud Two-City Three-Center DR
###### [Стр. 35](<../Presentations/11. Disaster Recovery System Design.pdf#page=35>)

> [!NOTE]
> **Решение**
>
> **Сервисы:** **ECS, DNS, ELB, Auto Scaling, RDS, OBS** (+ AAD, WAF, Cloud Eye)
> - Production и DR — в **двух разных регионах**
> - Production — **2 AZ**, AS работает между AZ; DR — **1 AZ**
> - RDS в обоих центрах — **1:1:1** primary/standby репликация
> - Конфигурации, логи, снапшоты, бэкапы — **OBS cross-region replication**
> - На DR-центре регулярно — патчи, обновления, антивирус
> - Сбой AZ → переключение на другую AZ + switchover БД
> - Сбой всего production → switchover БД + **DNS 100 %** на DR; после восстановления — обратно
> - DNS может делить нагрузку; DR обслуживает **read-only и аналитику**

### 4.2 Пять аспектов
###### [Стр. 36–40](<../Presentations/11. Disaster Recovery System Design.pdf#page=36>)

| Аспект | Ключевые моменты |
|---|---|
| **Security** (стр. 36) | Управление бэкапами разных систем и версий; **static data security** (шифрование, transparent encryption); **dynamic** (безопасность при передаче); холодные/горячие узлы **не должны стать точкой прорыва**; **логи при DR-переключениях** |
| **Reliability** (стр. 37) | **Бэкап и синхронизация — основа DR**; надёжные планы бэкапа; **point-in-time recovery** — чтобы **ошибки не реплицировались**; тестировать надёжность мониторинга; учитывать **UX** при восстановлении, правильные **elastic boundaries** |
| **Performance** (стр. 38) | Ключевые метрики — **RTO и RPO**; производительность DR — **по требованиям бизнеса** (не всем нужна максимальная); настроить **DNS и TTL** — баланс между нагрузкой DNS и скоростью переключения |
| **Cost-effectiveness** (стр. 39) | Затраты в фазах: **нормальная работа, переключение, после переключения**; затраты компонентов: передача, **хранение бэкапов**, мониторинг; **меньше ресурсов «только на случай аварии»** |
| **Maintainability** (стр. 40) | Использовать **multi-AZ** инфраструктуру; управлять бэкапами **на всём жизненном цикле**; мониторинг → **модель нормы** → быстро решать, нужен ли switchover; проверять состояние cold/hot standby; **отрабатывать план** |

---

## 5. DR Solution Design and Practices — VMALL
###### [Стр. 42–46](<../Presentations/11. Disaster Recovery System Design.pdf#page=42>)

**⭐ Core requirements (стр. 43)**

| Нагрузка | Решение |
|---|---|
| Сотни миллионов логинов за короткое время, миллионы конкурентных запросов, **DDoS**, **скальперы**, массовые заказы и платежи | **Cross-region isolation**: **pressure isolation** (flash sale отделён от основного сайта), **region isolation** (регионы, где потеря данных допустима / недопустима), **cross-region decoupling** (разделение деплоя, маршрутизация) |
| | **Distributed**: **вертикальное** разбиение сервисов на центры; все ресурсы и middleware — распределённые; **linear expansion** для заказов и пользователей; БД: сначала **vertical**, затем **horizontal** splitting; **read/write splitting, CDN, cache** |

**⭐ VMALL Active-Active DC (стр. 44–45)**
1. **DNS** резолвит IP разных регионов → балансировка
2. **ELB** делит трафик между **2 AZ**, health check против SPOF
3. Web и app-серверы **не перекрёстно связаны**, трафик между AZ — через ELB
4. **GaussDB(for Redis)** — front-end **кеш** для пиков
5. **GaussDB(for MySQL)** — multi-AZ primary/standby, **до 15 read replicas**
6. Сбой **AZ 1** → БД в **AZ 2** становятся primary

**VMALL Two-City Three-Center (стр. 46):** Region 1 (2 AZ, **100 % DNS**) + Region 2 (DR, **0 % DNS**), GaussDB **1:1:1**, OBS cross-region replication, AAD + WAF + Cloud Eye.

---

## Quiz
> [!IMPORTANT]
> **(Single-choice) When an AZ at the production site fails, which of the following services is used to switch services to the other AZ?**
>
> A. Auto Scaling
> B. Content Delivery Network (CDN)
> C. Domain Name Service (DNS)
> D. Elastic Load Balance (ELB)
>
> <details><summary>Ответ</summary>
>
> **D — ELB** (cross-AZ, health check). **DNS** — переключение между **регионами / сайтами**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which metric describes how much data can be lost?**
>
> A. RTO  B. RPO  C. MTTR  D. SLA
>
> <details><summary>Ответ</summary>
>
> **B — RPO**. RTO — сколько времени на восстановление.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) A system has MTBF = 999 h and MTTR = 1 h. What is its availability?**
>
> A. 99 %  B. 99,9 %  C. 99,99 %  D. 90 %
>
> <details><summary>Ответ</summary>
>
> **B** — 999 / (999 + 1) = **99,9 %**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What is the approximate yearly downtime for 99.99 % availability?**
>
> A. 8.76 hours  B. 52.56 minutes  C. 5.26 minutes  D. 3.65 days
>
> <details><summary>Ответ</summary>
>
> **B — 52,56 мин**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which DR solution achieves RPO = 0 and an RTO of seconds at a low cost?**
>
> A. Cold standby  B. Hot standby  C. Application active-active  D. On-cloud intra-region active-active
>
> <details><summary>Ответ</summary>
>
> **D** — 2 AZ + ELB health check + RDS multi-AZ.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) In red/blue testing, which team creates faults?**
>
> A. Red  B. Blue  C. Both  D. Neither
>
> <details><summary>Ответ</summary>
>
> **B — Blue** создаёт сбои, **Red** устраняет.
>
> </details>

> [!IMPORTANT]
> **(True/False) High reliability always means high availability.**
>
>
> <details><summary>Ответ</summary>
>
> **False** — нужна ещё высокая **maintainability** (низкий MTTR).
>
> </details>

> [!IMPORTANT]
> **(Single-choice) In cold standby DR, how are web/app servers at the DR site configured normally?**
>
> A. Running and serving traffic  B. Running but idle  C. Created via image + AS with minimum instances = 0, not started  D. Not created
>
> <details><summary>Ответ</summary>
>
> **C**.
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - **RTO** — время восстановления (скорость) · **RPO** — точка восстановления (потеря данных)
> - **Fault tolerance** — пользователь не замечает сбоя · **HA** — восстановление за время **без ручного вмешательства**
> - SLA: **99,9 % = 8,76 ч/год** · **99,99 % = 52,56 мин/год** · **99,999 % = 5,26 мин/год**
> - **Availability = MTBF / (MTBF + MTTR)**; MTBF → reliability, MTTR → maintainability; **reliability ≠ availability**
> - **OBS SLA 99,995 %** (< 5 мин на 100 000 мин)
> - Цель DR: авторазворот за **приемлемое время и стоимость** — решает **бизнес**
> - Меры: multi-active, active/standby · service splitting, physical isolation · **gray release**, мониторинг · automated testing, **DR drills**
> - **Chaos engineering**: эксперименты в production; формы — **reliability test**, **red/blue** (blue ломает, red чинит), **production raids** (без предупреждения); **blast radius**: change window, откатываемые инъекции, контролируемое время отката, порядок **tests → attack/defense → raids**
> - **Cold standby**: серверы созданы, **не запущены** (AS **min = 0**), БД через **DRS**; RPO/RTO — **минуты**; **дёшево**, для чувствительных к **TCO**
> - **Cloud Eye website monitoring → SMN → FunctionGraph → DNS** — автопереключение (у DNS нет health check)
> - **Hot standby**: серверы **работают без трафика**; RTO ≈ 0; **дорого**
> - **App active-active**: оба сайта **обслуживают** (intelligent DNS 80/20); RTO ≈ 0; **требования к сети**
> - **Intra-region active-active**: 2 AZ + **ELB** + **RDS multi-AZ**; **RPO = 0**, RTO — **секунды**, **дёшево**; приложение должно уметь переключаться
> - **Two-city three-center**: 2 AZ + **другой регион**, **DNS**, **DRS** cross-region, **OBS cross-region replication**, RDS **1:1:1**; защита от **региональных** катастроф, переживает отказ **двух** центров; дорого; быстрее с **GSLB**
> - Сервисы 2C3C: **ECS, DNS, ELB, AS, RDS, OBS**
> - 5 аспектов: security (шифрование static/dynamic, логи switchover) · reliability (**PITR**, чтобы ошибки не реплицировались) · performance (**RTO/RPO**, **DNS TTL**) · cost (фазы, хранение бэкапов, меньше «аварийных» ресурсов) · maintainability (multi-AZ, жизненный цикл бэкапов, учения)
> - Сбой AZ → **ELB**; сбой региона → **DNS**
> - VMALL: DNS → ELB (2 AZ) → **GaussDB(for Redis)** кеш → **GaussDB(for MySQL)** multi-AZ, **до 15 read replicas**

## Acronyms
**DR** Disaster Recovery · **HA** High Availability · **RTO** Recovery Time Objective · **RPO** Recovery Point Objective · **SLA** Service Level Agreement · **MTBF** Mean Time Between Failures · **MTTR** Mean Time To Recover · **DRS** Data Replication Service · **RDS** Relational Database Service · **ELB** Elastic Load Balance · **AS** Auto Scaling · **DNS** Domain Name Service · **GSLB** Global Server Load Balancing · **TTL** Time To Live · **SMN** Simple Message Notification · **OBS** Object Storage Service · **ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **LTS** Log Tank Service · **AAD** Advanced Anti-DDoS · **WAF** Web Application Firewall · **TCO** Total Cost of Ownership · **PITR** Point-In-Time Recovery · **SLB** Server Load Balancer · **AZ** Availability Zone · **2C3C** Two-City Three-Center
