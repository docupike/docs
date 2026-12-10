# Finder

<!-- REVIEW (`cpm358`, 2026-12-10): checked against i-doit up 4.0.0-rc.5 (code: `js/src/modules/ObjectsView`, `js/src/modules/Finder`, `l10n/static/messages.en.json`) and the documentation instance (4.0.0-rc.4 with sample data, 2026-12-10). Screenshots from the documentation instance. -->

The **Finder** is the central object browser of i-doit up.
It lists the objects of your tenant in a table, lets you narrow them down by class, search term, and filter, and is the starting point for creating, editing, archiving, and importing objects.

Open it from **Inventory > Finder** in the top navigation, or go to `/finder`.
The menu **Inventory** also contains **Locations** and **Networks**, which use the same layout scoped to a location tree or to networks.

![The Finder of i-doit up with sample data. At the top the collection dropdown "All classes (256)", the search field "What are you looking for?", and the button "Filters". On the left the class list "All classes" with "Sort", an eye icon, a search icon, and the entries "All objects 256", "Wireless access point 54", "Printer 36", and more. On the right the table "All objects" with the buttons "New object", "Edit", the import icon, the preset dropdown "Class default", and the column icon, the columns Name, Documentation state, Description, Last change, Class, and Purpose, and the footer "256 objects" with paging.](../../img/user/finder/finder-overview.png)

## Layout

| Area | Elements |
|---|---|
| **Top bar** | Collection dropdown (for example **All classes (256)**), search field _What are you looking for?_, button **Filters** |
| **Left sidebar** | The [class list](class-list.md): **Sort**, the eye icon (_Hide empty classes_ / _Show empty classes_), a search icon, **All objects**, and one entry per class with the number of objects. The arrow at the edge of the sidebar collapses it (_Close sidebar_). |
| **Toolbar above the table** | Heading (**All objects** or the class name), **New object**, **Edit** with the caret for [bulk actions](bulk-actions.md), the icon **Import from CSV file**, the preset dropdown (for example **Class default**), and the column icon that opens [Configure preset](preset-configuration.md) |
| **Table** | One row per object: checkbox, arrow icon **Open**, and the columns of the active preset. The column header sorts the table. The footer shows the number of objects (_256 objects_ or _3 of 256 objects are selected_), the page navigation, and the page size (default 50). |
| **Widgets** | As soon as you select at least one row, the panel **Widgets (n)** opens on the right with the widgets of the selected object, for example **Documents**, **History**, and **Information**. The gear icon at the bottom opens **Configure widgets**; the arrow at the edge hides the panel. |

## What you can do

- **Pick a class**: click a class in the sidebar.
    The table shows only objects of this class and the heading changes to the class name.
    To limit the sidebar to the classes of a [collection](../basics/collections.md) first, pick the collection in the collection dropdown, see [Class list](class-list.md#collection-dropdown).
- **Search**: type in the search field and press **Enter**, see [Search, filters, and reports](search-filters-and-reports.md#search).
- **Filter**: click **Filters** and set attribute filters, see [Filter the Finder](set-filter.md).
- **Save a search**: after a search or a filter, click **Save** in the search field, see [Save search](saved-views.md).
- **Open an object**: click the arrow icon **Open** in the row.
    The object page opens, see [Object details page](../basics/object-details.md).
- **Edit a value inline**: click a cell.
    The cell shows a pencil icon (edit) and the menu **More options** (three dots).

    ![A Finder row with the cell Description selected. The cell shows a pencil icon and three dots for "More options".](../../img/user/finder/inline-edit.png)

- **Select objects**: tick the checkboxes of the rows, or the checkbox in the column header (**Select all**).
    The footer counts the selection; **Deselect** clears it.
- **Edit several objects**: select rows and use **Edit** or its caret, see [Bulk actions](bulk-actions.md).
- **Change the columns**: switch the preset or click the column icon, see [Preset configuration](preset-configuration.md).
- **Create an object**: click **New object**, see [Create an object](../basics/create-object.md).
- **Import objects**: click the icon **Import from CSV file**, see [CSV import](../imports/csv.md).

## Rights

What you see in the Finder depends on your permissions for classes and objects, see [Rights and permissions](../../admin/rights-and-permissions.md).
Objects you may not read are not listed.
Editing, archiving, and deleting need the matching permissions; actions you may not perform end with the notice _Limited permission_ or a permission-denied message.
Creating objects and the CSV import can additionally be limited by the license; a blocked button is disabled and shows the limit in a tooltip, see [Licenses](../../admin/licenses.md).

## Related browsers

- [Locations](../basics/locations.md): the same layout with the location tree in the sidebar.
- [Networks](../basics/ipam.md): the same layout scoped to networks, with IP usage per network.
- [Report Manager](../reporting/report-manager.md): saved reports with conditions and columns.

## Further readings

- [Class list](class-list.md)
- [Search, filters, and reports](search-filters-and-reports.md)
- [Filter the Finder](set-filter.md)
- [Save search](saved-views.md)
- [Preset configuration](preset-configuration.md)
- [Bulk actions](bulk-actions.md)
- [Bulk-action dialogs](bulk-modals.md)
