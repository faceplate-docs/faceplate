# Руководство инженера проекта

> Тип: концепция · Статус: на проверке

Для инженеров, которые создают и сопровождают проект на FACEPLATE: объекты, связь с оборудованием, архивы, расчёты, экраны.

## Модель проекта

- [Модель объектов проекта](project-model.md)
- [Общий вид: папки и объекты](general-view.md)
- [Прототипы](prototypes.md)
- [Примитивы](primitives.md)
- [Каталоги](catalogs.md)
- [Локализация](localization.md)
- [Импорт и экспорт проекта](import-export.md)
- [Импорт проекта из файла](import-project.md)
- [Версионирование проекта (Git)](versioning.md)

## Связь с оборудованием

- [Каталог PLC-соединений](connections/README.md)
- [Учебный пример Modbus TCP](connections/getting-started.md)
- [Подготовка полей и привязки](connections/bindings.md)
- [Преобразования](connections/transformation.md)
- [Проверка PLC-обмена](connections/diagnostics.md)
- [Modbus TCP/RTU](connections/modbus.md)
- [МЭК 60870-5-101, клиент](connections/iec-101-client.md)
- [МЭК 60870-5-101, сервер](connections/iec-101-server.md)
- [МЭК 60870-5-104, клиент](connections/iec-104-client.md)
- [МЭК 60870-5-104, сервер](connections/iec-104-server.md)
- [МЭК 101/104: типы и атрибуты](connections/iec-reference.md)
- [OPC UA, клиент](connections/opc-ua-client.md)
- [OPC UA, сервер](connections/opc-ua-server.md)
- [OPC DA (Classic)](connections/opc-da.md)
- [Siemens S7 (ISO-on-TCP)](connections/s7.md)
- [EtherNet/IP](connections/ethernet-ip.md)
- [SNMP](connections/snmp.md)
- [M-Bus](connections/m-bus.md)
- [МЭК 62056](connections/iec-62056.md)
- [Меркурий 230](connections/mercury-230.md)
- [DCON](connections/dcon.md)

## IoT-соединения

- [Общие сведения](connections/iot.md)
- [HTTP](connections/iot-http.md)
- [MQTT](connections/iot-mqtt.md)
- [WebSocket](connections/iot-websocket.md)
- [Источники](connections/iot-sources.md)
- [Действия](connections/iot-actions.md)

## Архивы и тревоги

- [Архивы](archives.md)
- [Агрегаты](aggregates.md)
- [Сообщения и тревоги](alarms.md)
- [Советчик диспетчера](dispatcher-advisor.md)

## Расчёты и скрипты

- [Расчёты](calculations.md)
- [Топологическая раскраска схем (graph_engine)](graph-engine.md)
- [Пользовательские скрипты](scripts.md)
- [Библиотечные модули](library-modules.md)
- [Язык запросов](query-language.md)
- [Диагностика объектов Runtime](runtime-diagnostics.md)

## Экраны и мнемосхемы

- [Редактор мнемосхем](screens/editor.md)
- [Готовые UI-элементы](screens/ui-elements.md)
- [Графические элементы](screens/graphics.md)
- [Кнопки и ввод значений](screens/controls.md)
- [Выбор из списков](screens/lists.md)
- [Стрелочные и линейные индикаторы](screens/gauges.md)
- [Таблицы и временная шкала](screens/grid.md)
- [Привязки и анимация](screens/bindings.md)
- [Источники данных на схеме](screens/datasources.md)
- [Скрипты и события](screens/events.md)
- [Экраны и переходы](screens/navigation.md)
- [Отчёты и печать экрана](screens/reports.md)
- [Тревоги и тренды на экране](screens/alarms-trends.md)
- [Библиотека изображений](screens/image-library.md)
- [JS-библиотеки](screens/js-libraries.md)

## Интеграции и API

- [API платформы](api/README.md)
- [API объектов (CRUD)](api/objects-crud.md)
- [API архивов](api/archives-api.md)
- [REST API](api/rest-api.md)
- [Microsoft Power BI](integrations/power-bi.md)
- [OPC UA: пример с Prosys](integrations/opc-ua-prosys.md)
- [Загрузка данных в InfluxDB](integrations/influxdb.md)
- [Шаблон прототипа InfluxDB](integrations/influxdb-template.md)
- [PowerFactory Service](integrations/powerfactory.md)
