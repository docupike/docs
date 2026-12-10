---
title: Export Data
description: Export all data from your instance
lang: en
---

# Export Data

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`ExportBundle`: `Message/Handler/StartExportMessageHandler.php`, `Archive/ZipHelper.php`, `Domain/Export/Domain.php`; `pages/Settings/Export`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10, dialog opened and cancelled, no export started). Corrected: the file name uses underscores (`i-doit_up_export_…`). Not checked: what a finished export looks like on the page, because starting an export writes to the instance. -->

With **Export data** you download all data of your instance as one machine-readable file.
i-doit up stores every change as an event; the export contains all events from the beginning until now.

## Required right

You need the right **Export data** in the method **Export** (topic **i-doit up**), see [Rights and permissions](rights-and-permissions.md).

## Open the Export page

Open **Settings** from the user menu (top right) and go to **Administration > Export**.

![The page "Export data" in the settings of i-doit up with the text "Export all your data from events. The machine-readable export file will contain all data from the latest snapshot (probably from the beginning) until now. Please keep this file secure." and the button "Export".](../img/admin/export-data.png)

## Export your data

1. Click **Export**.
    The dialog **Start export** asks _Are you sure you want to start the export of all your data? This may take some time._
2. Click **Confirm**.
    Select **Don't show again** first if you do not want to see the question next time.
3. Wait until i-doit up reports _Your data has been exported successfully. Your export file will be available for download for 24 hours._
    While the file is prepared, the page shows _Preparing download_.
4. Click **Download file**.

![The dialog "Start export" with the question "Are you sure you want to start the export of all your data? This may take some time.", the checkbox "Don't show again", and the buttons "Confirm" and "Cancel".](../img/admin/export-data-confirm.png)

After the export, the page shows the **Size** of the file and when it **Expires at**.
If the export fails, i-doit up shows _Your data could not be exported._

## The export file

The file is a ZIP archive named `i-doit_up_export_<date>_<time>_UTC.zip`, for example `i-doit_up_export_2026-12-10_14-30-00_UTC.zip`.
It contains:

| File | Content |
|---|---|
| `meta.json` | The format version, the date of the export, and the number of events. |
| `events/events-<from>-<to>.json` | The events in JSON format, 2,000 events per file. |

The file contains all data of the instance.
Keep it secure.

<!-- REVIEW (`cpm358`, 2026-12-10): structure from `ZipHelper::createArchive` (meta.json with `version`, `date`, `events`) and `StartExportMessageHandler` (`LIMIT = 2000`, `events/events-{offset}-{end}.json`). Whether the events contain password hashes or app token hashes was not checked; Martin/development: is there a description of the event format for customers, and can an export be imported anywhere? -->

## Delete the export file

i-doit up deletes the export file automatically after 24 hours.
To delete it earlier, click **Delete file** and confirm _Are you sure you want to delete export file?_.

## Further readings

- [Rights and permissions](rights-and-permissions.md)
- [Licenses](licenses.md)
