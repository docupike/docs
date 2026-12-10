# Filter the Finder

<!-- REVIEW (`cpm358`, 2026-12-10): corrected for i-doit up 4.0 from the code of 4.0.0-rc.5 (`js/src/modules/Filtering`, `js/src/filters/*.js`, `modules.filter.*` in `l10n/static/messages.en.json`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10). -->

The button **Filters** at the top right of the Finder opens the dialog **Set filter**.
With it you narrow the table down by the value of any attribute, for example all objects of a vendor or all objects in a lifecycle stage.
Filters can be saved together with a search term and a column preset, see [Save search](saved-views.md).

## Open the dialog

Click **Filters** to the right of the search field.
The dialog **Set filter** opens.

![The dialog "Set filter" with three columns. Left the list of categories, for example "Installed software", "IP addresses", "License batches", "Location", "Memory", and the selected category "Model". In the middle the attributes of Model: Vendor (selected), Model, Product ID, Serial number, Service tag, Firmware, Portable, and Keyboard layout. On the right the label "Vendor is in list" with the field "Select values...". Top right a search field and the close icon, bottom right the buttons "Show results" (disabled) and "Cancel".](../../img/user/finder/set-filter.png)

## Layout

| Area | Content |
|---|---|
| **Header** | Title **Set filter**, search field **Search**, close icon |
| **Left column** | All categories of the instance, alphabetically. Click a category to show its attributes. |
| **Middle column** | The attributes of the selected category. Click an attribute to set its value. |
| **Right column** | The label _{Attribute} {operator}_, for example _Vendor is in list_, and the input for the value |
| **Footer** | **Show results** and **Cancel** |

The search field in the header filters the categories and attributes by name, so you can find an attribute without scrolling.

## Operators and values

The dialog does not let you choose the operator.
Each attribute type has a fixed operator:

| Attribute type | Label in the dialog | Input |
|---|---|---|
| Text, text area | _is like_ | Free text, placeholder _Type value_. The value matches as part of the text. |
| Dialog lists, yes/no fields, object links | _is in list_ | Multiple selection, placeholder _Select values..._ |
| Numbers, dates, times | _is in range_ | Two fields **From** and **To**. Both are required. |
| Check boxes | _is_ | Checked or not checked |

For other operators, for example _is not_, _not like_, or _earlier than_, use a [report](../reporting/report-manager.md).

## Set a filter

1. Click **Filters**.
2. In the left column, click the category, for example **Model**.
3. In the middle column, click the attribute, for example **Vendor**.
4. Enter or select the value in the right column.
5. Repeat steps 2 to 4 for further attributes.
6. Click **Show results**.

**Show results** stays disabled until at least one filter has a value and every range has both values.
The dialog closes and the table and the class list show only the matching objects.
The filters become part of the address of the page, so you can bookmark the result.

## Combine filters

Each attribute you fill in adds a filter.
The table shows the objects that match **every** filter and the search term (logical AND).
To change or remove a filter, open the dialog again, change or clear the value, and click **Show results**.
**Cancel** closes the dialog without changing the table.

## Save filters together with the search

When a search term or a filter is active, the search field shows the button **Save**.
Use it to store the filters together with the search term and a column preset as a [saved search](saved-views.md).

## Further readings

- [Search, filters, and reports](search-filters-and-reports.md)
- [Save search](saved-views.md)
- [Report Manager](../reporting/report-manager.md)
- [Preset configuration](preset-configuration.md)
