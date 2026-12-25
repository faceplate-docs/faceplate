# ECOMET management page

A document for the integration engineer: what the ECOMET database management page shows, how it differs from Studio, how to sign in to it and how to open it over HTTPS.

# Contents

- [Glossary](#glossary)
- [Introduction](#introduction)
- [Main part](#main-part)
    - [Signing in](#signing-in)
    - [What the page shows](#what-the-page-shows)
    - [HTTPS for the page](#https-for-the-page)
- [Conclusion](#conclusion)

# Glossary

| Term | Meaning |
|---|---|
| ECOMET | The FACEPLATE database; it stores the project |
| ECOMET management page | A service page of the node that shows the ECOMET database directly |

# Introduction

Everything the engineer builds in Studio (folders, objects, screens, users, roles) is stored in the ECOMET database. Studio shows this database through its sections: the project tree, object forms, user lists. The ECOMET management page shows the same database directly: all folders and objects from the root `/root`, including service ones that have no section in Studio.

| | Studio | ECOMET management page |
|---|---|---|
| What is shown | The project by main menu sections | The whole database from the root `/root`, including users, roles, nodes and service data |
| What for | Building and configuring the project | Service actions that Studio does not have, for example during a [major update](../update/major.md#ecomet-management-page) |
| Address | `http://<server>:9000/fp/studio` | `http://<server>:8000/static/admin.html` |
| Interface language | The user's language | English only |

The project is built in Studio; the ECOMET management page is opened only for actions that Studio does not have.

You need an account with the role `.administrators` and access from the workstation to port 8000 of the server. For HTTPS, also access to the server files and console.

# Main part

## Signing in

Open `http://<server>:8000/static/admin.html`. The page opens with its own sign-in form **Authorization**: **Login**, **Password**, the **Enter** button.

![Sign-in form of the ECOMET management page](images/ecomet_01_login.png)

A user with the role `.administrators` can sign in. For a user without this role the page does not show the database. The role is assigned in [Users](../../access/users.md).

## What the page shows

After signing in, the database root `/root` opens.

![ECOMET management page: database root /root](images/ecomet_02_page.png)

At the top are the path of the open folder and the `..` button to go one level up, in the centre is the table of the folder content, below it is the page navigation. A folder is opened with a double click. The buttons at the bottom:

| Button | Action |
|---|---|
| **create** | Create an object in the open folder |
| **edit** | Open the properties of the object marked with a check box |
| **delete** | Delete the marked object |
| **query** | Open the database query window, see [ECOMET query language](../../data_storage/ecomet_query/ecomet_query.md) |

## HTTPS for the page

By default the page opens only over HTTP, on port 8000. HTTPS on port 8443 is turned on in the settings file `fp.ecomet.config`; then the page opens at `https://<server>:8443/static/admin.html` with the same node certificate that Studio and Runtime use. HTTP on port 8000 keeps working until it is turned off in the same file. How to turn on HTTPS, turn off HTTP, replace the certificate and keep track of its validity: [Ports, HTTPS and node certificate, section "ECOMET management page"](../network/network.md#ecomet-management-page).

# Conclusion

1. The project is built in Studio; the ECOMET management page is opened for service actions that Studio does not have.
2. Address: `http://<server>:8000/static/admin.html`; sign in as a user with the role `.administrators`.
3. HTTPS on port 8443 is turned on separately, in the settings file `fp.ecomet.config`.
