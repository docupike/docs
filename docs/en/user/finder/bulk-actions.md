# Bulk actions

<!-- REVIEW (`cpm358`, 2026-12-10): corrected for i-doit up 4.0 from the code of 4.0.0-rc.5 (`js/src/modules/Finder/containers/Actions/Actions.js`, `js/src/shared/modules/Ranking`, `modules.finder.*` and `modules.ranking.*` in `l10n/static/messages.en.json`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10; menus and dialogs opened and cancelled, nothing executed). -->

The button **Edit** above the Finder table and the caret next to it are the entry point for actions on the selected objects: edit, duplicate, change the class, and change the state (archive, delete, restore).
Both are disabled until at least one row is selected.

## Select objects

1. Search or filter so that only the rows you need are listed (optional).
2. Tick the checkboxes of the rows, or tick the checkbox in the column header to select all rows of the current page.
3. The footer shows the selection, for example _3 of 256 objects are selected_.

The selection stays when you switch pages.
**Deselect** clears it.
While objects are selected, the panel **Widgets** on the right shows the widgets of the selected objects.

## The Edit menu

Click **Edit** to open the selected objects directly in the multi-edit page.
Click the caret next to **Edit** for the menu:

![The Finder with three selected person groups and the open menu of the caret next to "Edit". The group "Edit" contains "Edit (3)", "Duplicate", and "Change class (3)", the group "Change state" contains "Restore (0)", "Archive (3)", and "Delete (3)".](../../img/user/finder/bulk-edit-dropdown.png)

### Group Edit

| Action | Effect |
|---|---|
| **Edit (n)** | Opens the selected objects in the multi-edit page. All objects must belong to the same class. See [Bulk-action dialogs](bulk-modals.md#multi-edit-page-edit-n). |
| **Duplicate** | Opens the dialog **Duplicate {object}** for one object. With more than one object selected, i-doit up shows _Cannot duplicate more than one object at once_. See [Bulk-action dialogs](bulk-modals.md#duplicate). |
| **Change class (n)** | Opens the dialog **Change class** for the selected objects. See [Bulk-action dialogs](bulk-modals.md#change-class-change-class-n). |

### Group Change state

| Action | Effect |
|---|---|
| **Restore (n)** | Sets archived or deleted objects back to the state _Active_. |
| **Archive (n)** | Sets the objects to the state _Archived_. The content of archived objects cannot be changed until they are restored. |
| **Delete (n)** | Sets the objects to the state _Deleted_. Deleted objects can be restored with **Restore**. |

The number in parentheses counts the selected objects that are not yet in the target state.
An action with the count 0 is disabled, for example **Restore (0)** when all selected objects are active.

Archived and deleted objects remain in the database.
After a state change, the notification says _See your archived entries by setting the filter for attribute "state"_ (or _deleted_), and **Show** sets this filter for you.

<!-- REVIEW (`cpm358`, 2026-12-10): the code knows a state "Delete forever" (`modules.ranking.actions.purge`, right "Purge" under CMDB), but the Finder menu does not offer it in 4.0.0-rc.5 (`js/src/shared/modules/Ranking/consts/index.js`: purge commented out). Whether and where objects are removed permanently in 4.0 is not documented here; to be clarified. -->

## Confirm a state change

**Archive**, **Delete**, and **Restore** ask for confirmation:

![The dialog "Archive object?" with the text "You're about to change the state to archive. Are you sure you want to archive 3 objects?", the checkbox "Don't show again", and the buttons "Yes, archive" and "Cancel".](../../img/user/finder/archive-confirm.png)

- The title names the action, for example _Archive object?_ or _Delete object?_.
- The text names the number of objects, or the object name if you selected one object.
- **Yes, archive**, **Yes, delete**, or **Yes, restore** carries out the change; **Cancel** closes the dialog.
- **Don't show again** skips the confirmation for state changes from now on.
    This is a personal setting (`ui.ask_ranking_confirmation`); with it, the change is carried out as soon as you click the menu entry.

After the change, i-doit up shows a notification, for example _3 objects were archived_, and updates the table.

## Rights and limits

- You need the permission to edit the objects for **Edit**, **Duplicate**, and **Change class**, and the permission **Archive / Delete / Restore** for the state changes, see [Rights and permissions](../../admin/rights-and-permissions.md).
    Objects without permission are left out; i-doit up shows _Limited permission_ or a permission-denied notice.
- Archived objects cannot be edited and are removed from the multi-edit page and from **Change class**; restore them first.
- **Edit (n)** only works for objects of one class: _Cannot edit objects of different classes_.

## Further readings

- [Bulk-action dialogs](bulk-modals.md)
- [Object details page](../basics/object-details.md)
- [Filter the Finder](set-filter.md)
