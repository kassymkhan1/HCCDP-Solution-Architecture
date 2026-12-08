---
tags: [huawei, cloud, exam, chapter-12, automation, iac, rfs, terraform, hcl, visual-designer]
source: "12. Automated Deployment.pdf"
---

# Chapter 12 — Automated Deployment

> [!NOTE]
> **Источник**
>
> [12. Automated Deployment.pdf](<../Presentations/12. Automated Deployment.pdf>) (28 стр.)
> Номера страниц ниже — страницы PDF (ссылки открывают нужный слайд).

> [!NOTE]
> **Что нужно уметь после главы**
>
> 1. Объяснить **предпосылки** автоматизированного развёртывания и **IaC**
> 2. Знать возможности **RFS** (Resource Formation Service) и как он работает
> 3. Знать **форматы шаблонов** (TF, TF.JSON, ZIP) и **ключевые поля** (provider, resource, data, variable/output/locals)
> 4. Уметь создать **stack** через **Visual Designer** и через **TF-скрипт**

## Содержание
1. [1. About Automated Deployment](#1-about-automated-deployment) — стр. 5–8
2. [2. About RFS](#2-about-rfs) — стр. 10–19
   - [2.1 RFS — обзор](#21-rfs--обзор)
   - [2.2 Форматы шаблонов](#22-форматы-шаблонов)
   - [2.3 ⭐ Ключевые поля шаблона](#23--ключевые-поля-шаблона)
   - [2.4 Visual Designer](#24-visual-designer)
3. [3. Automated Deployment Demo](#3-automated-deployment-demo) — стр. 21–24
4. [Quiz](#quiz) · [Шпаргалка перед экзаменом](#шпаргалка-перед-экзаменом)

---

## 1. About Automated Deployment

### 1.1 Как разворачиваются облачные сервисы
###### [Стр. 5](<../Presentations/12. Automated Deployment.pdf#page=5>)
Все пути ведут к **API облачных сервисов**:
- **Huawei Cloud console**
- **Multi-language SDKs**
- **Command line tools — KooCLI**
- **Сторонние или собственные приложения**

### 1.2 Проблемы ручного развёртывания
###### [Стр. 6–7](<../Presentations/12. Automated Deployment.pdf#page=6>)

| Проблема | |
|---|---|
| **Exhausting repetition** | Изнурительное повторение |
| **Uncertain reliability** | Ненадёжный результат |
| **Inconsistent documentation** | Документация расходится с реальностью |
| **Complex version control** | Сложное версионирование |
| **Vague auditing** | Размытый аудит |
| **Difficult standardization** | Трудно стандартизировать |

При каждом изменении: тщательно **подготовиться** → выполнять **аккуратно** → **многократно проверять**.

**Автоматизированные окружения (стр. 7):** автоматизация **конфигурации, изменения и удаления** окружения.
- Вручную: сбой → **ручное** уведомление → ручное развёртывание → восстановление
- Автоматически: сбой → **аларм по AS health check** → **автозамена** → восстановление → **автоуведомление**

### 1.3 ⭐ Infrastructure as Code (IaC)
###### [Стр. 8](<../Presentations/12. Automated Deployment.pdf#page=8>)

> [!IMPORTANT]
> **Определение**
>
> **IaC** (programmable infrastructure) — построение, управление и настройка инфраструктуры **кодом**, а не ручными операциями → автоматизация, **DevOps**, эффективная совместная работа.

**Аналогия:** Software: **source code → interpreter → application**. Облако: **descriptive text (JSON или YAML) → Huawei Cloud / third-party tools → ожидаемое приложение**.

**⭐ Преимущества IaC:**
- **Меньше человеческих ошибок**
- **Ниже затраты**
- **Быстрое развёртывание**
- **Traceability** (отслеживаемость)
- **Consistency** (согласованность)
- **Repeatability** (повторяемость)

---

## 2. About RFS

### 2.1 RFS — обзор
###### [Стр. 10–11](<../Presentations/12. Automated Deployment.pdf#page=10>)

> [!IMPORTANT]
> **Определение**
>
> **RFS** — **final-state IaC engine** (декларативный: описываете **конечное состояние**).
> - **Полностью поддерживает Terraform** — фактический стандарт индустрии (**HCL и Provider**)
> - Управляет системными и сервисными ресурсами — **любыми физическими или логическими** сущностями, которые можно найти и описать (**БД, VPC, pipelines, IAM roles**)

**Процесс:**
1. **Template** (TF / TF.JSON / ZIP, синтаксис **HCL**) — параметры, описание приложений и сервисов
2. Загрузить шаблон в RFS → создаётся **stack**
3. RFS **настраивает** указанные облачные ресурсы для нового stack

**⭐ Как работает (стр. 11):** RFS запускает компоненты **в порядке зависимостей**, указанных в шаблоне (VPC → subnets → NAT Gateway, web-сервер, БД, кеш).

> [!TIP]
> **Термины**
>
> **Template** — «чертёж» (код). **Stack** — «построенное здание» (набор реально созданных ресурсов, которыми управляют вместе).

### 2.2 Форматы шаблонов
###### [Стр. 12–13](<../Presentations/12. Automated Deployment.pdf#page=12>)

**RFS template** — текстовый файл на **HCL**, описывающий облачные ресурсы: **.tf, .tf.json или .zip**.

| | **TF** (HCL) | **TF.JSON** |
|---|---|---|
| Пример | `provider "huaweicloud" { region = "cn-north-4" }` | `"provider": { "huaweicloud": { "region": "cn-north-4" } }` |
| Различия | **Формат полей**, использование **кавычек**, **двоеточие vs знак равенства**, **фигурные скобки**, переносы строк | |

**⭐ Как получить шаблон (стр. 13)**

| Способ | Суть |
|---|---|
| **Manual writing** | В любом редакторе, но **неэффективно**; совет — оптимизировать на основе примеров или визуальных правок |
| **Visual Designer** | Онлайн-среда: **проектировать, разрабатывать и разворачивать** архитектуру одновременно |
| **From others** | Использовать **shared templates** напрямую |

### 2.3 ⭐ Ключевые поля шаблона
###### [Стр. 14–16](<../Presentations/12. Automated Deployment.pdf#page=14>)

| Поле | Назначение | Объявление | Ссылка |
|---|---|---|---|
| **provider** | Поставщик сервиса; Terraform общается с провайдерами через **плагины** | `provider "huaweicloud" {...}` | — |
| **resource** | **Самый важный** элемент; каждый сервис провайдера = один или несколько ресурсов (`huaweicloud_compute_instance` = **ECS**, `huaweicloud_vpc` = **VPC**) | `resource "type" "name"` | `<Type>.<Name>.<Attribute>` |
| **data** | Особый ресурс для **запроса атрибутов существующих** ресурсов | `data "type" "name"` | `data.<Type>.<Name>.<Attribute>` |
| **variable** | **Input** — как аргументы модуля | `variable "name"` | `var.<name>` |
| **output** | **Output** — как возвращаемые значения модуля | `output "name"` | — |
| **locals** | **Local** — временные переменные, область действия — модуль | `locals {...}` | `local.<name>` |
| **Metadata** | Встроенные **meta-arguments** Terraform; в блоках provider, resource, data | — | — |

> [!NOTE]
> **Конфигурация Terraform**
>
> Файл заканчивается на **.tf** или **.tf.json** и состоит из **providers, resources, data sources и variables**.

**Пример TF (стр. 14–15) — ECS в VPC:**
```hcl
terraform {
  required_providers {
    huaweicloud = { source = "huawei.com/provider/huaweicloud", version = "1.46.0" }
  }
}
provider "huaweicloud" { region = "cn-north-4" }           # кто предоставляет ресурсы
data "huaweicloud_availability_zones" "myaz" {}             # запрос существующих данных
variable "vpc_name" { type = string, default = "rf_teststack_vpc", sensitive = true }
variable "ecs_admin_passwd" { type = string }               # без default → ввод при создании stack
resource "huaweicloud_vpc" "rf_doc_vpc" {
  name = var.vpc_name
  cidr = "172.16.0.0/16"
}
resource "huaweicloud_vpc_subnet" "rf_doc_subnet" {
  vpc_id     = huaweicloud_vpc.rf_doc_vpc.id                # ссылка → зависимость
  cidr       = "172.16.0.0/24"
  gateway_ip = "172.16.0.1"
}
resource "huaweicloud_compute_instance" "rf_doc_ecs" {
  flavor_name      = "s6.medium.4"
  admin_pass       = var.ecs_admin_passwd
  network { uuid = huaweicloud_vpc_subnet.rf_doc_subnet.id }
  system_disk_type = "SAS"
  system_disk_size = 100
  charging_mode    = "postPaid"
}
output "ecs_address" { value = huaweicloud_compute_instance.rf_doc_ecs.access_ip_v4 }
```

### 2.4 Visual Designer
###### [Стр. 17–19](<../Presentations/12. Automated Deployment.pdf#page=17>)

> [!IMPORTANT]
> **Определение**
>
> **Графический** инструмент для **создания, отображения и изменения** шаблонов: перетащить элементы на холст, соединить их, настроить в **attribute panel**.

**Интерфейс (стр. 17):** **resource pane** · **design console** (холст) · **control pane** · **attribute panel** · **template area** (код) · **log area**

**Развернуть один ресурс — EVS (стр. 18):**
1. Перетащить **EVS** из resource pane на design console
2. Настроить в **attribute panel**
3. **Код генерируется автоматически** в template area
4. Сохранить в **My Templates** (напр. `test-ecs`) или **создать stack**

**Несколько ресурсов (стр. 19):**
1. Перетащить **VPC** на холст
2. Перетащить **subnet** внутрь VPC
3. Перетащить **ECS** внутрь subnet, настроить
4. Перетащить **EVS**, настроить
5. **Привязать EVS к ECS**: выбрать ECS → серые точки → тянуть стрелку к EVS → пунктир становится **сплошным** = привязка успешна

---

## 3. Automated Deployment Demo
###### [Стр. 21–24](<../Presentations/12. Automated Deployment.pdf#page=21>)

**⭐ Stack через Visual Designer (стр. 21–22) — 5 шагов:**
1. Открыть **Visual Designer**
2. Создать шаблон (**импорт JSON-скрипта**)
3. Изменить ключевые параметры
4. Сохранить шаблон
5. **Создать stack**

> В JSON ссылки записываются как интерполяция: `"vpc_id": "${huaweicloud_vpc.vpc-2jmoy.id}"`

**⭐ Stack через TF-скрипт (стр. 23–24) — 4 шага:**
1. Открыть **RFS console**
2. **Импортировать TF-скрипт** как шаблон
3. Сохранить шаблон
4. **Создать stack**

---

## Quiz
> [!IMPORTANT]
> **(Multiple-choice) Which of the following statements about RFS functions are true?**
>
> A. Templates are mandatory when you use RFS to deploy resources.
> B. RFS templates are compatible with HCL format.
> C. Templates exported from RFS Visual Designer are in JSON format.
> D. TF templates downloaded from other cloud platforms can directly deploy Huawei Cloud resources without any modification.
>
> <details><summary>Ответ</summary>
>
> **ABC**. D — неверно: ресурсы и провайдеры у разных облаков **разные** (`huaweicloud_*`), шаблон нужно адаптировать.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) Which keyword is used to query attributes of an existing resource in a Terraform template?**
>
> A. resource  B. data  C. variable  D. output
>
> <details><summary>Ответ</summary>
>
> **B — data**. Ссылка: `data.<Type>.<Name>.<Attribute>`.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) How do you reference an input variable named `ecs_name`?**
>
> A. `variable.ecs_name`  B. `var.ecs_name`  C. `local.ecs_name`  D. `${ecs_name}`
>
> <details><summary>Ответ</summary>
>
> **B — var.ecs_name**.
>
> </details>

> [!IMPORTANT]
> **(Single-choice) What does RFS create from a template?**
>
> A. Image  B. Stack  C. Pipeline  D. Snapshot
>
> <details><summary>Ответ</summary>
>
> **B — Stack**.
>
> </details>

> [!IMPORTANT]
> **(Multiple-choice) Which are benefits of IaC?**
>
> A. Less human error  B. Traceability  C. Repeatability  D. Requires no testing
>
> <details><summary>Ответ</summary>
>
> **ABC** (+ lower costs, rapid deployment, consistency).
>
> </details>

> [!IMPORTANT]
> **(True/False) RFS creates resources in the order of dependencies specified in the template.**
>
>
> <details><summary>Ответ</summary>
>
> **True**.
>
> </details>

---

## Шпаргалка перед экзаменом
> [!NOTE]
> **Must-know**
>
> - Способы развёртывания: **console, SDK, KooCLI, сторонние приложения** → API
> - Проблемы ручного: повторение, ненадёжность, расхождение документации, версионирование, аудит, стандартизация
> - Автоматизация: **AS health check → аларм → автозамена → автоуведомление**
> - **IaC** = инфраструктура кодом (**JSON/YAML**); выгоды: **меньше ошибок, дешевле, быстрее, traceability, consistency, repeatability**
> - **RFS** = **final-state IaC engine**, **полная поддержка Terraform (HCL + Provider)**; управляет БД, VPC, pipelines, IAM roles
> - **Template → RFS → Stack**; создание **в порядке зависимостей**
> - Форматы: **.tf, .tf.json, .zip** (HCL); TF vs JSON — кавычки, `:` vs `=`, скобки, переносы
> - Получить шаблон: **вручную** (неэффективно), **Visual Designer**, **shared templates**
> - Поля: **provider** (плагины) · **resource** (главный; `Type.Name.Attr`) · **data** (существующие; `data.Type.Name.Attr`) · **variable** (input, `var.x`) · **output** (return) · **locals** (temp) · **metadata** (meta-arguments)
> - `huaweicloud_compute_instance` = ECS · `huaweicloud_vpc` = VPC · `huaweicloud_vpc_subnet` = subnet
> - **Visual Designer**: resource pane, design console, attribute panel, template area (**автогенерация кода**), log area; экспорт — **JSON**; drag & drop + связывание (EVS → ECS)
> - Stack через **Visual Designer**: 5 шагов (импорт JSON → параметры → сохранить → stack)
> - Stack через **TF**: 4 шага (RFS console → импорт TF → сохранить → stack)
> - TF-шаблоны **других облаков** напрямую **не работают**

## Acronyms
**RFS** Resource Formation Service · **IaC** Infrastructure as Code · **HCL** HashiCorp Configuration Language · **TF** Terraform · **JSON** JavaScript Object Notation · **YAML** YAML Ain't Markup Language · **SDK** Software Development Kit · **CLI** Command Line Interface (KooCLI) · **API** Application Programming Interface · **ECS** Elastic Cloud Server · **EVS** Elastic Volume Service · **VPC** Virtual Private Cloud · **IAM** Identity and Access Management · **AS** Auto Scaling · **SAS** Serial Attached SCSI · **DevOps** Development and Operations
