# Search, filters, and reports

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of 4.0.0-rc.5 (`js/src/modules/ObjectsView/containers/SearchSuggestions`, `searchBar.*` and `modules.objects-view.filter.*` in `l10n/static/messages.en.json`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10). -->

The Finder offers three ways to narrow down the objects you see, from the quickest to the most reusable: the search, filters, and saved searches or reports.
This page explains the search field and when to use which tool.

## Search

The search field _What are you looking for?_ at the top of the Finder accepts free text.

### Suggestions while you type

Click into the search field.
Before you type, the dropdown shows **Recent searches** (term and number of results, **Clear** removes the list) and **Last viewed** objects.
If you have saved searches, the section **My saved searches** appears as well, see [Save search](saved-views.md).

From three characters on, the dropdown shows suggestions:

![The search field of the Finder with the term "SRV". The dropdown shows the button "Filters", the tabs "All objects 4", "Operating system 1", "Person 1", "Room 1", and "Server 1", and four matches. Each match shows the object name and class on the left and the matching value with its attribute on the right, for example "SRV-RZ01-U01" in "Name" and in "Contacts (linked objects) > Name". The first match has the button "11 matches". In the search field are the icons for clearing, "Save", and the red search button.](../../img/user/finder/search-suggestions.png)

- One tab per class with the number of matching objects; **All objects** combines them.
- For each object the matching value and the attribute it was found in.
    The search also finds objects through linked objects, for example a person whose contact assignment points to the server _SRV-RZ01-U01_ (attribute _Contacts (linked objects) > Name_).
- **N matches** lists all matches of one object; click a match to open the object at the category entry that contains it.
- **Show more** and **Show all** extend the list.
- Click a suggestion to open the object.

With fewer than three characters, the dropdown says _Type at least 3 characters to view suggestions_.

### Filter the table with the search term

Press **Enter** or click the red search button.
The table and the class list show only the matching objects, and the class list shows the number of matches per class.
The search term becomes part of the address (`/finder?f[]=basic.search.text:~:<term>`), so you can bookmark or share the result.

To remove the term, click the **×** in the search field.
The button **Save** in the search field stores the search, see [Save search](saved-views.md).

## Filters

The button **Filters** to the right of the search field opens the dialog **Set filter**, see [Filter the Finder](set-filter.md).
A filter is a rule on one attribute, for example _Vendor is in list "Cisco"_.
Filters combine with the search term and with each other.
Like the search term, active filters are part of the address and apply only to the current view until you save them.

## Saved searches and reports

To reuse a search later, store it:

- A **saved search** keeps the search term, the filters, and a column preset under a name.
    It is personal: only you see it, in the dropdown of the search field.
    See [Save search](saved-views.md).
- A **report** is a stored set of conditions and columns in the [Report Manager](../reporting/report-manager.md).
    Reports are evaluated each time you open them, so they always show the current data, and they can be exported as a CSV file.

<!-- REVIEW (`cpm358`, 2026-12-10): whether reports are visible to all users with the right "Manage reports" or only to their creator is not checked; the instance contains no report and none may be created. The list has the columns "Created by" and "Last modified by", which suggests shared reports. -->

## Choosing the right tool

| If you want to … | Use |
|---|---|
| Find one object quickly | the suggestions of the search field |
| Narrow the table down for the current task | the search field with **Enter** |
| Narrow down by attribute values, for example vendor or lifecycle stage | the [Filters](set-filter.md) dialog |
| Repeat the same search yourself later | a [saved search](saved-views.md) |
| Combine conditions with _And_ and _Or_, choose columns freely, or export the result | a [report](../reporting/report-manager.md) |

## Further readings

- [Filter the Finder](set-filter.md)
- [Save search](saved-views.md)
- [Report Manager](../reporting/report-manager.md)
- [Preset configuration](preset-configuration.md)
