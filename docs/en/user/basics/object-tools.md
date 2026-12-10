# Object tools

The section **Tools** at the bottom of the sidebar on the [object details page](object-details.md) collects pages that are not categories: **History**, **Permissions**, and **Relations**.
This page explains the history and the permissions of an object; the relations have their own page.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`modules/Logbook`, `modules/ObjectDetails/containers/Permissions`, `modules/PermissionsSettings`, translations `history.*`, `modules.settings.permissions.*`) and checked on the documentation instance (4.0.0-rc.4, object SRV-RZ01-U01, 2026-12-10). Relations added for 4.0 (route in `v4.0.0-rc.5`, see relations.md). -->

## Open the tools

1. Open the object.
2. Scroll to the end of the sidebar **Overview** and click **Tools**.
3. Click **History**, **Permissions**, or **Relations**.

The address changes to `/object/{object-id}/history`, `/object/{object-id}/permissions`, or `/object/{object-id}/relations`.

## History

The history lists every change of this object: who changed what and when.

![Tools > History of the server SRV-RZ01-U01. Above the table the filters "Type of change", "Changed by", and "Affected categories". The table has the columns Actions, Date of change, Type of change, Affected category, and Changed by, and lists ten changes of the type "Set data" by Admin, for example in the categories Contacts, Installed OS, Location, and Devices. Below the table "18 entries" and the page navigation.](../../img/user/basics/object-tools-history.png)

### Columns

| Column | Content |
|---|---|
| **Actions** | Arrow icon that opens the details of the change. |
| **Date of change** | Date and time of the change. The list is sorted by this column, newest first. |
| **Type of change** | For example **Set data**, **Unassigned entry**, **Object archived**, or **Object restored**. |
| **Affected category** | The category in which the change happened. |
| **Changed by** | The user who made the change. |

### Filters

| Filter | Description |
|---|---|
| **Type of change** | Shows only changes of the selected types. |
| **Changed by** | Shows only changes by the selected users. |
| **Affected categories** | Shows only changes in the selected categories. |

### Details of a change

Click the arrow icon in the column **Actions**.
The page **Change details in _name_** shows the **Affected category**, the **Change type**, the **Date of change**, and **Changed by**, and under **Overview of changes** every changed **Attribute** with its value before (**Changed from**) and after the change (**Changed to**).

### History in other places

- The widget **History** on the right of the object page shows the last changes; **View complete history** opens this page.
- **History** in the top bar opens the history of the whole tenant, see [Top bar](top-bar.md).

## Permissions

The page **Permissions on object** lists every permission that applies to this object: for the object itself, for its class, its location, or for all objects.
Use it to answer the question _Who can read or change this object?_ without searching the permission settings.

![Tools > Permissions of the server SRV-RZ01-U01 with the heading "Permissions on object" and an icon that opens the permission settings. The table has the columns "User / Role / Group", Scope, Scope Details, Permission, and Category and lists three permissions: admin with All Objects and All permissions, admin with Object lifecycle and Create, Delete, and user with All Objects and Read. Below the table "3 permissions".](../../img/user/basics/object-tools-permissions.png)

### Requirements

You need the right **Manage Permissions** in the **Administration** rights.
Without it, the page shows _No permission_.

### Columns

| Column | Content |
|---|---|
| **User / Role / Group** | Who the permission is granted to. |
| **Scope** | What the permission covers, for example **All Objects**, **Objects in class**, **Objects in location (and Sublocations)**, **Specific Object**, **Own created objects**, or **Object lifecycle**. |
| **Scope Details** | The class, location, or object of the scope. |
| **Permission** | The operations, for example **Read**, **Edit**, **Create**, **Delete**, **Archive / Delete / Restore**, or **All permissions**. |
| **Category** | The category the permission is limited to; _n / a_ if it applies to all categories. |

The table is read-only.
To add or change permissions, click the icon next to the heading; it opens **Settings > User management > Permissions** in a new tab, see [Permissions](../../admin/permissions.md).

<!-- REVIEW (`cpm358`, 2026-12-10): on the documentation instance the column "Scope Details" shows "No permission" with a prohibition icon for the scopes "All Objects" and "Object lifecycle", which have no details (screenshot object-tools-permissions.png). This reads like a denied permission. Question for development, see findings. -->

## Relations

**Relations** shows the relations of this object to other objects and lets you create new ones.
See [Relations](relations.md).

## When to use which tool

- **Tools > History**: you want to know who changed what on this object, for example after an unexpected change.
- **Tools > Permissions**: you want to check or troubleshoot who can read or change this object.
- **Tools > Relations**: you want to see or document how this object depends on other objects.
- For attribute values, IP addresses, contracts, and so on, use the regular [categories](categories-and-attributes.md).

## Further readings

- [Object details page](object-details.md)
- [Relations](relations.md)
- [Top bar](top-bar.md)
- [Permissions](../../admin/permissions.md)
- [Rights and permissions](../../admin/rights-and-permissions.md)
