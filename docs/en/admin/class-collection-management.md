# Manage classes and collections

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten from the code of `4.0.0-rc.5` (`js/src/modules/CmdbConfiguration`, `routes/settings/cmdb.yaml`) and the documentation instance (4.0.0-rc.4, 2026-12-10). Corrected against the previous version: the class list has the groups "In collection" and "Without collection" (not three groups), list items show no collection tags, the texts of the delete dialogs, and the icon of a class can only be changed for custom classes. Dialogs were opened and closed with Cancel or Close; nothing was saved or deleted, so the success notifications are taken from the translation keys. -->

The **CMDB Configuration** section of the settings defines the structure of your CMDB: **Collections** group classes, **Classes** are the object types, and **Categories** hold the attributes.
This page describes the three list pages and the day-to-day actions on them: create and rename collections, assign classes to collections, delete collections, classes, and custom categories.
For creating classes and categories, see [Create custom classes](custom-classes.md) and [Creating custom categories](custom-categories.md).
For the concepts, see [Classes](../user/basics/classes.md) and [Collections](../user/basics/collections.md).

## Rights

Each list page needs its own right in the **CMDB** rights, see [Rights and permissions](rights-and-permissions.md):

| Page | Right |
|---|---|
| **Collections** | **Manage Collections** |
| **Classes** | **Manage Classes** |
| **Categories** and the [Category Builder](category-builder.md) | **Manage Categories** |

Grant the rights in **Settings > User management > Rights**.

## Common layout

Open **Settings** from the user menu (top right).
The group **CMDB Configuration** in the left navigation contains **Collections**, **Classes**, **Categories**, and **Relations**.
Relations are described in [Relations](../user/basics/relations.md).

Each of the three pages has the same layout:

- A list with a create button (**New collection +**, **New class +**, **New category +**) and a search field (_Search in 13 Collections_ and so on).
    The search filters the list by name.
- The number to the right of each list item counts its content: classes for a collection, categories for a class, attributes for a category.
- Hovering over a list item shows a trash icon, if the item can be deleted.
- Selecting an item shows its details on the right.

## Collections

Go to **Settings > CMDB Configuration > Collections**.
The list is headed **Collections (n)**.
Turn on **Show empty only** to list only collections without classes.

![The Collections page in the settings. The list shows 13 collections with the number of classes, for example Hardware with 26; the mouse is over Hardware, which shows a trash icon. On the right, the details of Hardware show the button Delete, the required field Title with the value "Hardware", and the list "Containing classes (26)" with the button Add class.](../img/admin/cmdb-collections.png)

The details of a collection contain:

| Element | Description |
|---|---|
| **Delete** | Deletes the collection, see below. |
| **Title** | Required. Hover over it and click the edit icon to rename the collection, then click **Confirm**. |
| **Containing classes (n)** | The classes of the collection, in alphabetical order. **Add class +** adds classes. |

### Create a collection

1. Click **New collection +**.
2. In the dialog **Create new collection**, enter the **Name**.
3. Click **Save**.

The new collection is empty.
Add classes to it as described in the next section.

### Add classes to a collection

1. Select the collection and click **Add class +**.
2. In the dialog **Add class**, search for classes and check them.
    Checked classes are listed under **Added classes**, the others under **Not added classes**.
3. Click **Confirm**.

![The dialog "Add class" with a search field and the list "Added classes (26)". The classes of the collection Hardware are checked, each with its icon, for example Appliance, Blade server, Client, Printer, Router, and Server. At the bottom are the buttons Confirm and Cancel.](../img/admin/cmdb-collection-add-class.png)

