# Интеграция с Microsoft Power BI

> Тип: инструкция · Статус: на проверке

## Введение

Интеграция FACEPLATE/EMS с Power BI позволяет строить отчёты по архивам FACEPLATE. Power BI отправляет HTTP-запрос, FACEPLATE возвращает данные за нужный период.

### Архитектура решения

- **Источник (FACEPLATE/EMS):** Хранит архивы тегов (давление, температура, потребление энергии). Сервер FACEPLATE предоставляет API-интерфейс (REST), который принимает внешние запросы.
- **Транспорт (HTTP API):** Слой обмена данными. Power BI отправляет HTTP-запрос, содержащий ID параметров и временной интервал, а сервер возвращает данные (обычно в формате JSON).
- **Обработка (Power Query):** Внутри Power BI Desktop JSON-ответ разбирается, типы данных преобразуются, а списки разворачиваются в плоские таблицы.

### Что это даёт

- **Агрегация на стороне сервера:** Вместо миллионов исходных строк можно запрашивать средние значения, минутные или часовые. Отчёты работают быстрее.
- **Единое окно:** Можно совместить данные из SCADA с данными из ERP (например, 1С или SAP) для расчёта себестоимости или удельного расхода ресурсов.
- **Автоматизация:** Один раз настроенная модель данных будет обновляться нажатием одной кнопки или по расписанию в Power BI Service.

## Настройка REST API сервера в FACEPLATE

### Создание объекта HTTP сервера

Чтобы FACEPLATE принимал запросы Power BI, создайте объект типа `iot_http_server_connection`.

Основные настройки соединения:

| Поле | Значение | Описание |
|---|---|---|
| Endpoint | `/api/data` | Адрес, по которому доступно API |
| Method | `POST` | Параметры передаются в теле запроса |
| State | `RUN` | Сервер должен быть включён |

### Режимы обработки

#### Приём запроса (Request)

Выберите режим обработки JSON и задайте схему:

```json
{
  "from": $from,
  "to": $to,
  "archive": $archives,
  "step": $step
}
```

`$from`, `$to`, `$archives`, `$step` — переменные, через которые значения попадают в скрипт FACEPLATE.

Power BI будет формировать и отправлять JSON-объект в теле запроса. Вот что должно быть внутри:

- **from / to**: Даты в формате `YYYY-MM-DDTHH:mm:ss.SSS+TZ` (например, `2026-01-16T00:00:00.000+5`).
- **archive**: Массив полных путей к архивам (например, `/root/FP/PROJECT/block-A/pump-1/flow/archives/out_value`).
- **step**: Шаг агрегации в секундах. Для суточного анализа используйте 3600 (1 час), для месячного — 86400 (1 день).

#### Ответ на запрос (Response)

В поле Response выберите обработку через скрипт. В примере он написан на Erlang. Скрипт принимает JSON с временными границами и списком архивов, парсит даты и возвращает готовый набор данных.

Фрагмент кода:

```erlang
archive_handler:get_json(#{
    "from" => fp_util:parse_dt(From),
    "to" => fp_util:parse_dt(To),
    "archive" => Archive,
    "step" => Step
    })
```

Функция `fp_util:parse_dt()` из встроенного модуля `fp_util` переводит дату из ISO 8601 во внутренний формат системы.

Функция `archive_handler:get_json()` читает архивы и возвращает данные в JSON. Модуля `archive_handler` нет в поставке FACEPLATE, его нужно добавить в проект.

<!-- TODO: приложить исходный текст модуля archive_handler: в исходниках 4.0.7 его нет -->

### Проверка REST API сервера FACEPLATE

После завершения настройки серверной части проверьте API командой `curl`.

Пример запроса:

```bash
curl --location 'http://192.168.20.200:7080/api/data' \
  --header 'Content-Type: application/json' \
  --data '{"from": "2026-01-28T00:00:00.000+5", "to": "2026-01-29T00:00:00.000+5", "archive": ["/root/FP/PROJECT/block-A/pump-1/flow/archives/out_value", "/root/FP/PROJECT/block-A/pump-1/pressure/archives/out_value"], "step": 3600}'
```

