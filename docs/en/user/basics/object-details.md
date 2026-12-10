# Object details page

The **object details page** shows one object with all its categories.
Here you read and edit the attribute values, see the history and the documents of the object, and change its documentation state.
This page explains the layout of the page, the actions in the header, and how you adapt categories, attributes, and widgets to your needs.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`modules/ObjectDetails`, `modules/Finder/containers/Actions`, `shared/modules/Ranking`, `widgets/`, translations `l10n/static/messages.en.json`) and checked on the documentation instance (4.0.0-rc.4, object SRV-RZ01-U01, 2026-12-10). Screenshots from the documentation instance. -->

## Open an object

- In the [Finder](../finder/finder.md) or in [Locations](locations.md), click the arrow icon at the start of the object's row.
- After you create a single object, click **Open** in the notification, see [Create an object](create-object.md).

The address of the page has the form `/object/{object-id}`.
When you select a category, the category ID is added, for example `/object/{object-id}/cmdb.cpu`.
You can bookmark or share this address.

Click the back arrow **←** at the top left to return to the list you came from.

The first time you open an object, the **Quick tour** explains the page in three steps.
Click **Next** to step through it, or **Skip tour** to close it; see [Quick tours](quick-tours.md).

## Layout

![The object page of the server SRV-RZ01-U01. At the top the back arrow, the class icon with the name and the class Server, the button Edit with an arrow for more actions, the state Active, and the field "Search in SRV-RZ01-U01". On the left the sidebar Overview with Favorites, Islands with Documents, and All categories, each category with the number of its entries. In the centre the category General with the attributes Name, System ID, Lifecycle stage, Purpose, Tags, and Description, and below "8 more attributes" with the button Show. On the right the widget area "Widgets (3)" with the widgets Documents (two PDF files and the button Manage in DMS), History, and Information, and the gear icon at the bottom.](../../img/user/basics/object-details.png)

The page has a header and three columns: the category sidebar on the left, the category content in the centre, and the widget area on the right.

### Header

