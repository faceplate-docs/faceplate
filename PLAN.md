# План наполнения документации

Выпуск 4.0 — только русская версия. Статусы: `—` заглушка · `черновик` · `на проверке` · `готово`.

Колонка «Источник» указывает страницу в `docs/ru/` рабочей ветки `rev1.0-draft`, из которой перенесён материал.

## Написано по исходному коду

Страницы написаны по исходникам версии 4.0.7. Основные запросы, вызовы API и действия оператора проверены на стенде 4.0.7. В рабочей ветке этих страниц нет.

| Страница | Тема | RU | Что проверить |
|---|---|---|---|
| operator/monitoring.md | Мониторинг объектов | на проверке | — |
| operator/control.md | Управление оборудованием | черновик | снимок отказа по правам |
| operator/reports.md | Отчёты и выгрузка данных | на проверке | — |
| engineer/screens/ui-elements.md | Готовые UI-элементы | на проверке | — |
| overview/architecture.md | Архитектура | черновик | подтверждение разработчиков |
| engineer/import-project.md | Импорт проекта из файла | черновик | импорт полного проекта на стенде |
| engineer/query-language.md | Язык запросов | на проверке | полный список функций ECOMET |
| engineer/graph-engine.md | Топологическая раскраска схем (graph_engine) | черновик | расчёт на стенде, применение новой конфигурации, обмен между двумя узлами |
| engineer/api/README.md | API платформы | черновик | подключение внешней программы |
| engineer/api/objects-crud.md | API объектов (CRUD) | на проверке | пример на Python |
| engineer/api/archives-api.md | API архивов | на проверке | вызов из скрипта экрана |
| admin/requirements.md | Системные требования | черновик | рекомендованные конфигурации |
| admin/installation.md | Установка | черновик | где клиент получает архив, пример службы systemd |
| admin/configuration.md | Конфигурация | черновик | папка архивов новой установки, смена служебного пароля |
| admin/projects.md | Проекты и запуск на чистой БД | черновик | шаги на стенде |
| admin/backup-restore.md | Резервное копирование и восстановление | черновик | восстановление на стенде |
| reference/changelog.md | История изменений | черновик | дата 4.0.7, состав изменений |

## Перенесено из рабочей ветки

### Общие сведения

| Страница | RU | Источник |
|---|---|---|
| overview/README.md | на проверке | `readme.md` |
| overview/interfaces.md | на проверке | `general/interfaces/interfaces.md` |

### Руководство оператора

| Страница | RU | Источник |
|---|---|---|
| operator/getting-started.md | на проверке | `operator/desktop.md` |
| operator/status.md | на проверке | `operator/status.md` |
| operator/trends.md | на проверке | `data_storage/archives/trends.md` |
| operator/playback.md | на проверке | `operator/playback.md` |

### Руководство инженера проекта

