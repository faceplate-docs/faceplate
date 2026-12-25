# Запросы ECOMET из внешней программы

Документ для разработчика интеграции: как своей программой читать объекты проекта, записывать их и получать изменения по WebSocket.

# Содержание

- [Глоссарий](#глоссарий)
- [Введение](#введение)
- [Основная часть](#основная-часть)
    - [Подключение и первый запрос](#подключение-и-первый-запрос)
    - [Запись объектов](#запись-объектов)
    - [Транзакция из нескольких сообщений](#транзакция-из-нескольких-сообщений)
    - [Подписка на изменения](#подписка-на-изменения)
    - [Программа в Docker-контейнере](#программа-в-docker-контейнере)
- [Заключение](#заключение)

# Глоссарий

| Термин | Значение |
|---|---|
| WebSocket | Постоянное соединение, по которому программа и сервер обмениваются сообщениями в обе стороны |
| Подписка | Запрос, после которого сервер сам присылает найденные объекты и каждое их изменение |
| OID | Внутренний номер объекта вида `{131165,1}`. При переименовании и переносе объекта не меняется |

# Введение

Внешняя программа — отчёт, учётная система, обработчик данных — работает с проектом FACEPLATE через одно соединение WebSocket. По нему она выполняет запросы на [языке ECOMET](ecomet_query.md), записывает объекты и подписывается на изменения.

Программе доступны любые объекты базы, а не только насосы: примеры построены на них, см. [«Данные примера»](ecomet_query.md#данные-примера). Для других объектов подставьте свой тип и поля, см. [«Тип и поля объекта»](ecomet_query.md#тип-и-поля-объекта). Сам запрос удобнее сначала отладить в [окне **query**](ecomet_query.md#первый-запрос-в-окне-query), а потом перенести в программу.

Для программы заведите отдельного пользователя только с нужными правами, см. [«Роли и права доступа»](../../access/roles.md). Объекты, которые ему нельзя читать, в ответ и подписку не попадут, а `create`, `update` и `delete` без права на запись вернут ошибку `access_denied`.

# Основная часть

## Подключение и первый запрос

Адрес — `ws://<сервер>:9000/websocket`. Обмен идёт сообщениями JSON: первым — вход, затем запросы в том же соединении. Порты и HTTPS описаны в [«Порты, HTTPS и сертификат узла»](../../administration/network/network.md).

```json
{"id": 1, "action": "login", "params": {"login": "<логин>", "pass": "<пароль>"}}
{"id": 2, "action": "query", "params": {"statement": "get .name, state from * where state='run' format $to_json"}}
```

Ответ приходит с тем же `id`. При успехе `type` — `ok`, а данные в `result`; при ошибке `type` — `error`, а в `result` её текст. Если через `;` отправлено несколько запросов, `type` — `ok`, а ошибка стоит в `result` на месте ответа, например `"{error,no_base_conditions}"`: проверяйте каждый ответ.

```json
{"id": 2, "type": "ok", "result": [[".name", "state"], ["pump_1", "run"], ["pump_3", "run"], ["pump_5", "run"]]}
```

Вид ответа для разных запросов показан в разделе [«Запрос из скрипта»](ecomet_query.md#запрос-из-скрипта), сообщения об ошибках — в разделе [«Права и сообщения об ошибках»](ecomet_query.md#права-и-сообщения-об-ошибках).

Пример на Python с библиотекой `websockets`:

```python
import asyncio
import json
import websockets

URL = "ws://<сервер>:9000/websocket"
QUERY = "get .name, state from * where state='run' format $to_json"

async def call(ws, id, action, params):
    await ws.send(json.dumps({"id": id, "action": action, "params": params}))
    return json.loads(await ws.recv())

async def main():
    async with websockets.connect(URL) as ws:
        print(await call(ws, 1, "login", {"login": "<логин>", "pass": "<пароль>"}))
        print(await call(ws, 2, "query", {"statement": QUERY}))

asyncio.run(main())
```

## Запись объектов

Один объект программа может записать без языка запросов. Поля передают в JSON, ссылки — путями, `format` не нужен:

```json
{"id": 3, "action": "create", "params": {"fields": {".name": "pump_6", ".folder": "/root/FP/PROJECT/station/north", ".pattern": "/root/FP/primitives/pump", "title": "Pump 6", "state": "stop", "power": 18.5, "labels": ["water", "main"]}}}
{"id": 4, "action": "update", "params": {"oid": "/root/FP/PROJECT/station/north/pump_6", "fields": {"state": "run", "reserve": "/root/FP/PROJECT/station/north/pump_2"}}}
{"id": 5, "action": "delete", "params": {"oid": "/root/FP/PROJECT/station/north/pump_6"}}
```

| `action` | Что делает |
|---|---|
| `create` | Создаёт объект. Если имя занято — ошибка `not_unique` |
| `edit_or_create` | Создаёт объект, а существующий изменяет. Параметры как у `create` |
| `update` | Изменяет поля. `null` очищает поле |
| `delete` | Удаляет объект |

В `oid` указывают OID или полный путь. Ответ — OID объекта. Если записать не удалось, приходит ошибка, а не `0`.

## Транзакция из нескольких сообщений

Когда новое значение зависит от прочитанного, программа начинает транзакцию, читает данные, вычисляет результат и записывает его. Все сообщения идут по одному соединению. В примере наработка `pump_1` увеличивается с 1200 до 1201 часа:

```json
{"id": 6, "action": "query", "params": {"statement": "transaction_start"}}
{"id": 7, "action": "query", "params": {"statement": "get hours from * where .path='/root/FP/PROJECT/station/north/pump_1' lock write format $to_json"}}
{"id": 8, "action": "query", "params": {"statement": "set hours=1201 in * where .path='/root/FP/PROJECT/station/north/pump_1' format $from_string"}}
{"id": 9, "action": "query", "params": {"statement": "transaction_commit"}}
```

| Запрос | Что делает |
|---|---|
| `transaction_start` | Начинает транзакцию |
| `transaction_commit` | Применяет все изменения вместе |
| `transaction_rollback` | Отменяет все изменения транзакции |

До `transaction_commit` новые значения не видны в ответах `get`. Если соединение закрыто раньше, изменения не применяются. Действия `create`, `update` и `delete` тоже входят в транзакцию.

Ошибка в одном из сообщений не отменяет остальные: получив её, отправьте `transaction_rollback`.

`lock write` в конце `get`, перед `format`, блокирует найденные объекты до конца транзакции. Другая программа, которая запросит их с `lock write`, получит ответ только после этого, поэтому две программы не перезапишут результат друг друга. Запросы без `lock` не ждут, так что указывайте его во всех программах, которые изменяют эти объекты. `lock` используют только внутри транзакции.

| Блокировка | Когда нужна | Кто ждёт |
|---|---|---|
| `lock read` | Прочитанные данные не должны измениться до конца транзакции | Запросы с `lock write` |
| `lock write` | Объекты будут изменены | Запросы с `lock read` и `lock write` |

В `set` и `insert` блокировку тоже пишут перед `format`, в `delete` — в конце запроса: `set hours=1201 in * where … lock write format $from_string`.

## Подписка на изменения

Чтобы не повторять запрос по таймеру, подпишитесь на него. Перед `get` ставят `subscribe` и имя подписки:

```sql
subscribe 'pumps' get .name, state from * where .pattern=$oid('/root/FP/primitives/pump') format $to_json
```

Ответ `ok` означает, что подписка принята. Сервер присылает все найденные объекты, затем — каждое изменение. Имя подписки приходит в `id`:

```json
{"id": "pumps", "type": "ok", "result": {"action": "update", "oid": "{131165,3}", "fields": {"state": "stop"}}}
```

| `action` | Когда приходит | `fields` |
|---|---|---|
| `create` | Объект найден при подписке, создан или стал подходить под условие | Все поля из `get` |
| `update` | Изменилось поле из `get` | Только изменившиеся поля |
| `delete` | Объект удалён или перестал подходить под условие | Пусто |

В конце подписки можно указать параметры, по одному или вместе, в любом порядке:

| Параметр | Что меняет |
|---|---|
| `stateless` | Найденные объекты при подписке не присылаются, приходят только изменения |
| `no_feedback` | Не приходят изменения, сделанные через это же соединение. Нужен программе, которая и читает, и записывает: она не получит в ответ свою же запись |
| `format $to_json` | Вид значений, как в `get` |

```sql
subscribe 'pumps' get .name, state from * where .pattern=$oid('/root/FP/primitives/pump') stateless no_feedback format $to_json
```

Чтобы следить за одним объектом, укажите его путь единственным условием:

```sql
subscribe 'pump_1' get .name, state from * where .path='/root/FP/PROJECT/station/north/pump_1' format $to_json
```

Подписка сохранится и после переименования объекта. Если объекта с таким путём нет, вместо `ok` придёт ошибка `invalid_path`.

`order by`, `group by` и `page` в подписке не пишут. Папку в условии задают через `.folder=` или `.fp_path like`. Отменить подписку — `unsubscribe 'pumps'`.

## Программа в Docker-контейнере

Подписка подходит для постоянно работающей программы. Эта держит текущее состояние насосов и выводит каждое изменение. После обрыва связи она подключается заново и снова получает все насосы.

`app.py`:

```python
import asyncio
import json
import os

import websockets

URL = os.environ["FP_URL"]
LOGIN = {"login": os.environ["FP_LOGIN"], "pass": os.environ["FP_PASSWORD"]}
QUERY = """
subscribe 'pumps' get .name, state, power
from project
where .pattern=$oid('/root/FP/primitives/pump')
format $to_json
"""

async def send(ws, id, action, params):
    await ws.send(json.dumps({"id": id, "action": action, "params": params}))

def apply(pumps, event):
    if event["action"] == "delete":
        pump = pumps.pop(event["oid"], {})
    else:
        pump = pumps.setdefault(event["oid"], {})
        pump.update(event["fields"])
    print(event["action"], pump, flush=True)

async def session():
    pumps = {}
    async with websockets.connect(URL, max_size=None) as ws:
        await send(ws, 1, "login", LOGIN)
        await send(ws, 2, "query", {"statement": QUERY})
        async for text in ws:
            message = json.loads(text)
            if message["type"] == "error":
                raise RuntimeError(message["result"])
            if message["id"] == "pumps":
                apply(pumps, message["result"])

async def main():
    while True:
        try:
            await session()
        except (OSError, websockets.WebSocketException) as error:
            print("connection lost:", error, flush=True)
        await asyncio.sleep(5)

asyncio.run(main())
```

- Ответы на запросы и события подписки приходят в одно соединение, поэтому все сообщения разбирает один цикл.
- `max_size=None` снимает ограничение библиотеки на размер сообщения, 1 МБ: ответ на большой запрос может быть больше.
- При ошибке входа или запроса программа завершается с текстом ошибки, а Docker запускает её снова. Исправьте `.env` или запрос и повторите `docker compose up -d --build`.

`Dockerfile`:

```dockerfile
FROM python:3.12-slim
WORKDIR /src
RUN pip install --no-cache-dir websockets==15.0.1
COPY app.py .
CMD ["python", "app.py"]
```

`docker-compose.yaml`:

```yaml
services:
  pump_watch:
    build: .
    env_file: .env
    restart: unless-stopped
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

`.env` — адрес и учётная запись:

```ini
FP_URL=ws://<сервер>:9000/websocket
FP_LOGIN=<логин>
FP_PASSWORD='<пароль>'
```

Пароль оставьте в одинарных кавычках: без них символы `$` и `#` могут исказить его.

Если FACEPLATE работает на том же компьютере, вместо `<сервер>` укажите `host.docker.internal`: `localhost` внутри контейнера — это сам контейнер.

Запустите программу и откройте её вывод:

```bash
docker compose up -d --build
docker compose logs -f
```

```text
create {'.name': 'pump_1', 'power': 15.5, 'state': 'run'}
create {'.name': 'pump_2', 'power': 15.5, 'state': 'stop'}
…
update {'.name': 'pump_2', 'power': 15.5, 'state': 'run'}
```

# Заключение

| Задача | Что использовать |
|---|---|
| Прочитать данные один раз | `query` с запросом `get … format $to_json` |
| Получать изменения | `query` с запросом `subscribe` |
| Записать один объект | `create`, `edit_or_create`, `update`, `delete` |
| Прочитать, вычислить и записать без вмешательства других программ | `transaction_start`, `get … lock write`, `set`, `transaction_commit` |
| Изменить много объектов по условию | `query` с запросом `set`, см. [«Изменение данных»](ecomet_query.md#изменение-данных) |

Порядок работы:

1. Заведите пользователя для программы.
2. Отладьте запрос в окне **query**.
3. Подключитесь, отправьте `login`, затем запрос.
4. Проверяйте `type` и содержимое каждого ответа.
