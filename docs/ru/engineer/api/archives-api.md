# API архивов

> Тип: справочник · Статус: на проверке

Чтение исторических данных: `read_archives`, `get_points`, `get_tags_archive`, `get_aggregates`.

Функции вызывают действием `application` [JSON API](README.md#функции-модулей). Как создать архив, описано в [«Архивах»](../archives.md).

## Понятия: archive, reference, storage, alias

| Понятие | Значение |
|---|---|
| archive | Объект-архив проекта. В API его задают полным путём, например `/root/FP/PROJECT/station/pressure_archive` |
| storage | База, в которой лежат значения. У каждой базы проекта своя база архивов |
| reference | Внутренний номер ряда значений в этой базе, поле объекта-архива. Клиенту он не нужен |
| alias | То, чем клиент назвал архив в запросе. Под этим же именем приходят его значения |

## Метки времени

Время задают числом миллисекунд с 1 января 1970 года UTC. Часовой пояс учитывает клиент. В JavaScript текущее время возвращает `Date.now()`.

## read_archives

Все значения за период. Модуль `fp_json`.

| Параметр | Значение |
|---|---|
| `archives` | Список путей архивов |
| `from` | Начало, мс |
| `to` | Конец, мс |

Вместо границы в `from` можно передать `"start"` или `"end"`. Тогда `to` означает длительность в миллисекундах: первые или последние данные такой длины.

```json
{"id": 20, "action": "application", "params": {
  "module": "fp_json", "function": "read_archives",
  "function_params": {
    "archives": ["/root/FP/PROJECT/station/pressure_archive"],
    "from": 1767225600000, "to": 1767229200000
  }
}}
```

Ответ — пары «время, значение» для каждого архива:

```json
{"/root/FP/PROJECT/station/pressure_archive": [
  [1767225600000, 4.2], [1767226215300, 4.3], [1767229200000, 4.3]
]}
```

- Архив хранит изменения, поэтому точки идут неравномерно. Между точками действует предыдущее значение.
- На начало периода всегда есть точка: если записи ровно в это время не было, подставляется действовавшее значение, а если архив ещё не писался, `null`.
- `null` означает, что достоверного числа нет, например не было связи с устройством.

## get_points

Значения нескольких архивов на один момент. Модуль `fp_json`, параметры `archives` и `ts`.

```json
{"archives": ["/root/FP/PROJECT/station/pressure_archive"], "ts": 1767225600000}
```

Ответ:

```json
{"/root/FP/PROJECT/station/pressure_archive": 4.2}
```

Если на этот момент данных ещё нет, вместо числа приходит строка `"undefined"`, а не `null`.

## get_tags_archive

Находит архивы, в которые пишутся поля тегов. Модуль `fp_json`. Параметр — объект «путь тега: список полей»:

```json
{"/root/FP/PROJECT/station/pressure": ["value"]}
```

Ответ:

```json
{
  "tags": {"/root/FP/PROJECT/station/pressure": {"value": "/root/FP/PROJECT/station/pressure_archive"}},
  "invalid_tags": []
}
```

- Находятся только архивы, у которых источник — сам тег. Архивы со скриптовым источником не попадают.
- Если архивов несколько, выбирается включённый.
- Если архива у поля нет, поля нет и в ответе.
- Если передать путь архива с полем `value`, вернётся он сам.
- В `invalid_tags` попадают несуществующие пути.

## get_aggregates

Среднее, минимум и другие [агрегаты](../aggregates.md) по интервалам. Модуль `fp_archive`.

| Параметр | Значение |
|---|---|
| `aggregates` | Список пар «путь архива, функция». Своя функция записывается как `"fp_aggregates:<имя>"` |
| `timestamps` | Границы интервалов по возрастанию, мс |

```json
{
  "aggregates": [["/root/FP/PROJECT/station/pressure_archive", "avg"]],
  "timestamps": [1767225600000, 1767229200000, 1767232800000]
}
```

Три границы задают два интервала. В ответе `values` ключ — конец интервала:

```json
{
  "values": {
    "1767229200000": {"/root/FP/PROJECT/station/pressure_archive": {"avg": 4.25}},
    "1767232800000": {"/root/FP/PROJECT/station/pressure_archive": {"avg": 4.31}}
  },
  "invalid": {}
}
```

Список доступных функций возвращает `get_available_aggregates`: `avg`, `min`, `max`, `integral`, `standard_deviation` и функции проекта.

## Вызов с фронта

Среднее за последний час в скрипте экрана:

```js
const connection = fp.rt.get_connection();
const archive = "/root/FP/PROJECT/station/pressure_archive";
const to = Date.now();
const from = to - 3600000;

connection.application("fp_archive", "get_aggregates",
    { aggregates: [[archive, "avg"]], timestamps: [from, to] },
    result => console.log(result.values[to][archive].avg),
    error => console.error(error),
    60000
);
```

В серверных скриптах архивы читают функцией `fp.api.archives_get`, см. [«Пользовательские скрипты»](../scripts.md).

## Ограничения

- `read_archives` возвращает все точки без прореживания. Длинный период делите на части или запрашивайте агрегаты.
- Память сеанса ограничена, см. `process_memory_limit` в [«Конфигурации»](../../admin/configuration.md#параметры-хранилища).
- Один несуществующий путь отменяет весь запрос `read_archives` или `get_points`: приходит ошибка с текстом `invalid_path`.
- Эти функции только читают. Значения в архив пишут источник архива или [скрипт](../archives.md#скриптовый-источник).
- Данные старше срока хранения удалены, см. [«Параметры хранилища»](../../admin/configuration.md#параметры-хранилища).

## См. также

- [Архивы](../archives.md)
- [Агрегаты](../aggregates.md)
- [API платформы](README.md)
