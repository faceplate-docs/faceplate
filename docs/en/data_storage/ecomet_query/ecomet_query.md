# ECOMET query language

For the integration engineer: how to find, count and change any objects of the FACEPLATE database with a query. A query is run in the browser or in a script; connecting your own program is described in [ECOMET queries from an external program](ecomet_websocket.md).

# Contents

- [Glossary](#glossary)
- [Introduction](#introduction)
- [Main part](#main-part)
    - [Example data](#example-data)
    - [First query in the query window](#first-query-in-the-query-window)
    - [Object type and fields](#object-type-and-fields)
    - [Conditions](#conditions)
    - [Searching by folder and path](#searching-by-folder-and-path)
    - [Date and time](#date-and-time)
    - [Result columns](#result-columns)
    - [Sorting and pages](#sorting-and-pages)
    - [Totals and grouping](#totals-and-grouping)
    - [Alarms](#alarms)
    - [Typical tasks](#typical-tasks)
    - [Changing data](#changing-data)
    - [Query from a script](#query-from-a-script)
    - [Rights and error messages](#rights-and-error-messages)
- [Conclusion](#conclusion)

# Glossary

| Term | Meaning |
|---|---|
| ECOMET | The FACEPLATE database that stores the project |
| Object type | Defines the set of fields of an object: folder, primitive instance, alarm. In a query it is the `.pattern` field |
| Link | Value of a `link` field: points to another object |
| OID | Internal object number such as `{131165,1}`. It does not change when the object is renamed or moved |
| Index | A field setting that allows searching by the field directly, without going through the objects. It is set in the form of a primitive field, see [Primitives, section "Creating a Field"](../../project_objects/primitives/primitives.md#creating-a-field) |

# Introduction

The General View in Studio shows objects by folder. When a slice of the whole project is needed — equipment under repair, disabled connections, alarms for a day — it is obtained with a query to the ECOMET database. A query resembles SQL, but it searches for objects in the project tree rather than rows in tables.

If you know SQL: instead of `in (…)` write `or(…)`, instead of `join` follow a link, `reserve>state`, instead of `distinct` use `group by`, and calculate an average from `$sum` and `$count`. There is no filter by a total like `having`.

Everything in the database is stored as objects: equipment, folders, scripts, connections, archives, alarms, images, users. The query is the same for all of them, only the type and the fields change.

| Where to run | What for |
|---|---|
| The **query** window on the ECOMET management page | View data once, debug a condition |
| User script | Use the result in the project logic |
| [External program over WebSocket](ecomet_websocket.md) | Pass data to another system, receive changes |

You need access to the [ECOMET management page](../../administration/ecomet/ecomet.md#signing-in). For your own scripts you also need access to Studio (`http://<server>:9000/fp/studio`) under an account with the right to change the project.

# Main part

## Example data

The queries below were run on a small project with pumps. This is only an example: for other objects use your own type and fields. The project has the primitive `pump` and five pumps in the folders `/station/north` and `/station/south`:

| Object | `title` | `state` | `serial_no` | `power` | `in_service` | `hours` | `started_at` | `labels` | `reserve` |
|---|---|---|---|---|---|---|---|---|---|
| `north/pump_1` | Pump 1 | `run` | KSB-1001 | 15.5 | yes | 1200 | 01.12.2026 08:00 | water, main | `pump_2` |
| `north/pump_2` | Pump 2 | `stop` | KSB-1002 | 15.5 | yes | 300 | 10.12.2026 06:30 | water, reserve | — |
| `south/pump_3` | Pump 3 | `run` | GRF-2001 | 22 | yes | 4100 | 10.12.2026 09:15 | oil, main | `pump_4` |
| `south/pump_4` | Pump 4 | `repair` | GRF-2002 | 22 | no | 8700 | 20.11.2026 12:00 | oil, reserve | — |
| `south/pump_5` | Pump 5 | `run` | GRF-2003 | 30 | yes | 950 | 15.12.2026 10:00 | oil, main | — |

Fields of the primitive:

| Field | Type | Index |
|---|---|---|
| `state` | `string` | `simple` |
| `serial_no` | `string` | `simple`, `3gram` |
| `power` | `float` | — |
| `in_service` | `bool` | `simple` |
| `hours` | `integer` | `simple` |
| `started_at` | `integer`, milliseconds since 01.01.1970 UTC | `simple`, `datetime` |
| `labels` | `list` with the `string` subtype | `simple` |
| `reserve` | `link` | `simple` |

Time in the table is UTC.

## First query in the query window

Sign in to the ECOMET management page and press **query** at the bottom of the page.

![The query button on the ECOMET management page](images/ecomet_query_01_button.png)

Enter the query and press **Run**. The input field is stretched by its lower right corner.

```sql
get .name, title, state, power
from *
where .pattern=$oid('/root/FP/primitives/pump')
order by .name
```

![Query result: five pumps](images/ecomet_query_02_result.png)

| Part | Meaning |
|---|---|
| `get` | Which fields to show, separated by commas |
| `from *` | Search in all databases. One database — by name: `from project`. Databases with a common tag — in quotes: `from 'archive'`, the tags are in the `tags` field of the database. Names and tags can be listed with commas: `from project, 'archive'` |
| `where` | The condition, a mandatory part. Here — objects of the type `pump` |
| `order by`, `group by`, `page` | Sorting, grouping, page. Optional parts |
| `$oid('<path>')` | Turns a path into a link to an object. The path is full, starting from `/root` |

Keywords can be written in any case: `get` and `GET` are the same. Function names after `$`, as well as `true`, `false` and `none`, are written only in lower case. Field names and values are case-sensitive. Text is put in single quotes, and so is a field name that matches a keyword: `'group'`, `'page'`. A comment is `/* … */` or `--` up to the end of the line.

The **query** window is intended for viewing data. A `set` run there is also applied at once, so make changes [from a script](#query-from-a-script) or [from an external program](ecomet_websocket.md).

## Object type and fields

Almost every query starts with a type. The general form is:

```sql
get <fields>
from *
where and(.pattern=$oid('<type path>'), <condition>)
```

Paths of the types needed most often:

| What to find | Path in `$oid('…')` |
|---|---|
| Primitive instances | `/root/FP/primitives/<primitive>` |
| Prototype instances | `/root/FP/prototypes/<prototype>/fields` |
| Project folders | `/root/.patterns/FOLDER` |
| User scripts | `/root/.patterns/user_script` |
| Calculations | `/root/.patterns/calculation` |
| PLC connections | `/root/.patterns/plc_connection` |
| IoT connections | `/root/.patterns/iot_connection` |
| Archives | `/root/.patterns/ARCHIVE` |
| Alarms and messages | `/root/.patterns/alarm` |
| Images | `/root/.patterns/IMAGE` |
| Users | `/root/.patterns/.user` |
| Roles | `/root/.patterns/.usergroup` |

These are not all the types. The full list, including the primitives and prototypes of the project, is given by the query:

```sql
get .path from * where .pattern=$oid('/root/.patterns/.pattern') order by .path
```

The prototype itself stores a sample of its content — an object of the same type. To keep it out of the result, add a project folder to the prototype type, see [Searching by folder and path](#searching-by-folder-and-path).

If the object is known but its type is not, a query on the object path shows it:

```sql
get .name, .pattern from * where .path='/root/FP/PROJECT/station/north/pump_1'
```

The `.pattern` column holds the type path, in the example `/root/FP/primitives/pump`. The fields of any type, with their types and indexes, are inside it, so the type path is put in `.folder`:

```sql
get .name, type, subtype, index from * where .folder=$oid('/root/FP/primitives/pump')
```

When the field names are unknown, a script or an [external program](ecomet_websocket.md) can get all fields of an object at once:

```sql
get * from * where .path='/root/FP/PROJECT/station/north/pump_1' format $to_json
```

Each row of the answer is one object with all its fields, and the column is named `1`. Other columns are not listed next to `*`.

Some types are created on the basis of others. The condition `.pattern=` finds objects of the given type and of all types created on its basis, so a general type covers the whole group at once:

| Type in the condition | What it finds |
|---|---|
| `/root/.patterns/fp_primitive` | Instances of all primitives |
| `/root/FP/primitives/pump` | Instances of the primitive `pump` only |
| `/root/.patterns/plc_connection` | PLC connections of all protocols |
| `/root/.patterns/plc_modbus_connection` | Modbus connections only |
| `/root/.patterns/iot_connection` | IoT connections of all kinds |

The field `parent_pattern` shows what each type is based on:

```sql
get .name, parent_pattern from * where .pattern=$oid('/root/.patterns/.pattern') order by .name
```

If only objects of the type itself are needed, without the types created on its basis, use `.pattern:=`. No second condition is needed next to it:

```sql
get .name, .folder from * where .pattern:=$oid('/root/.patterns/FOLDER')
```

Besides the fields of its type, a project object has common ones:

| Field | Value |
|---|---|
| `.name` | Name |
| `.folder` | The folder that holds the object (link) |
| `.pattern` | Type (link) |
| `.path`, `.fp_path` | Full path. They differ in how they are searched, see [Searching by folder and path](#searching-by-folder-and-path) |
| `.oid` | OID |
| `.ts` | Creation time, nanoseconds since 01.01.1970 UTC |
| `title`, `comment` | Title and comment |

## Conditions

The operator is chosen by the field index. Operators without a colon search by index. Operators with a colon check the values of the found objects one by one and work with any field.

| Operator | What it finds | Index required |
|---|---|---|
| `=` | Exact match | `simple` |
| `like` | Similar text: it has all the three-character combinations of the fragment, their order is not checked. The fragment has at least three characters, case does not matter | `3gram` |
| `[ … : … ]` | A time interval, see [Date and time](#date-and-time) | `datetime` |
| `:=`, `:<>` | Equal, not equal | — |
| `:>`, `:>=`, `:<`, `:=<` | Greater, greater or equal, less, less or equal | — |
| `:like` | An exact text fragment of any length, case-sensitive | — |

If the field does not have the required index, the query runs without an error but finds nothing. That is why `power=22` returns an empty result, while `power:=22` returns `pump_3` and `pump_4`.

Operators with a colon are not enough on their own: there must be an index condition next to them, usually a type or a folder. It defines which objects to check, and the narrower it is, the faster the answer.

```sql
get .name, power
from *
where and(.pattern=$oid('/root/FP/primitives/pump'), power:>20, power:<30)
```

In the example — `pump_3` and `pump_4`.

When comparing, keep in mind:

- An empty value is greater than any number: a pump with no power filled in also gets into `power:>20`. To skip it, add `:<>none`.
- Numbers are written without quotes. `hours:<'1000'` compares a number with text and finds all pumps.
- `>`, `<`, `>=` and `=<` are always preceded by a colon: `hours:>1000`. Instead of `not`, write `:<>` or `andnot`.
- To the right of the operator there is a value, not another field. To compare two fields, get both and compare them in a script or program.
- Text is compared alphabetically: `.name:>='pump_2', .name:=<'pump_4'` finds the pumps from the second to the fourth.
- For a list, `:<>` checks every item, so `labels:<>'main'` also finds `water, main`. Objects without the label are found by `andnot`: `andnot(.pattern=$oid('/root/FP/primitives/pump'), labels='main')` — `pump_2` and `pump_4`.

```sql
get .name, power
from *
where and(.pattern=$oid('/root/FP/primitives/pump'), power:>20, power:<>none)
```

Conditions are combined with functions, which can be nested:

| Notation | Meaning | Example | Result |
|---|---|---|---|
| `and(A, B, …)` | All conditions | `and(state='run', in_service=true)` | `pump_1`, `pump_3`, `pump_5` |
| `or(A, B, …)` | At least one | `or(state='stop', state='repair')` | `pump_2`, `pump_4` |
| `andnot(A, B)` | A except B | `andnot(.pattern=$oid('/root/FP/primitives/pump'), state='run')` | `pump_2`, `pump_4` |

In `or`, every branch needs an index condition:

```sql
get .name
from *
where or(
    state='run',
    and(.pattern=$oid('/root/FP/primitives/pump'), power:>20)
)
```

How to write a value:

| Field type | Notation | Example |
|---|---|---|
| `string` | In quotes. A quote inside the text is `\'` | `state='run'` |
| `integer`, `float` | Without quotes, with a decimal point | `hours=1200`, `power:>15.5` |
| `bool` | `true`, `false` without quotes | `in_service=false` |
| `link` | `$oid('<path>')` | `reserve=$oid('/root/FP/PROJECT/station/north/pump_2')` |
| `list` | One list item: objects that have it are found | `labels='main'` |
| Empty value | `none` with the operator `:=` or `:<>` | `reserve:=none` |

In `like`, the character `^` means the start of the text and `$` the end: `serial_no like '^ksb'` finds `KSB-1001` and `KSB-1002`, `serial_no like '01$'` finds `KSB-1001` and `GRF-2001`. In `:like` only `^` works: `serial_no :like '^KSB'`.

## Searching by folder and path

| Task | Condition |
|---|---|
| Objects of one folder, without nested ones | `.folder=$oid('/root/FP/PROJECT/<folder>')` |
| A folder and all its content | `.path like '/root/FP/PROJECT/<folder>'` |
| A path fragment, case-insensitive | `.fp_path like '<fragment>'` |
| One object | `.path='/root/FP/PROJECT/<folder>/<object>'` |
| A path fragment, case-sensitive. A type or a folder is needed next to it | `.path :like '/station/north'` |
| An object by the OID from an answer or a subscription | `.oid=$oid('{131165,1}')` |

In `.path like`, the case of the folders matters. The last part of the path is the beginning of a name, at least two characters, and its case does not matter: `/station/so` finds the folder `south`. All pumps of the station, whatever folders they are in:

```sql
get .name, .folder
from *
where and(
    .pattern=$oid('/root/FP/primitives/pump'),
    .path like '/root/FP/PROJECT/station'
)
```

## Date and time

Time in the database is the number of milliseconds since 01.01.1970 UTC. For a field with the `datetime` index, an interval is given in square brackets, the bounds are included:

```sql
get .name, started_at
from *
where started_at['2026-12-10T00:00:00Z' : '2026-12-11T00:00:00Z']
```

In the example — `pump_2` and `pump_3`. `Z` at the end means UTC. Local time is written with an offset: `'2026-12-10T05:00:00+05:00'`. Give both the date and the time. Milliseconds can be used instead of text: `started_at[1796860800000 : 1796947200000]`. The interval is searched by whole seconds, so the last three digits of the number do not affect the result.

Without an upper or lower bound, use an operator with a colon, here only in milliseconds: `started_at:>=1796860800000`.

## Result columns

| Notation | What the column holds |
|---|---|
| `power as 'kW'` | A field under your own name |
| `reserve>state` | A field of the object the link points to: the state of the reserve pump |
| `.folder>title` | The title of the folder that holds the object |
| `$concat([$.name, ' : ', $state])` | Joined text. Inside a function, `$` is put before a field name |
| `.folder>.folder>title` | The title of the folder one level up. There can be several steps |
| `$path($reserve)` | The path of the object the link points to |
| `$string($power)` | A number written as text |
| `$concat('#', $labels)` | A list with the text added to every item: `#water`, `#main` |
| `$join($reserve, '.folder', 'title')` | The same as `reserve>.folder>title`, as a function |

```sql
get .name, .folder>title as 'site', reserve>.name as 'reserve pump', reserve>state as 'reserve state'
from *
where state='run'
```

| `.name` | `site` | `reserve pump` | `reserve state` |
|---|---|---|---|
| `pump_1` | North site | `pump_2` | `stop` |
| `pump_3` | South site | `pump_4` | `repair` |
| `pump_5` | South site | | |

If `undefined` is shown instead of a value (`undefined_field` in a script and an external program), the object has no such field: check the name.

`$concat` joins only text, so a number is first converted to text:

```sql
get .name, $concat([$title, ', ', $string($power), ' kW']) as 'label'
from *
where .pattern=$oid('/root/FP/primitives/pump')
```

The first row holds `Pump 1, 15.5 kW`.

`$path` and `$concat` work with filled fields. If a field can be empty, select the filled ones:

```sql
get .name, $path($reserve) as 'reserve'
from *
where and(.pattern=$oid('/root/FP/primitives/pump'), reserve:<>none)
```

### Converting values

| Function | What it does | When it is needed |
|---|---|---|
| `$term('<text>')` | Turns text into a number, `true` or `false` | The value comes as text, for example from a form or a file |
| `$atom('<text>')` | Turns text into `true`, `false` or `none` | The same, for `bool` fields |
| `$to_base64($<field>)` | Turns plain text into a Base64 string | To pass text with quotes and line breaks, for example script code |
| `$from_base64('<Base64 string>')` | The reverse: turns a Base64 string into plain text | To write such text, see [Changing data](#changing-data) |

A program has put values received as text into the condition:

```sql
get .name, hours
from *
where and(.pattern=$oid('/root/FP/primitives/pump'), hours:>$term('1000'), in_service=$atom('true'))
```

In the example — `pump_1` and `pump_3`.

The name of a message archive record is a number written as text. With `$term` the records are sorted as numbers:

```sql
get $term($.name) as 'number', type, text
from *
where and(
    .pattern=$oid('/root/.patterns/alarm'),
    dt_on['2026-12-10T00:00:00Z' : '2026-12-11T00:00:00Z']
)
order by number desc
```

## Sorting and pages

```sql
get .name, power, hours
from *
where .pattern=$oid('/root/FP/primitives/pump')
order by power desc, hours asc
page 1:2
```

- `asc` — ascending (also the default), `desc` — descending.
- Sorting is possible only by a column from `get`. If the column has its own name, that name is used in `order by`.
- With `desc`, empty values come first. To leave them out, add `power:<>none` to the condition.
- `page <number>:<size>` — a page of the result. In large projects always specify it.

In the example the first page holds `pump_5` and `pump_3`.

## Totals and grouping

| Function | Result |
|---|---|
| `$count()` | Number of objects |
| `$sum($<field>)` | Sum |
| `$min($<field>)`, `$max($<field>)` | Smallest and largest value |

How many pumps are in each state and their total power:

```sql
get state, $count() as 'pumps', $sum($power) as 'kW'
from *
where .pattern=$oid('/root/FP/primitives/pump')
group by state
```

![Grouping by state in the query window](images/ecomet_query_03_group.png)

The grouping field must be among the columns.

The total number, without a breakdown by state, is given by grouping by type:

```sql
get .pattern, $count() as 'pumps' from * where .pattern=$oid('/root/FP/primitives/pump') group by .pattern
```

In a script and an external program the same totals can be obtained without grouping:

```sql
get $count() as 'pumps', $sum($power) as 'kW' from project where .pattern=$oid('/root/FP/primitives/pump')
```

Grouping by several fields is possible. How many pumps are in each state at each site:

```sql
get .folder>title as 'site', state, $count() as 'pumps'
from *
where .pattern=$oid('/root/FP/primitives/pump')
group by site, state
```

| `site` | `state` and `pumps` |
|---|---|
| North site | `run` 1, `stop` 1 |
| South site | `repair` 1, `run` 2 |

A total can also be calculated by a field of the object that a link points to. The longest running hours of the reserve pumps at each site:

```sql
get .folder>title as 'site', $max($reserve>hours) as 'max reserve hours'
from *
where .pattern=$oid('/root/FP/primitives/pump')
group by site
```

In the example — 300 for North site and 8700 for South site.

Without total functions a group holds the objects themselves, and `order by` sorts them inside the group:

```sql
get state, .name, power
from *
where .pattern=$oid('/root/FP/primitives/pump')
group by state
order by power desc
```

## Alarms

Records of the message archive are found with the same queries. The start time is the field `dt_on`, the end time is `dt_off`, the point is `point`, the text is `text`. Messages for a day, newest first:

```sql
get dt_on, type, point, text
from *
where and(
    .pattern=$oid('/root/.patterns/alarm'),
    dt_on['2026-12-10T00:00:00Z' : '2026-12-11T00:00:00Z']
)
order by dt_on desc
page 1:50
```

| Condition | What it adds |
|---|---|
| `type='error'` | Only this message type |
| `point like '/station/north'` | Points whose path contains this fragment |
| `acknowledged=false` | Unacknowledged ones |

Messages are kept in separate databases with the tag `archive`: `from project` does not find them, use `from *` or `from 'archive'`.

The archive keeps growing, so always limit the `dt_on` interval. The number by type:

```sql
get type, $count() as 'n'
from *
where and(
    .pattern=$oid('/root/.patterns/alarm'),
    dt_on['2026-12-10T00:00:00Z' : '2026-12-11T00:00:00Z']
)
group by type
```

## Typical tasks

The same techniques in queries needed in operation. The first two work in any project, in the queries about pumps replace the type and fields with your own.

**What the project consists of.** The number of objects of each type:

```sql
get .pattern, $count() as 'n'
from *
where .path like '/root/FP/PROJECT'
group by .pattern
order by n desc
```

**What is disabled.** All disabled objects of the project, whatever their type:

```sql
get .path, .pattern
from *
where and(.path like '/root/FP/PROJECT', disabled=true)
```

**Which pumps are due for maintenance.** More than 4000 running hours, the largest first:

```sql
get .name, .folder>title as 'site', hours
from *
where and(.pattern=$oid('/root/FP/primitives/pump'), hours:>4000, hours:<>none)
order by hours desc
```

In the example — `pump_4` (8700) and `pump_3` (4100).

**Whether a pump can be taken out for repair.** For which pumps `pump_2` is the reserve and whether they are running:

```sql
get .name, .folder>title as 'site', state
from *
where reserve=$oid('/root/FP/PROJECT/station/north/pump_2')
```

In the example — `pump_1`: it is running and will be left without a reserve.

**Summary by site.** The number, total power and largest running hours. Sorting by a total is also possible:

```sql
get .folder>title as 'site', $count() as 'pumps', $sum($power) as 'kW', $max($hours) as 'max hours'
from *
where .pattern=$oid('/root/FP/primitives/pump')
group by site
order by kW desc
```

| `site` | `pumps` | `kW` | `max hours` |
|---|---|---|---|
| South site | 3 | 74 | 8700 |
| North site | 2 | 31 | 1200 |

**Where most messages come from.** Ten points with the largest number of messages for a day:

```sql
get point, $count() as 'n'
from *
where and(
    .pattern=$oid('/root/.patterns/alarm'),
    dt_on['2026-12-10T00:00:00Z' : '2026-12-11T00:00:00Z']
)
group by point
order by n desc
page 1:10
```

**What is not acknowledged.** Errors and warnings for a day:

```sql
get dt_on, type, point, text
from *
where and(
    .pattern=$oid('/root/.patterns/alarm'),
    dt_on['2026-12-10T00:00:00Z' : '2026-12-11T00:00:00Z'],
    acknowledged=false,
    or(type='error', type='warning')
)
order by dt_on desc
```

In the example — `Pump 3 failure`.

**Which scripts a change will affect.** Scripts whose code contains the path of the primitive:

```sql
get .path
from *
where and(
    .pattern=$oid('/root/.patterns/user_script'),
    script :like '/root/FP/primitives/pump'
)
```

**What was added last.** Five objects of the station created later than the others:

```sql
get .path, .ts
from *
where .path like '/root/FP/PROJECT/station'
order by .ts desc
page 1:5
```

## Changing data

> Changes are applied at once and cannot be undone. First run `get` with the same condition and check the list, and before a mass change [export the project](../../project_objects/import_export/import_export.md).

Change fields of all found objects:

```sql
set state='repair', in_service=false
in *
where .path='/root/FP/PROJECT/station/north/pump_2'
format $from_string
```

Create an object. `.name`, `.folder` and `.pattern` are mandatory:

```sql
insert .name='pump_6',
    .folder='/root/FP/PROJECT/station/north',
    .pattern='/root/FP/primitives/pump',
    title='Pump 6', state='stop', power=18.5, labels=['water', 'main']
format $from_string
```

Delete the found objects. A folder is deleted together with all its content:

```sql
delete from * where .path='/root/FP/PROJECT/station/north/pump_6'
```

- `format $from_string` is needed in every `set` and `insert`: with it the value is converted to the field type, and a link can be written simply as a path. It is not written in `delete`.
- To clear a field, use `none`: `reserve=none`.
- `insert` with a name already in use returns the error `not_unique`. To change the existing object in this case, add the word `update` before `format`.
- A quote inside text is written as `\'`: `title='it\'s'`. If the query itself is in a JavaScript, Python or JSON string, double the backslash: `\\'`.
- Text can be put together from ready parts: `title=$concat(['Pump ', '2'])`.
- `$from_base64` turns a Base64 string into plain text and writes it to the field. This is how text with quotes and line breaks is passed, for example script code. The Base64 string is prepared before the query, in Python with `base64.b64encode(text.encode()).decode()`. In the example `UHVtcCAyICdyZXNlcnZlJw==` is `Pump 2 'reserve'`:

```sql
set title=$from_base64('UHVtcCAyICdyZXNlcnZlJw==')
in *
where .path='/root/FP/PROJECT/station/north/pump_2'
format $from_string
```

The answer of `set` and `delete` is the number of processed objects. `0` means that nothing matched the condition or that the object could not be changed: the value does not fit the type, there is no such field, or the rights are insufficient.

Several changes that must be applied only together are enclosed in a transaction and sent as one query separated by `;`. If one of the queries returns an error, none is applied:

```sql
transaction_start;
set state='stop' in * where .path='/root/FP/PROJECT/station/south/pump_3' format $from_string;
set state='run' in * where .path='/root/FP/PROJECT/station/south/pump_5' format $from_string;
transaction_commit
```

The answer `0` is not an error: check the numbers in the answer. An external program can send the parts of a transaction as separate messages and cancel it, see [Transaction of several messages](ecomet_websocket.md#transaction-of-several-messages).

## Query from a script

In a JavaScript [user script](../../project_logic/user_script/user_script.md) a query is run by `fp.db.query`. The example counts the running pumps and writes the result to the title of the folder `station`:

```javascript
async function(VARS, State) {
    const result = await fp.db.query("get .name from * where and(.pattern=$oid('/root/FP/primitives/pump'), state='run')");
    const rows = result.slice(1);
    await fp.api.set_value('/root/FP/PROJECT/station', 'title', 'Running pumps: ' + rows.length);
    return { state: State };
}
```

The script needs only **Period (ms)**, `5000` in the example; the variable table is empty. The result is visible in the General View, in the **Title** column:

![The title of the folder station is updated by the script](images/ecomet_query_05_script.png)

The same in Erlang. The result is written through the variable `title` bound to the `title` field of the folder:

```erlang
fun(_VARS, State) ->
    {_Header, Rows} = fp_db:query("get .name from * where and(.pattern=$oid('/root/FP/primitives/pump'), state='run')"),
    Text = "Running pumps: " ++ integer_to_list(length(Rows)),
    { #{"title" => list_to_binary(Text)}, State }
end.
```

The form of the answer is the same in JavaScript and in an external program:

| Query | Answer |
|---|---|
| `get` with fields | `[["<column>", …], [<value>, …], …]`: the first row holds the column names |
| `get *` | `[["1"], [{"<field>": <value>, …}], …]`: one object in each row |
| `get` with fields and a page | `{"count": <total found>, "result": [<rows as above>]}` |
| `get .oid`, without other fields | `["{131165,1}", …]`: a list without a row of names |
| `get $count()` | A number |
| `get` with totals without `group by` | `[["<column>", …], <value>, …]`: the values come right after the row of names |
| `get` with `group by` on two fields | `[<group>, [[<second group>, …], …]]` for each group |
| Several queries separated by `;` | `[<answer of the first>, <answer of the second>, …]` |
| `get` with `group by` without functions | `[<group>, [<rows of the group>]]` for each group |
| `set`, `delete` | Number of processed objects |
| `insert` | OID of the created object |

By default links come as OIDs. To get paths, add `format $to_json` to the end of the query. The **query** window does this itself. For a column that follows a link, `$path` gives the path: `$path($reserve>.folder)`.

| Format | Where | What it does |
|---|---|---|
| `$to_json` | `get`, `subscribe` | Links as paths, numbers as numbers, an empty value as `null` |
| `$to_string` | `get`, `subscribe` | Field values as text, an empty one as `none`, fractional numbers in the form `1.55000000000000000000e+01` |
| `$from_string` | `set`, `insert` | Converts the value to the field type |
| `$from_json` | `set`, `insert` | The same for values from JSON |

## Rights and error messages

A query runs with the rights of the signed-in user. Objects the user may not read do not get into the answer; `set` and `delete` skip objects the user may not change, and `insert` returns `access_denied`. Rights are set up as described in [Roles and access rights](../../access/roles.md).

In the **query** window the error text is shown in a separate message:

![The message no_base_conditions](images/ecomet_query_04_error.png)

| Message | What to correct |
|---|---|
| `No objects found` | Nothing matches the condition. Check the case, the quotes and the field index |
| `no_base_conditions` | There is no index condition: add a type or a folder |
| `syntax error before: …` | An error before the given word: a comma, bracket or quote is missing, or there is no colon before `>` or `<`. If no word is given, `[]`, there is an extra `;` at the end of the query |
| `invalid_path`, `invalid_oid` | Wrong path in `$oid('…')`: it is written starting from `/root` |
| `badkey, <<"…">>` | The field from `order by` or `group by` is not among the columns |
| `mix_aggegated_and_plain_fields` | A total function stands next to an ordinary field without `group by` |
| `invalid_time_range` | The start of the interval is later than the end |
| `user_undefined` | The query was sent before the login |

# Conclusion

| Task | What to use |
|---|---|
| View objects of one type | `get … where .pattern=$oid('<type path>')` |
| Select by a field with an index | `=`, `like`, `[ … : … ]` |
| Select by a field without an index or compare numbers | `:=`, `:>`, `:<` together with a type or a folder |
| Count | `$count()`, `$sum()`, `group by` |
| Change | `set`, `insert` with `format $from_string`, `delete` |
| Use in the project logic | `fp.db.query` in a script |
| Pass to another system | [ECOMET queries from an external program](ecomet_websocket.md) |

Procedure:

1. Find out the type path, the fields and their indexes.
2. Debug the condition in the **query** window.
3. Move the query to a script or an [external program](ecomet_websocket.md).
