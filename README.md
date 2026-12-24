<p align="left">
  <a href="https://faceplate-docs.github.io/faceplate/"><img src="brand/assets/faceplate-logo.png" alt="FACEPLATE" width="420"></a>
  <br>
  <em>Physical AI for energy and industrial infrastructure</em> · <a href="https://faceplate.io/">faceplate.io</a>
</p>

# Документация FACEPLATE

FACEPLATE — SCADA/EMS-платформа: собирает данные с промышленного оборудования и IoT-источников, хранит их, обрабатывает и показывает. Проект создают в **Studio**, операторы работают в **Runtime**.

Документация версии 4.0 выпускается на русском языке. Полное оглавление — в [docs/ru/README.md](docs/ru/README.md).

[English version](#english-version) · [Сайт документации](https://faceplate-docs.github.io/faceplate/)

## С чего начать

| Вы | Начните с раздела |
|---|---|
| Знакомитесь с продуктом | [Что такое FACEPLATE](docs/ru/overview/README.md) |
| Оператор или диспетчер | [Руководство оператора](docs/ru/operator/README.md) |
| Инженер проекта | [Руководство инженера проекта](docs/ru/engineer/README.md) |
| Администратор | [Руководство администратора](docs/ru/admin/README.md) |
| Ищете сводные таблицы и историю изменений | [Справочник](docs/ru/reference/README.md) |

Часто нужны:

- [Установка](docs/ru/admin/installation.md) и [развёртывание в Docker](docs/ru/admin/docker.md)
- [Модель объектов проекта](docs/ru/engineer/project-model.md)
- [Импорт проекта из файла](docs/ru/engineer/import-project.md)
- [Каталог PLC-соединений](docs/ru/engineer/connections/README.md)
- [Архивы](docs/ru/engineer/archives.md) и [тревоги](docs/ru/engineer/alarms.md)
- [Редактор мнемосхем](docs/ru/engineer/screens/editor.md)
- [API платформы](docs/ru/engineer/api/README.md)
- [Резервное копирование и восстановление](docs/ru/admin/backup-restore.md)
- [История изменений](docs/ru/reference/changelog.md)

## Структура репозитория

```
docs/
├── ru/              русская документация 4.0
│   ├── overview/    что такое FACEPLATE, архитектура, интерфейсы, глоссарий
│   ├── operator/    руководство оператора
│   ├── engineer/    руководство инженера проекта
│   │   ├── api/
│   │   ├── connections/
│   │   ├── integrations/
│   │   └── screens/
│   ├── admin/       руководство администратора
│   ├── reference/   сводные таблицы, история изменений
│   └── assets/      изображения по разделам и страницам
├── en/              английские страницы: прежняя структура и заглушки под новую
└── source/          исходные файлы .docx
templates/           шаблоны страниц
tools/               сборка сайта и проверка ссылок
brand/               логотип и стили сайта
mkdocs.*.yml         настройки сайта и меню
```

## Для авторов

- [CONTRIBUTING.md](CONTRIBUTING.md) — правила оформления страниц
- [PLAN.md](PLAN.md) — состояние каждой страницы и что осталось проверить
- [DEPLOYMENT.md](DEPLOYMENT.md) — сборка и публикация сайта

## English version

**FACEPLATE** collects data from industrial equipment and IoT sources, stores and processes it, and gives access to it through the **Studio** (development) and **Runtime** (operator) web interfaces.

Release 4.0 is documented in Russian. The English pages below describe earlier material and keep the previous layout; they have not been updated for 4.0.

<details>
<summary>Contents (English)</summary>

### General
- [General information, launch and licensing](docs/en/readme.md)
- [First steps in FACEPLATE Studio: project structure](docs/en/Project_strucure/FACEPLATE-start.md)
- [Deploying FACEPLATE in a Docker container](<docs/en/quick_start/deploy as docker.md>)

### Data acquisition
- [PLC connections: overview](docs/en/plc_connections/general_en.md)
  - [Modbus TCP/RTU](docs/en/plc_connections/plc_modbus_connection_en.md)
  - [OPC UA client](docs/en/plc_connections/old_plc_opcua_client_connection_en.md)
  - [OPC UA server](docs/en/plc_connections/old_plc_opcua_server_connection_en.md)
  - [OPC DA (Classic)](docs/en/plc_connections/plc_opcda_connection_en.md)
  - [Siemens S7 (ISO-on-TCP)](docs/en/plc_connections/old_plc_s7_connection_en.md)
  - [EtherNet/IP (Rockwell Automation)](docs/en/plc_connections/plc_ethernet_ip_connection_en.md)
  - [IEC 60870-5-101 client](docs/en/plc_connections/plc_iec101_client_connection_en.md)
  - [IEC 60870-5-101 server](docs/en/plc_connections/plc_iec101_server_connection_en.md)
  - [IEC 60870-5-104 client](docs/en/plc_connections/plc_iec104_client_connection_en.md)
  - [IEC 60870-5-104 server](docs/en/plc_connections/plc_iec104_server_connection_en.md)
  - [M-Bus (Meter-Bus)](docs/en/plc_connections/plc_mbus_connection_en.md)
  - [SNMP](docs/en/plc_connections/plc_snmp_connection_en.md)
  - [Transformation feature](docs/en/plc_connections/transformation_en.md)
  - [Diagnostics](docs/en/plc_connections/diagnostics_en.md)
- [IoT Connections module](docs/en/IoT/IoT.md)

### Data storage
- [Storage: databases and distributed storage](docs/en/storage/Storage_en.md)
- [Archives](docs/en/Archives/Archives.md)
- [Historian server](docs/en/historian/historian_server_en.md)

### Integrations
- [Microsoft Power BI](docs/en/PowerBI_en/PowerBi_FP_en.md)
- [REST API interface](<docs/en/quick_start/connectivity/rest api/rest api.md>)
- [OPC UA client (quick start)](docs/en/quick_start/connectivity/opc_ua/opc_ua_client.md)
- [Power BI (quick start)](docs/en/quick_start/connectivity/powerbi/powerbi_en.md)
- [Loading data into InfluxDB over HTTPS](docs/en/quick_start/connectivity/influxdb/influxdb_en.md)

### Prototype templates
- [InfluxDB integration template](docs/en/quick_start/prptotypes/influxdb/influxdb_en.md)
- [Pump template](docs/en/quick_start/prptotypes/pump/pump_en.md)
- [Sensor template](docs/en/quick_start/prptotypes/sensor/sensor_en.md)

### Machine learning
- [Forecasting models](docs/en/machine_learning/forecasting_models_en.md)
- [Project export (`faceplate_project-*.xlsx`)](docs/en/machine_learning/project_export_en.md)

### Administration
- [Resource redundancy](docs/en/Redundancy/Redundancy_en.md)
- [Git module](docs/en/git/git_en.md)

</details>