| Element | Description |
|---|---|
| **←** | Back to the list you came from. |
| Class icon, name, class | The name of the object and, below it, its class. |
| **Edit** | Opens the edit view of the object. The arrow next to it opens more actions, see [Actions in the Edit menu](#actions-in-the-edit-menu). |
| State | The documentation state of the object, for example **Active**, see [Documentation state and lifecycle stage](#documentation-state-and-lifecycle-stage). |
| **Search in _name_** | Searches the categories and attributes of this object, see [Search in the object](#search-in-the-object). |
| **Widgets** | Shown only while the widget area is hidden. Shows the widget area again. |

### Sidebar Overview

The sidebar lists everything you can open for this object:

- **Favorites**: your favorite attributes for objects of this class, see [Favorites](favorites.md#favorite-attributes).
- **Islands**: islands of add-ons that are available for this object, for example **Documents** of the [DMS add-on](../dms.md).
- **All categories**: every category of the class, with the number of entries next to the name.
    Categories that belong to a group, for example **Storage** or **Software**, appear below the group name.
- **Tools**: **History**, **Permissions**, and **Relations**, see [Object tools](object-tools.md).

The header of the sidebar has two icons:

- The gear icon **Edit categories** opens a dialog in which you choose which categories the sidebar shows, see [Show and hide categories](#show-and-hide-categories).
- The magnifying glass **Search** opens the field _Search in all categories_, which filters the sidebar by category name.

### Category content

The centre shows the category you selected in the sidebar.
How it looks depends on the kind of category, see [Single-value categories](#single-value-categories) and [Multi-value categories](#multi-value-categories).

### Widget area

The widget area on the right summarizes the object.
By default it shows the widgets **History** and **Information**, plus **Documents** when the DMS add-on is installed.
See [Widgets](#widgets).

## Actions in the Edit menu

Click the arrow next to **Edit** to open the menu with all actions for this object.

![The open menu of the Edit button. Under the heading Edit the entries Edit, Duplicate, and Change class; under the heading Change state the entries Restore, Archive, and Delete.](../../img/user/basics/object-details-edit-menu.png)

| Entry | What it does |
|---|---|
| **Edit** | Opens the edit view, in which you change the attribute values of the object; the same view opens for bulk editing in the Finder, see [Bulk actions](../finder/bulk-actions.md). |
| **Duplicate** | Opens the dialog **Duplicate _name_**, which creates a copy of the object. With **Duplicate all Object Categories** you decide whether the categories are copied as well. Some categories cannot be copied because of technical dependencies; the dialog says so. |
| **Change class** | Gives the object another class. Categories that the new class does not have are not deleted; their content stays hidden until the categories are assigned to the class. |
| **Restore** | Sets the documentation state to **Active**. |
| **Archive** | Sets the documentation state to **Archived**. |
| **Delete** | Sets the documentation state to **Deleted**. |

Before i-doit up changes the state, it asks for confirmation, for example _Archive object?_ with the button **Yes, archive**.

<!-- REVIEW (`cpm358`, 2026-12-10): on the documentation instance, the Edit menu of an active object also offers "Restore" (screenshot object-details-edit-menu.png). `useStatusItems` in `shared/modules/Ranking/consts/hooks.js` hides only the current state; the object page apparently does not pass it. Whether this is intended is a question for development, see findings. -->

To change the state you need the permission for the object lifecycle (**Object lifecycle: create, archive, restore and delete**), see [Permissions](../../admin/permissions.md).
Archived objects cannot be edited; restore them first.

## Documentation state and lifecycle stage

i-doit up uses two different values that are easy to mix up:

| Value | Where you see it | Values | Changed with |
|---|---|---|---|
| **Documentation state** | Header of the object page, column **Documentation state** in the Finder | **Active**, **Archived**, **Deleted** | **Restore**, **Archive**, **Delete** in the **Edit** menu |
| **Lifecycle stage** | Attribute in the category **General** (required) | For example _In operation_, _Planned_, _Ordered_, _Stored_, _Defect_, _Scrapped_ | Editing the attribute |

The documentation state says whether the record is in use in the CMDB.
The lifecycle stage describes the real device or item, for example whether a server is in operation or in stock.

## Single-value categories

A single-value category holds one set of values per object, for example **General**, **Form factor**, or **Model**.
The centre shows the attributes as a form:

- The label of the attribute is above the field.
    Required attributes are marked **REQUIRED**.
- To change a value, click into the field or on the pencil icon **Edit** that appears when you point at the field.
- The star **Add to favorites** next to the field adds the attribute to your favorites, see [Favorites](favorites.md#favorite-attributes).

If a category has hidden attributes, the end of the form shows _8 more attributes_ (with the actual number) and the button **Show**.
**Show** displays the hidden attributes below the others, **Hide** collapses them again.

![The category General with the attributes Name, System ID, Lifecycle stage, Purpose, Tags, and Description. Below the line "8 more attributes" with the button Hide, and the shown attributes Object ID, Last change, Documentation state, and Tenant.](../../img/user/basics/object-details-single-value.png)

### Choose which attributes are shown

The gear icon **Configure attributes** next to the category name opens the dialog **Edit attributes**:

![The dialog "Edit attributes" with a search field, the checked attributes Name, System ID, Lifecycle stage, Purpose, Tags, and Description under "Attributes (6)", the unchecked attributes Object ID, Documentation state, Class, Created by, Created, Changed by, Last change, and Tenant under "Hidden Attributes (8)", and the buttons Confirm and Cancel.](../../img/user/basics/object-details-edit-attributes.png)

1. Click the gear icon next to the category name.
2. Tick the attributes you want to see in the form; untick the ones you want to move behind **Show**.
3. Click **Confirm**.

i-doit up saves the choice for your user account, for this category in all objects of the same class.
Other users are not affected.

## Multi-value categories

A multi-value category holds any number of entries per object, for example **CPU**, **Memory**, **IP networking**, or **Contacts**.
The centre shows the entries as a table:

![The multi-value category CPU with the buttons New entry, Delete (disabled), Columns, and Filters, and a table with two entries and the columns Vendor, Model, Clock speed, Cores, and Threads. Each column header has a star.](../../img/user/basics/object-details-multi-value.png)

| Control | Description |
|---|---|
| **New entry** | Adds an entry. Some categories have their own buttons instead, for example **Add IPv4** and **Add IPv6** in **IP networking**. |
| **Delete** | Deletes the selected entries. Disabled until you select at least one row. i-doit up asks for confirmation (_Delete entry?_); deleting cannot be undone. |
| **Columns** | Chooses the columns of the table, see [Preset configuration](../finder/preset-configuration.md). |
| **Filters** | Filters the entries. |
| Star in the column header | Adds the attribute to your favorites. |
| Arrow icon in a row | Opens the entry. |

If the category has no entries yet, the table shows a prompt such as _There are no IP networking for this object defined yet. Let’s create one._
The number of entries and the page navigation are below the table.

## Show and hide categories

You decide which categories the sidebar shows:

![The dialog "Edit categories" with a search field and the list "Categories (19)", in which every category of the server is checked, for example Access, Accounting, Assigned licenses, Contacts, CPU, and General, and the buttons Confirm and Cancel.](../../img/user/basics/object-details-edit-categories.png)

1. Click the gear icon **Edit categories** next to **Overview** in the sidebar.
2. Untick the categories you do not need. Use the search field to find a category quickly.
3. Click **Confirm**.

i-doit up saves the choice for your user account and applies it to all objects of the same class.
The categories and their data stay unchanged; they are only hidden from your sidebar.
Which categories a class has at all is decided by an administrator, see [Manage classes and collections](../../admin/class-collection-management.md).

## Search in the object

Click into **Search in _name_** in the header and type a term.
i-doit up searches the categories and attribute values of this object and lists the matches under **Results**; click a match to open it.
If nothing matches, the list shows _No results found for “term”. Try adjusting your search._
Before you type, the list shows your last five searches in this object under **Recently searched**.

## Widgets

![The widget area of the server SRV-RZ01-U01 with the heading "Widgets (3)". The widget Documents lists two PDF files with their size and the button "Manage in DMS". The widget History shows three changes "Set data" by admin with date and time and the link "View complete history". The widget Information shows Name, Class, Link, and Contact. Each widget has a drag handle on the left and an arrow on the right. At the bottom the gear icon "Configure widgets".](../../img/user/basics/object-details-widgets.png)

| Widget | Content |
|---|---|
| **Documents** | The documents assigned to the object, with the button **Manage in DMS**. Only with the DMS add-on, see [Documents (DMS)](../dms.md). |
| **History** | The last changes of the object with type, user, and time. **View complete history** opens [Tools > History](object-tools.md#history). |
| **Information** | Key facts such as **Name**, **Class**, **Link**, and **Contact**. |
| **suite plus** | Only on tenants with the [Suite+ bridge](../../admin/suite-plus.md). Shows **Open in Suite+** when the object has a matching asset in Suite+, otherwise _Object is not available in Suite+_. |

You decide which widgets you see and in which order.
i-doit up saves your choice for your user account; it applies to every object.

- **Change the order:** drag a widget by its handle (_Drag to change the order_) to a new position.
- **Show or hide widgets:** click the gear icon **Configure widgets** below the widgets, tick the widgets you want to see, and click **Save**.
    **Reset to default** brings back the default widgets and their order.

    ![The dialog "Configure widgets" with the text "Choose which widgets are shown. To change their order, drag a widget by its handle in the widget area.", the checked boxes Documents, History, and Information, and the buttons Save, Cancel, and Reset to default.](../../img/user/basics/object-details-configure-widgets.png)

- **Hide the whole area:** click the notch in the middle of the left border of the widget area (_Hide widgets_).
    While the area is hidden, the header shows the **Widgets** button, which shows the area again.

If you hide every widget, the area shows _All widgets are hidden_ and the gear icon to show them again.

## Rights and permissions

The object page has no right of its own.
What you see and change depends on your permissions:

- To see the object and its categories you need the **Read** permission for the object, its class, or its location.
- To change values you need the **Edit** permission; for new entries in multi-value categories the **Create** permission.
- For **Archive**, **Delete**, and **Restore** you need the permission for the object lifecycle.
- **Tools > Permissions** requires the right **Manage Permissions**.

Permissions can also be limited to single categories and attributes (**Category Scope**).
See [Rights and permissions](../../admin/rights-and-permissions.md) and [Permissions](../../admin/permissions.md).

## Further readings

- [Objects](objects.md)
- [Object tools](object-tools.md)
- [Favorites](favorites.md)
- [Categories and attributes](categories-and-attributes.md)
- [IP networking](ip-networking.md)
- [Documents (DMS)](../dms.md)
