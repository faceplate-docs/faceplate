# Сыртқы бағдарламадан ECOMET сұраулары

Бұл құжат интеграция әзірлеушісіне арналған: өз бағдарламаңыз WebSocket арқылы жоба нысандарын қалай оқи, жаза және олардың өзгерістерін қалай ала алады.

# Мазмұны

- [Терминдер сөздігі](#терминдер-сөздігі)
- [Кіріспе](#кіріспе)
- [Негізгі бөлім](#негізгі-бөлім)
    - [Қосылу және алғашқы сұрау](#қосылу-және-алғашқы-сұрау)
    - [Нысандарды жазу](#нысандарды-жазу)
    - [Бірнеше хабарламадан тұратын транзакция](#бірнеше-хабарламадан-тұратын-транзакция)
    - [Өзгерістерге жазылу](#өзгерістерге-жазылу)
    - [Docker контейнеріндегі бағдарлама](#docker-контейнеріндегі-бағдарлама)
- [Қорытынды](#қорытынды)

# Терминдер сөздігі

| Термин | Мағынасы |
|---|---|
| WebSocket | Бағдарлама мен сервер екі бағытта хабарлама алмасатын тұрақты қосылым |
| Жазылым | Сервер табылған нысандарды және олардың әр өзгерісін өзі жіберіп тұратын сұрау |
| OID | Нысанның `{131165,1}` түріндегі ішкі нөмірі. Нысанның атауы өзгерсе де, ол басқа бумаға көшірілсе де, өзгермейді |

# Кіріспе

Сыртқы бағдарлама — есеп, есепке алу жүйесі, деректерді өңдеуші — FACEPLATE жобасымен бір WebSocket қосылымы арқылы жұмыс істейді. Сол қосылым арқылы ол [ECOMET тілінде](ecomet_query.md) сұрауларды орындайды, нысандарды жазады және өзгерістерге жазылады.

Бағдарламаға тек сорғылар емес, дерекқордың кез келген нысандары қолжетімді: мысалдар ғана сорғыларға құрылған, қараңыз: [«Мысал деректері»](ecomet_query.md#мысал-деректері). Басқа нысандар үшін өз типіңіз бен өрістеріңізді қойыңыз, қараңыз: [«Нысанның типі мен өрістері»](ecomet_query.md#нысанның-типі-мен-өрістері). Сұрауды алдымен [**query** терезесінде](ecomet_query.md#query-терезесіндегі-алғашқы-сұрау) тексеріп дәлдеп, содан кейін бағдарламаға көшірген ыңғайлы.

Бағдарлама үшін тек қажетті құқықтары бар бөлек пайдаланушы жасаңыз, қараңыз: [«Рөлдер және кіру құқықтары»](../../access/roles.md). Оның оқуға құқығы жоқ нысандар жауапқа да, жазылымға да түспейді, ал жазу құқығы болмаса, `create`, `update` және `delete` `access_denied` қатесін қайтарады.

# Негізгі бөлім

## Қосылу және алғашқы сұрау

Мекенжай — `ws://<сервер>:9000/websocket`. Алмасу JSON хабарламаларымен жүреді: біріншісі — кіру, содан кейін сол қосылымдағы сұраулар. Порттар мен HTTPS [«Порттар, HTTPS және түйін сертификаты»](../../administration/network/network.md) құжатында сипатталған.

```json
{"id": 1, "action": "login", "params": {"login": "<логин>", "pass": "<құпиясөз>"}}
{"id": 2, "action": "query", "params": {"statement": "get .name, state from * where state='run' format $to_json"}}
```

Жауап сол `id`-мен келеді. Сәтті болса, `type` — `ok`, ал деректер `result` ішінде; қате болса, `type` — `error`, ал `result` ішінде оның мәтіні болады. `;` арқылы бірнеше сұрау жіберілсе, `type` — `ok`, ал қате `result` ішінде жауаптың орнында тұрады, мысалы `"{error,no_base_conditions}"`: әр жауапты тексеріңіз.

```json
{"id": 2, "type": "ok", "result": [[".name", "state"], ["pump_1", "run"], ["pump_3", "run"], ["pump_5", "run"]]}
```

Әртүрлі сұраулардың жауап түрі [«Скрипттен сұрау»](ecomet_query.md#скрипттен-сұрау) бөлімінде, қате хабарламалары [«Құқықтар және қате хабарламалары»](ecomet_query.md#құқықтар-және-қате-хабарламалары) бөлімінде көрсетілген.

`websockets` кітапханасымен Python тіліндегі мысал:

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
        print(await call(ws, 1, "login", {"login": "<логин>", "pass": "<құпиясөз>"}))
        print(await call(ws, 2, "query", {"statement": QUERY}))

asyncio.run(main())
```

## Нысандарды жазу

Бағдарлама бір нысанды сұрау тілінсіз жаза алады. Өрістер JSON түрінде, сілтемелер жол түрінде беріледі, `format` қажет емес:

```json
{"id": 3, "action": "create", "params": {"fields": {".name": "pump_6", ".folder": "/root/FP/PROJECT/station/north", ".pattern": "/root/FP/primitives/pump", "title": "Pump 6", "state": "stop", "power": 18.5, "labels": ["water", "main"]}}}
{"id": 4, "action": "update", "params": {"oid": "/root/FP/PROJECT/station/north/pump_6", "fields": {"state": "run", "reserve": "/root/FP/PROJECT/station/north/pump_2"}}}
{"id": 5, "action": "delete", "params": {"oid": "/root/FP/PROJECT/station/north/pump_6"}}
```

| `action` | Не істейді |
|---|---|
| `create` | Нысан жасайды. Мұндай атау бұрыннан бар болса — `not_unique` қатесі |
| `edit_or_create` | Нысан жасайды, ал бар нысанды өзгертеді. Параметрлері `create` сияқты |
| `update` | Өрістерді өзгертеді. `null` өрісті тазартады |
| `delete` | Нысанды жояды |

`oid` ішінде OID немесе толық жол көрсетіледі. Жауап — нысанның OID-і. Жазу мүмкін болмаса, `0` емес, қате келеді.

## Бірнеше хабарламадан тұратын транзакция

Жаңа мән оқылған мәнге тәуелді болса, бағдарлама транзакцияны бастайды, деректерді оқиды, нәтижені есептейді және жазады. Барлық хабарлама бір қосылым арқылы жіберіледі. Мысалда `pump_1` жұмыс істеген сағат саны 1200-ден 1201-ге артады:

```json
{"id": 6, "action": "query", "params": {"statement": "transaction_start"}}
{"id": 7, "action": "query", "params": {"statement": "get hours from * where .path='/root/FP/PROJECT/station/north/pump_1' lock write format $to_json"}}
{"id": 8, "action": "query", "params": {"statement": "set hours=1201 in * where .path='/root/FP/PROJECT/station/north/pump_1' format $from_string"}}
{"id": 9, "action": "query", "params": {"statement": "transaction_commit"}}
```

| Сұрау | Не істейді |
|---|---|
| `transaction_start` | Транзакцияны бастайды |
| `transaction_commit` | Барлық өзгерісті бірге қолданады |
| `transaction_rollback` | Транзакцияның барлық өзгерісін болдырмайды |

`transaction_commit` жіберілгенге дейін жаңа мәндер `get` жауаптарында көрінбейді. Қосылым одан бұрын жабылса, өзгерістер қолданылмайды. `create`, `update` және `delete` әрекеттері де транзакцияға кіреді.

Хабарламалардың біріндегі қате қалғандарын болдырмайды деген сөз емес: қате келсе, `transaction_rollback` жіберіңіз.

`get` соңында, `format` алдында жазылған `lock write` табылған нысандарды транзакция аяқталғанша бұғаттайды. Оларды `lock write` арқылы сұраған басқа бағдарлама жауапты содан кейін ғана алады, сондықтан екі бағдарлама бір-бірінің нәтижесін қайта жазып жібермейді. `lock` жоқ сұраулар күтпейді, сондықтан оны осы нысандарды өзгертетін барлық бағдарламада көрсетіңіз. `lock` тек транзакция ішінде қолданылады.

| Бұғаттау | Қашан қажет | Кім күтеді |
|---|---|---|
| `lock read` | Оқылған деректер транзакция аяқталғанша өзгермеуі керек | `lock write` бар сұраулар |
| `lock write` | Нысандар өзгертіледі | `lock read` және `lock write` бар сұраулар |

`set` пен `insert` сұрауларында да бұғаттау `format` алдында, ал `delete` сұрауында соңында жазылады: `set hours=1201 in * where … lock write format $from_string`.

## Өзгерістерге жазылу

Сұрауды таймер бойынша қайталамау үшін оған жазылыңыз. `get` алдына `subscribe` және жазылым атауы қойылады:

```sql
subscribe 'pumps' get .name, state from * where .pattern=$oid('/root/FP/primitives/pump') format $to_json
```

`ok` жауабы жазылым қабылданғанын білдіреді. Сервер барлық табылған нысандарды, содан кейін әр өзгерісті жібереді. Жазылым атауы `id` ішінде келеді:

```json
{"id": "pumps", "type": "ok", "result": {"action": "update", "oid": "{131165,3}", "fields": {"state": "stop"}}}
```

| `action` | Қашан келеді | `fields` |
|---|---|---|
| `create` | Нысан жазылу кезінде табылды, жасалды немесе шартқа сәйкес келе бастады | `get` ішіндегі барлық өрістер |
| `update` | `get` ішіндегі өріс өзгерді | Тек өзгерген өрістер |
| `delete` | Нысан жойылды немесе шартқа сәйкес келмей қалды | Бос |

Жазылымның соңында параметрлерді біреуден немесе бірге, кез келген ретпен көрсетуге болады:

| Параметр | Нені өзгертеді |
|---|---|
| `stateless` | Жазылу кезінде табылған нысандар жіберілмейді, тек өзгерістер келеді |
| `no_feedback` | Осы қосылымның өзі арқылы жасалған өзгерістер келмейді. Әрі оқитын, әрі жазатын бағдарламаға қажет: ол өз жазбасын қайта алмайды |
| `format $to_json` | Мәндердің түрі, `get` сұрауындағыдай |

```sql
subscribe 'pumps' get .name, state from * where .pattern=$oid('/root/FP/primitives/pump') stateless no_feedback format $to_json
```

Бір нысанды бақылау үшін оның жолын жалғыз шарт ретінде көрсетіңіз:

```sql
subscribe 'pump_1' get .name, state from * where .path='/root/FP/PROJECT/station/north/pump_1' format $to_json
```

Нысанның атауы өзгергеннен кейін де жазылым сақталады. Мұндай жолы бар нысан болмаса, `ok` орнына `invalid_path` қатесі келеді.

Жазылымда `order by`, `group by` және `page` жазылмайды. Шартта бума `.folder=` немесе `.fp_path like` арқылы беріледі. Жазылымнан бас тарту — `unsubscribe 'pumps'`.

## Docker контейнеріндегі бағдарлама

Жазылым үнемі жұмыс істейтін бағдарламаға қолайлы. Бұл бағдарлама сорғылардың ағымдағы күйін сақтап, әр өзгерісті шығарады. Байланыс үзілгеннен кейін ол қайта қосылып, барлық сорғыларды қайтадан алады.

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

- Сұраулардың жауаптары мен жазылым оқиғалары бір қосылым арқылы келеді, сондықтан барлық хабарламаларды бір цикл өңдейді.
- `max_size=None` кітапхананың хабарлама өлшеміне қойған 1 МБ шектеуін алып тастайды: үлкен сұраудың жауабы одан үлкен болуы мүмкін.
- Кіру немесе сұрау қатесі болса, бағдарлама қате мәтінін шығарып, жұмысын тоқтатады, ал Docker оны қайта іске қосады. `.env` файлын немесе сұрауды түзетіп, `docker compose up -d --build` командасын қайталаңыз.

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

`.env` — мекенжай мен тіркелгі:

```ini
FP_URL=ws://<сервер>:9000/websocket
FP_LOGIN=<логин>
FP_PASSWORD='<құпиясөз>'
```

Құпиясөзді жалғыз тырнақшада қалдырыңыз: онсыз `$` және `#` таңбалары оны бұрмалауы мүмкін.

FACEPLATE сол компьютерде жұмыс істесе, `<сервер>` орнына `host.docker.internal` көрсетіңіз: контейнер ішіндегі `localhost` — контейнердің өзі.

Бағдарламаны іске қосып, журналын ашыңыз:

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

# Қорытынды

| Міндет | Не қолдану керек |
|---|---|
| Деректерді бір рет оқу | `get … format $to_json` сұрауы бар `query` |
| Өзгерістерді алу | `subscribe` сұрауы бар `query` |
| Бір нысанды жазу | `create`, `edit_or_create`, `update`, `delete` |
| Басқа бағдарламалардың араласуынсыз оқу, есептеу және жазу | `transaction_start`, `get … lock write`, `set`, `transaction_commit` |
| Шарт бойынша көп нысанды өзгерту | `set` сұрауы бар `query`, қараңыз: [«Деректерді өзгерту»](ecomet_query.md#деректерді-өзгерту) |

Жұмыс реті:

1. Бағдарлама үшін пайдаланушы жасаңыз.
2. Сұрауды **query** терезесінде тексеріп дәлдеңіз.
3. Қосылыңыз, `login`, содан кейін сұрауды жіберіңіз.
4. Әр жауаптың `type` мәні мен мазмұнын тексеріңіз.