To remove a class from the collection, hover over the class in **Containing classes** and click the round **×** icon.
The class itself is not deleted.
A class can belong to several collections; you can also change its collections on the class, see [Class details](custom-classes.md#class-details).

### Delete a collection

1. Hover over the collection in the list and click the trash icon, or select it and click **Delete**.
2. The dialog **Delete collection** asks _Are you sure you want to delete this collection?_.
3. Click **Delete**.

Deleting a collection does not delete its classes.
Classes that belong to no other collection move to the group **Without collection** of the class list and are hidden from users.

<!-- REVIEW (`cpm358`, 2026-12-10): "hidden from users" follows the banner text of the class dialog ("Classes without any collections remain hidden in the system"); the effect of deleting a collection on objects and on the Finder was not checked (needs a delete). -->

## Classes

Go to **Settings > CMDB Configuration > Classes**.
The list has two groups:

- **In collection (n)**: classes that belong to at least one collection.
- **Without collection (n)**: classes that belong to no collection. Users cannot use them.

Each class shows its icon and the number of its categories.

![The end of the class list. Below the classes in collections, from System account to Workplace, follows the group "Without collection (3)" with the classes Power source, Process, and Supplier.](../img/admin/cmdb-classes-without-collection.png)

Select a class to see its details.
The fields, the table columns, and the categories of a class are described in [Create custom classes](custom-classes.md#class-details).

### Delete a class

A class can only be deleted when no object uses it.

1. Hover over the class in the list and click the trash icon, or select the class and click **Delete**.
2. i-doit up counts the objects of the class:
    - If objects use it, the dialog **Can't delete class** explains: _Class can't be deleted because it is used by … objects. To delete this class, check the usage in class settings and change class of all related objects or delete them._ Click **Close**.
    - Otherwise, the dialog **Delete class** asks _Do you really want to remove this class?_. Click **Delete**.

![The dialog "Can't delete class" in front of the class Server: "Class can't be deleted because it is used by 1 objects. To delete this class, check the usage in class settings and change class of all related objects or delete them." The only button is Close.](../img/admin/cmdb-class-delete-blocked.png)

The tab **Statistics** of the class shows in which tenants the objects are, see [Statistics](custom-classes.md#statistics).

<!-- REVIEW (`cpm358`, 2026-12-10): the trash icon is shown for every class, also for the classes that ship with i-doit up (`ClassificationsGroupList.js` passes `onDelete` for all items). Whether deleting an unused standard class is intended is a product question (Martin). -->

### Remove a category from a class

Select the class, hover over the category in **Containing categories**, and click the round **×** icon.
The category is removed from this class, the category itself is not deleted.
**General** cannot be removed.
See [Add or remove categories](custom-classes.md#add-or-remove-categories).

### Change the icon of a class

The field **Icon** is only shown for custom classes.
Select the class, hover over the icon field, click the edit icon, select an icon from the list, and click **Confirm**.
The notification _Icon for class … was changed._ confirms the change.

## Categories

Go to **Settings > CMDB Configuration > Categories**.
The list has two groups:

- **Assigned to classes (n)**: categories that belong to at least one class.
- **Not yet assigned to classes (n)**: categories that belong to no class and therefore appear on no object.

![The Categories page. The list "Assigned to classes (56)" shows the categories with their number of attributes; Contract with 23 attributes is selected. The details show the button "Edit category", the tabs Details and Statistics, the Category type "Single value", the Constant "cmdb.contract", and the list "Attributes (23)" with Contract type, Contract status, Contract ID, and more.](../img/admin/cmdb-categories.png)

The details of a category contain:

| Element | Description |
|---|---|
| **Edit category** | Opens the [Category Builder](category-builder.md). |
| **Title** | Only for custom categories. Rename the category here or in the Category Builder. |
| **Category type** | **Single value** or **Multi value**, read-only. |
| **Constant** | The technical identifier of the category, for example `cmdb.contract`. It is used in the API and in imports. |
| **Attributes (n)** | The attributes in the configured order. If attributes are hidden, the list is split into **Visible Attributes** and **Hidden Attributes**. |

The tab **Statistics** shows **Usage details** like for classes: the number of objects per tenant that use the category.

### Delete a custom category

Only custom categories show a trash icon; the categories that ship with i-doit up cannot be deleted.

1. Hover over the custom category and click the trash icon.
2. The dialog **Delete category** shows how many objects use the category.
    If objects use it, only **Cancel** is offered.
    Otherwise, click **Delete**.

See [Creating custom categories](custom-categories.md#delete-a-custom-category).

## Further readings

- [Create custom classes](custom-classes.md)
- [Creating custom categories](custom-categories.md)
- [Category Builder](category-builder.md)
- [Classes](../user/basics/classes.md)
- [Collections](../user/basics/collections.md)
- [Categories and attributes](../user/basics/categories-and-attributes.md)
- [Rights and permissions](rights-and-permissions.md)
