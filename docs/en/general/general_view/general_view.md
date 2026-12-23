# General View: project folders and objects

A document for the integration engineer: how the project tree in Studio's **General View** is organized, how to create, copy, move, find and delete folders and objects, how to transfer a folder to another project and how to start the project Runtime.

# Contents

- [Glossary](#glossary)
- [Introduction](#introduction)
- [Main part](#main-part)
    - [The General View window](#the-general-view-window)
    - [Creating a folder](#creating-a-folder)
    - [Moving between folders](#moving-between-folders)
    - [Creating an object](#creating-an-object)
    - [Editing and renaming](#editing-and-renaming)
    - [Copying](#copying)
    - [Moving](#moving)
    - [Search](#search)
    - [Refreshing the list](#refreshing-the-list)
    - [Deleting](#deleting)
    - [Folder export and import](#folder-export-and-import)
    - [Project Runtime](#project-runtime)
    - [Other control panel buttons](#other-control-panel-buttons)
- [Conclusion](#conclusion)

# Glossary

| Term | Meaning |
|---|---|
| General View | The first section of the Studio main menu: the tree of project folders and objects |
| Object | An element of the project tree: an instance of a primitive or prototype, a script, a calculation, an archive, a connection, etc. A folder is an object too |
| Object type | What the object is created from: a built-in Studio type (`FOLDER`, `user_script` and others), a primitive or a prototype. Shown in the **Type** column and in the **Pattern** field of the form |
| Object path | The object's position from the project root: `/<folder>/<object>`. The project root is `/` |
| Runtime object | An object that runs on the server: a script, a calculation, an archive, a connection. Its form has the **State**, **Node**, **PID**, **Disabled** panel, see [«Diagnostics of Runtime objects»](../../administration/diagnostics/diagnostics.md#where-to-open-diagnostics) |

# Introduction

Everything an engineer builds in a project — screens, tags, scripts, archives, controller connections — lives in a single folder tree. **General View** shows this tree and lets you work with it: create folders and objects, arrange them in folders, multiply objects of the same kind, find them by name, delete them and transfer a folder to another project. The operator sees the tree structure too: the Runtime navigator repeats the project folders.

The document shows how this is done on one end-to-end example. Pump `pump_1` stands on site `north` ("North site"). The engineer creates the site folder and the pump object, makes two more pumps from it by copying, sets up a second site `south` ("South site") and moves the third pump there, finds all pumps with search and saves the site folder to a file. The pump is an instance of primitive `pump` with field `pressure`; creating a primitive is described in [«Primitives»](../../project_objects/primitives/primitives.md).

You need access to Studio (`http://<server>:9000/fp/studio`) under an account allowed to change the project.

# Main part

## The General View window

**General View** opens right after you sign in to Studio; the first item of the main menu returns to it.

![General View: folders north and south expanded](images/tree_01_overview.png)

At the top is the control panel, below it the path line and the search icon, then the table with the contents of the open folder, and at the bottom the page navigation bar with the number of rows per page (30, 100 or 10000). The counter in the bottom right shows how many objects the open folder holds. All areas of the Studio window are shown in [FACEPLATE interfaces, section Studio](../interfaces/interfaces.md#studio).

Table columns:

| Column | What it shows |
|---|---|
| **Name** | Type icon and name. The **+** sign at a folder expands it right in the table; an expanded folder shows the number of objects in it. The name of a folder with a screen is bold, see [«Screen editor», section «Folder screens»](../../mnemo/editor.md#folder-screens) |
| **Type** | Object type: `FOLDER`, `user_script`, a primitive name, etc. |
| **Title** | The object title from its form |
| **Runtime** | For a folder, whether Runtime of its objects is on (`ON` / `OFF`); for a Runtime object, whether it is switched off with the **Disabled** field |
| **Run Nodes** | For a Runtime object, the node it runs on, for example `:atom:fp@master.fp`; for a folder, its **Runtime nodes** list |
| **State** | For a Runtime object, `Run` (running) or `Stop` |
| **Errors** | For a Runtime object, the last error; details in [«Diagnostics of Runtime objects»](../../administration/diagnostics/diagnostics.md) |

In the example both sites are expanded: `north` holds two pumps, `south` one. Every project has the `@FIXED SCREEN AREA` folder: the fixed screen is drawn in it, see [«Screens and navigation», section «Fixed screen»](../../mnemo/screens.md#fixed-screen).

## Creating a folder

Folders split the project into sites, units and machines: each folder can have its own screen, its own access rights and its own nodes on which its objects run.

Click **Create**. The type selection window opens; the types are grouped:

| Group | What it holds |
|---|---|
| **iot** | HTTP, MQTT, WebSocket IoT connections, their sources and actions, see [«IoT connections»](../../data_collection/IoT/IoT.md) |
| **plc** | Controller connections, see [«PLC connections»](../../data_collection/plc_connections/index.md) |
| **primitives** | Project primitives |
| **prototypes** | Project prototypes, see [«Prototypes»](../../project_objects/prototypes/prototypes.md) |
| **system** | Built-in Studio types: `FOLDER` (folder), `ARCHIVE`, `REPLICA`, `alarm_template`, `calculation`, `dsf_service`, `graph_engine`, `js_library`, `modeling`, `user_script` |

A double click opens a group, the path line above the list returns to the groups, the magnifier searches for a type by name. Types that can be created in the open folder are bold.

In the example the **system** group is open and `FOLDER` is selected:

![Type selection window: system group, FOLDER selected](images/tree_02_type.png)

Click **Ok**. The form of the new folder opens:

![Form of folder north](images/tree_03_folder_form.png)

Above the tabs are the fields common to all objects:

| Field | Meaning |
|---|---|
| **Folder** | Path of the folder in which the object is created. For the project root, `/` |
| **Pattern** | Object type |
| **Name** | Name in the tree and in the object path. Must be unique within the folder: on a clash an **ERROR!** window with the text `not_unique` and the name appears, and the object is not saved |
| **Title** | Object caption, shown in the **Title** column |

The **settings** tab (**System** section) holds the folder fields:

| Field | Meaning |
|---|---|
| **Storage** | The database that holds everything created in the folder, see [«Storages», section «A separate database for a folder»](../../data_storage/storage/storage.md#a-separate-database-for-a-folder) |
| **Runtime**, **Runtime nodes** | Whether the folder's objects run and on which nodes, see [«Cluster nodes», section «Where objects run»](../../administration/nodes/nodes.md#where-objects-run) |
| **Title** | The same value as **Title** above the tabs |
| **Icon**, **Alias**, **Favorite** | How the folder screen looks to the operator in the Favorites and History windows, see [«Screens and navigation», section «Folder fields»](../../mnemo/screens.md#folder-fields). The icon also appears in the **Name** column |

In the example **Name** is `north` and **Title** is "North site"; the other fields are left as they are. Click **save**: the folder appears in the table.

## Moving between folders

A double click on a folder opens it: the table shows its contents and the path line above the table shows its name, for example `⌂ / north`. The house icon in the path line returns to the project root.

![Folder north open](images/tree_06_inside.png)

**Create** creates an object in the open folder. The **+** sign only expands a folder in the table without opening it: this way you can view several folders at once, as in the picture in [The General View window](#the-general-view-window).

## Creating an object

Open folder `north` and click **Create**. In the example primitive `pump` is selected in the **primitives** group, **Ok**. In the instance form **Name** is `pump_1` and **Title** is "Pump P-1":

![Form of object pump_1](images/tree_04_object_form.png)

The **Folder** line shows where the object goes: `/north`. Below the common fields are the fields of the type itself. For a primitive instance these are its fields with the **Run-time** flag, `pressure` in the example, see [«Primitives», section «Instances in the General View»](../../project_objects/primitives/primitives.md#instances-in-the-general-view). Built-in types have their own fields on the **settings** tab; Runtime objects have the **State**, **Node**, **PID**, **Disabled** panel at the top of the tab, see [«User scripts», section «A running script»](../../project_logic/user_script/user_script.md#a-running-script).

Click **save**. The object appears in the folder with `pump` in **Type** and "Pump P-1" in **Title**.

## Editing and renaming

The form of an existing object opens with a double click on it or with **Edit** (available when one object is selected). Change the fields and click **save**; **cancel** closes the form without saving.

To rename an object, change **Name** in the form and save. The object path changes with the name.

Buttons in the top right corner of the form:

| Button | Action |
|---|---|
| Circular arrow (**Refresh**) | Reloads the object fields from the server |
| Two sheets (**Copy Path**) | Copies the object path to the clipboard, for example `/north/pump_1` |

## Copying

Copying quickly gives objects of the same kind with the same settings: pumps of one series, identical units on different sites.

1. Select an object with a click. Select several objects with a **Ctrl** click; **Copy** is available only if all selected objects are in the same folder.
2. Click **Copy**, open the folder where the copies are needed and click **Paste**.
3. In the **Paste items?** window keep **Operation** `copy`, enter the number of copies in **Copies count** and click **OK**.

![Paste items? window: two copies](images/tree_05_paste.png)

A copy gets the name of the source object with a number — `<name>_1`, `<name>_2` and so on — together with its title and fields. A folder is copied with all its contents.

In the example `pump_1` is pasted into the same folder `north` in two copies: `pump_1_1` and `pump_1_2` appeared with the title "Pump P-1". They were renamed in the form to `pump_2` and `pump_3` with the titles "Pump P-2" and "Pump P-3".

## Moving

Moving transfers an object to another folder without a copy. It uses the same window as copying.

1. Select the object and click **Copy**.
2. Open the target folder and click **Paste**.
3. In the **Paste items?** window select `move` in **Operation** (the **Copies count** field becomes unavailable) and click **OK**.

The object disappears from the old folder and appears in the new one with the same name.

In the example a second site was created — folder `south` with the title "South site", as in [Creating a folder](#creating-a-folder) — and `pump_3` was moved into it. `pump_1` and `pump_2` stayed in `north`.

## Search

When there are many objects, you find the one you need by name. The magnifier icon on the right above the table opens the search line. Enter at least three characters and press **Enter** or the magnifier next to the line. With fewer characters the message "You must enter at least 3 characters to search" appears.

Search runs over the object path, ignores case and covers only the open folder, including nested folders. Titles are not searched. Under the name of each found object the folder it lies in is shown.

In the example a search for `pump` from the project root finds the three pumps on both sites:

![Search result for pump](images/tree_07_search.png)

A double click on a found folder opens it, on an object opens its form. The cross in the search line closes search and returns the table of the open folder.

## Refreshing the list

The table does not refresh by itself when the project is changed elsewhere: by another engineer, by you in another browser tab, by an import. The circular arrow on the left of the control panel reloads the table of the open folder.

## Deleting

Select objects and click **Delete**. A window with the question `delete items: <number>` appears; **yes** deletes, **no** cancels.

A folder is deleted with all its contents. Deleted objects can only be brought back by importing a file made beforehand, see [Folder export and import](#folder-export-and-import).

## Folder export and import

A folder file transfers its contents to another folder or another project, and also serves as a copy of the folder before major changes. The whole project is transferred with a project file, see [«Project import and export»](../../project_objects/import_export/import_export.md).

**Export.** Open a folder and click **Export folder**. The browser saves the file `folder.fp` with the contents of the open folder; the folder itself is not in the file, and neither are its own screens. In the example `pump_1` and `pump_2` are exported from `north`. To transfer a folder together with its screens, export the folder that contains it or the whole project. A single screen is transferred with a file from the editor, see [«Screen editor», section «Exporting and importing a screen»](../../mnemo/editor.md#exporting-and-importing-a-screen).

**Import.** Open the folder to load objects into and click **Import folder**. The **Import folder from file** window opens:

![Import folder from file window](images/tree_08_import.png)

Select the file with **Select files...**, turn on the switches you need and click **save**. The message `The folder was imported successfully` appears. Objects from the file go into the open folder.

The switches are the same as for a project import, only they act within the open folder:

| Switch | What it does |
|---|---|
| **create** | Creates objects from the file that are not in the folder |
| **Update** | Writes the fields from the file into objects present both in the file and in the folder |
| **Delete** | Deletes objects from the folder that are not in the file |

If all switches are off, the import changes nothing. Switch combinations and when to use which are in [«Project import and export», section «Importing an export file»](../../project_objects/import_export/import_export.md#importing-an-export-file).

## Project Runtime

Runtime objects — scripts, calculations, archives, connections — run only while the project Runtime is started. The control panel button shows what can be done with it now:

- **Start Runtime** — the project Runtime is stopped; after confirming with **yes** the objects start, `Run` appears in **State** and a node in **Run Nodes**;
- **Stop Runtime** — Runtime is running; after confirming with **yes** all Runtime objects of the project stop (**State** `Stop`).

Studio does not depend on the project Runtime: while Runtime is stopped, folders and objects are created and changed as usual, only Runtime objects do not run.

To stop the objects of one folder only, use the **Runtime** field in its form; for one object, the **Disabled** field in its form, see [«Cluster nodes», section «Where objects run»](../../administration/nodes/nodes.md#where-objects-run).

## Other control panel buttons

| Button | What it does | Where it is described |
|---|---|---|
| **Screen** | Opens the screens window of the open folder; at the root, the project screens | [«Screen editor», section «Folder screens»](../../mnemo/editor.md#folder-screens) |
| **Export project**, **Import project** | Open the same windows as the **Export project to file** and **Import project from file** icons on the auxiliary control panel | [«Project import and export»](../../project_objects/import_export/import_export.md) |

# Conclusion

| Task | What to use |
|---|---|
| Set up a folder for a site or unit | **Create** → **system** → `FOLDER` |
| Create an object in a folder | Open the folder with a double click → **Create** → type |
| Change or rename an object | Double click on the object, **Name** → **save** |
| Make several identical objects | **Copy** → **Paste**, `copy`, **Copies count** |
| Move an object to another folder | **Copy** → **Paste**, `move` |
| Find an object | Magnifier above the table, at least three characters of the name |
| See changes made elsewhere | Circular arrow on the left of the control panel |
| Transfer or save a folder | **Export folder** / **Import folder** |
| Start or stop all Runtime objects | **Start Runtime** / **Stop Runtime** |

Order of work:

1. Create the folders of sites and units.
2. Create objects in them; multiply objects of the same kind by copying.
3. Arrange objects in folders by moving.
4. Before major changes, save the folder to a file.
5. Start the project Runtime and check the **State** and **Errors** columns.
