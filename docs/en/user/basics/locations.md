# Locations

The **Locations** view shows your objects by where they are: in a tree of countries, buildings, floors, rooms, and racks.
It uses the same object table as the Finder, but instead of the class list the sidebar shows the location tree.
This page explains the layout, how you add objects to a location, and how you move objects with the **Move** button or by drag and drop.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`app/js/src/modules/LocationDragMove`, `modules/MoveObjects`, route `docu.location` in `src/App/config/routes/spa.yaml`, translations `modules.objects-view.sidebar.locations.*`, `move-from-location.*`, `move-to-location.*`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10). All dialogs were opened and closed with Cancel; nothing was moved (checked afterwards: no write request, location tree unchanged). -->

## Open the view

Open **Inventory > Locations** in the top navigation.
The address is `/location`.

## Layout

![The Locations view with the location HQ - EG selected. On the left the sidebar Overview with the location tree: Root location (4), below it BC-RZS-01, Deutschland, and Hamburg-Mitte, opened down to Hauptverwaltung Hamburg and HQ - EG (35) with its rooms. Below the tree "Classes in HQ - EG (All objects)" with All objects (35) and Room (35). On the right the heading HQ - EG with the buttons Add object, Edit, Move, and the icon Import from CSV file, the preset "Class default", and the table of the 35 rooms with the columns Name, Documentation state, Description, Last change, and Class.](../../img/user/basics/locations.png)

### Sidebar: location tree

The tree starts with **Root location**; below it are all locations that are not placed in another location.
Next to each location is the number of objects placed directly in it.

- Click a location to show its objects in the table.
- Click the arrow next to a location to open or close it.
- The magnifying glass opens the field _Search in all locations_, which finds a location by name.

Locations you have no permission for are marked _Limited permissions_.

Below the tree, **Classes in _location_** lists the classes of the objects in the selected location, starting with **All objects**.
Click a class to show only objects of this class.

### Object table

The table works like the Finder table, see [Finder](../finder/finder.md).
Above the table:

| Element | Description |
|---|---|
| Heading | The name of the selected location. |
| **Add object** | Adds existing objects to the selected location, see [Add objects to a location](#add-objects-to-a-location). |
| **Edit** | Bulk actions for the selected rows, see [Bulk actions](../finder/bulk-actions.md). |
| **Move** | Moves the selected objects to another location, see [Move objects with the Move button](#move-objects-with-the-move-button). Disabled until you select an object (_Select an object to move it_). |
| Icon **Import from CSV file** | Opens the CSV import, as in the Finder. |
| **Class default** | Column preset, see [Preset configuration](../finder/preset-configuration.md). |

When you select a row, the widget area of the selected object appears on the right, as on the [object details page](object-details.md#widgets).

## Add objects to a location

**Add object** places objects that already exist in the selected location.

![The dialog "Add objects" with the hint "Select objects you want to add to the current location.", a search field with Filters, the class list "All classes" with All objects (221), and the object table with the button New object. At the bottom the buttons Move (disabled) and Cancel.](../../img/user/basics/locations-add-objects-dialog.png)

1. Select the target location in the tree.
2. Click **Add object**.
3. Find the objects with the search, the filters, or the class list, and tick them.
4. Click **Move**.

A notification confirms the result, for example _3 objects added_.
If some objects cannot be moved, the notification _Some objects couldn’t be moved_ appears.

To create a new object, use **New object** in this dialog, see [Create an object](create-object.md).
When you create an object here, you can only choose classes that are shown in the location view (hint _Only classes visible in location view can be selected._).

## Move objects with the Move button

1. Tick the objects you want to move in the table.
2. Click **Move**.
    The dialog **Move objects** opens with the text _Select a location to move 1 selected object to._ (with the actual number).
3. Choose the new location in the tree of the dialog, or find it with _Search in all locations_.
4. Click **Move**.

![The dialog "Move objects" with the text "Select a location to move 1 selected object to.", the field "Search in all locations", the locations BC-RZS-01, Deutschland, Hamburg-Mitte, and RM-RZS-01-U01 with a radio button each, and the buttons Move and Cancel.](../../img/user/basics/locations-move-dialog.png)

i-doit up changes the category **Location** of each moved object and shows the result, for example _2 objects moved_ with the button **Show**.

## Move objects by drag and drop

<!-- REVIEW (`cpm358`, 2026-12-09, checked again 2026-12-10): new in i-doit up 4.0, from the code of `4.0.0-rc.5` (`app/js/src/modules/LocationDragMove`). The confirmation runs the same move as the Move button (`locationDragMove.saga.js` calls `handleMoveObjects`); a separate rights check for drag and drop was not found. Screenshots from the documentation instance (4.0.0-rc.4, 2026-12-10), dialogs closed with Cancel. -->

You can also move objects with the mouse:

- **In the tree:** drag a location onto another location in the tree.
    The location is moved together with everything placed in it.
- **From the table:** point at a row; a drag handle appears at the start of the row (_Drag to a location in the tree to move_).
    Drag the row by this handle onto a location in the tree.
    If the row is selected, all selected rows are moved together.

![A row of the object table in the Locations view. At the start of the row "Büro EK 01" the drag handle with six dots is shown, followed by the checkbox, the arrow icon, the location icon, and the name.](../../img/user/basics/locations-drag-handle.png)

If you hold an object over a closed location for a moment, the location opens, so you can drop the object deeper in the tree.

Nothing changes when you drop the object.
i-doit up first asks for confirmation in the dialog **Move object** or **Move _n_ objects**:

| Line | Content |
|---|---|
| First line | The moved object, or the number of moved objects. |
| **From** | The current location. |
| **To** | The location you dropped the objects on. |
| _+ n objects below_ | Shown if objects are placed in the moved objects; they are moved along. |

Click **Move** to move the objects, or **Cancel** to keep everything as it is.

![The dialog "Move object" for the room Büro EK 01: under From the floor HQ - EG, under To the room Büro EK 02, below it "+ 3 objects below", and the buttons Move and Cancel.](../../img/user/basics/locations-move-object-dialog.png)

![The dialog "Move 2 objects" for the two selected rooms Büro FIN 01 and Büro FM 01: the line "2 objects", under From HQ - EG, under To Besprechungsraum Süd, below it "+ 6 objects below", and the buttons Move and Cancel. In the table behind the dialog the two rooms are selected.](../../img/user/basics/locations-move-objects-dialog.png)

You cannot drop objects

- on their current location,
- on themselves,
- on a location below themselves,
- on **Root location**.

## Rights and permissions

- To see a location and its objects you need the **Read** permission for them; a permission with the scope **Objects in location (and Sublocations)** covers a whole subtree.
- To move objects you need the **Edit** permission for the category **Location** of the objects you move.

<!-- REVIEW (`cpm358`, 2026-12-10): the rights statement for moving is a conclusion from the code: Move, Add object, and drag and drop all call `handleMoveObjects` (`modules/MoveObjects/Shared/handleMoveObjects.saga.js`), which changes the category Location; failed objects are reported as "Some objects couldn’t be moved". Not tested with a restricted user on the instance. -->

See [Permissions](../../admin/permissions.md) and [Rights and permissions](../../admin/rights-and-permissions.md).

## Further readings

- [Finder](../finder/finder.md)
- [Object details page](object-details.md)
- [Create an object](create-object.md)
- [Categories and attributes](categories-and-attributes.md)
