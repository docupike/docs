# Bulk-action dialogs

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of 4.0.0-rc.5 (`js/src/pages/EditPage`, `js/src/modules/ObjectCreation`, `js/src/modules/ClassEditing`, `modules.category-edit.*`, `modules.object-creation.*`, `modules.edit-class.*` in `l10n/static/messages.en.json`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10; dialogs opened and cancelled, nothing saved). The former description (multi-edit modal with "Leave unchanged / Set value / Clear value", duplicating several objects with a name suffix) did not match the product. -->

The actions in the menu **Edit** above the Finder table (see [Bulk actions](bulk-actions.md)) open a page or a dialog in which you make or confirm the change.
This page describes them.

## Multi-edit page, Edit (n)

**Edit** or **Edit (n)** opens the selected objects on a page of their own.

![The multi-edit page "Edit General of Abteilung Einkauf, Abteilung ..." with the buttons "Save" and "Save and close". Left the list "Objects" with "Select all" and three ticked person groups. In the middle the list "Categories" with "Contacts (linked objects)", "General" (selected), and "Person group members". Right the category "General" as a table with one row per object and the columns Name, System ID, Lifecycle stage, Purpose, and Tags.](../../img/user/finder/multi-edit-page.png)

| Area | Content |
|---|---|
| **Header** | Back arrow, title _Edit {category} of {objects}_, **Save**, **Save and close** |
| **Objects** | The selected objects with checkboxes and **Select all**. Untick objects to leave them out of the table. |
| **Categories** | The categories of the class. Click a category to edit it. |
| **Table** | One row per object, one column per attribute of the category. Edit the values directly in the cells. |

1. Select the objects in the Finder and click **Edit** or **Edit (n)**.
2. Click the category in the list **Categories**.
3. Change the values in the rows of the objects.
4. Click **Save**, or **Save and close** to return to the Finder.

i-doit up confirms with _Changes saved_.
If values are invalid, the page shows _There are validation errors_ and marks the categories and fields; fix them and save again.
If you leave the page with unsaved changes, i-doit up asks: _You will lose all unsaved work. Are you sure you want to leave this page?_

Limits:

- All objects must belong to the same class, otherwise i-doit up shows _Cannot edit objects of different classes_.
- Archived objects and objects you may not edit are removed from the list (_One or more objects can not be edited_).
- New entries in multi-value categories can only be added with one object selected (_Select a single object to create a new entry_).

## Duplicate

**Duplicate** works for one object at a time.
With several objects selected, i-doit up shows _Cannot duplicate more than one object at once. Please select only one object to duplicate._

![The dialog "Duplicate Abteilung Finanzen" with the field "Name" (required, prefilled with "Abteilung Finanzen"), the ticked checkbox "Duplicate all Object Categories", the toggle "Show Categories", and the buttons "Save" and "Cancel".](../../img/user/finder/duplicate-object.png)

| Field | Meaning |
|---|---|
| **Name** | Name of the copy, prefilled with the name of the original. Required. |
| **Duplicate all Object Categories** | Copies the data of all categories of the original. **Show Categories** lists the categories. |

Some categories cannot be copied for technical reasons; the dialog then says _Some categories can't be duplicated because of technical dependencies._
**Save** creates the copy; i-doit up confirms with _An object has been duplicated._ and _A new object "{name}" has been created successfully._
**Cancel** closes the dialog.

## Change class, Change class (n)

**Change class (n)** moves the selected objects to another class.

![The dialog "Change class" with the required field "Class" (placeholder "Select an object class") and the buttons "Save" and "Cancel".](../../img/user/finder/change-class.png)

1. Select the target class under **Class**.
2. If the target class does not have all categories of the current class, the dialog shows the banner _Some categories are missing in selected class_.
    **Show missing categories** lists them.
    Their content is not lost: it stays hidden until the categories are assigned to the target class.
3. Click **Save**.

i-doit up shows the progress (_Changing class (n/m)_) and then _The class for n objects was changed to {class}_.
Objects you may not change are left out (_Limited permission_); archived objects cannot be changed.

## Archive, delete, restore

The state changes ask for confirmation in the dialog _{Action} object?_, see [Bulk actions](bulk-actions.md#confirm-a-state-change).

## Further readings

- [Bulk actions](bulk-actions.md)
- [Notifications](../basics/notifications.md)
- [Object details page](../basics/object-details.md)
