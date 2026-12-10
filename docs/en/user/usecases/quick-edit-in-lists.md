---
title: Quick edit in lists
description: Change attribute values of many objects directly in the Finder list
lang: en
---

# Quick edit in lists

You can change attribute values directly in the object lists of the Finder and the Locations view.
You do not have to open every object.
This use case shows how to change one value in a single cell and how to set the same value for many objects at once.

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of 4.0.0-rc.5 (`js/src/modules/InlineEditing/controls/Menu.js`, `InlineControl.js`, `InlineControlPasteMenuItem.js`, `js/src/library/helpers/selection.js`, translations `inline-edit.menu.*`) and checked on the documentation instance (4.0.0-rc.4, class Printer of the sample data). Cells were selected, the menu and the editor were opened and closed with Escape; no value was saved (no write request recorded). -->

## Requirements

- The objects exist, created by hand, with the [CSV import](import-data.md) or through the API.
- The attribute you want to change is shown as a column in the list.
    Columns come from the preset of the list (**Class default** above the table).
    To add columns, see [Preset configuration](../finder/preset-configuration.md).
- You have the permission **Edit** for the category of the attribute, see [Permissions](../../admin/permissions.md).
    Archived objects cannot be edited.

## Edit a single cell

1. Open **Inventory > Finder** and select a class in the sidebar, for example **Printer**.
2. Point at the cell you want to change.
    A pencil icon (**Edit attribute**) and three dots (**More options**) appear in the cell.
3. Double-click the cell, or click the pencil icon.
    The cell turns into an input field.
4. Enter or select the new value.
5. Click the check mark to save, or the cross (or **Escape**) to cancel.

[![A row of the printer list with the pointer on the empty cell Description of the printer Drucker EK-01. The cell shows a pencil icon and three dots.](../../img/screenshots/user/usecases/quick-edit/qe-cell-hover.png)](../../img/screenshots/user/usecases/quick-edit/qe-cell-hover.png)

[![The cell Description of the printer Drucker EK-01 in edit mode: a text field with the placeholder Type description and the counter 0 / 10000, next to it a check mark and a cross](../../img/screenshots/user/usecases/quick-edit/qe-inline-editor.png)](../../img/screenshots/user/usecases/quick-edit/qe-inline-editor.png)

The input depends on the attribute: a text field, a number field, a date picker or a selection list.
For attributes that consist of several fields, for example an address, the pencil opens the dialog **Edit entry** for the whole category entry instead.

## Set the same value for many objects

Example: the three printers of the purchasing office (Drucker EK-01 to EK-03) get the same note in **Description**, for example `Toner via central purchasing`.
The same procedure works for selection lists such as **Lifecycle stage**.

1. Click the cell **Description** of the first printer.
2. Hold **Ctrl** (macOS: **Cmd**) and click the same cell of the other printers.
    All selected cells are highlighted.
    **Escape** clears the selection.
3. Click the three dots in one of the selected cells.
    The menu shows **Edit _n_ attributes**, for example **Edit 3 attributes**.
4. Click **Edit _n_ attributes**, enter or select the new value, and confirm with the check mark.
    i-doit up writes the value into all selected cells.

[![Three selected cells in the column Description of the printers Drucker EK-01 to EK-03 and the open menu of the third cell with the group Editing and the entries Copy, Edit 3 attributes, and Edit entry](../../img/screenshots/user/usecases/quick-edit/qe-cells-selected-menu.png)](../../img/screenshots/user/usecases/quick-edit/qe-cells-selected-menu.png)

## The cell menu

The three dots in a cell open a menu with the group **Editing**.
Which entries appear depends on the attribute and the category:

| Entry | Effect |
|---|---|
| **Copy** | Copies the value of the cell. |
| **Paste** / **Paste to selection** | Appears after **Copy**. Inserts the copied value into the cell or into all selected cells. |
| **Edit attribute** / **Edit _n_ attributes** | Opens the input field for the selected cell or cells. |
| **Edit entry** | Opens the dialog for the whole category entry of this object. |
| **Add entry** | Only for multi-value categories, for example **Memory** or **Contacts**: adds a new entry. |
| **Duplicate entry** | Only for multi-value categories: opens a copy of the entry as a new entry. |

## Tips and limits

- For multi-value categories with several entries per object, check the result on the object page, or use **Edit entry**.
- Use the search and the filters of the Finder first to list exactly the objects you want to change.
- For changes to many categories of several objects at once, use the multi-edit page (**Edit** above the table), see [Bulk actions](../finder/bulk-actions.md).
- Every change is recorded in the history of the object.

<!-- REVIEW (`cpm358`, 2026-12-10): "Every change is recorded in the history" is taken from the History widget on the object page (instance) and not tested with an inline change, because nothing may be saved on the documentation instance. -->

## Further readings

- [Finder](../finder/finder.md)
- [Bulk actions](../finder/bulk-actions.md)
- [Preset configuration](../finder/preset-configuration.md)
