# FACEPLATE interfaces

A document for the integration engineer: which interfaces FACEPLATE has, at which addresses they open, who needs which one, which parts the Studio and Runtime windows consist of and how to switch between the interfaces.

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
    - [ECOMET management page](#ecomet-management-page)
- [Conclusion](#conclusion)

# Glossary

| Term | Meaning |
|---|---|
| Studio | The interface where the project is built and configured. Opens only for users with the role `.administrators` |
| Runtime | The operator interface: project screens with current values, the message log, trends. Opens for any project user |
| ECOMET | The FACEPLATE database; it stores the project. Its service page is the ECOMET management page |

# Introduction

FACEPLATE works in the browser. The server opens two interfaces to the same project: in Studio the engineer creates folders and objects, draws screens, configures data collection, archives, alarms, users; in Runtime the operator sees the result of this work and works with it.

How one project looks in the two interfaces is shown on a running example. In the example, the folder `station` has the screen "Station: overview": Studio shows the folder itself and the folders and objects inside it, and the operator `smirnov` without the role `.administrators` opens the screen of this folder in Runtime.

You need access to Studio (`http://<server>:9000/fp/studio`) under an account allowed to change the project, and an operator account for Runtime.

# Main part

## Server and browser requirements

FACEPLATE is installed on a server, and users work with it in a browser. The minimum to run it:

| What | Requirement |
|---|---|
| Operating system | 64-bit Linux on an Intel or AMD processor (x86_64) |
| Distribution | Ubuntu 22.04, Ubuntu 24.04 or Debian 12 |
| RAM | From 4 GB |
| Disk | From 10 GB of free space |
| Installation folder | A path of Latin letters only, without spaces, brackets or special characters |
| Open files | At least 200,000 for the node process, see [Starting and stopping a node, section "Open files limit"](../../administration/start_stop/start_stop.md#open-files-limit) |
| Network | Clients reach the server over HTTP, port 9000, or over HTTPS, port 9443. For the ECOMET management page: port 8000, over HTTPS 8443. All node ports: [Ports, HTTPS and node certificate](../../administration/network/network.md#node-ports) |
| Time | The server clock shows the exact time: the clock in the [Runtime status bar](../../operator/status.md#status-bar) and the time in the [server logs](../../administration/logs/logs.md#log-line) follow it. To check it, run `timedatectl` on the server |

This is the minimum to run and check a project. For industrial operation the server resources are chosen by the load.

The client needs only the latest version of a browser: Google Chrome, Microsoft Edge, Mozilla Firefox or Apple Safari, including mobile ones. Nothing has to be installed on the client.

## Addresses and access

| Interface | Address | Who can sign in |
|---|---|---|
| Studio | `http://<server>:9000/fp/studio` or `https://<server>:9443/fp/studio` | Users with the role `.administrators` |
| Runtime | `http://<server>:9000/fp/runtime` or `https://<server>:9443/fp/runtime` | Any project user. The user sees only the screens they have rights to |
| ECOMET management page | `http://<server>:8000/static/admin.html`; `https://<server>:8443/static/admin.html` if HTTPS is [enabled](../../administration/network/network.md#ecomet-management-page) | Users with the role `.administrators` |

The server address without a path, `http://<server>:9000/` or `https://<server>:9443/`, opens Runtime.

HTTP and HTTPS work at the same time: Studio and Runtime open both on port 9000 and on port 9443. HTTPS is a separate setting with its own port; it does not replace HTTP or turn it off. The ECOMET management page works the same way with ports 8000 and 8443. How to keep HTTPS only and replace the certificate: [Ports, HTTPS and node certificate](../../administration/network/network.md#http-and-https).

Both interfaces open with the same sign-in form, see [Sign-in and sessions](../../access/login.md). A user without the role `.administrators` who signs in to Studio gets an **Error** window saying that they have no access to the system and should contact the administrator, see [Sign-in and sessions, section "Sign-in errors"](../../access/login.md#sign-in-errors). Roles and folder rights are set in [Users](../../access/users.md) and [Roles and access rights](../../access/roles.md).

## Studio

After sign-in Studio opens **General View**: the tree of project folders and objects. The Studio window consists of five areas:

![Studio: window areas, General View open, search for station](images/interfaces_01_studio.png)

| No. | Area | Where | What it holds |
|---|---|---|---|
| 1 | Navigation bar | Left | The main menu: Studio sections. The ☰ button above the menu shows the section captions, the ✕ button leaves only the icons again |
| 2 | Control panel | Top | Buttons of the open section. In **General View** these are **Create**, **Edit**, **Delete** and others, see [General View: project folders and objects](../general_view/general_view.md) |
| 3 | Workspace | Center | The content of the open section: a table of objects, a form or an editor |
| 4 | Page navigation bar | Bottom | Moving between pages of the list, the number of rows per page and the object counter |
| 5 | Auxiliary control panel | Right | The icons **Export .xlsx** and **Import .xlsx**, **Export project to file** and **Import project from file**, **Authorization history**. The panel is the same in all sections |

The navigation bar and the auxiliary panel are present in all sections. Each section has its own control panel; the page navigation bar exists only in sections with a list. In **Servers**, **Security settings** and **Graph Engine** the workspace holds node cards, a form or an editor, and there is no page navigation.

In the example, a search in **General View** for the word `station` shows the folder `station` and everything in it: the folders `tank_1`, `pumps`, `pump_1`, the object `tank`, the alarm template `level_high` and the archive `tank_level`. The magnifier icon on the right above the table opens the search line.

The icons of the auxiliary panel are described in [Project import and export](../../project_objects/import_export/import_export.md) (project file: section [Export](../../project_objects/import_export/import_export.md#export), `.xlsx`: section [Excel exchange](../../project_objects/import_export/import_export.md#excel-exchange)) and in [Sign-in and sessions, section "Authorization history"](../../access/login.md#authorization-history).

## Studio main menu sections

Each menu section is responsible for its own part of the project:

| Section | What it holds | Document |
|---|---|---|
| **General View** | The tree of project folders and objects, folder screens | [General View: project folders and objects](../general_view/general_view.md) |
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

The folder `station` from the example is saved in Studio together with its screen. Now the operator opens it. The Runtime window consists of four parts. The side menu slides out on the left when the button in the left corner of the top bar is clicked and covers part of the work area; in the screenshot it is open:

![Runtime: window parts, side menu and the station screen open](images/interfaces_03_runtime.png)

| No. | Part | Where | What it holds |
|---|---|---|---|
| 1 | Top bar | Top | Menu and navigation buttons, path of the current screen, view modes, server time, project state, account. The button in the left corner opens and closes the side menu |
| 2 | Alarm strip | Below the top bar | The latest unacknowledged message. When there are no such messages the strip is empty, as in the example |
| 3 | Side menu | Left, slides out with the button | **Screens**, the screen navigator; the message log, trends, authorization history, the dispatcher advisor; **Studio** and **Logout**. At the bottom: node and license details, the **Dark theme** switch |
| 4 | Work area | Center | The screen the operator selected. Only this part changes on navigation |

The navigator repeats the Studio folder tree but shows only folders with a screen that the user has the read right to. In the example `smirnov` sees one folder, `/station`. If the project has a fixed screen, Runtime shows it between the alarm strip and the work area (see [Fixed screen](../../mnemo/screens.md#fixed-screen)).

The Runtime window is described in detail in [Desktop and navigator](../../operator/desktop.md), the top bar and the connection to the server in [Status bar and connection](../../operator/status.md).

## Switching between Studio and Runtime

The engineer checks the work the way the operator will see it: Studio and Runtime are open at the same time, Studio under the engineer's own account, Runtime under an operator account. The sessions do not depend on each other.

The **Run-Time** item of the Studio main menu opens Runtime with the sign-in form; Studio stays open.

![The Run-Time item in the Studio main menu](images/interfaces_02_studio_runtime.png)

The **Studio** item of the Runtime side menu opens Studio, also with the sign-in form. Studio opens only for a user with the role `.administrators`.

![The Studio item in the Runtime side menu](images/interfaces_04_runtime_studio.png)

## ECOMET management page

ECOMET is the FACEPLATE database. It stores everything the project consists of: folders, objects, screens, users, roles, nodes, each as an object with its own fields. The ECOMET management page is a service entry point straight into this database. It shows the database content folder by folder, starting from the root `/root`, and lets you create, edit or delete an object and run a query against the database. It is an administrator tool: for example, the service steps of a FACEPLATE update are done on it.

![ECOMET management page: database root /root](images/interfaces_06_ecomet.png)

The page opens at `http://<server>:8000/static/admin.html`; a user with the role `.administrators` can sign in. How the page differs from Studio, what it shows, how to enable HTTPS and keep track of the certificate validity is described in [ECOMET management page](../../administration/ecomet/ecomet.md).

# Conclusion

1. Prepare the server according to the [requirements](#server-and-browser-requirements): Linux x86_64 (Ubuntu 22.04 or 24.04, Debian 12), from 4 GB of RAM and 10 GB of disk, open files limit from 200,000.
2. Studio: `http://<server>:9000/fp/studio` or `https://<server>:9443/fp/studio`, only for users with the role `.administrators`.
3. Runtime: `http://<server>:9000/fp/runtime` (`https://<server>:9443/fp/runtime`) or the server address without a path, for all project users; the navigator shows folders with a screen that the user has the read right to.
4. The project is built in the sections of the Studio main menu, starting with **General View**.
5. The work is checked in Runtime under an operator account: **Run-Time** in Studio and **Studio** in Runtime open the other interface.
6. ECOMET management page: `http://<server>:8000/static/admin.html`, for service actions with the database; see [ECOMET management page](../../administration/ecomet/ecomet.md).
