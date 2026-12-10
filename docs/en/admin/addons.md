# Add-on management

Add-ons extend i-doit up with additional functionality.
They can add menu entries, widgets, islands, CMDB categories, rights, and API endpoints.
This page explains how administrators switch add-ons on and off on the **Add-on management** page.

## Required right

To open the **Add-on management** page you need the right **Manage** in the rights section **Addons** of i-doit up.
The administrator role holds this right.
See [Rights and permissions](rights-and-permissions.md).

## Open the Add-on management page

Open **Settings** from the user menu (top right) and go to **Administration > Add-on management**.

![The Add-on management page in the settings of i-doit up. The table has the columns "Add-on", "Description", "Status", and "Action". It lists the DMS Add-on and Flows by i-doit and the suite plus Add-on by synetics, each with the status "Enabled" and the button "Disable". Above the table is the button "Refresh".](../img/admin/addon-management.png)

<!-- REVIEW (`cpm358`, 2026-12-10): screenshot retaken on the documentation instance (2026-12-10) with the add-ons DMS, Flows, and suite plus. Next to each add-on it shows the hint "Not in subscription" from the licensing of the instance, which this page does not describe. Cropping to licensed add-ons only is not possible: on 2026-12-10 all three add-ons of the instance show the hint. Retake it on an instance with a matching license. -->

The table lists the add-ons of the instance:

| Column | Content |
|---|---|
| **Add-on** | Name and vendor. The hint _Retired_ marks an add-on that is no longer offered. |
| **Description** | Short description of the add-on. |
| **Status** | _Enabled_ or _Disabled_. |
| **Action** | **Enable** or **Disable**. |

Click **Refresh** to read the list again.

## Enable or disable an add-on

1. Open **Administration > Add-on management**.
2. Click **Enable** or **Disable** in the row of the add-on.
3. When you disable an add-on, confirm the dialog **Disable add-on?** with **Disable**.

![The dialog "Disable add-on?" on the Add-on management page. It reads "DMS Add-on is switched off. Its pages and menu entries disappear until you enable it again." and offers the buttons "Disable" and "Cancel".](../img/admin/addon-management-disable-dialog.png)

i-doit up confirms the change with _Add-on enabled_ or _Add-on disabled_.
If the add-on itself reports an error while it is switched, i-doit up shows _Add-on reported an error_; the change is still saved, check the add-on.

A disabled add-on keeps its data.
Its pages and menu entries disappear until you enable it again.
The change is visible without reloading the page.

## Add-on rights

Add-ons control access to their features with the standard rights system.
After installation, the rights of an add-on appear on the **Rights** page in the group **Add-on rights**, with one entry per add-on, for example **DMS Add-on** with the right **Access DMS**, **Flows** with **Manage Flows** and **Select Flow Operator**, or **suite plus Add-on** with **Manage settings**.
Assign them to users, groups, or roles the same way as other rights.
See [Rights and permissions](rights-and-permissions.md).

## Further readings

- [Rights and permissions](rights-and-permissions.md)
- [Flows add-on](flows.md)
- [Model Context Protocol (MCP)](mcp.md)
- [Suite+ bridge](suite-plus.md)
