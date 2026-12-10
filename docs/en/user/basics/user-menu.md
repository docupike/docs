# User menu

The **user menu** opens when you click the round avatar at the far right of the [top bar](top-bar.md).
It leads to the settings, to the feedback form, and to the logout.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`js/src/modules/User/containers/UserMenu.js`, `modules/Whitelabel/useBranding.ts`, `components/Avatar`) and the documentation instance (4.0.0-rc.4, 10.12.2026). Removed: the claim that the avatar color is generated per account (the avatar always uses the brand color) and that Logout exists nowhere else (not verified for the mobile view). -->

![The opened user menu below the avatar with the entries Give feedback (star icon), Settings (gear icon) and, separated by a line, Logout.](../../img/user/basics/user-menu.png)

## The avatar

The avatar shows the first letter of the name of your user account in capitals, for example **A** for *admin*.
Its color is the same for all users.

## Entries

| Entry | What it does |
|---|---|
| **Give feedback** | Opens the i-doit up feedback survey in a new browser tab. With [Whitelabeling](../../admin/whitelabeling.md), an administrator can rename the entry, point it to another address, or hide it. |
| **Settings** | Opens the **Settings** overview (`/settings/`). |
| **Add-ons** | Opens the legacy add-on section. Shown only if this section is enabled on the server (`DOCU_LEGACY_ADDONS_ENABLED`); in a standard installation the entry is not there. Add-ons are managed in **Settings > Administration > Add-on management**, see [Add-on management](../../admin/addons.md). |
| **Logout** | Ends your session. The login page then shows *You logged out successfully. See you soon!* |

## The Settings area

**Settings** opens a page with a sidebar.
Which entries you see depends on your rights; a user without administrative rights sees only **Overview** and **Profile**.

| Group | Entries | Documentation |
|---|---|---|
| — | **Overview** | |
| **Settings** | **Profile** | [Your profile](profile.md) |
| **CMDB Configuration** | **Collections**, **Classes**, **Categories**, **Relations** | [Manage classes and collections](../../admin/class-collection-management.md), [Creating custom categories](../../admin/custom-categories.md), [Relations](relations.md) |
| **User management** | **Users**, **User groups**, **Roles**, **Rights**, **Permissions** | [User management](../../admin/user-management.md), [Rights and permissions](../../admin/rights-and-permissions.md), [Permissions](../../admin/permissions.md) |
| **Administration** | **Export**, **Tenants**, **Two-Factor Authentication**, **Whitelabeling**, **Add-on management**, **Licenses** | [Export Data](../../admin/export-data.md), [Tenants](../../admin/tenants.md), [Two-factor authentication](../../admin/two-factor-authentication.md), [Whitelabeling](../../admin/whitelabeling.md), [Add-on management](../../admin/addons.md), [Licenses](../../admin/licenses.md) |

<!-- REVIEW (`cpm358`, 2026-12-10): The sidebar was read for the user admin on the documentation instance. That a user without administrative rights sees only Overview and Profile follows from the route rights in the code (the profile route has no right, the other settings routes have one); not checked with a second user, because creating one would be a write operation. -->

## Operate the menu

- Click the avatar, or focus it and press **Enter** or the space bar, to open and close the menu.
- The menu closes when you choose an entry, click outside it, or press **Esc**.

## Further readings

- [Top bar](top-bar.md)
- [Your profile](profile.md)
- [Whitelabeling](../../admin/whitelabeling.md)
