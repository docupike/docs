# Switch between tenants

The **tenant switcher** is the menu at the top left of every page, directly to the right of the logo.
It shows the name of the tenant you are working in, with the label *Tenant* below it.
All objects, classes and settings you see belong to this tenant.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`js/src/modules/TenantsSelect`, `modules/Errors/components/NoTenants.js`) and the documentation instance (4.0.0-rc.4, 10.12.2026). The instance has only the tenant "Default"; switching was not tried. A screenshot with several tenants would show the list better. -->

![The opened tenant switcher: the search field "Search tenant", the tenant "Default" with a check mark, the marker "Default" and the object count 256, and below a line the entry "Tenants settings".](../../img/user/basics/tenant-switcher.png)

## The menu

Click the tenant name to open the menu.
It contains:

| Element | Description |
|---|---|
| **Search tenant** | Filters the list by tenant name. If nothing matches, the menu shows *No tenants found*. |
| Tenant list | Every tenant assigned to your user account, sorted by name. The active tenant has a check mark. Your default tenant is marked **Default**. The number on the right is the number of objects in the tenant. |
| **Tenants settings** | Opens **Settings > Administration > Tenants**. Shown only if you have the right **Tenants > Manage**. See [Tenants](../../admin/tenants.md). |

The menu is shown even if you are assigned to only one tenant; it then lists just this tenant.

## Switch tenant

1. Click the tenant name at the top left.
2. Optionally type part of the name in **Search tenant**.
3. Click the tenant you want to work in.

i-doit up loads the [Finder](../finder/finder.md) of the selected tenant.
Each object belongs to one tenant, so the Finder now shows the objects of the selected tenant.

## Default tenant

Each user has a **default tenant**, which is selected automatically when you log in.
An administrator sets it in the field **Default tenant** of the user, see [Tenants](../../admin/tenants.md#assign-tenants-to-a-user) and [User management](../../admin/user-management.md).

## No tenant assigned

If your user account is not assigned to any tenant, the switcher shows **No tenants**.
The menu and the page show *No tenant assigned* and *Your user account is not assigned to any tenant, so you can't access any objects.*

- With the right to manage tenants you also see *Go to the settings or contact your admin for further support.* and the entry **Tenants settings**.
- Without this right you see *Contact your admin for further support.*

An administrator has to assign you to at least one tenant before you can work with objects.

## Further readings

- [Tenants](../../admin/tenants.md), creating tenants and assigning users
- [Top bar](top-bar.md)
- [Your profile](profile.md)
