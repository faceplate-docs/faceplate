# Project object model

A document for an integration engineer who starts building a project in Studio: what objects a project consists of, which object type to choose when and where each one is described.

# Contents

- [Glossary](#glossary)
- [Introduction](#introduction)
- [Main part](#main-part)
    - [Object and type](#object-and-type)
    - [The Create window](#the-create-window)
    - [Primitive or prototype](#primitive-or-prototype)
    - [Connections](#connections)
    - [System types](#system-types)
- [Conclusion](#conclusion)

# Glossary

| Term | Meaning |
|---|---|
| Object | An element of the project tree in the General View: a folder, a tag, a connection, an archive, a script, etc. |
| Type | What an object is created from. It defines the object's fields and behaviour. Shown in the **Type** column and in the **Pattern** line of the object form |
| Instance | An object created from a primitive or a prototype |
| Field | An object attribute: a value stored in the object and shown in its form |
| Primitive | Your own type of a single object: fields and behaviour (see [Primitives](../primitives/primitives.md)) |
| Prototype | Your own template of a repeated project part: an object tree, screens, fields and behaviour (see [Prototypes](../prototypes/prototypes.md)) |
| System type | A built-in Studio type from the **system** group (see [System types](#system-types)) |
| General View | The Studio section with the project object tree (see [General View: project folders and objects](../../general/general_view/general_view.md)) |

# Introduction

Everything configured in a project is stored as objects: folders, tags with current values, equipment connections, archives, scripts, alarms. Objects lie in folders, and folders lie in other folders, like files on a disk. Every object has a type: it defines which fields the object has, what its form shows and what the server does with the object in Runtime.

Some types are built into Studio. The engineer describes their own types: [primitives](../primitives/primitives.md) for single objects and [prototypes](../prototypes/prototypes.md) for repeated project parts.

The document helps to choose a type: for each group and each type it says when it is used and links to the document that describes the setup.

# Main part

## Object and type

In the General View the type of every object is shown in the **Type** column. For a primitive or prototype instance it is the name of the primitive or prototype, for other objects it is the name of the built-in type.

![The Type column in the General View](images/om_01_tree.png)

The object form opens with the **Edit** button, see [General View, section "Editing and renaming"](../../general/general_view/general_view.md#editing-and-renaming). The top of the form shows the folder the object lies in (**Folder**) and its type (**Pattern**). Below are **Name** and **Title**, then the type fields: for a primitive instance, the fields with the **Run-time** flag; for built-in types and prototype instances, on the **settings** and **Runtime** tabs.

![Object form: folder, type, name](images/om_02_form.png)

**Name** is the object name in its folder and is unique within the folder. The path to an object consists of the folder names and the object name: `/<folder>/<object>`. Screens, archives, scripts and other objects refer to the object by this path.

## The Create window

All objects are created with the **Create** button in the General View: first the type is selected, then the form is filled in, see [General View, section "Creating an object"](../../general/general_view/general_view.md#creating-an-object). The types in the window are arranged in groups:

![Type selection window](images/om_03_create.png)

| Group | When it is chosen | Details |
|---|---|---|
| **system** | A folder, an archive, a message template, a calculation, a script or another built-in type is needed | [System types](#system-types) |
| **primitives** | An object of your own type described by a primitive is needed | [Primitive or prototype](#primitive-or-prototype) |
| **prototypes** | An instance of a repeated project part described by a prototype is needed | [Primitive or prototype](#primitive-or-prototype) |
| **plc** | Data comes from a controller or a device over an industrial protocol | [Connections](#connections) |
| **iot** | Data comes from an external system over HTTP, MQTT or WebSocket | [Connections](#connections) |

The **primitives** and **prototypes** groups are filled by the engineer: the primitives and prototypes created in the main menu sections of the same name appear in them.

## Primitive or prototype

Both define your own object type, but they describe different things:

| | Primitive | Prototype |
|---|---|---|
| What it describes | One object: a [set of fields](../primitives/primitives.md#fields) and [behaviour](../primitives/primitives.md#behaviour) | A project part: an [object tree (content)](../prototypes/prototypes.md#content), [screens](../../mnemo/editor.md#prototype-screens), [fields](../prototypes/prototypes.md#fields) and [behaviour](../prototypes/prototypes.md#behaviour) |
| Instance | One object with the primitive fields, see [Instances in the General View](../primitives/primitives.md#instances-in-the-general-view) | A folder with a copy of the prototype content, see [Creating an instance](../prototypes/prototypes.md#creating-an-instance) |
| Screens | None | `screen`, `view1`–`view15`, `settings`; placed on project screens with the "Prototype" element |
| Template change in existing instances | Immediately: a new primitive field appears in the form of already created instances | With the **Sync** command in the selected modes, see [Synchronizing a prototype with its instances](../prototypes/prototypes.md#synchronizing-a-prototype-with-its-instances) |

- A **primitive** is chosen when a project has many similar objects with the same set of fields: pumps, sensors, meters. How to create one: [Primitives, section "Creating a Primitive"](../primitives/primitives.md#creating-a-primitive).
- A **prototype** is chosen when a whole unit of several objects with its own screens repeats: a unit, a feeder, a section. Instances of primitives and of [other prototypes](../prototypes/prototypes.md#nested-prototypes) can be used in a prototype content. How to create one: [Prototypes, section "Creating a prototype"](../prototypes/prototypes.md#creating-a-prototype).

In a prototype instance, fields and inner objects can be changed: synchronization overwrites only the fields with the **Prototype** flag and deletes only the objects deleted from the prototype. Objects added to the instance manually remain. The behaviour is common to all instances — it is defined in the prototype.

## Connections

Connections bring values from equipment and external systems into the project. A connection is a folder object: the objects inside it describe which data is transferred.

| Group | When it is chosen | Connection types | What lies inside |
|---|---|---|---|
| **plc** | A controller or a device works over an industrial protocol. The type is chosen by the equipment protocol; the protocols are compared in [PLC connections, section "Choose a connection"](../../data_collection/plc_connections/index.md#choose-a-connection) | [DCON](../../data_collection/plc_connections/plc_dcon_connection.md), [EtherNet/IP](../../data_collection/plc_connections/plc_ethernet_ip_connection.md), IEC 60870-5-101 ([client](../../data_collection/plc_connections/plc_iec101_client_connection.md), [server](../../data_collection/plc_connections/plc_iec101_server_connection.md)), IEC 60870-5-104 ([client](../../data_collection/plc_connections/plc_iec104_client_connection.md), [server](../../data_collection/plc_connections/plc_iec104_server_connection.md)), [IEC 62056](../../data_collection/plc_connections/plc_iec62056_connection.md), [M-Bus](../../data_collection/plc_connections/plc_mbus_connection.md), [Mercury 230](../../data_collection/plc_connections/plc_mercury230_connection.md), [Modbus](../../data_collection/plc_connections/plc_modbus_connection.md), [OPC DA](../../data_collection/plc_connections/plc_opcda_connection.md), OPC UA ([client](../../data_collection/plc_connections/old_plc_opcua_client_connection.md), [server](../../data_collection/plc_connections/old_plc_opcua_server_connection.md)), [S7](../../data_collection/plc_connections/old_plc_s7_connection.md), [SNMP](../../data_collection/plc_connections/plc_snmp_connection.md): 15 types in all | [Bindings](../../data_collection/plc_connections/bindings.md): one binding links one device data item to one tag field |
| **iot** | An external system exchanges messages over HTTP, MQTT or WebSocket | **HTTP**: client and server; **MQTT**: publisher and subscriber; **WEBSOCKET**: client and server, see [IoT connections, section "Creating a connection"](../../data_collection/IoT/IoT.md#creating-a-connection) | Sources (**source**) and actions (**action**) of four kinds: event log, script, tag, archive, see [Module contents](../../data_collection/IoT/IoT.md#module-contents) |

Each **plc** connection type has its own binding type, and when an object is created inside the connection, the **Create** window offers only that type.

## System types

| Type | When it is chosen | Document |
|---|---|---|
| `FOLDER` | Project objects need to be grouped. A folder can have its own screen | [General View: project folders and objects](../../general/general_view/general_view.md) |
| `ARCHIVE` | The history of numeric values of a tag field or a script result needs to be kept. The history of messages and alarms is kept separately, in the message log | [Archives](../../data_storage/archives/archives.md) |
| `alarm_template` | A message or an alarm is needed: the source, condition and text | [Messages and alarms in Faceplate](../../alarms/alarm/alarm.md) |
| `calculation` | A formula over tag fields needs to be evaluated and the result written to tag fields | [Calculations](../../project_logic/calculation/calculation.md) |
| `user_script` | A formula is not enough: your own logic in Erlang or JavaScript is needed | [User scripts](../../project_logic/user_script/user_script.md) |
| `js_library` | The same code is needed in several project JavaScript scripts | [JS Libraries](../../project_logic/js_library/js_library.md) |
| `REPLICA` | Data needs to be transferred between FACEPLATE projects, for example from a site to a dispatch centre | [Replication in Faceplate](../../administration/replica/replica.md) |
| `modeling` | A forecast from an archive is needed. The form sets the target and final archives, regressors, history and forecast depth | [Forecasting models](../../machine_learning/forecasting_models.md) |
| `dsf_service` | A dispatcher advisor is needed: alarms analyzed with a language model and instructions selected | [Dispatcher Support in Faceplate](../../alarms/dsf/dsf.md) |
| `graph_engine` | An electrical network graph is needed. The nodes and equipment connections are described in the **Graph Engine** main menu section | — |

# Conclusion

A convenient order for building a project from objects:

1. Arrange the project in folders: [Creating a folder](../../general/general_view/general_view.md#creating-a-folder).
2. Describe the types of similar objects with primitives: [Creating a Primitive](../primitives/primitives.md#creating-a-primitive).
3. Describe repeated units with prototypes: [Creating a prototype](../prototypes/prototypes.md#creating-a-prototype).
4. Create instances in the required folders: [primitive instances](../primitives/primitives.md#instances-in-the-general-view), [prototype instances](../prototypes/prototypes.md#creating-an-instance).
5. Connect data sources: [PLC connections](../../data_collection/plc_connections/index.md), [IoT connections](../../data_collection/IoT/IoT.md).
6. Add archives, message templates, calculations and scripts from the **system** group: [System types](#system-types).
