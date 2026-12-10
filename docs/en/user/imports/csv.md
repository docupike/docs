---
title: CSV import
description: Import data from a CSV file
lang: en
---

# CSV import

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of 4.0.0-rc.5 (`js/src/pages/Import`, `src/Bundles/ImportBundle`, translations `src/Bundles/ImportBundle/Resources/translations/messages.en.json`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10; the dialog was opened up to the file selection, nothing was imported). The former fixed limits (128 MB, 250 rows) are not fixed in 4.0: the size comes from the server configuration, the number of rows from the license. -->

The CSV import creates or updates objects of one class from a CSV file ("comma-separated values").
A dialog with six steps guides you from the upload to the start of the import.

## Requirements

- **Right:** you need the right **Process** in the **Import** rights of i-doit up, see [Rights and permissions](../../admin/rights-and-permissions.md).
    Without it, i-doit up shows _Limited Rights: You do not have the necessary rights to perform this operation_.
- **License:** the CSV import is a feature of the license.
    If the license does not include it, the button **Import from CSV file** is disabled and its tooltip explains the limit, see [Licenses](../../admin/licenses.md).
    If the license limits the number of rows, the dialog adds the limit to the file size hint (_max. {n} rows_); a larger file is rejected with _Upload failed: Selected file contain too many rows_.
- **File size:** the maximum size is the upload limit of the server (the smaller of the PHP settings `upload_max_filesize` and `post_max_size`).
    The dialog shows it, for example _CSV file only - max. 128 MB_.
- **File type:** only CSV files are accepted (_Upload failed: only CSV files can be uploaded_).
- **One class per file:** all rows of a file are imported into the same object class.

## Start the import

In the toolbar of the [Finder](../finder/finder.md), click the icon **Import from CSV file**.

[![The toolbar of the Finder with the buttons "New object" and "Edit" and the highlighted icon "Import from CSV file".](../../img/screenshots/user/imports/csv.png)](../../img/screenshots/user/imports/csv.png){:target="_blank"}

The dialog **Import from CSV file** opens.
The footer shows the step (_Step 1 / 6_) and the buttons **Back**, **Next**, and **Cancel**.

## Step 1: Upload the file

**Which file should be uploaded?**
Drag the file into the area or click **Choose file**.

![The dialog "Import from CSV file" in step 1 with the question "Which file should be uploaded?", the upload area "Drag & drop file to upload or" with the button "Choose file" and the hint "CSV file only - max. 128 MB", and in the footer "Step 1 / 6", "Next", and "Cancel".](../../img/screenshots/user/imports/csv-upload.png)

After the upload the dialog shows _Your file was uploaded successfully._
**Delete** removes the uploaded file again (dialog **Delete CSV file**), so you can choose another one.

## Step 2: Format

**What's the format of this CSV file?**

| Question | Options |
|---|---|
| **Has this CSV file a header column?** | **Yes**, **No** |
| **What column separator has this CSV file?** | **Semicolon [ ; ]**, **Comma [ , ]** |

The **CSV File Preview** shows the first 20 lines with the chosen settings.

## Step 3: Class

**Which object class should new objects be imported to?**
Select one class from the list; the search field (_Search in n classes_) filters it.
Only one class can be selected for a file.

## Step 4: Mapping

**How do columns in CSV file match to attributes in i-doit up?**
The table has one row per column of the file with the **Header column**, the **First data row**, and the **i-doit up attribute**.

1. In the row of a column, click **Add**.
2. In the dialog **Select attribute**, pick the category on the left (or **All attributes**) and the attribute on the right; the search field (_Search in n attributes_) finds attributes by name.
3. Click **Save**.
4. Repeat for every column you want to import.

Columns without an attribute are not imported.
**Remove** deletes a mapping.

The step checks that:

- at least one column is mapped (_Please select at least one i-doit up attribute to proceed._),
- one column is mapped to the object name (_Please select at least one column as the object name to proceed._),
- no attribute is mapped twice (_Mapping multiple columns to the same attribute is not allowed._).

## Step 5: Existing objects

**Do you want to update data of already existing objects?**

- **No**: every row creates a new object.
- **Yes**: rows that match an existing object update it.
    Under **Which attributes are qualified to identify existing objects?**, click **Add identifier** and select one or more of your mappings in the dialog **Add object identifier**.
    At least one identifier is required (_Please select at least one identifier to proceed._).

Further options of this step:

| Question | Options |
|---|---|
| **In case there are empty cells in the CSV file:** | **Keep the existing values in i-doit up**, **Delete the existing values in i-doit up** |
| **How do you want to handle multi-value categories?** | **Add CSV data as new entries in the MV category**, **Delete existing entries in MV categories, then add new ones** |

Multi-value (MV) categories contain attributes that can be documented several times per object, for example IP addresses.

## Step 6: Preview and import

**Preview: {file name}** shows the objects as they will be imported; **Previous page** and **Next page** page through them.
If something is wrong, go **Back** and change the settings.

1. Click **Start import**.
2. Confirm the dialog **Start import** (_Are you sure you want to import the data of the CSV file into i-doit up?_).

The dialog shows the progress (_Importing objects from CSV file (n/m)_) and then the result, for example _n objects imported successfully_.
If some rows fail, it shows _Some imports failed._ with the number of failed and imported objects and a **Log file** with the details.

## Further readings

- [Finder](../finder/finder.md)
- [Use case: import your first CSV file](../usecases/import-data.md)
- [Rights and permissions](../../admin/rights-and-permissions.md)
