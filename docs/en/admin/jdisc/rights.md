# JDisc rights

<!--alex disable failed-->

The JDisc add-on brings nine rights of its own.
This page lists them, shows which right opens which page, and explains which i-doit up rights a sync needs besides them.

## The rights of the add-on

| Right | Allows |
| --- | --- |
| **Manage JDisc settings** | Opening the JDisc pages at all: the bridge list, the bridge pages, the device list, and the sync logs. |
| **Manage i-doit up jdisc bridges** | Setting up, editing, and deleting bridges. |
| **Start JDisc syncs** | Starting, pausing, resuming, and stopping syncs. |
| **Manage scheduled syncs** | Creating, editing, and deleting scheduled syncs. |
| **View JDisc discovery info** | Opening **Discovery Info** of a bridge. |
| **Start JDisc discovery jobs** | Starting, queueing, and stopping discovery jobs in JDisc. |
| **Manage sync profiles** | Editing, exporting, and importing sync profiles. |
| **Manage matching profiles** | Editing matching profiles and using the matching preview. |
| **Start JDisc syncs on objects** | **Sync now** and **Discover and sync** in the JDisc widget of an object. |

**Manage JDisc settings** is the base right.
Users without it cannot see bridges, JDisc devices, or sync logs, also not through the API of the add-on.

To grant the rights, open **Settings → User management → Rights** and choose _Add-on rights → JDisc Add-on_, see [Rights and permissions](../rights-and-permissions.md).
When the add-on is set up for the first time, the admin role receives all rights of the add-on.
Later updates of the add-on keep the rights as you set them.

![The rights of "JDisc Add-on" under Settings, Rights, with the button "New right", the filters "User / Role / Group" and "Right", and one row that grants the user "admin" "All rights".](../../img/admin/jdisc/jdisc-rights.png)

## Which right opens which page

The add-on checks the rights itself, also for every request a page sends.
A user without the right sees the i-doit up error page for missing access, or a message that names the missing right.

| Page or function | Right |
| --- | --- |
| **Add-ons > JDisc**: bridge list, bridge pages, sync logs, device list, estimate, running syncs | **Manage JDisc settings** |
| Setup of a bridge, registration of a bridge | **Manage i-doit up jdisc bridges** |
| Bridge settings: name, JDisc connection, deleting the bridge | **Manage i-doit up jdisc bridges** and **Manage JDisc settings** |
| **Start sync**, **Sync selection**, pause, resume, stop | **Start JDisc syncs** and **Manage JDisc settings** |
| Scheduled syncs on the bridge page | **Manage scheduled syncs**, **Start JDisc syncs**, and **Manage JDisc settings** |
| **Discovery Info** | **View JDisc discovery info** and **Manage JDisc settings** |
| Starting, queueing, and stopping discovery jobs | **Start JDisc discovery jobs**, **View JDisc discovery info**, and **Manage JDisc settings** |
| Links from a sync log or schedule to its profiles | **Manage sync profiles** or **Manage matching profiles**, otherwise the name is plain text |
| Settings, **Sync Profile** | **Manage sync profiles** |
| Settings, **Matching Profile** | **Manage matching profiles** |
| Object widget: **Sync now**, **Discover and sync** | **Start JDisc syncs on objects** and **Start JDisc syncs** |
| Object widget: **Open sync log** | **Manage JDisc settings** |
| Object widget: what is shown | No add-on right, everyone who may open the object |

Buttons and links for actions you do not have the right for are hidden, for example the checkboxes of the device list without **Start JDisc syncs**.
Without any of the profile rights, the group **JDisc** is not shown in the settings.

## The add-on acts as you

A sync you start, the actions of the object widget, and the device list read and write i-doit up with your own i-doit up rights, from start to end.
Someone else opening a JDisc page meanwhile does not change that.
Besides the rights of the add-on, the person who starts a sync therefore needs the i-doit up rights to read, create, and change the objects and categories the sync writes, see [Permissions](../permissions.md).
Because a sync reads every object, starting one also needs the i-doit up right to read all objects.

-   If i-doit up refuses only some objects, the sync goes on with the others, and the sync log names each refused object.
-   If i-doit up refuses writes on three different objects in a row and accepts nothing in between, the sync stops and fails with one line that names the user, for example _Sync failed: Anna Admin may not create or change objects in i-doit up, so the sync stopped._

Scheduled syncs run as the user who saved the schedule, with an API token created for this purpose, see [Scheduled syncs](syncs.md#scheduled-syncs).

## Further readings

-   [JDisc add-on](../jdisc.md)
-   [Sync JDisc devices](syncs.md)
-   [Troubleshooting JDisc](troubleshooting.md)
-   [Rights and permissions](../rights-and-permissions.md)
-   [Permissions](../permissions.md)
