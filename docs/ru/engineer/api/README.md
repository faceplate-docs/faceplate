# API платформы

> Тип: справочник · Статус: черновик

Программный доступ к FACEPLATE: чтение и изменение объектов, запросы, подписки, архивы.

## Способы доступа

| Способ | Когда подходит | Описание |
|---|---|---|
| JSON API через WebSocket | Внешняя программа читает и меняет объекты, подписывается на изменения, читает архивы | Эта страница |
| Объект соединения в скриптах экрана | То же самое из JavaScript на мнемосхеме | [Вызов с экрана](#вызов-с-экрана) |
| Серверы и клиенты IoT | Нужен свой адрес и свой формат обмена по HTTP, MQTT или WebSocket | [IoT-соединения](../connections/iot.md) |
| Скрипты на сервере | Логика внутри FACEPLATE | [Пользовательские скрипты](../scripts.md) |

JSON API использует сам веб-интерфейс, поэтому внешней программе доступно то же, что пользователю с такими же правами.

Адрес подключения:

```
ws://<сервер>:9000/websocket
wss://<сервер>:9443/websocket
```

По `ws://` пароль и данные идут открытым текстом. Для внешних систем используйте `wss://`.

## Аутентификация

Первым сообщением после подключения отправьте вход:

```json
{"id": 1, "action": "login", "params": {"login": "<пользователь>", "pass": "<пароль>"}}
```

Сеанс живёт, пока открыто соединение. Права те же, что в интерфейсе, см. [«Роли и права доступа»](../../admin/roles.md). Заведите для внешней системы отдельного пользователя с минимальными правами.

Соединение без обмена закрывается через час. Чтобы его удержать, время от времени отправляйте любой запрос, например `get_server_time`.

## Формат запросов и ответов

Запрос — текстовое сообщение JSON:

| Поле | Значение |
|---|---|
| `id` | Номер запроса, его выбирает клиент. По нему находят ответ: ответы могут приходить в другом порядке |
| `action` | Действие |
| `params` | Параметры действия |

Ответ:

```json
{"id": 1, "type": "ok", "result": "…"}
```

`type` равен `ok` или `error`. При ошибке в `result` её причина.

| Действие | Параметры | Что делает |
|---|---|---|
| `login` | `login`, `pass` | Вход |
| `query` | `statement` | Выполняет [запрос](../query-language.md), в том числе подписку |
| `create` | `fields` | [Создаёт объект](objects-crud.md#создание-объекта) |
| `edit_or_create` | `fields` | [Изменяет объект или создаёт его](objects-crud.md#создание-объекта) |
| `update` | `oid`, `fields` | [Изменяет поля](objects-crud.md#изменение-полей) |
| `delete` | `oid` | [Удаляет объект](objects-crud.md#удаление) |
| `application` | `module`, `function`, `function_params` | Вызывает функцию модуля FACEPLATE |

### Функции модулей

```json
{"id": 5, "action": "application", "params": {
  "module": "fp_json", "function": "get_server_time", "function_params": {}
}}
```

| Модуль | Функция | Что возвращает |
|---|---|---|
| `fp_json` | `get_server_time` | Время сервера |
| `fp_json` | `get_version` | Версию FACEPLATE |
| `fp_json` | `get_servers` | Узлы кластера |
| `fp_json` | `read_archives`, `get_points`, `get_tags_archive` | Данные архивов, см. [«API архивов»](archives-api.md) |
| `fp_archive` | `get_aggregates`, `get_available_aggregates` | Агрегаты, см. [«API архивов»](archives-api.md#get_aggregates) |

Остальные функции обслуживают интерфейс Studio, их параметры могут измениться в следующей версии.

### Подписка на изменения

Подписку отправляют действием `query`:

```
SUBSCRIBE '<имя>' get .oid, value from project where .oid=$oid('/root/FP/PROJECT/station/pressure') format $to_json
```

`<имя>` выбирает клиент, оно не должно повторяться в одном соединении. Веб-интерфейс берёт для имени номер запроса `id`, делайте так же. Когда объект появляется, меняется или перестаёт подходить под условие, сервер сам присылает событие с действием `create`, `update` или `delete`. Отписка: `unsubscribe '<имя>'`.

### Вызов с экрана

В скрипте мнемосхемы соединение уже открыто и вход выполнен:

```js
const connection = fp.rt.get_connection();

connection.application("fp_json", "get_server_time", {},
    result => console.log(result),
    error => console.error(error)
);
```

| Метод | Назначение |
|---|---|
| `query(statement, onOk, onError, timeout)` | Выполнить запрос, результат как в [языке запросов](../query-language.md#форматы-ответа-to_json-и-др) |
| `get(statement, onOk, onError, timeout)` | То же для запроса `get … format $to_json`, но каждая строка приходит объектом «поле: значение» |
| `create_object(fields, onOk, onError, timeout)` | Создать объект |
| `edit_object(oid, fields, onOk, onError, timeout)` | Изменить поля |
| `edit_or_create_object(fields, onOk, onError, timeout)` | Изменить или создать |
| `delete_object(oid, onOk, onError, timeout)` | Удалить |
| `subscribe(statement, onCreate, onUpdate, onDelete, onError)` | Подписаться. `format` в запрос не добавляют, метод делает это сам |
| `application(module, function, params, onOk, onError, timeout)` | Вызвать функцию модуля |

`timeout` задаётся в миллисекундах. Создавайте подписку один раз при открытии экрана и отменяйте её методом `unsubscribe`, когда она не нужна.

## Коды ошибок

Ошибка приходит как `{"id": …, "type": "error", "result": "<причина>"}`.

| Причина | Что значит |
|---|---|
| `invalid_request` | Сообщение не разобрано: нет `action`, неизвестное действие или не те параметры |
| `invalid_application` | Нет такого модуля или функции |
| `access_denied` | У пользователя нет прав |
| `different_pattern` | `edit_or_create` нашёл объект с тем же именем, но другого типа |

Подробности пишутся в [журналы сервера](../../admin/troubleshooting.md).

## Содержание раздела

- [API объектов (CRUD)](objects-crud.md) — создание, чтение, изменение и удаление объектов.
- [API архивов](archives-api.md) — чтение исторических данных.
- [REST API](rest-api.md) — обмен по HTTP.

<!-- TODO: адресов /api и /history/read из rest-api.md в исходниках 4.0.7 нет, подтвердить у разработчиков -->

## См. также

- [Язык запросов](../query-language.md)
- [JS-библиотеки](../screens/js-libraries.md)
