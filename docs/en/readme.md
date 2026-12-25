# What FACEPLATE is

A document for those starting to work with FACEPLATE: what the product is, which tasks it solves, what it consists of and where to start.

# Contents

- [Glossary](#glossary)
- [Introduction](#introduction)
- [Main part](#main-part)
    - [Purpose](#purpose)
    - [Composition](#composition)
    - [Capabilities](#capabilities)
    - [First steps](#first-steps)
- [Conclusion](#conclusion)

# Glossary

| Term | Meaning |
|---|---|
| Project | Everything configured for the automated facility: folders, objects, screens, connections, archives, users and rights |
| Studio | The interface in which the project is built and configured |
| Runtime | The operator interface: project screens with current values, messages, trends |
| ECOMET | The FACEPLATE database. It stores the project and everything created in it |
| Node | A running FACEPLATE instance on a server. Several nodes form a cluster |

# Introduction

FACEPLATE is a software suite for collecting data from equipment and information systems, processing and storing it and showing it to the people who work with the facility. The server collects and processes the data, and engineers and operators work with it in a browser: nothing has to be installed on workstations.

The document answers a newcomer's questions: what FACEPLATE can do and what it is for, what parts it consists of, where each capability is described and in what order to learn the product. Which capabilities are available and the license terms are defined by the FACEPLATE usage agreement; the platform capabilities are described below.

# Main part

## Purpose

FACEPLATE brings data about a facility — from controllers, sensors, external systems — into a single information space and provides an environment for building solutions for industrial enterprises from this data: from an operator workstation for one unit to a distributed system on several servers.

FACEPLATE is used to:

- monitor production and equipment in real time and see how parameters changed in the past;
- learn about deviations from alarms and the message log;
- analyze accumulated data with reports and trends;
- calculate derived indicators and automate data processing with scripts;
- forecast values with machine learning models;
- get recommendations on alarm analysis from the dispatcher advisor based on a language model;
- study electrical network modes together with PowerFactory.

The goals behind this:

- transparency and flexibility of production;
- accounting of equipment operation and maintenance quality;
- production safety and environmental reliability;
- analysis of production efficiency and equipment performance;
- use of advanced optimization methods, including machine learning and predictive analysis.

## Composition

![Studio, Runtime and ECOMET](images/common.png)

FACEPLATE consists of three parts:

- **Studio** — the development environment. In it the engineer builds the project: the tree of folders and objects, screens, data collection, archives, alarms, calculations, users and rights;
- **Runtime** — the runtime environment. In it the operator works with the project: views screens with current values, acknowledges alarms, opens trends;
- **ECOMET** — the database that stores the project: everything created in Studio and what is accumulated during operation.

Studio and Runtime open in a browser on any device with network access to the server. The addresses and who can use which interface are described in [«FACEPLATE interfaces»](general/interfaces/interfaces.md).

FACEPLATE runs on one server or in a cluster of several nodes: the nodes share the work of project objects and replace each other on failure, see [«Cluster nodes»](administration/nodes/nodes.md) and [«Resource redundancy»](administration/redundancy/redundancy.md).

## Capabilities

Each capability is described in its own document.

| Capability | What it gives | Document |
|---|---|---|
| Project tree | Project folders and objects, creating, copying and moving them | [«General View: project folders and objects»](general/general_view/general_view.md) |
| Typical objects | Your own object types with fields and behaviour; templates of repeated project parts together with screens | [«Primitives»](project_objects/primitives/primitives.md), [«Prototypes»](project_objects/prototypes/prototypes.md) |
| Reference data | Project reference data as tables | [«Catalogs»](project_objects/catalogs/catalogs.md) |
| Data collection | Exchange with controllers over industrial protocols and with external systems over HTTP, MQTT, WebSocket | [«PLC connections»](data_collection/plc_connections/index.md), [«IoT connections»](data_collection/IoT/IoT.md) |
| Screens | Screens with display and control elements bound to data | [«Screen editor»](mnemo/editor.md) |
| Archives | Storing value history and showing it over a long period | [«Archives»](data_storage/archives/archives.md), [«Aggregates»](data_storage/archives/aggregates.md) |
| Messages and alarms | Event registration, alarms, showing and acknowledging them | [«Messages and alarms in Faceplate»](alarms/alarm/alarm.md), [«Alarms and trends on a screen»](mnemo/alarms_trends.md) |
| Trends and reports | Graphs of archived values, reports and screen printing, viewing screens for a past time | [«Alarms and trends on a screen»](mnemo/alarms_trends.md), [«Reports and screen printing»](mnemo/reports.md), [«Archive playback»](operator/playback.md) |
| Scripts and calculations | Your own logic in Erlang and JavaScript, formula calculations, shared code libraries | [«User scripts»](project_logic/user_script/user_script.md), [«Calculations»](project_logic/calculation/calculation.md), [«Library Modules»](project_logic/library_modules/library_modules.md), [«JS Libraries»](project_logic/js_library/js_library.md) |
| Testing without equipment | Field values are set manually in the object form or by a script, and screens, alarms and archives are tested before devices are connected. No additional software is needed for this | [«Primitives»](project_objects/primitives/primitives.md), [«Prototypes»](project_objects/prototypes/prototypes.md), [«User scripts»](project_logic/user_script/user_script.md) |
| Forecasting | Time series forecasting models | [«Forecasting models»](machine_learning/forecasting_models.md) |
| Dispatcher advisor | Alarm analysis by a language model and selection of instructions | [«Dispatcher Support in Faceplate»](alarms/dsf/dsf.md) |
| Electrical networks | Linking project objects to a network model in PowerFactory | [«Powerfactory Service»](integrations/powerfactory_service/powerfactory_service.md) |
| Multilingualism | Interface and project texts in Kazakh, Russian and English | [«Localization»](project_objects/localization/localization.md) |
| Access | Accounts, roles, rights to folders and screens | [«Users»](access/users.md), [«Roles and access rights»](access/roles.md) |
| Cluster and storage | Several nodes, distribution of objects, database copies, data exchange between projects | [«Cluster nodes»](administration/nodes/nodes.md), [«Storages»](data_storage/storage/storage.md), [«Replication in Faceplate»](administration/replica/replica.md) |
| Data queries | Queries to the project database: search, totals, changes, transfer to an external system | [«ECOMET query language»](data_storage/ecomet_query/ecomet_query.md), [«ECOMET queries from an external program»](data_storage/ecomet_query/ecomet_websocket.md) |
| Project transfer | Export and import of a whole project or a folder, project versions in Git | [«Project import and export»](project_objects/import_export/import_export.md), [«Git in Faceplate»](administration/git/git.md) |

## First steps

A convenient order for learning FACEPLATE:

1. Prepare the server according to the requirements — [«FACEPLATE interfaces», section «Server and browser requirements»](general/interfaces/interfaces.md#server-and-browser-requirements).
2. Start the node — [«Starting and stopping a node»](administration/start_stop/start_stop.md).
3. Load the license — [«Licensing»](administration/license/license.md).
4. Open Studio and sign in — [«FACEPLATE interfaces», section «Addresses and access»](general/interfaces/interfaces.md#addresses-and-access), [«Sign-in and sessions»](access/login.md).
5. Set up users and roles — [«Users»](access/users.md), [«Roles and access rights»](access/roles.md).
6. Build the project tree — [«General View: project folders and objects»](general/general_view/general_view.md).
7. Describe typical objects — [«Primitives»](project_objects/primitives/primitives.md), [«Prototypes»](project_objects/prototypes/prototypes.md).
8. Connect data sources — [«PLC connections»](data_collection/plc_connections/index.md), [«IoT connections»](data_collection/IoT/IoT.md).
9. Draw screens — [«Screen editor»](mnemo/editor.md).
10. Check the result as the operator sees it — [«Desktop and navigator»](operator/desktop.md).

# Conclusion

| Question | Where to find the answer |
|---|---|
| What FACEPLATE is and what it is for | [Purpose](#purpose) |
| What it consists of | [Composition](#composition) |
| Where a capability is described | [Capabilities](#capabilities) |
| Where to start | [First steps](#first-steps) |
| How to open Studio and Runtime | [«FACEPLATE interfaces»](general/interfaces/interfaces.md) |
