# API объектов (CRUD)

> Тип: справочник · Статус: на проверке

Создание, чтение, изменение и удаление объектов через [JSON API](README.md).

В API используют полные пути: папка `station` из дерева Studio имеет путь `/root/FP/PROJECT/station`. Кроме пути у объекта есть внутренний идентификатор OID, строка вида `{131165,1}`. Его возвращает создание и поле `.oid` в запросе.

## Создание объекта

| Поле | Значение |
|---|---|
| `.name` | Имя, уникальное в папке |
| `.folder` | Папка, в которой создаётся объект |
| `.pattern` | Тип объекта |
| остальные | Поля этого типа |

```json
{"id": 10, "action": "create", "params": {"fields": {
  ".name": "pressure",
  ".folder": "/root/FP/PROJECT/station",
  ".pattern": "<путь типа>",
  "title": "Давление на входе"
}}}
```

В `result` приходит OID нового объекта. Путь типа узнайте у существующего объекта запросом `get $path($.pattern) from …`, см. [«Язык запросов»](../query-language.md#выбор-полей).

`edit_or_create` принимает те же поля. Если в папке уже есть объект с таким именем и типом, он изменяется, если нет — создаётся. Поля `.name`, `.folder` и `.pattern` обязательны. `create` в такой папке вернёт ошибку `not_unique`. Объект другого типа с тем же именем даёт ошибку `different_pattern`. Этот вызов удобен для повторяемой синхронизации.

Чтобы создать объект по прототипу вместе с содержимым, пользуйтесь Studio, см. [«Прототипы»](../prototypes.md).

## Чтение

Отдельного действия для чтения нет, поля читают [запросом](../query-language.md):

```json
{"id": 11, "action": "query", "params": {
  "statement": "get .oid, title, value from project where .path='/root/FP/PROJECT/station/pressure' format $to_json"
}}
```

Первая строка результата содержит имена полей, следующие — значения:

```json
[[".oid", "title", "value"], ["<OID>", "Давление на входе", 4.2]]
```

## Изменение полей

Передайте объект и только те поля, которые меняются. В `oid` можно указать идентификатор или полный путь:

```json
{"id": 12, "action": "update", "params": {
  "oid": "<OID>", "fields": {"title": "Давление, вход НС-1"}
}}
```

Запись в поле тега, связанное с контроллером, уходит в устройство, если [привязка](../connections/bindings.md) разрешает запись. Проверяйте такие вызовы на испытательном проекте.

## Удаление

```json
{"id": 13, "action": "delete", "params": {"oid": "<OID>"}}
```

Удаление нельзя отменить. Папка удаляется вместе с содержимым. На объект могут ссылаться экраны, архивы и скрипты: заранее проверьте, где он используется.

## Примеры

### Изменить уставку с экрана

```js
const connection = fp.rt.get_connection();
const path = "/root/FP/PROJECT/station/setpoint";

connection.get(`get .oid from project where .path='${ path }' format $to_json`,
    items => {
        if (!items.length) return console.error("объект не найден", path);
        connection.edit_object(items[0][".oid"], { value: 4.5 },
            () => console.log("записано"),
            error => console.error(error)
        );
    },
    error => console.error(error)
);
```

Метод `get` возвращает список объектов «поле: значение».

### Создать или обновить объект из внешней программы

Пример на Python с библиотекой `websockets`:

```python
import asyncio, json, websockets

async def call(ws, id, action, params):
    await ws.send(json.dumps({"id": id, "action": action, "params": params}))
    while True:
        answer = json.loads(await ws.recv())
        if answer.get("id") == id:
            if answer["type"] != "ok":
                raise RuntimeError(answer["result"])
            return answer["result"]

async def main():
    async with websockets.connect("wss://server1.fp:9443/websocket") as ws:
        await call(ws, 1, "login", {"login": "integration", "pass": "<пароль>"})
        oid = await call(ws, 2, "edit_or_create", {"fields": {
            ".name": "pressure",
            ".folder": "/root/FP/PROJECT/station",
            ".pattern": "<путь типа>",
            "title": "Давление на входе",
        }})
        print(oid)

asyncio.run(main())
```

<!-- TODO: пример на Python проверить с отдельным пользователем интеграции -->

## См. также

- [API платформы](README.md)
- [Язык запросов](../query-language.md)
- [Модель проекта](../project-model.md)