| Страница | RU | Источник |
|---|---|---|
| engineer/project-model.md | на проверке | `project_objects/object_model/object_model.md` |
| engineer/general-view.md | на проверке | `general/general_view/general_view.md` |
| engineer/prototypes.md | на проверке | `project_objects/prototypes/prototypes.md` |
| engineer/primitives.md | на проверке | `project_objects/primitives/primitives.md` |
| engineer/catalogs.md | на проверке | `project_objects/catalogs/catalogs.md` |
| engineer/localization.md | на проверке | `project_objects/localization/localization.md` |
| engineer/import-export.md | на проверке | `project_objects/import_export/import_export.md` |
| engineer/versioning.md | на проверке | `administration/git/git.md` |
| engineer/connections/README.md | на проверке | `data_collection/plc_connections/index.md` |
| engineer/connections/getting-started.md | на проверке | `data_collection/plc_connections/general.md` |
| engineer/connections/bindings.md | на проверке | `data_collection/plc_connections/bindings.md` |
| engineer/connections/transformation.md | на проверке | `data_collection/plc_connections/transformation.md` |
| engineer/connections/diagnostics.md | на проверке | `data_collection/plc_connections/diagnostics.md` |
| engineer/connections/modbus.md | на проверке | `data_collection/plc_connections/plc_modbus_connection.md` |
| engineer/connections/iec-101-client.md | на проверке | `data_collection/plc_connections/plc_iec101_client_connection.md` |
| engineer/connections/iec-101-server.md | на проверке | `data_collection/plc_connections/plc_iec101_server_connection.md` |
| engineer/connections/iec-104-client.md | на проверке | `data_collection/plc_connections/plc_iec104_client_connection.md` |
| engineer/connections/iec-104-server.md | на проверке | `data_collection/plc_connections/plc_iec104_server_connection.md` |
| engineer/connections/iec-reference.md | на проверке | `data_collection/plc_connections/iec_reference.md` |
| engineer/connections/opc-ua-client.md | на проверке | `data_collection/plc_connections/old_plc_opcua_client_connection.md` |
| engineer/connections/opc-ua-server.md | на проверке | `data_collection/plc_connections/old_plc_opcua_server_connection.md` |
| engineer/connections/opc-da.md | на проверке | `data_collection/plc_connections/plc_opcda_connection.md` |
| engineer/connections/s7.md | на проверке | `data_collection/plc_connections/old_plc_s7_connection.md` |
| engineer/connections/ethernet-ip.md | на проверке | `data_collection/plc_connections/plc_ethernet_ip_connection.md` |
| engineer/connections/snmp.md | на проверке | `data_collection/plc_connections/plc_snmp_connection.md` |
| engineer/connections/m-bus.md | на проверке | `data_collection/plc_connections/plc_mbus_connection.md` |
| engineer/connections/iec-62056.md | на проверке | `data_collection/plc_connections/plc_iec62056_connection.md` |
| engineer/connections/mercury-230.md | на проверке | `data_collection/plc_connections/plc_mercury230_connection.md` |
| engineer/connections/dcon.md | на проверке | `data_collection/plc_connections/plc_dcon_connection.md` |
| engineer/connections/iot.md | на проверке | `data_collection/IoT/IoT.md` |
| engineer/connections/iot-http.md | на проверке | `data_collection/IoT/http.md` |
| engineer/connections/iot-mqtt.md | на проверке | `data_collection/IoT/mqtt.md` |
| engineer/connections/iot-websocket.md | на проверке | `data_collection/IoT/websocket.md` |
| engineer/connections/iot-sources.md | на проверке | `data_collection/IoT/sources.md` |
| engineer/connections/iot-actions.md | на проверке | `data_collection/IoT/actions.md` |
| engineer/archives.md | на проверке | `data_storage/archives/archives.md` |
| engineer/aggregates.md | на проверке | `data_storage/archives/aggregates.md` |
| engineer/alarms.md | на проверке | `alarms/alarm/alarm.md` |
| engineer/dispatcher-advisor.md | на проверке | `alarms/dsf/dsf.md` |
| engineer/calculations.md | на проверке | `project_logic/calculation/calculation.md` |
| engineer/scripts.md | на проверке | `project_logic/user_script/user_script.md` |
| engineer/library-modules.md | на проверке | `project_logic/library_modules/library_modules.md` |
| engineer/runtime-diagnostics.md | на проверке | `administration/diagnostics/diagnostics.md` |
| engineer/screens/editor.md | на проверке | `mnemo/editor.md` |
| engineer/screens/graphics.md | на проверке | `mnemo/graphics.md` |
| engineer/screens/controls.md | на проверке | `mnemo/controls.md` |
| engineer/screens/lists.md | на проверке | `mnemo/lists.md` |
| engineer/screens/gauges.md | на проверке | `mnemo/gauges.md` |
| engineer/screens/grid.md | на проверке | `mnemo/tables.md` |
| engineer/screens/bindings.md | на проверке | `mnemo/bindings.md` |
| engineer/screens/datasources.md | на проверке | `mnemo/datasources.md` |
| engineer/screens/events.md | на проверке | `mnemo/events.md` |
| engineer/screens/navigation.md | на проверке | `mnemo/screens.md` |
| engineer/screens/reports.md | на проверке | `mnemo/reports.md` |
| engineer/screens/alarms-trends.md | на проверке | `mnemo/alarms_trends.md` |
| engineer/screens/image-library.md | на проверке | `mnemo/images.md` |
| engineer/screens/js-libraries.md | на проверке | `project_logic/js_library/js_library.md` |
| engineer/integrations/power-bi.md | на проверке | `integrations/powerbi/powerbi.md` |
| engineer/integrations/opc-ua-prosys.md | на проверке | `integrations/opc_ua/opc_ua_client.md` |
| engineer/integrations/influxdb.md | на проверке | `integrations/influxdb/influxdb.md` |
| engineer/integrations/influxdb-template.md | на проверке | `prototype_templates/influxdb/influxdb.md` |
| engineer/integrations/powerfactory.md | на проверке | `integrations/powerfactory_service/powerfactory_service.md` |

### Руководство администратора

| Страница | RU | Источник |
|---|---|---|
| admin/docker.md | на проверке | `general/docker/deploy as docker.md` |
| admin/start-stop.md | на проверке | `administration/start_stop/start_stop.md` |
| admin/license.md | на проверке | `administration/license/license.md` |
| admin/network.md | на проверке | `administration/network/network.md` |
| admin/login.md | на проверке | `access/login.md` |
| admin/users-access.md | на проверке | `access/users.md` |
| admin/roles.md | на проверке | `access/roles.md` |
| admin/external-auth.md | на проверке | `access/external_auth.md` |
| admin/storage.md | на проверке | `data_storage/storage/storage.md` |
| admin/historian.md | на проверке | `data_storage/historian/historian_server.md` |
| admin/nodes.md | на проверке | `administration/nodes/nodes.md` |
| admin/redundancy.md | на проверке | `administration/redundancy/redundancy.md` |
| admin/replication.md | на проверке | `administration/replica/replica.md` |
| admin/troubleshooting.md | на проверке | `administration/logs/logs.md` |
| admin/ecomet.md | на проверке | `administration/ecomet/ecomet.md` |
| admin/upgrade.md | на проверке | `administration/update/update.md` |
| admin/upgrade-major.md | на проверке | `administration/update/major.md` |
| admin/upgrade-minor.md | на проверке | `administration/update/minor.md` |
| admin/hotfix.md | на проверке | `administration/update/hotfix.md` |

## Не перенесено

| Страница в `rev1.0-draft` | Причина |
|---|---|
| `integrations/powerbi/PowerBi_FP.md` | удалена из `main` как устаревшая |
| `integrations/rest api/rest api.md` | описанных адресов `/api` и `/history/read` нет в версии 4.0.7 |
| `machine_learning/forecasting_models.md`, `machine_learning/project_export.md` | удалены из `main` как устаревшие, в тексте остались TODO |
| `prototype_templates/pump/pump.md`, `prototype_templates/sensor/sensor.md` | текст повторяет страницу шаблона InfluxDB, описания самих шаблонов нет |
