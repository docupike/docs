# Top bar reference

The dark bar at the top of every page holds the main navigation, the tenant switcher, and the menus for history, help, language, display density, and your account.
This page describes each element from left to right.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`js/src/containers/NavigationTop.js` and the components it uses, `src/App/config/routes/spa.yaml`, `AddonBundle`, `WorldsAndIslandsBundle`, `ReportBundle` routes) and the documentation instance (4.0.0-rc.4, 10.12.2026). The documentation instance has a bought license, so the Upgrade button is not visible in the screenshot. -->

![The i-doit up top bar from left to right: the i-doit up logo, the tenant switcher with "Default" and "Tenant", the menus Inventory, Reporting, Worlds and Add-ons, then on the right History with a clock icon, the help icon (question mark), the language selection EN, the View Mode Menu icon and the round avatar with the letter A.](../../img/user/basics/top-bar.png)

## Logo

The logo at the far left opens the [Finder](../finder/finder.md).
With [Whitelabeling](../../admin/whitelabeling.md), an administrator can replace it with the company logo.

## Tenant switcher

Next to the logo, the [tenant switcher](tenant-switcher.md) shows the name of the active tenant with the label *Tenant* below it.
Click it to search for and switch to another tenant.

## Inventory

**Inventory** opens a menu with the views on your documentation:

| Entry | Description |
|---|---|
| **Finder** | Objects by class and collection, see [Finder](../finder/finder.md). |
| **Locations** | Objects in the location tree, see [Locations](locations.md). |
| **Networks** | Networks and IP addresses, see [IP address management](ipam.md). |

![The opened Inventory menu with the entries Finder, Locations and Networks.](../../img/user/basics/top-bar-inventory.png)

## Reporting

**Reporting** opens a menu with **Report Manager**, see [Report Manager](../reporting/report-manager.md).

<!-- REVIEW (`cpm358`, 2026-12-10): The entries "Data Protection" (Inventory) and "Documents Creator" (Reporting) of earlier versions are teaser routes of the legacy add-on section. In 4.0 they only exist if the server variable `DOCU_LEGACY_ADDONS_ENABLED` is set (default `false`, `config/packages/parameters.yaml`). Martin to decide whether the documentation mentions them at all. -->

## Worlds

**Worlds** opens the first world you have access to, for example the [License world](../license-world-and-island.md).
See [Worlds and islands](../worlds-and-islands.md).
The entry is shown only if at least one world is available to you; opening worlds requires the right **Access all Worlds**.

## Add-ons

**Add-ons** opens a menu with the installed add-ons that have their own pages, for example **DMS**, see [Documents (DMS)](../dms.md).
Installing and configuring add-ons is described in [Add-on management](../../admin/addons.md).

## Upgrade

For a free or evaluation subscription, the purple **Upgrade** button opens the **Licenses** page, see [Licenses](../../admin/licenses.md#the-upgrade-button).
The button is shown only to users with the right **Manage Licenses**.
It is hidden while a grace period or expiry banner is shown and for bought subscriptions.

## History

**History** opens a popup with the heading **Last changed**.
It lists the three most recent changes in the active tenant, each with the type of change (for example *Set data:*), the object, the user, and the time.
**Show complete History** opens the history page of the tenant, where you can filter by **Type of change**, **Changed by**, and **Affected categories**.

![The opened History popup with the heading "Last changed", three entries "Set data:" for the objects "Büro MKT 01" and "HQ - EG", each by admin with date and time, and the link "Show complete History".](../../img/user/basics/top-bar-history.png)

The history of a single object is shown in the **History** widget on the [object details page](object-details.md), see [Object Tools](object-tools.md).

## Help

The question mark icon opens a menu with two entries:

- **Explore guide** opens a panel with all [Quick tours](quick-tours.md) to read again.
- **Documentation** opens the i-doit up documentation in a new browser tab.

![The opened help menu with the entries Explore guide and Documentation.](../../img/user/basics/top-bar-help.png)

## Language

The language selection shows the active language (**EN** or **DE**).
The menu offers **English - EN** and **Deutsch - DE**.

Your choice is saved as the **Language** setting of your user account and applies on every device you log in from.
It is the same setting as on your [profile](profile.md); the profile additionally offers **Browser default**.

![The opened language menu with the entries "English - EN" (selected) and "Deutsch - DE".](../../img/user/basics/top-bar-language.png)

## View Mode Menu

The icon with the horizontal lines (label **View Mode Menu**) sets the row density of tables:

- **Compact**: smaller rows, more entries on the screen.
- **Comfortable**: larger rows. This is the default.

A check mark shows the active mode, and the icon changes with it.
The choice is stored in your browser, not in your user account: on another browser or computer you start with **Comfortable** again.

![The opened View Mode Menu with the entries Compact and Comfortable; Comfortable has a check mark.](../../img/user/basics/top-bar-view-mode.png)

## User menu

The round avatar at the far right shows the first letter of your name and opens the [user menu](user-menu.md) with **Give feedback**, **Settings**, and **Logout**.

## Further readings

- [Tenant switcher](tenant-switcher.md)
- [User menu](user-menu.md)
- [Quick tours](quick-tours.md)
- [Your profile](profile.md)
- [Licenses](../../admin/licenses.md)
