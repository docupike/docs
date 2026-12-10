# JDisc rights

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
| **Start JDisc discovery jobs** | Starting discovery jobs in JDisc. |
| **Manage sync profiles** | Editing, exporting, and importing sync profiles. |
| **Manage matching profiles** | Editing matching profiles and using the matching preview. |
| **Start JDisc syncs on objects** | **Sync now** and **Discover and sync** in the JDisc widget of an object. |

**Manage JDisc settings** is the base right.
Users without it cannot see bridges, JDisc devices, or sync logs, also not through the API of the add-on.

To grant the rights, open the rights settings of i-doit up, choose the topic **Add-ons**, and then **JDisc add-on**.
The names of the rights stay English, also on a German user interface.
When the add-on is registered for the first time, the admin role receives all rights of the add-on.

## Which right opens which page

The add-on checks the rights itself, also for every request a page sends.
A user without the right sees the i-doit up error page for missing access, or a message that names the missing right.

| Page or function | Right |
| --- | --- |
| **JDisc** in the menu: bridge list, bridge pages, sync logs, device list, estimate, running syncs | **Manage JDisc settings** |
| Setup of a bridge, registration of a bridge | **Manage i-doit up jdisc bridges** |
| Bridge settings: name, JDisc connection, deleting the bridge | **Manage i-doit up jdisc bridges** and **Manage JDisc settings** |
| **Start sync**, **Sync selection**, pause, resume, stop | **Start JDisc syncs** and **Manage JDisc settings** |
| Scheduled syncs on the bridge page | **Manage scheduled syncs**, **Start JDisc syncs**, and **Manage JDisc settings** |
| **Discovery Info** | **View JDisc discovery info** and **Manage JDisc settings** |
| Starting discovery jobs | **Start JDisc discovery jobs** and **Manage JDisc settings** |
| Links from a sync log or schedule to its profiles | **Manage sync profiles** or **Manage matching profiles**, otherwise the name is plain text |
| Settings, **Sync Profile** | **Manage sync profiles** |
| Settings, **Matching Profile** | **Manage matching profiles** |
| Object widget: **Sync now**, **Discover and sync** | **Start JDisc syncs on objects** and **Start JDisc syncs** |
| Object widget: **Open sync log** | **Manage JDisc settings** |
| Object widget: what is shown | No add-on right, everyone who may open the object |

Buttons and links for actions you do not have the right for are hidden, for example the checkboxes of the device list without **Start JDisc syncs**.

## The add-on acts as you

A sync you start, the actions of the object widget, and the device list read and write i-doit up with your own i-doit up rights, from start to end.
Someone else opening a JDisc page meanwhile does not change that.
Besides the rights of the add-on, the person who starts a sync therefore needs the i-doit up rights to read all objects and to create and change the objects the sync writes.
If these rights are missing, the sync log names the user and the objects i-doit up refused.

Scheduled syncs run as the user who saved the schedule, with an API token created for this purpose.

## Further readings

-   [JDisc add-on](../jdisc.md)
-   [Sync JDisc devices](syncs.md)
-   [Troubleshooting JDisc](troubleshooting.md)
-   [Rights and permissions](../rights-and-permissions.md)
