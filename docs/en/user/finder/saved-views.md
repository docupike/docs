# Save search

<!-- REVIEW (`cpm358`, 2026-12-10): completed for i-doit up 4.0 from the code of 4.0.0-rc.5 (`js/src/modules/Views`, `js/src/modules/ObjectsView/containers/SearchSuggestions/components/SavedFilters`, `src/Bundles/PresetBundle/config/routes/v2.yaml`, `modules.views.*` and `searchBar.savedFilters.*` in `l10n/static/messages.en.json`). The dialog "Save search" was checked on the documentation instance (4.0.0-rc.4, 2026-12-10). The instance contains no saved search and none may be created, so the sections "Apply a saved search" and "Manage saved searches" are written from the code only. -->

A **saved search** stores a search term, the active filters, and a column [preset](preset-configuration.md) under a name.
You apply the whole combination again later from the search field of the Finder.
Saved searches are personal: other users do not see them.

## Rights

No right is required.
Every user can create, apply, change, and delete their own saved searches; the API routes for saved searches (`/api/v2/filter`) do not check a right.

## Save the current search

1. Open the [Finder](finder.md).
2. Type a term in the search field _What are you looking for?_ and press **Enter**, or set filters with **Filters**, or both.
    As soon as a term or a filter is active, the search field shows the button **Save**.
3. Click **Save**.
    The dialog **Save search** opens.

    ![The dialog "Save search" with the fields "Name" (required, placeholder "Type a name") and "Preset for" (required, empty dropdown), below them the read-only values "Term: Switch" and "Filters: -", and the buttons "Save & apply" and "Cancel".](../../img/user/finder/save-search.png)

4. Fill in the fields and click **Save & apply**.

| Field | Required | Notes |
|---|---|---|
| **Name** | yes | Free text, placeholder _Type a name_ |
| **Preset for** | yes | The column preset that is applied together with the search. The list contains the saved presets. |
| **Term** | – | Read-only: the current search term |
| **Filters** | – | Read-only: the active filters, or `-` if there are none |

i-doit up confirms with _Filter {name} was saved._ and applies the search.
**Cancel** or the **×** closes the dialog without saving.

If you changed the columns of the table without saving them as a preset, the changed columns are not offered under **Preset for**.
The dialog then shows the hint _Can't find your current preset? If you have modified the columns in the table, you need to save it before you can choose it as a preset._
Save the columns first with **Save as** in [Configure preset](preset-configuration.md#configure-a-preset).

<!-- REVIEW (`cpm358`, 2026-12-10): on the documentation instance the field "Preset for" was empty when the dialog opened, although the preset "Class default" was active. Whether the active preset should be preselected is open (finding for development). -->

## Apply a saved search

1. Click into the search field of the Finder.
2. The dropdown shows the section **My saved searches** with up to three saved searches.
    Each entry shows the name and the number of matching objects.
3. Click a saved search.

The Finder applies the term and the filters of the saved search.

<!-- REVIEW (`cpm358`, 2026-12-10): in the code of 4.0.0-rc.5 applying a saved search from the search field or from the dialog "My saved searches" passes only the filters and the term (`SavedFilters.tsx`: `applySearch(filter.criteria, filter.term)`, `SavedFilterView.tsx`); the stored preset ("Preset for") is not applied. Not checked on the instance. Whether this is intended is open (finding for development). -->
The section **My saved searches** appears only if you have at least one saved search.

## Manage saved searches

1. Click into the search field of the Finder.
2. In the section **My saved searches**, click the gear icon.
    The dialog **My saved searches** opens with all your saved searches in a list on the left.
3. Click a saved search in the list.
    On the right you see **Name**, **Preset**, the term, and the filters.

| Task | How |
|---|---|
| Rename | Change **Name** and confirm the field. i-doit up confirms with _View {name} was saved._ |
| Change the preset | Choose another preset under **Preset** and confirm the field. |
| Apply | Click **Save & apply**. |
| Delete | Click the trash icon next to the entry in the list, then confirm with the check-mark icon (the cross icon cancels). i-doit up confirms with _Filter {name} was deleted._ |

**Close** closes the dialog.
The term and the filters of a saved search cannot be changed in this dialog; apply the search, change it, and save it under a new name.

## Further readings

- [Preset configuration](preset-configuration.md)
- [Search, filters, and reports](search-filters-and-reports.md)
- [Filter the Finder](set-filter.md)
