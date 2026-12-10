---
title: Import data
description: How to import existing data from a CSV file into i-doit up
lang: en
---

# How do I get existing data imported

To bring existing data into i-doit up, for example from a spreadsheet, an inventory tool, or another CMDB, use the **CSV import**.
The import creates new objects of one class or updates existing objects, and fills the attributes you map to the columns of the file.

<!-- REVIEW (`cpm358`, 2026-12-10): checked for i-doit up 4.0 against the code of `4.0.0-rc.5` (`app/js/src/pages/Import`, translations `import.*` in `src/Bundles/ImportBundle/Resources/translations/messages.en.json`) and on the documentation instance. Only step 1 could be photographed: uploading a file already stores it on the server, so the steps after the upload were not reproduced. The images of steps 2 to 6 show the predecessor version (product name "docupike"); the field labels in the text are taken from the 4.0 code. -->

## Requirements

| Requirement | Details |
|---|---|
| File format | A CSV file (`.csv`) with semicolon or comma as separator. |
| File size | At most 128 MB; the dialog shows the limit of your installation (_CSV file only - max. …_). |
| Number of rows | Depends on your license. If the file has more rows than allowed, the upload fails with _Upload failed: Selected file contain too many rows_. |
| One class per file | All rows of a file are imported into the same class. Split mixed data into one file per class. |
| Rights | **Settings > Rights > Import**: **Import** (open the import) and **Process** (run it). You also need the permission to create or edit objects of the target class, see [Rights assignment](rights-assignment.md). |

<!-- REVIEW (`cpm358`, 2026-12-10): the row limit comes from the license feature `i-doit:csv` (`app/js/src/pages/Import/pages/File/redux/file.sagas.js`, `checkCanAccess('i-doit:csv', count)`); the previous text named a fixed limit of 250 rows. Please confirm the limits per license edition. The exact meaning of the two rights Import and Process was not verified in the code. -->

!!! tip "Prepare the file"
    - Put one object per row and one attribute per column.
    - Use a header row with clear column names; it makes the mapping easier.
    - The object name is mandatory: one column must be mapped to the attribute **Name** (category **General**).
    - For values from a list (for example **Lifecycle stage** or a location), use exactly the names shown in i-doit up.

## Start the import

Open **Inventory > Finder**, select the class into which you want to import (for example **Person**), and click the icon **Import from CSV file** next to **New object** and **Edit**.
The same icon is available in **Inventory > Locations**.

![The Finder with the class Person selected. The icon "Import from CSV file" next to the buttons New object and Edit is framed in red.](../../img/screenshots/import-data-via-csv/button-import-csv.png)

The dialog **Import from CSV file** guides you through six steps.
**Next** and **Back** switch between the steps, **Cancel** closes the dialog; the footer shows the current step, for example _Step 1 / 6_.

## Step 1: Upload the file

_Which file should be uploaded?_
Drag the file into the area or click **Choose file**.
After the upload the message _Your file was uploaded successfully._ appears; with **Delete** you remove the file again and can choose another one.

![Step 1 of the dialog "Import from CSV file": the heading "Which file should be uploaded?", a large drop area with "Drag & drop file to upload or", the button Choose file, and the note "CSV file only - max. 128 MB". At the bottom "Step 1 / 6", Next, and Cancel.](../../img/screenshots/import-data-via-csv/file-upload.png)

## Step 2: Describe the format

_What's the format of this CSV file?_

| Field | Options |
|---|---|
| **Has this CSV file a header column?** | **Yes** if the first row contains column names, otherwise **No**. |
| **What column separator has this CSV file?** | **Semicolon [ ; ]** or **Comma [ , ]**. |
| **CSV File Preview** | Shows the first 20 lines with the current settings. |

If the preview shows all values in one column, the separator is wrong.

![Step 2 with the options for header and separator and the preview of the file (predecessor version).](../../img/screenshots/import-data-via-csv/csv-format.png)

## Step 3: Select the class

_Which object class should new objects be imported to?_
Select one class from the list; the field _Search in … classes_ filters the list.
Only one class can be selected for each file.

![Step 3 with the list of classes (predecessor version).](../../img/screenshots/import-data-via-csv/class-selection.png)

## Step 4: Map the columns

_How do columns in CSV file match to attributes in i-doit up?_
The table lists each column of the file with **Header column**, **First data row**, and **i-doit up attribute**.

![Step 4 with the mapping table (predecessor version).](../../img/screenshots/import-data-via-csv/attribute-mapping.png)

1. Click **Add** in the row of a column.
2. In the dialog **Select attribute**, select a category on the left or search with _Search in … attributes_.

    ![The dialog for selecting an attribute with the category list and the attributes (predecessor version).](../../img/screenshots/import-data-via-csv/attribute-mapping-title.png)

3. Select the attribute and click **Save**.
4. Repeat this for every column you want to import. Columns without an attribute are ignored. **Remove** deletes a mapping.

![The mapping table with all columns assigned (predecessor version).](../../img/screenshots/import-data-via-csv/attribute-mapping-done.png)

The step cannot be completed if no column is mapped to the object name (_Please select at least one column as the object name to proceed._) or if two columns are mapped to the same attribute (_Mapping multiple columns to the same attribute is not allowed._).

## Step 5: New or existing objects

_Do you want to update data of already existing objects?_

- **No**: every row creates a new object.
- **Yes**: existing objects are updated. Then define:

| Field | Description |
|---|---|
| **Which attributes are qualified to identify existing objects?** | With **Add identifier**, select one or more mapped columns (for example the name or the serial number) by which an existing object is recognized. |
| **In case there are empty cells in the CSV file:** | **Keep the existing values in i-doit up** or **Delete the existing values in i-doit up**. |
| **How do you want to handle multi-value categories?** | **Add CSV data as new entries in the MV category** or **Delete existing entries in MV categories, then add new ones**. Multi-value categories (for example **Contacts** or **Memory**) can hold several entries per object. |

![Step 5 with the question whether existing objects are to be updated (predecessor version).](../../img/screenshots/import-data-via-csv/update-data.png)

## Step 6: Check the preview and start

The preview (_Preview: …_) shows how the objects will be imported; **Previous page** and **Next page** page through it.
Click **Start import** and confirm the question _Are you sure you want to import the data of the CSV file into i-doit up?_.

![Step 6 with the preview of the objects to be imported (predecessor version).](../../img/screenshots/import-data-via-csv/preview.png)

During the import a progress bar shows _Importing objects from CSV file (…/…)_.
At the end, the dialog reports how many objects were imported.
If some rows failed, the message _Some imports failed._ appears with a **Log file** that lists the reasons.

## Tips and limits

- Test the import with a few rows first, then import the complete file.
- To fill the location tree, import the locations from top to bottom (buildings, then floors, then rooms), one file per class, see [Locations](locations.md).
- When updating, choose an identifier that is unique, for example a serial number or inventory number; the name alone is not always unique.
- An import cannot be undone automatically. Check the preview carefully before you start.

## Further readings

- [Locations](locations.md)
- [Workplace documentation](workplace-documentation.md)
- [Rights assignment](rights-assignment.md)
