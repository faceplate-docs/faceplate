# ECOMET queries from an external program

For the integration developer: how your own program can read project objects, write them and receive changes over WebSocket.

# Contents

- [Glossary](#glossary)
- [Introduction](#introduction)
- [Main part](#main-part)
    - [Connection and first query](#connection-and-first-query)
    - [Writing objects](#writing-objects)
    - [Transaction of several messages](#transaction-of-several-messages)
    - [Subscribing to changes](#subscribing-to-changes)
    - [Program in a Docker container](#program-in-a-docker-container)
- [Conclusion](#conclusion)

# Glossary

| Term | Meaning |
|---|---|
| WebSocket | A permanent connection through which a program and the server exchange messages in both directions |
| Subscription | A query after which the server itself sends the found objects and every change in them |
| OID | Internal object number such as `{131165,1}`. It does not change when the object is renamed or moved |

# Introduction

An external program — a report, an accounting system, a data handler — works with a FACEPLATE project through one WebSocket connection. Through it the program runs queries in the [ECOMET language](ecomet_query.md), writes objects and subscribes to changes.

The program can work with any objects of the database, not only pumps: the examples use them, see [Example data](ecomet_query.md#example-data). For other objects use your own type and fields, see [Object type and fields](ecomet_query.md#object-type-and-fields). It is easier to debug a query in the [**query** window](ecomet_query.md#first-query-in-the-query-window) first and then move it to the program.

Create a separate user for the program with only the necessary rights, see [Roles and access rights](../../access/roles.md). Objects this user may not read do not get into answers and subscriptions, and `create`, `update` and `delete` without the right to write return the error `access_denied`.

# Main part

## Connection and first query

The address is `ws://<server>:9000/websocket`. The exchange uses JSON messages: first the login, then queries in the same connection. Ports and HTTPS are described in [Ports, HTTPS and node certificate](../../administration/network/network.md).

```json
{"id": 1, "action": "login", "params": {"login": "<login>", "pass": "<password>"}}
{"id": 2, "action": "query", "params": {"statement": "get .name, state from * where state='run' format $to_json"}}
```

The answer comes with the same `id`. On success `type` is `ok` and the data is in `result`; on an error `type` is `error` and `result` holds its text. If several queries separated by `;` are sent, `type` is `ok` and the error stands in `result` in place of the answer, for example `"{error,no_base_conditions}"`: check every answer.

```json
{"id": 2, "type": "ok", "result": [[".name", "state"], ["pump_1", "run"], ["pump_3", "run"], ["pump_5", "run"]]}
```

The form of the answer to different queries is shown in the section [Query from a script](ecomet_query.md#query-from-a-script), error messages are in the section [Rights and error messages](ecomet_query.md#rights-and-error-messages).

An example in Python with the `websockets` library:

```python
import asyncio
import json
import websockets

URL = "ws://<server>:9000/websocket"
QUERY = "get .name, state from * where state='run' format $to_json"

async def call(ws, id, action, params):
    await ws.send(json.dumps({"id": id, "action": action, "params": params}))
    return json.loads(await ws.recv())

async def main():
    async with websockets.connect(URL) as ws:
        print(await call(ws, 1, "login", {"login": "<login>", "pass": "<password>"}))
        print(await call(ws, 2, "query", {"statement": QUERY}))

asyncio.run(main())
```

## Writing objects

A program can write a single object without the query language. Fields are passed in JSON, links as paths, `format` is not needed:

```json
{"id": 3, "action": "create", "params": {"fields": {".name": "pump_6", ".folder": "/root/FP/PROJECT/station/north", ".pattern": "/root/FP/primitives/pump", "title": "Pump 6", "state": "stop", "power": 18.5, "labels": ["water", "main"]}}}
{"id": 4, "action": "update", "params": {"oid": "/root/FP/PROJECT/station/north/pump_6", "fields": {"state": "run", "reserve": "/root/FP/PROJECT/station/north/pump_2"}}}
{"id": 5, "action": "delete", "params": {"oid": "/root/FP/PROJECT/station/north/pump_6"}}
```

| `action` | What it does |
|---|---|
| `create` | Creates an object. If the name is in use — the error `not_unique` |
| `edit_or_create` | Creates an object, and changes an existing one. The parameters are the same as for `create` |
| `update` | Changes fields. `null` clears a field |
| `delete` | Deletes an object |

`oid` holds an OID or a full path. The answer is the OID of the object. If the write fails, an error comes, not `0`.

## Transaction of several messages

When a new value depends on the one that was read, the program starts a transaction, reads the data, calculates the result and writes it. All messages go through one connection. In the example, the running hours of `pump_1` grow from 1200 to 1201:

```json
{"id": 6, "action": "query", "params": {"statement": "transaction_start"}}
{"id": 7, "action": "query", "params": {"statement": "get hours from * where .path='/root/FP/PROJECT/station/north/pump_1' lock write format $to_json"}}
{"id": 8, "action": "query", "params": {"statement": "set hours=1201 in * where .path='/root/FP/PROJECT/station/north/pump_1' format $from_string"}}
{"id": 9, "action": "query", "params": {"statement": "transaction_commit"}}
```

| Query | What it does |
|---|---|
| `transaction_start` | Starts a transaction |
| `transaction_commit` | Applies all changes together |
| `transaction_rollback` | Cancels all changes of the transaction |

Until `transaction_commit`, the new values are not visible in `get` answers. If the connection is closed earlier, the changes are not applied. The actions `create`, `update` and `delete` are also part of the transaction.

An error in one of the messages does not cancel the others: when you receive it, send `transaction_rollback`.

`lock write` at the end of `get`, before `format`, locks the found objects until the end of the transaction. Another program that requests them with `lock write` gets an answer only after that, so two programs do not overwrite each other's result. Queries without `lock` do not wait, so use it in every program that changes these objects. `lock` is used only inside a transaction.

| Lock | When it is needed | Who waits |
|---|---|---|
| `lock read` | The data that was read must not change until the end of the transaction | Queries with `lock write` |
| `lock write` | The objects will be changed | Queries with `lock read` and `lock write` |

In `set` and `insert` the lock is also written before `format`, in `delete` — at the end of the query: `set hours=1201 in * where … lock write format $from_string`.

## Subscribing to changes

To avoid repeating a query on a timer, subscribe to it. `subscribe` and the subscription name are put before `get`:

```sql
subscribe 'pumps' get .name, state from * where .pattern=$oid('/root/FP/primitives/pump') format $to_json
```

The answer `ok` means that the subscription is accepted. The server sends all found objects and then every change. The subscription name comes in `id`:

```json
{"id": "pumps", "type": "ok", "result": {"action": "update", "oid": "{131165,3}", "fields": {"state": "stop"}}}
```

| `action` | When it comes | `fields` |
|---|---|---|
| `create` | The object was found on subscribing, was created or began to match the condition | All fields from `get` |
| `update` | A field from `get` changed | Only the changed fields |
| `delete` | The object was deleted or no longer matches the condition | Empty |

Parameters can be given at the end of a subscription, one or several together, in any order:

| Parameter | What it changes |
|---|---|
| `stateless` | The found objects are not sent on subscription, only changes come |
| `no_feedback` | Changes made through the same connection do not come. A program that both reads and writes needs it: it does not get its own write back |
| `format $to_json` | The form of the values, as in `get` |

```sql
subscribe 'pumps' get .name, state from * where .pattern=$oid('/root/FP/primitives/pump') stateless no_feedback format $to_json
```

To follow one object, give its path as the only condition:

```sql
subscribe 'pump_1' get .name, state from * where .path='/root/FP/PROJECT/station/north/pump_1' format $to_json
```

The subscription continues after the object is renamed. If there is no object with this path, the error `invalid_path` comes instead of `ok`.

`order by`, `group by` and `page` are not written in a subscription. A folder in the condition is set with `.folder=` or `.fp_path like`. To cancel the subscription — `unsubscribe 'pumps'`.

## Program in a Docker container

A subscription suits a program that runs all the time. This one keeps the current state of the pumps and prints every change. After a connection loss it connects again and receives all pumps anew.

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

- Answers to queries and subscription events come through one connection, so one loop handles all messages.
- `max_size=None` removes the library limit on the message size, 1 MB: the answer to a large query can be bigger.
- On a login or query error the program stops with the error text, and Docker starts it again. Correct `.env` or the query and repeat `docker compose up -d --build`.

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

`.env` — the address and the account:

```ini
FP_URL=ws://<server>:9000/websocket
FP_LOGIN=<login>
FP_PASSWORD='<password>'
```

Keep the password in single quotes: without them the characters `$` and `#` can corrupt it.

If FACEPLATE runs on the same computer, specify `host.docker.internal` instead of `<server>`: `localhost` inside a container is the container itself.

Start the program and open its output:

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

# Conclusion

| Task | What to use |
|---|---|
| Read data once | `query` with `get … format $to_json` |
| Receive changes | `query` with `subscribe` |
| Write one object | `create`, `edit_or_create`, `update`, `delete` |
| Read, calculate and write without interference from other programs | `transaction_start`, `get … lock write`, `set`, `transaction_commit` |
| Change many objects by a condition | `query` with `set`, see [Changing data](ecomet_query.md#changing-data) |

Procedure:

1. Create a user for the program.
2. Debug the query in the **query** window.
3. Connect, send `login` and then the query.
4. Check `type` and the content of every answer.
