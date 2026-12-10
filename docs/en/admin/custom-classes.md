# Create custom classes

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten from the code of `4.0.0-rc.5` (`js/src/modules/CmdbConfiguration`, `routes/settings/cmdb.yaml`, `AdvancedSecurityBundle/config/default/rights.yaml`) and the documentation instance (4.0.0-rc.4, 2026-12-10). The documentation instance has no custom class, so the fields Title and Icon of a custom class are described from `ClassificationForm.js` only. Dialogs were opened and closed with Cancel; nothing was saved. Correction: the right "Manage Classes" belongs to the CMDB rights, not to the Administration rights. -->

The classes shipped with i-doit up cover most IT documentation needs.
When the standard model is missing a concept, an administrator can define a **custom class**: a new object type with its own icon, its own categories, and its own collection memberships.
This page describes how to create a class and which settings a class has.
Deleting classes and managing collections is described in [Manage classes and collections](class-collection-management.md).

## Requirements

- **Right:** You need the right **Manage Classes** in the **CMDB** rights, see [Rights and permissions](rights-and-permissions.md).
    The page **Settings > CMDB Configuration > Classes** is only reachable with this right.
- **License:** New classes are limited by the metric **Custom classes**, see [Licenses](licenses.md#metrics-of-i-doit-up).
    When the limit is reached, **New class** is disabled.

## Open the class list

Open **Settings** from the user menu (top right) and go to **CMDB Configuration > Classes**.
The structure of the list is described in [Manage classes and collections](class-collection-management.md#classes).

## Create a class

1. Click **New class +** above the list.
    The dialog **Create new class** opens.
2. Enter the **Name**.
3. Under **Collection**, select one or more [collections](../user/basics/collections.md).
4. Click **Save**.

![The dialog "Create new class" with the required field Name ("Type a name"), the field Collection ("Select collection"), and the dark banner "No Collection selected: Classes without any collections remain hidden in the system and users are unable to use the class." The button Save is disabled, next to it is Cancel.](../img/admin/cmdb-class-new.png)

**Save** stays disabled as long as the name is empty.
As long as no collection is selected, the banner **No Collection selected** warns that the class stays hidden and users cannot use it.
You can still save the class and add collections later.

After saving, i-doit up selects the new class in the list and shows its details.
New classes appear in the [Finder](../user/finder/finder.md) as soon as they belong to at least one collection.

## Class details

Select a class in the list to see its details.
The tab **Details** contains the settings of the class, the tab **Statistics** shows how many objects use it.

![The class Server in the settings. The list on the left shows the classes with their icon and the number of categories; Server is selected. The details show the button Delete, the tabs Details and Statistics, the fields Location Class ("Disable") and Collections ("Hardware"), the section "Table columns" with the buttons Edit and Reset default and a preview table, and the list "Containing categories (19)" with the button Add category. The preview table is covered by a loading indicator.](../img/admin/cmdb-classes.png)

<!-- REVIEW (`cpm358`, 2026-12-10): on the documentation instance, the preview of the table columns stays covered by a loading indicator in the headless browser (several attempts, 30 seconds). Check in a normal browser and retake the screenshot if this is an artefact; otherwise it is a bug, see the findings. -->

| Field | Description |
|---|---|
| **Title** | Only for custom classes, required. The name of the class. |
| **Icon** | Only for custom classes. The icon next to the class name, selected from a predefined list. |
| **Location Class** | **Is used as location**: objects of this class can be the location of other objects, for example floors or racks, see [Locations](../user/basics/locations.md). **Disable**: objects of this class cannot be a location. |
| **Collections** | The collections the class belongs to. A class without a collection is hidden from users. |
| **Table columns** | The default columns of the object list of this class, see [Table columns](#table-columns). |
| **Containing categories (n)** | The categories of the class, see [Add or remove categories](#add-or-remove-categories). |

For classes that ship with i-doit up, **Title** and **Icon** are not shown and cannot be changed.

### Change a field

Changes in the tab **Details** are saved field by field, without a separate save button:

1. Hover over the value and click the edit icon that appears.
2. Change the value.
3. Click **Confirm** to save it, or **Cancel** to discard it.

A notification confirms the change, for example _Class Server updated_.

## Table columns

The section **Table columns** defines which attributes the object list of this class shows by default, see [Preset configuration](../user/finder/preset-configuration.md).
Below the heading, a preview table shows the current columns with an example object.

- **Edit** opens the dialog **Edit table columns**.
- **Reset default** opens the dialog **Reset table columns to default?**: _All customizations will be reset to the default table columns of this class. This action cannot be undone._ **Yes, reset** confirms.

![The dialog "Edit table columns" for the class Server. Below the hint "Select attributes to be shown in table columns of this class." are the class selector and the search field "Search for attributes". The left list "Available attributes (308)" groups the attributes by category, the right list "Columns in table (8)" shows the selected columns grouped by General, Model, and IP networking. Between the lists are two arrow buttons. Below is the "Table columns preview" with the columns Name, Lifecycle stage, Purpose, Vendor, Model, and IP address, and the buttons Save and Cancel.](../img/admin/cmdb-class-table-columns.png)

In the dialog **Edit table columns**:

1. Select attributes in **Available attributes** and move them to **Columns in table** with the arrow button, or drag them.
2. Select columns in **Columns in table** and move them back to remove them.
3. Check the result in **Table columns preview**.
4. Click **Save**.

A notification confirms _Table columns for class … were updated_.

## Add or remove categories

The list **Containing categories (n)** shows the categories that objects of this class have.

**Add categories:**

1. Click **Add category +**.
2. In the dialog **Add category**, search for categories and check them.
    The checked categories are listed under **Added categories**, the others under **Not added categories**.
3. Click **Confirm**.

![The dialog "Add category" with a search field and the list "Added categories (19)". All categories of the class Server are checked, for example Access, Accounting, CPU, General, and Memory. At the bottom are the buttons Confirm and Cancel.](../img/admin/cmdb-class-add-category.png)

**Remove a category:**
Hover over the category in the list and click the round **×** icon.
The category is removed from this class immediately, the category itself is not deleted.
The category **General** cannot be removed this way.

You can also assign a category to classes in the [Category Builder](category-builder.md#category-settings), field **Classes**.

<!-- REVIEW (`cpm358`, 2026-12-10): whether the values of a category stay in the objects when the category is removed from their class, and reappear when it is added again, was not checked (needs a save). -->

## Statistics

The tab **Statistics** shows the table **Usage details** with one row per tenant: **Tenant** and **Number of objects**.
The icon in the first column (tooltip _Open tenant in new tab_) opens the Finder of that tenant in a new tab, filtered to the class.
If the class is used in tenants you have no access to, a note says so.

![The tab Statistics of the class Server with the heading "Usage details" and a table with an action column and the columns Tenant and Number of objects. One row shows the tenant Default with 1 object.](../img/admin/cmdb-class-statistics.png)

## Further readings

- [Manage classes and collections](class-collection-management.md)
- [Classes](../user/basics/classes.md)
- [Collections](../user/basics/collections.md)
- [Categories and attributes](../user/basics/categories-and-attributes.md)
- [Creating custom categories](custom-categories.md)
- [Preset configuration](../user/finder/preset-configuration.md)
