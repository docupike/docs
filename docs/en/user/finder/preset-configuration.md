# Preset configuration

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of 4.0.0-rc.5 (`js/src/modules/ObjectsView/containers/Presets`, `js/src/modules/CmdbConfiguration/components/Classifications/Presets`, `src/Bundles/PresetBundle/config/routes/v2.yaml`, `presets.*` and `modules.presets.*` in `l10n/static/messages.en.json`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10). The settings page "Views and Theming > View presets" described before no longer exists in 4.0. -->

A **preset** defines which attributes the Finder table shows as columns and in which order.
Every class has a **Class default** preset; in addition, you can save your own **custom presets**.
The active preset is shown in the dropdown above the table, for example **Class default**.

## Rights

No right is required to switch presets or to create, change, rename, and delete your own custom presets.
The API routes for user presets (`/api/v2/preset/user`, `/api/v2/preset/{id}`) do not check a right.

The columns of the **Class default** preset of a class are set by an administrator in the class settings, see [Class default columns](#class-default-columns).

## Switch the active preset

1. Open the dropdown with the name of the active preset, for example **Class default**.

    ![The open preset dropdown of the Finder with "Add preset", the search field "Search for preset", the entry "Class default" with a check mark, and the group "Custom presets" with the text "No custom presets yet".](../../img/user/finder/preset-dropdown.png)

2. Pick a preset.
    **Search for preset** filters the list by name.

The table redraws with the columns of the preset.

The dropdown contains:

| Entry | Meaning |
|---|---|
| **Add preset** | Saves the current columns as a new custom preset under a name (dialog **Add preset**, field **Preset name**). |
| **Class default** | The default columns of the class. |
| **Custom presets** | Your own presets, or _No custom presets yet_. |

A preset with changes that are not saved yet carries the marker **Unsaved** or **Modified**.

## Configure a preset

Click the column icon to the right of the preset dropdown.
The drawer **Configure preset** opens on the right side of the page.

![The drawer "Configure preset" for the preset "Class default". At the top the pencil and trash icons, the dropdown "All attributes", and the field "Search for attributes". Left the list "Available attributes (309)" with the categories General, Access, and Accounting and their attributes, for example "Changed by", "Created", and "Object ID". In the middle two arrow buttons. Right the list "Columns in table (7)" with Name, Documentation state, Description, Last change, Class, Purpose, and Lifecycle stage. At the bottom the buttons "Save as", "Update" (disabled), and "Close".](../../img/user/finder/configure-preset.png)

### Header

| Element | Meaning |
|---|---|
| Preset name and type | The name of the preset and below it **Class default** or **Custom preset** |
| Pencil icon (**Rename preset**) | Renames a custom preset. For the class default it is disabled: _Class default can not be renamed._ |
| Trash icon (**Delete**) | Deletes a custom preset after the confirmation _Delete preset?_ (_Preset will be deleted permanently. This action cannot be undone._, button **Yes, delete**). For the class default it is disabled: _It is not possible to delete the class default._ |
| **All attributes** | Limits the lists to the attributes of one class. |
| **Search for attributes** | Filters both lists by name. |

### Available attributes

The left list **Available attributes (n)** shows all attributes that you can add, grouped by category, with the number of attributes per category.

- Select a category or an attribute and click **Add 1 category** or **Add 1 attribute**.
- Or select several attributes and click the right-arrow button between the lists (**Add n attributes**).
- Or drag attributes into the right list (_Drop here to add column_).
- **Expand all** and **Collapse all** open or close all categories.

### Columns in table

The right list **Columns in table (n)** shows the columns of the table in their order.

- **Remove 1 attribute**, the left-arrow button, or dragging back (_Drop here to remove column_) removes columns.
- The button **Change order** offers **Send to top**, **Move up**, **Move down**, and **Send to bottom** for the selected columns.
    Select several columns to move them as a group.
- **Expand all** and **Collapse all** open or close the categories.

### Save

| Button | Effect |
|---|---|
| **Save as** | Saves the columns as a new custom preset under a name. |
| **Update** | Saves the changes in the active custom preset. For the class default it is disabled (_Default preset cannot be modified_). |
| **Close** | Closes the drawer. Unsaved changes are marked with _Unsaved changes_. |

When you change the columns of the class default, the drawer shows the hint _You can save changes to default as custom preset._: save them with **Save as**.

## Typical workflow: your own columns for a class

1. In the Finder, click the class in the class list, for example **Switch**.
2. Click the column icon.
3. Add the attributes you need, for example **Model > Vendor** and **Model > Serial number**, and remove the columns you do not need.
4. Sort the columns with **Change order** or by drag and drop.
5. Click **Save as** and enter a name.

The new preset appears under **Custom presets** in the preset dropdown and can be chosen in [Save search](saved-views.md) under **Preset for**.

## Class default columns

The columns of **Class default** for a class are set in the settings of the class:
**Settings > CMDB Configuration > Classes**, open the class and click **Edit** next to its table columns.
The dialog **Edit table columns** works like the drawer described above and shows a **Table columns preview**.
**Reset** returns the columns to the default of the class after the confirmation _Reset table columns to default?_.
The change applies to all users.
See [Classes and collections](../../admin/class-collection-management.md).

<!-- REVIEW (`cpm358`, 2026-12-10): the class settings were not opened on the documentation instance (area of another group); labels from `presets.manageAttributes.editPresetModal.*` and `presets.manageAttributes.resetClassPreset.*`. Which right is required to edit the class default columns: the route `PUT /api/v2/class/{id}/columns` has no `_rights` entry; the settings page itself is presumably limited to "Manage Classes". To be checked. -->

## Further readings

- [Save search](saved-views.md): store a search term, filters, and a preset under a name.
- [Search, filters, and reports](search-filters-and-reports.md)
- [Finder](finder.md)
