# Time Travel add-on

The Time Travel add-on keeps a history of the changes to your objects and lets you restore earlier versions.
You can view an object as it was at an earlier point in time, restore a category to an earlier version, and bring back deleted objects.
This page describes which rights the add-on uses, where you find it, and how to restore data.

## Rights

The add-on brings two rights of its own:

-   **View history**: shows the menu item **Time Travel** and the widget **Time travel** on objects.
-   **Restore history**: allows restoring versions and deleted objects.

After installing the add-on, check whether the administrator role has these rights.
To grant them to the administrator role or to other users, roles, or groups, proceed as follows:

1.  Go to **Settings > User management > Rights**.
2.  In the section **Add-on rights**, open the entry **i-doit up Add-on Time Travel**.
3.  Click **New right**.
4.  Under **User / Role / Group**, select a user, role, or group.
5.  Select **View history**, **Restore history**, or both.
6.  Click **Save**.

![The "Create new right" dialog of the Time Travel add-on with the options "All available Rights (Including future updates)", "View history", and "Restore history".](../img/admin/time_travel/rights_new_right_dialog.png)

Users without the right **View history** do not see the add-on.
To export the restore history or to restore data, users also need the rights **Export** and **Revert** of i-doit up.
You grant them under **Settings > User management > Rights** in the section **i-doit up**, entry **History**.
Without these rights, the buttons for the export are hidden and a restore ends with the message **Restore failed**.
For more about rights, see [Rights and permissions](rights-and-permissions.md).

## Open Time Travel

Open the menu **Add-ons** in the top bar and click **Time Travel**.

![The menu "Add-ons" in the top bar with the entry "Time Travel".](../img/admin/time_travel/addons_menu.png)

The menu on the left contains these pages:

-   **Overview**: a short introduction.
-   **Timeline**: all changes in a chosen period.
-   **Restore object & category**: the history of a single object and its deleted objects.
-   **Restore complete system**: restores all objects to a chosen point in time.
-   **Restore change-set**: restores the changes of one change-set.
-   **Restore history**: a list of all restores, exportable as CSV or JSON.

## Timeline

The page **Timeline** lists every change, for example **Object created**, **Object deleted**, or a changed field.
You can filter the list by **Period**, **From** and **To**, **Author**, **Activity**, and **Source**.

![The page "Timeline" with the counters "Changes", "Touched objects", and "Deleted objects" and the list of changes.](../img/admin/time_travel/timeline.png)

Click an entry to see the details.
**Only changes** shows the changed attributes, **All attributes** shows every attribute of the category.
With **Compare with**, you compare the version with the previous or the current version.

## Restore an object or a category

1.  Open **Restore object & category** and click **Select an object**.
2.  Search for the object and select it.
    Time Travel shows the versions of the object, newest first.
3.  Click a version.
    The table shows the values of the selected version next to the current values.
    Under **Select category**, you limit the view to one category.
4.  Click **Restore this version**.

![The history of an object with the list of versions on the left and the changed attributes of the selected version on the right.](../img/admin/time_travel/object_history.png)

To see the object at an exact point in time, open **More** and set **State as of**.
Time Travel then shows the state at that moment, and you restore it with **Restore to this point in time**.

The dialog **Restore version?** shows how many attributes will change.
Select **I understand that this version will be restored.** and click **Restore version**.

![The dialog "Restore version?" with the version date, the number of changed attributes, and the confirmation checkbox.](../img/admin/time_travel/restore_version_dialog.png)

The restore is saved as a new change.
The message after the restore offers **Undo**.
The restore appears on the page **Restore history**.

## Restore a deleted object

1.  Open **Restore object & category** and click **Select a deleted object**.
    The list shows the deleted objects with the date and the user who deleted them.
2.  Click **Show info** to see the attributes the object had before it was deleted.
3.  Click **Restore**.
4.  Select **I understand that this object will be restored.** and click **Restore object**.

![The list of deleted objects with the buttons "Show info" and "Restore".](../img/admin/time_travel/deleted_objects.png)

Time Travel recreates the object with the same ID and the data it had immediately before it was deleted.

## Widget Time travel

On the page of an object, the widget **Time travel** shows when the object was last changed, by whom, and how many versions exist.
**See all versions** opens the history of the object in a dialog.

![The page of an object with the widget "Time travel" in the widget panel on the right.](../img/admin/time_travel/object_widget.png)

## Further readings

-   [Add-on management](addons.md)
-   [Rights and permissions](rights-and-permissions.md)
