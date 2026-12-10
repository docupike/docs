---
title: Reports
description: Build a report step by step in the Report Manager, using printers and their locations as an example
lang: en
---

# Reports

A report answers a recurring question about your documentation, for example *Which printers do we have, where are they, and which models are they?*
It stores a filter (which objects) and a list of columns (which attributes), so you can run the same question again at any time.
This use case builds such a report step by step with the sample data of a municipal utility.
The reference for all fields is [Report Manager](../reporting.md) and [Report Manager overview](../reporting/report-manager.md).

## Requirements

- The right **Manage reports** (**Settings > User management > Rights > Reports**).
    Without it, the Report Manager, the creation and the editing of reports are not available.
- The report shows the objects that match the filter.
    Make sure the objects and attributes you want to evaluate are documented, here the categories **Location** and **Model** of the printers.

## Open the Report Manager

1. In the top navigation, click **Reporting > Report Manager**.
    The page lists all saved reports with **Title**, **Description**, **Created by**, **Creation date**, **Last modified by** and **Last modified date**.
2. Click **Add**.
    The page **Create Report** opens.

## Step 1: Title and description

Enter a **Title**, for example `Printers by location`.
The title is required.
**Description** is optional and is shown in the report details later.

## Step 2: Which objects? (filters)

The section **What objects should be included in your report?** decides which objects appear.
As long as there is no filter, the hint **No filters selected** says that all objects will be shown.

1. In the empty filter row, click **Add attribute** and type the name of the attribute, for example `Class`.
    The list shows each attribute with its category in brackets, for example **Class (General)**.
2. Select **Class (General)**.
    The operator **in list** is preselected.
3. In **Select values...**, select **Printer**.

[![The section What objects should be included in your report? with the filter row And, Class (General), in list, Printer, and an empty second filter row](../../img/screenshots/user/usecases/reports/report-create-with-filter.png)](../../img/screenshots/user/usecases/reports/report-create-with-filter.png)

To narrow the result further, fill in the next row.
Each row starts with **And** or **Or** and has an attribute, an operator and a value.
**Quick filter** above the rows searches the available filter attributes by name.
The trash icon at the end of a row removes the filter.
The operators depend on the type of the attribute (text, date, selection list); see [Report Manager](../reporting.md#operators).

## Step 3: Which columns? (attributes)

The section **What attributes should be shown in your report?** decides the columns.
**General → Name** is always included at the start.

1. Click **Add attribute**.
    The dialog **Add attributes** opens.
2. Select a category on the left, or type in **Search for attributes**.
3. Tick the attributes, in this example **Location** in the category **Location**, and **Vendor** and **Model** in the category **Model**.
    **Selected attributes** on the left shows what you have ticked so far.
4. Click **Save** in the dialog.
    This only adds the columns to the editor; the report itself is not saved yet.

[![The dialog Add attributes with the search field, the entry Selected attributes (4) and the category list on the left, and on the right the selected attributes General: Name, Location: Location, and Model: Vendor and Model](../../img/screenshots/user/usecases/reports/report-add-attributes.png)](../../img/screenshots/user/usecases/reports/report-add-attributes.png)

When you point at a column, two buttons appear:

- The minus button (**Remove**) removes the column.
- The plus button (**Add**) appears for attributes that link to another object, such as **Location → Location**.
    It adds attributes of the linked object, for example the location of the room in which the printer stands.
    This lets you build a chain across several objects.

[![The column Location → Location with the buttons Remove and Add](../../img/screenshots/user/usecases/reports/report-add-related-attributes.png)](../../img/screenshots/user/usecases/reports/report-add-related-attributes.png)

## Step 4: Check the preview

The section **Preview** shows the first rows of the result with your columns (hint: check whether the report fulfills your needs).
Use it to check that the filter and the columns are right before you save.
The preview only shows a few rows; the full result is available after saving.

[![The preview with the columns General → Name, Location → Location, Model → Vendor and Model → Model and three printers from the sample data](../../img/screenshots/user/usecases/reports/report-preview.png)](../../img/screenshots/user/usecases/reports/report-preview.png)

## Step 5: Save and run

1. Click **Save** at the top of the page.
    **Cancel** discards the report.
2. In the Report Manager, open the report from the list.
    The report page shows the details (description, creator, dates) and the result table with all matching objects.
3. Use **Edit** to change the report and **Share** to export the result, for example with **Export as CSV**.

[![A saved report with the details and the result table](../../img/screenshots/user/usecases/reports/report-view.png)](../../img/screenshots/user/usecases/reports/report-view.png)

## More examples with the sample data

| Question | Filter | Columns |
|---|---|---|
| Which clients belong to whom? | **Class (General)** in list **Client** | **Contacts → Name**, **Model → Model** |
| What is in a building? | **Location (Location)** with the building or floor | **General → Class**, **Location → Location** |
| Which devices have their warranty ending? | **Class (General)** in list of the device classes, plus a date filter on the warranty end | **Warranty** attributes, **Model → Vendor** |

## Further readings

- [Report Manager](../reporting.md)
- [Report Manager overview](../reporting/report-manager.md)
- [Rights and permissions](../../admin/rights-and-permissions.md)
