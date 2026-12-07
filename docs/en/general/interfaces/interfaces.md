# FACEPLATE interfaces

A document for the integration engineer: which interfaces FACEPLATE has, at which addresses they open, who needs which one and how to switch between them.

# Contents

- [Glossary](#glossary)
- [Introduction](#introduction)
- [Main part](#main-part)
    - [Server and browser requirements](#server-and-browser-requirements)
    - [Addresses and access](#addresses-and-access)
    - [Studio](#studio)
    - [Studio main menu sections](#studio-main-menu-sections)
    - [Runtime](#runtime)
    - [Switching between Studio and Runtime](#switching-between-studio-and-runtime)
- [Conclusion](#conclusion)

# Glossary

| Term | Meaning |
|---|---|
| Studio | The interface where the project is built and configured. Opens only for users with the role `.administrators` |
| Runtime | The operator interface: project screens with current values, the message log, trends. Opens for any project user |

# Introduction

FACEPLATE works in the browser. The server opens two interfaces to the same project: in Studio the engineer creates folders and objects, draws screens, configures data collection, archives, alarms, users; in Runtime the operator sees the result of this work and works with it.

How one project looks in the two interfaces is shown on a running example. In the example, the folder `station` has the screen "Station: overview": Studio shows the folder itself and the folders and objects inside it, and the operator `smirnov` without the role `.administrators` opens the screen of this folder in Runtime.

You need access to Studio (`http://<server>:9000/fp/studio`) under an account allowed to change the project, and an operator account for Runtime.

# Main part

## Server and browser requirements

FACEPLATE is installed on a server, and users work with it in a browser. The minimum to run it:

| What | Requirement |
|---|---|
| Operating system | 64-bit Linux (x86_64), any distribution with kernel 5.15 or newer, as in Ubuntu 22.04. The command `uname -r` shows the kernel version. When run in Docker, this applies to the kernel of the server that runs Docker |
| RAM | From 4 GB |
| Disk | From 10 GB of free space |
| Installation folder | A path of Latin letters only, without spaces, brackets or special characters |
| Open files | At least 200,000 for the node process, see [Starting and stopping a node, section "Open files limit"](../../administration/start_stop/start_stop.md#open-files-limit) |
| Network | Clients reach the server over HTTP, port 9000, or over HTTPS, port 9443 |
| Time | The server system time is set correctly |

This is the minimum to run and check a project. For industrial operation the server resources are chosen by the load.

The client needs only the latest version of a browser: Google Chrome, Microsoft Edge, Mozilla Firefox or Apple Safari, including mobile ones. Nothing has to be installed on the client.

## Addresses and access

| Interface | Address | Who can sign in |
|---|---|---|
| Studio | `http://<server>:9000/fp/studio` or `https://<server>:9443/fp/studio` | Users with the role `.administrators` |
| Runtime | `http://<server>:9000/fp/runtime` or `https://<server>:9443/fp/runtime` | Any project user. The user sees only the screens they have rights to |

The server address without a path, `http://<server>:9000/` or `https://<server>:9443/`, opens Runtime.

Both interfaces open with the same sign-in form, see [Sign-in and sessions](../../access/login.md). A user without the role `.administrators` who signs in to Studio gets an **Error** window saying that they have no access to the system and should contact the administrator, see [Sign-in and sessions, section "Sign-in errors"](../../access/login.md#sign-in-errors). Roles and folder rights are set in [Users](../../access/users.md) and [Roles and access rights](../../access/roles.md).

## Studio

After sign-in Studio opens **General View**: the tree of project folders and objects with buttons for creating, editing and exporting. The window has three parts:

- on the left, the main menu; the ☰ button above it shows the section captions;
- in the centre, the open section;
- on the right, a narrow icon panel: **Export .xlsx** and **Import .xlsx**, **Export project to file** and **Import project from file**, **Authorization history**.

![Studio: main menu with captions, General View open, search for station](images/interfaces_01_studio.png)

In the example, a search in **General View** for the word `station` shows the folder `station` and everything in it: the folders `tank_1`, `pumps`, `pump_1`, the object `tank`, the alarm template `level_high` and the archive `tank_level`. The magnifier icon on the right above the table opens the search line.

The icons of the right panel are described in [Project import and export](../../project_objects/import_export/import_export.md) (project file: section [Export](../../project_objects/import_export/import_export.md#export), `.xlsx`: section [Excel exchange](../../project_objects/import_export/import_export.md#excel-exchange)) and in [Sign-in and sessions, section "Authorization history"](../../access/login.md#authorization-history).

## Studio main menu sections

Each menu section is responsible for its own part of the project:

| Section | What it holds | Document |
|---|---|---|
| **General View** | The tree of project folders and objects, folder screens | — |
| **Prototypes** | Templates of repeating parts of the project | [Prototypes](../../project_objects/prototypes/prototypes.md) |
| **Primitives** | Own object types: fields and behaviour | [Primitives](../../project_objects/primitives/primitives.md) |
| **Catalogs** | Tables of project reference data | [Catalogs](../../project_objects/catalogs/catalogs.md) |
| **Library modules** | Shared Erlang code for project scripts | [Library Modules](../../project_logic/library_modules/library_modules.md) |
| **Localization** | Dictionary of translations of the interface and screen texts | [Localization](../../project_objects/localization/localization.md) |
| **User rights** → **Roles**, **Users** | Accounts, roles and folder rights | [Users](../../access/users.md), [Roles and access rights](../../access/roles.md) |
| **Servers** | Cluster nodes and their state | [Cluster nodes](../../administration/nodes/nodes.md) |
| **Alarm** | Messages and alarms | [Messages and alarms in Faceplate](../../alarms/alarm/alarm.md) |
| **Archive** | Archives: sources and data recording | [Archives](../../data_storage/archives/archives.md) |
| **Aggregation** | Aggregates: calculating and exporting indicators | [Aggregates](../../data_storage/archives/aggregates.md) |
| **Security settings** | Disclaimer text on the sign-in form, external authorization | [Sign-in and sessions, section "Disclaimer text"](../../access/login.md#disclaimer-text), [External authorization](../../access/external_auth.md) |
| **Calculation** | Formula calculations | [Calculations](../../project_logic/calculation/calculation.md) |
| **Git** | Connection to Git and configuration exchange | [Git in Faceplate](../../administration/git/git.md) |
| **Graph Engine** | General graph settings | — |
| **IoT connections** | HTTP, MQTT, WebSocket connections | [IoT connections](../../data_collection/IoT/IoT.md) |
| **PLC Drivers** | Connections to controllers | [PLC connections](../../data_collection/plc_connections/index.md) |
| **Powerfactory Service** | Link between project objects and the network model in PowerFactory | [Powerfactory Service](../../integrations/powerfactory_service/powerfactory_service.md) |
| **Replica** | Replication: configuring data exchange | [Replication in Faceplate](../../administration/replica/replica.md) |
| **Script** | Project user scripts | [User scripts](../../project_logic/user_script/user_script.md) |
| **Storages** | Which servers hold the project data | [Storages](../../data_storage/storage/storage.md) |
| **Run-Time** | Opens Runtime with the sign-in form | [Switching between Studio and Runtime](#switching-between-studio-and-runtime) |
| **About** | FACEPLATE version | [FACEPLATE version and update, section "Where the version is shown"](../../administration/update/update.md#where-the-version-is-shown) |
| **Logout** | Ends the session | [Sign-in and sessions, section "Logout and end of session"](../../access/login.md#logout-and-end-of-session) |

## Runtime

The folder `station` from the example is saved in Studio together with its screen. Now the operator opens it. After sign-in Runtime opens the desktop: the top bar and the screen in the work area. The button in the left corner of the top bar opens the side menu.

![Runtime: side menu and the station screen](images/interfaces_03_runtime.png)

The side menu holds:

- **Screens**, the screen navigator. It repeats the Studio folder tree but shows only folders with a screen that the user has the read right to. In the example `smirnov` sees one folder, `/station`;
- the message log, trends, authorization history, the dispatcher advisor;
- **Studio** and **Logout**.

The Runtime window is described in detail in [Desktop and navigator](../../operator/desktop.md), the top bar and the connection to the server in [Status bar and connection](../../operator/status.md).

## Switching between Studio and Runtime

The engineer checks the work the way the operator will see it: Studio and Runtime are open at the same time, Studio under the engineer's own account, Runtime under an operator account. The sessions do not depend on each other.

The **Run-Time** item of the Studio main menu opens Runtime with the sign-in form; Studio stays open.

![The Run-Time item in the Studio main menu](images/interfaces_02_studio_runtime.png)

The **Studio** item of the Runtime side menu opens Studio, also with the sign-in form. Studio opens only for a user with the role `.administrators`.

![The Studio item in the Runtime side menu](images/interfaces_04_runtime_studio.png)

# Conclusion

1. Prepare the server according to the [requirements](#server-and-browser-requirements): Linux with kernel 5.15 or newer, from 4 GB of RAM and 10 GB of disk, open files limit from 200,000.
2. Studio: `http://<server>:9000/fp/studio` or `https://<server>:9443/fp/studio`, only for users with the role `.administrators`.
3. Runtime: `http://<server>:9000/fp/runtime` (`https://<server>:9443/fp/runtime`) or the server address without a path, for all project users; the navigator shows folders with a screen that the user has the read right to.
4. The project is built in the sections of the Studio main menu, starting with **General View**.
5. The work is checked in Runtime under an operator account: **Run-Time** in Studio and **Studio** in Runtime open the other interface.