## Настройка Power BI Desktop

Для получения данных необходимо использовать **Power Query**.

- Создайте **Пустой запрос** (**Get Data** → **Blank Query**).
- Откройте **Расширенный редактор** (**Advanced Editor**).
- Вставьте Power Query скрипт (M-language) из примера ниже.

### Пример Power Query скрипта

Скрипт для получения данных из одного архива. Например, расход одного насоса.

Тело скрипта (m-script):

```m
let
// === ПАРАМЕТРЫ ЗАПРОСА ===
DateFrom = "2026-01-28T00:00:00.000+5",
DateTo = "2026-01-29T23:59:59.000+5",
ArchivePath = "/root/FP/PROJECT/block-A/pump-1/flow/archives/out_value",
StepSeconds = 3600,
ApiUrl = "http://192.168.20.200:7080/api/data",
// === ФОРМИРОВАНИЕ ЗАПРОСА ===
body = Text.ToBinary("{
""from"": """ & DateFrom & """,
""to"": """ & DateTo & """,
""archive"": [""" & ArchivePath & """],
""step"": " & Number.ToText(StepSeconds) & "
}"),
// === ОТПРАВКА ЗАПРОСА ===
response = Web.Contents(ApiUrl, [
Headers = [#"Content-Type"="application/json"],
Content = body
]),
// === ОБРАБОТКА ОТВЕТА ===
json = Json.Document(response),
archiveData = Record.Field(json, ArchivePath),
// === ПРЕОБРАЗОВАНИЕ В ТАБЛИЦУ ===
toTable = Table.FromList(archiveData, Splitter.SplitByNothing()),
addTimestamp = Table.AddColumn(toTable, "Timestamp", each
if [Column1] is list and List.Count([Column1]) > 0 then [Column1]{0} else null
),
addValue = Table.AddColumn(addTimestamp, "Value", each
if [Column1] is list and List.Count([Column1]) > 1 then [Column1]{1} else null
),
removeColumn = Table.RemoveColumns(addValue, {"Column1"}),
// === ФИЛЬТРАЦИЯ NULL ЗНАЧЕНИЙ ===
filtered = Table.SelectRows(removeColumn, each [Value] <> null),
// === ПРЕОБРАЗОВАНИЕ TIMESTAMP В DATETIME ===
addDateTime = Table.AddColumn(filtered, "DateTime", each
#datetime(1970,1,1,0,0,0) + #duration(0,0,0,[Timestamp]/1000),
type datetime
),
// === УСТАНОВКА ТИПОВ ДАННЫХ ===
setTypes = Table.TransformColumnTypes(addDateTime, {
{"Timestamp", Int64.Type},
{"Value", type number}
}),
// === ПЕРЕУПОРЯДОЧИВАНИЕ КОЛОНОК ===
reordered = Table.ReorderColumns(setTypes, {"DateTime", "Timestamp", "Value"})
in
reordered
```

Результат:

| DateTime | Timestamp | Value |
| --- | --- | --- |
| 28.01.2026 01:00:00 | 1769281200000 | 0.332 |
| 28.01.2026 02:00:00 | 1769284800000 | 0.954 |

## Полезные советы

- **Часовые пояса**: FACEPLATE при обработке запроса использует часовой пояс сервера.
- **Формат даты**: Всегда пишите часы двумя цифрами: 00, а не 0.
- **Null-значения**: Если данных за какой-то период нет, API вернёт null. Скрипт из примера отбрасывает такие строки.
- **Структура элемента массива FACEPLATE:** Каждый элемент массива представляет собой массив из 3 элементов: `[timestamp, value, quality]`. В примере `quality` не используется.

## Внешние источники

- [Power BI Desktop](https://www.microsoft.com/ru-ru/power-platform/products/power-bi/desktop?market=ru) — бесплатное приложение для Windows, в котором строят отчёты Power BI
