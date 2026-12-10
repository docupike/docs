---
title: Report Manager
description: Reports of objects
lang: en
---

# Report Manager

<!-- REVIEW (`cpm358`, 2026-12-10): corrected for i-doit up 4.0 from the code of 4.0.0-rc.5 (`js/src/modules/Reports`, `js/src/filters/*.js`, `js/src/filters/Criteria/constants.js`, `modules.reports.*` in `l10n/static/messages.en.json`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10; the page "Create Report" and its dialogs were opened and cancelled, no report was saved). -->

A report compiles documentation data filtered in a targeted manner.
It is similar to the [search and filters of the Finder](finder/search-filters-and-reports.md), but offers more operators, combines conditions with _And_ and _Or_, lets you choose the columns freely, and is stored so you can run it again at any time.
Reports are generated when you open them, so they always show the current data.

You build a report in two steps: first you filter which objects are included, then you define which attributes are shown in the columns.
How to create, run, share, and delete reports is described in [Report Manager](reporting/report-manager.md).

!!! tip "A use case can be found [here](usecases/reports.md)."

![The page "Create Report" with the buttons "Save" and "Cancel", the fields "Title" (required) and "Description", the section "What objects should be included in your report?" with the banner "No filters selected", the field "Quick filter", a condition row with "And", "Add attribute", and "Select operator", the button "Add filter", and the section "What attributes should be shown in your report?" with the column "General -> Name" and the button "Add attribute".](../img/user/reporting/create-report.png)

## Objects: filters

The section **What objects should be included in your report?** defines which objects the report contains.
Without filters, the banner _No filters selected_ says that all objects available are shown in the report.

A filter always consists of an attribute, an operator, and a value.

- **Add filter** opens the dialog **Add filter**: pick a category under **Category**, then an attribute, then the **Operator** and the value, and click **Save**.
    The search field **Search for attributes** finds attributes by name.
- **Quick filter** (_Type to search available filters_) adds a filter by typing the attribute name.
- In the condition row, the first field combines the filter with the previous ones: **And** or **Or**.
- Filters can be grouped into condition blocks and condition groups (**Add block**, **Add group**, labelled _1. Condition block_, _1. Condition group_, and so on) to build expressions such as _(A and B) or C_.

![The dialog "Add filter" with the search field "Search for attributes". Left the list "Category" with the selected category "Model", in the middle its attributes with "Vendor" selected, right "Model -> Vendor" with the open dropdown "Operator" and the options is, like, is not, in list, and not in list. At the bottom the buttons "Save" (disabled) and "Cancel".](../img/user/reporting/add-filter.png)

<!-- REVIEW (`cpm358`, 2026-12-10): blocks and groups were not built on the instance (labels from `modules.reports.folder.report.create.conditions.edit.*`); the exact way to create them in the UI is to be checked with a test report. -->

### Operators

The operators depend on the type of the attribute:

| Attribute type | Operators |
|---|---|
| Text, text area | `is`, `like`, `is not`, `not like` |
| Dialog lists, yes/no fields, object links | `is`, `like`, `is not`, `in list`, `not in list` |
| Numbers | `is`, `is not`, `less than`, `greater than`, `less than or equal`, `greater than or equal`, `in range` |
| Dates and times | `is`, `is not`, `earlier than`, `later than`, `not later than`, `not earlier than`, `in range` |
| Check boxes | `is`, `is not` |

| Operator | Description |
|---|---|
| `is` | Matches exactly the given value; case insensitive |
| `is not` | Matches if the value is not exactly the given value; case insensitive |
| `in list` | Matches one of the selected values |
| `not in list` | Matches none of the selected values |
| `like` | Matches if the value contains the text, for example `cd` matches `abcdefg` |
| `not like` | Matches if the value does not contain the text |
| `less than`, `greater than`, `less than or equal`, `greater than or equal` | Compares numbers |
| `earlier than`, `later than` | Matches if the point in time is before or after the given value |
| `not earlier than`, `not later than` | Matches if the point in time is on or after, or on or before, the given value |
| `in range` | Matches if the value lies between a start and an end value. The end value must be higher than the start value (_Value must be higher than value of range start._) |

## Columns

The section **What attributes should be shown in your report?** defines the columns of the result table.
A new report starts with the column **General -> Name**; a report needs at least one attribute (_Add at least one attribute to create a report._).

Click **Add attribute** to open the dialog **Add attributes**:

![The dialog "Add attributes" with the search field "Search for attributes". Left "Selected attributes 1" and the list "Category" with "All attributes 322", Access, Accounting, Address and contact, and more. Right "All attributes" with "Select all attributes (322)", "Select all attributes of Access (8)", and checkboxes for the attributes Title, URL, Username, and more. At the bottom the buttons "Save" and "Cancel".](../img/user/reporting/add-attributes.png)

- Tick the attributes, or a whole category with **Select all attributes of {category} (n)**.
- **Selected attributes** lists what you have chosen so far.
- **Save** adds the columns; **Cancel** discards the selection.

On attributes that link to other objects you can add attributes of the linked objects, so you build a chain of linked information.
Linked attributes are set after the report has been saved (_Set linked attributes after saving._).

!!! info "Example"
    You want to report all company cars and the addresses of their owners.
    You select the attributes `Vendor` and `Model` of the category `Model`.
    To get the addresses of the owners, you select the attribute `Name` of the category `Contact` and then add the attributes `Street address`, `City`, and `Postcode` of the category `Address and contact` of the linked contact.

<!-- REVIEW (`cpm358`, 2026-12-10): the chain of linked attributes (formerly the `+` button at the end of the line) was not checked on the instance, because it is only available in a saved report. -->

The section **Preview** shows the result while you build the report (the hint asks you to check whether the report fulfills your needs).

## Result

When you open a report, i-doit up shows a table with your selected attributes as columns.
Each row is an object that matches the filters.
See [Run a report](reporting/report-manager.md#run-a-report).

## Further readings

- [Report Manager](reporting/report-manager.md)
- [Search, filters, and reports](finder/search-filters-and-reports.md)
- [Use case: reports](usecases/reports.md)
