# Create an object

With **New object** you add objects to your CMDB.
One dialog creates a single object or up to 100 objects of the same class at once, numbered automatically if you like.
This page explains the fields of the dialog, the numbering, and what happens after saving.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`modules/ObjectCreation`: `CreateButton.js`, `CreateObjectDialog.js`, `ObjectsCreationStrategies.js`, `AffixOptions.js`, `constants/validation.js`, `objectCreation.sagas.js`; `library/permissions.js` `checkCanCreate`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10). The dialog was only opened and closed with Cancel; saving was not tested on the instance. -->

## Requirements

You need the permission to create objects of the class: a permission with the scope **Object lifecycle** and the operation **Create**, for the class or for all classes.
See [Permissions](../../admin/permissions.md).

- Without this permission for any class, i-doit up does not open the dialog and shows _Limited permissions_ with the text _You cannot create object because of limited permissions_.
- If you can create objects of a class but not read them, i-doit up warns you: _You don’t have a reading permission for the selected class. Therefore you will not be able to see your created objects_.

Object creation is not limited by the license.

## Open the dialog

- In the [Finder](../finder/finder.md), click **New object** above the object table, or press <kbd>n</kbd>.
- In [Locations](locations.md#add-objects-to-a-location), the dialog **Add objects** also has the button **New object**.

If a class is selected in the Finder, the dialog preselects it.
If the collection **Favorites** is selected and you have no favorite class yet, i-doit up shows _You need to favorite at least one class to create new objects._

## Fields

![The dialog "Create new object" with the name SRV-RZ02, the class Server, the number of objects 3 with the hint "Max. 100 objects can be created at once", the field "Prefix/suffix of object names" with the value Suffix, the fields "Starting number" (1) and "Fixed digits" (1), the preview with SRV-RZ021, SRV-RZ022, and SRV-RZ023, and the buttons Save and Cancel.](../../img/user/basics/create-object-dialog.png)

| Field | Required | Description |
|---|---|---|
| **Name** | yes | The name of the new object, at most 250 characters (placeholder _Type an object name_). |
| **Class** | yes | The class of the new object (placeholder _Select an object class_). Type to filter the list. |
| **Number of objects** | yes | How many objects you create, from 1 to 100 (hint _Max. 100 objects can be created at once_). Default: 1. |
| **Prefix/suffix of object names** | yes | Shown when you create more than one object. **None**, **Prefix**, or **Suffix**, see below. |
| **Starting number** | yes | Shown with **Prefix** or **Suffix**. The number of the first object. Default: 1. |
| **Fixed digits** | yes | Shown with **Prefix** or **Suffix**. The minimum number of digits, 1 to 5; shorter numbers are filled with leading zeros. Default: 1. |

**Save** creates the objects; **Cancel** or **×** closes the dialog without creating anything.

### Number the names

When you create several objects, choose how their names are built.
The **Preview** shows the first names before you save.

| Setting | Name | Starting number | Fixed digits | Result |
|---|---|---|---|---|
| **None** | `SRV-RZ02` | – | – | `SRV-RZ02`, `SRV-RZ02`, `SRV-RZ02` |
| **Suffix** | `SRV-RZ02-` | 1 | 2 | `SRV-RZ02-01`, `SRV-RZ02-02`, `SRV-RZ02-03` |
| **Prefix** | `-Floor` | 1 | 1 | `1-Floor`, `2-Floor`, `3-Floor` |

With **None**, all objects get exactly the same name.
The number is appended or prepended without a separator; add the separator to the name yourself, for example `SRV-RZ02-`.

## Create objects

1. Click **New object**.
2. Enter the **Name** and choose the **Class**.
3. To create several objects, enter the **Number of objects** and choose **Prefix** or **Suffix** with the **Starting number** and the **Fixed digits**.
4. Check the **Preview**.
5. Click **Save**.

While i-doit up creates the objects, the dialog shows the progress, for example _We’re creating your objects ... please wait (2/3)_.

## After saving

A notification confirms the result:

- One object: _New object has been created._ with the buttons **Filter** and **Open**.
- Several objects: _New objects have been created._ with the number of objects and the button **Filter**.

| Button | What it does |
|---|---|
| **Filter** | Filters the Finder so that it shows only the objects you just created (filter _Recent_). |
| **Open** | Opens the new object on its [details page](object-details.md). |

Fill in further attributes on the details page of each object.

## Duplicate an existing object

To create a copy of an object with its values, open the object and choose **Duplicate** in the **Edit** menu, see [Object details page](object-details.md#actions-in-the-edit-menu).
You can duplicate only one object at a time.

## Further readings

- [Object details page](object-details.md)
- [Classes](classes.md)
- [Locations](locations.md)
- [Bulk actions](../finder/bulk-actions.md)
- [Permissions](../../admin/permissions.md)
