# Report Manager

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of 4.0.0-rc.5 (`js/src/modules/Reports`, `src/Bundles/ReportBundle/config/routes/spa.yaml`, `src/Bundles/AdvancedSecurityBundle/config/default/rights.yaml`, `modules.reports.*` and `data-export.share.csv.*` in the translation files) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10). The instance contains no report and none may be created, so "Run a report", "Share and export", "Edit", and "Delete" are written from the code only. -->

The **Report Manager** is the place to save, browse, and run object reports.
A report stores which objects to include (filters) and what to show about them (columns), so you can ask the same question again at any time.
How filters, operators, and columns work is described in [Reporting overview](../reporting.md).

Open it from **Reporting > Report Manager** in the top navigation, or go to `/report`.
The first time you open the page, a quick tour explains the concept in two steps (_Create a report_, _Run a report_).

## Rights

You need the right **Manage reports** in the **Reports** rights of i-doit up, see [Rights and permissions](../../admin/rights-and-permissions.md).
The Report Manager, the pages for creating and editing reports, and the report API all check this right.

The number of reports can be limited by the license (metric for reports).
When the limit is reached, **Add** is disabled and its tooltip shows the limit, see [Licenses](../../admin/licenses.md).

## The list of reports

![The Report Manager with the card "Reports", the buttons "Add" and "Delete" (disabled), and an empty table with the columns Actions, Title, Description, Created by, Creation date, Last modified by, and Last modified date.](../../img/user/reporting/report-manager.png)

The card **Reports** contains a table with these columns:

| Column | Content |
|---|---|
| (checkbox) | Selects reports for **Delete**. The header checkbox selects all. |
| **Actions** | **Open**, **Edit**, and **Share** for the report |
| **Title** | Name of the report. Click the column header to sort. |
| **Description** | Description of the report |
| **Created by**, **Creation date** | Who created the report and when |
| **Last modified by**, **Last modified date** | Who changed the report last and when |

Above the table are **Add** and **Delete**; the footer shows the number of reports, for example _0 reports_, or the selection, and the page navigation.

## Create a report

1. Click **Add**.
    The page **Create Report** opens.
2. Enter a **Title** (required, placeholder _Enter report name_) and optionally a **Description**.
3. Under **What objects should be included in your report?**, add filters with **Add filter** or **Quick filter**.
    Without filters, the report contains all objects.
4. Under **What attributes should be shown in your report?**, add the columns with **Add attribute**.
    At least one attribute is required.
5. Check the result under **Preview**.
6. Click **Save**.

i-doit up confirms with _Report created successfully_ and offers **Show** to open the report.
**Cancel** or the back arrow leaves the page without saving.
If required fields are missing, i-doit up shows _Saving failed. Report could not be saved. Please check the marked fields._

Details on filters, operators, and columns: [Reporting overview](../reporting.md).

## Run a report

Click the title of a report or **Open** in the column **Actions**.
The report page shows:

- a toolbar with the back arrow, the title, a trash icon, **Edit**, and **Share**,
- on the left the **Details** of the report (title, description, creator, dates),
- on the right the table **Results** with one row per object and one column per selected attribute.

The report is evaluated when you open it, so it always shows the current data.

## Share and export

**Share** (in the report or in the column **Actions**) offers:

| Entry | Effect |
|---|---|
| **Copy link** | Copies the address of the report to the clipboard (_Link copied to clipboard_). Users with the right **Manage reports** can open it. |
| **Export as CSV** | Creates a CSV file of the result. i-doit up shows _Preparing CSV for download_ and then _File is ready for download_ with the button **Download**. |

## Edit a report

Click **Edit** in the report or in the column **Actions**.
The page **Edit Report** has the same sections as **Create Report**.
Click **Save**; i-doit up confirms with _Report updated successfully_.

## Delete reports

1. Tick the reports in the list, or open a report.
2. Click **Delete** above the table, or the trash icon in the report.
3. Confirm the dialog **Delete Report** (_Are you sure you want to delete {title}?_, or _Are you sure you want to delete n reports?_ for several).

Deleting a report does not delete any objects.

## Further readings

- [Reporting overview](../reporting.md)
- [Search, filters, and reports](../finder/search-filters-and-reports.md)
- [Save search](../finder/saved-views.md)
- [Use case: reports](../usecases/reports.md)
