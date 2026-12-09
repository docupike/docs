# Locations

The **Locations** view is a Finder-style browser focused on the *physical* placement of objects.
It uses the same table, filters, and column controls as the Finder, but the left sidebar shows a hierarchical **location tree** instead of a flat class list.

Open it from **Inventory > Locations** in the top navigation.

## Rights

You can browse Locations with read access to objects.
Editing locations on objects requires write access on the object.
See [Rights and permissions](../../admin/rights-and-permissions.md).

## Layout

The page has two regions side-by-side.

### Sidebar, location tree

A hierarchical tree showing where each object sits.
A typical chain is *Country → Building → Room → individual objects*.

- The top entry **All objects** lists every object regardless of location.
- Clicking any node in the tree filters the right pane to objects placed below that node.
- The tree expands and collapses by clicking a node.

The lower half of the sidebar reuses the *All classes* list from the Finder, so you can combine a location filter with a class filter.

### Main pane

The main pane behaves like the Finder table:

- **New object +** creates an object and assigns its location automatically to the currently selected node, see [Create an object](create-object.md).
- **Edit ⌄** drives bulk actions on selected rows.
- **Move ⌘** is the location-specific action, see *Move objects between locations* below.
- **Class default ⌄**, the **Edit** (pencil-on-list) icon, and **Widgets** work exactly as in the Finder; see [Preset configuration](../finder/preset-configuration.md).

## Move objects between locations

The **Move ⌘** button replaces the *Import from CSV file* upload button you see in the regular Finder.

1. Tick the rows of the objects you want to move.
2. Click **Move ⌘** above the table.
3. In the dialog, pick the new parent location.
4. Confirm.

Each moved object's *Location* category is updated to the new parent.

## Move objects by drag and drop

<!-- REVIEW (`cpm358`, 2026-12-09): new in i-doit up 4.0, from the code of `4.0.0-rc.5` (`app/js/src/modules/LocationDragMove`). Rights check for drag and drop not verified separately; the confirmation runs the same move as the Move ⌘ button. Screenshot from the documentation instance (4.0.0-rc.4, 2026-12-09). -->

You can also move objects with the mouse:

- **In the tree:** drag a location onto another location in the tree.
- **From the table:** hover over a row and drag it by the handle that appears (_Drag to a location in the tree to move_) onto a location in the tree.
    If the row is selected, all selected rows are moved together.

If you hold an object over a collapsed location for a moment, the location opens, so you can drop the object deeper in the tree.

Nothing is changed when you drop the object.
i-doit up first shows the dialog **Move object** (or **Move _n_ objects**) with the old location under **From**, the new location under **To**, and the number of objects placed below the moved ones.
Click **Move** to move the objects or **Cancel** to keep everything as it is.

![The dialog "Move object" for a room: under From its current floor, under To the room it was dropped on, and the buttons Move and Cancel.](../../img/user/basics/locations-move-object-dialog.png)

You cannot drop objects on their current location, on themselves, on a location below themselves, or on the top entry **All objects**.

## Further readings

- [Class list](../finder/class-list.md)
- [Object details page](object-details.md)
- [Categories and attributes](categories-and-attributes.md)
