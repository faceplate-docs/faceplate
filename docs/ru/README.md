# Документация FACEPLATE

Русская документация FACEPLATE 4.0. Начните с раздела [«Что такое FACEPLATE»](overview/README.md).

## Общие сведения

- [Что такое FACEPLATE](overview/README.md)
- [Архитектура](overview/architecture.md)
- [Интерфейсы FACEPLATE](overview/interfaces.md)
- [Глоссарий](overview/glossary.md)

## [Руководство оператора](operator/README.md)

- [Рабочий стол и навигатор](operator/getting-started.md)
- [Строка состояния и связь](operator/status.md)
- [Мониторинг объектов](operator/monitoring.md)
- [Управление оборудованием](operator/control.md)
- [Тревоги и события](operator/alarms.md)
- [Тренды](operator/trends.md)
- [Отчёты и выгрузка данных](operator/reports.md)
- [Воспроизведение архива](operator/playback.md)

## [Руководство инженера проекта](engineer/README.md)

### Модель проекта

- [Модель объектов проекта](engineer/project-model.md)
- [Общий вид: папки и объекты](engineer/general-view.md)
- [Прототипы](engineer/prototypes.md)
- [Примитивы](engineer/primitives.md)
- [Каталоги](engineer/catalogs.md)
- [Локализация](engineer/localization.md)
- [Импорт и экспорт проекта](engineer/import-export.md)
- [Импорт проекта из файла](engineer/import-project.md)
- [Версионирование проекта (Git)](engineer/versioning.md)

### Связь с оборудованием

- [Каталог PLC-соединений](engineer/connections/README.md)
- [Учебный пример Modbus TCP](engineer/connections/getting-started.md)
- [Подготовка полей и привязки](engineer/connections/bindings.md)
- [Преобразования](engineer/connections/transformation.md)
- [Проверка PLC-обмена](engineer/connections/diagnostics.md)
- [Modbus TCP/RTU](engineer/connections/modbus.md)
- [МЭК 60870-5-101, клиент](engineer/connections/iec-101-client.md)
- [МЭК 60870-5-101, сервер](engineer/connections/iec-101-server.md)
- [МЭК 60870-5-104, клиент](engineer/connections/iec-104-client.md)
- [МЭК 60870-5-104, сервер](engineer/connections/iec-104-server.md)
- [МЭК 101/104: типы и атрибуты](engineer/connections/iec-reference.md)
- [OPC UA, клиент](engineer/connections/opc-ua-client.md)
- [OPC UA, сервер](engineer/connections/opc-ua-server.md)
- [OPC DA (Classic)](engineer/connections/opc-da.md)
- [Siemens S7 (ISO-on-TCP)](engineer/connections/s7.md)
- [EtherNet/IP](engineer/connections/ethernet-ip.md)
- [SNMP](engineer/connections/snmp.md)
- [M-Bus](engineer/connections/m-bus.md)
- [МЭК 62056](engineer/connections/iec-62056.md)
- [Меркурий 230](engineer/connections/mercury-230.md)
- [DCON](engineer/connections/dcon.md)

### IoT-соединения

- [Общие сведения](engineer/connections/iot.md)
- [HTTP](engineer/connections/iot-http.md)
- [MQTT](engineer/connections/iot-mqtt.md)
- [WebSocket](engineer/connections/iot-websocket.md)
- [Источники](engineer/connections/iot-sources.md)
- [Действия](engineer/connections/iot-actions.md)

### Архивы и тревоги

- [Архивы](engineer/archives.md)
- [Агрегаты](engineer/aggregates.md)
- [Сообщения и тревоги](engineer/alarms.md)
- [Советчик диспетчера](engineer/dispatcher-advisor.md)

### Расчёты и скрипты

- [Расчёты](engineer/calculations.md)
- [Топологическая раскраска схем (graph_engine)](engineer/graph-engine.md)
- [Пользовательские скрипты](engineer/scripts.md)
- [Библиотечные модули](engineer/library-modules.md)
- [Язык запросов](engineer/query-language.md)
- [Диагностика объектов Runtime](engineer/runtime-diagnostics.md)

### Экраны и мнемосхемы

- [Редактор мнемосхем](engineer/screens/editor.md)
- [Готовые UI-элементы](engineer/screens/ui-elements.md)
- [Графические элементы](engineer/screens/graphics.md)
- [Кнопки и ввод значений](engineer/screens/controls.md)
- [Выбор из списков](engineer/screens/lists.md)
- [Стрелочные и линейные индикаторы](engineer/screens/gauges.md)
- [Таблицы и временная шкала](engineer/screens/grid.md)
- [Привязки и анимация](engineer/screens/bindings.md)
- [Источники данных на схеме](engineer/screens/datasources.md)
- [Скрипты и события](engineer/screens/events.md)
- [Экраны и переходы](engineer/screens/navigation.md)
- [Отчёты и печать экрана](engineer/screens/reports.md)
- [Тревоги и тренды на экране](engineer/screens/alarms-trends.md)
- [Библиотека изображений](engineer/screens/image-library.md)
- [JS-библиотеки](engineer/screens/js-libraries.md)

### Интеграции и API

- [API платформы](engineer/api/README.md)
- [API объектов (CRUD)](engineer/api/objects-crud.md)
- [API архивов](engineer/api/archives-api.md)
- [REST API](engineer/api/rest-api.md)
- [Microsoft Power BI](engineer/integrations/power-bi.md)
- [OPC UA: пример с Prosys](engineer/integrations/opc-ua-prosys.md)
- [Загрузка данных в InfluxDB](engineer/integrations/influxdb.md)
- [Шаблон прототипа InfluxDB](engineer/integrations/influxdb-template.md)
- [PowerFactory Service](engineer/integrations/powerfactory.md)

## [Руководство администратора](admin/README.md)

### Развёртывание

- [Системные требования](admin/requirements.md)
- [Установка](admin/installation.md)
- [Конфигурация](admin/configuration.md)
- [Проекты и запуск на чистой БД](admin/projects.md)
- [Запуск в Docker](admin/docker.md)
- [Запуск и остановка узла](admin/start-stop.md)
- [Лицензирование](admin/license.md)
- [Порты, HTTPS и сертификат узла](admin/network.md)

### Доступ

- [Вход и сеансы](admin/login.md)
- [Пользователи](admin/users-access.md)
- [Роли и права доступа](admin/roles.md)
- [Внешняя авторизация](admin/external-auth.md)

### Данные и отказоустойчивость

- [Хранилища](admin/storage.md)
- [Резервное копирование и восстановление](admin/backup-restore.md)
- [Historian-сервер](admin/historian.md)
- [Узлы кластера](admin/nodes.md)
- [Резервирование ресурсов](admin/redundancy.md)
- [Репликация](admin/replication.md)

### Обслуживание

- [Журналы сервера](admin/troubleshooting.md)
- [Страница управления ECOMET](admin/ecomet.md)
- [Версия и обновление](admin/upgrade.md)
- [Мажорное обновление](admin/upgrade-major.md)
- [Минорное обновление и патч](admin/upgrade-minor.md)
- [Хотфикс](admin/hotfix.md)

## [Справочник](reference/README.md)

- [Сводная таблица протоколов](reference/protocols.md)
- [История изменений](reference/changelog.md)
