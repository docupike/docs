# Add-on management

<!-- REVIEW (`cpm358`, 2026-12-09): rewritten for i-doit up 4.0 from the code of `4.0.0-rc.5` (`AddonBundle`, `docs/framework/licensing.md` "Add-on management page"). The former page described the Add-ons list in the user menu with Install/Uninstall and trials; in 4.0 that list is switched off by default (`DOCU_LEGACY_ADDONS_ENABLED=false`). -->

Add-ons extend i-doit up with additional functionality.
They can add menu entries, widgets, islands, CMDB categories, rights, and API endpoints.
This page explains how add-ons get onto your instance and how administrators switch them on and off on the **Add-on management** page.

## How add-ons get onto your instance

Add-ons are part of your subscription.
You buy them in the i-doit shop, see [Licenses](licenses.md#open-the-licenses-page).
A purchased add-on is installed on your instance automatically.
Until the installation has finished, the add-on is listed as _Not installed yet_.

<!-- REVIEW: self-hosted instances register add-ons with the console command `docu:addons:register` (see `admin/flows/self-hosting.md`, `admin/mcp.md`). Whether the automatic installation also applies to self-hosted instances is open. -->

## Required right

To open the **Add-on management** page you need the right **Manage** in the rights section **Addons** of i-doit up.
The administrator role holds this right.
See [Rights and permissions](rights-and-permissions.md).

## Open the Add-on management page

Open **Settings** from the user menu (top right) and go to **Administration > Add-on management**.

![The Add-on management page in the settings of i-doit up. The table has the columns "Add-on", "Description", "Status", and "Action". It lists the DMS Add-on by i-doit with the hint "Not in subscription", the status "Enabled", and the button "Disable". Above the table is the button "Refresh".](../img/admin/addon-management.png)

<!-- REVIEW: screenshot from the documentation instance with the license mock (2026-12-09). The DMS add-on shows "Not in subscription" because the mock sells no products; replace it with a screenshot of a regular subscription if the hint is confusing here. -->

<!-- REVIEW (`cpm358`, 2026-12-10): screenshot checked against the documentation instance on 2026-12-10, it still matches the page. -->

The table lists every add-on of your subscription and every add-on installed on the instance:

| Column | Content |
|---|---|
| **Add-on** | Name and vendor. The hint _Not in subscription_ marks an installed add-on that your subscription does not include (any more). The hint _Retired_ marks an add-on that is no longer offered. |
| **Description** | Short description of the add-on. |
| **Status** | _Enabled_, _Disabled_, or _Not installed yet_. |
| **Action** | **Enable** or **Disable**. |

Click **Refresh** to fetch the license and read the list again, for example after a purchase.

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

You can enable an add-on only if it is installed on the instance and part of your subscription:

- An add-on with the status _Not installed yet_ has no button; instead the row reads _Purchased add-ons are installed automatically. Refresh in a moment._
- For an add-on with the hint _Not in subscription_, **Enable** is disabled; its tooltip reads _This add-on is not part of your subscription and cannot be enabled._
- If your license is not active, the page shows _Your license is not active, so add-ons can't be enabled_ with the link **Go to Licenses**, and **Enable** is disabled for all add-ons.

Disabling always works.
If your subscription contains no add-ons yet, the page shows _No add-ons are available for your subscription yet._

## Add-on rights

Add-ons control access to their features with the standard rights system.
After installation, the rights of an add-on appear on the **Rights** page in the group **Add-on rights**, with one entry per add-on, for example **DMS Add-on** with the right **Access DMS**.
Assign them to users, groups, or roles the same way as other rights.
See [Rights and permissions](rights-and-permissions.md).

## Further readings

- [Licenses](licenses.md)
- [Rights and permissions](rights-and-permissions.md)
- [Flows add-on](flows.md)
- [Model Context Protocol (MCP)](mcp.md)
- [Suite+ bridge](suite-plus.md)
