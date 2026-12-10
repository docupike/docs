# Tenants

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`modules/TenantsSettings`, `pages/Settings/TenantDetailsPage`, `modules/TenantsSelect`, `CqrsIntegrationBundle/Domain/User/Domain.php`, `Permissions/Acl/AclEntry.php`, routes `AdvancedSecurityBundle/config/routes/v2.yaml`) and checked on the documentation instance (4.0.0-rc.4, one tenant "Default", 2026-12-10). Corrected: the right is "Manage" in the method Tenants; a tenant with objects cannot be deleted (the former page said deleting removes all objects); deleting is done in the list, not on the details page; the tenant selector is always shown; rights are not tenant-specific. -->

i-doit up can divide one instance into several **tenants**.
Every object belongs to exactly one tenant, and a user sees only the objects of the tenants assigned to the user.
This page explains how to create, rename, and delete tenants, how to assign users, and how tenants affect permissions.

## Required right

To manage tenants you need the right **Manage** in the method **Tenants** (topic **i-doit up**), see [Rights and permissions](rights-and-permissions.md).
The number of tenants is limited by the metric **Tenants** of your license; when the limit is reached, **New tenant** is disabled, see [Licenses](licenses.md#when-a-limit-is-reached).
Renaming a tenant also needs the license metric **Rights management**.

## The Tenants page

Open **Settings** from the user menu (top right) and go to **Administration > Tenants**.

![The Tenants page with the button "New tenant", the filter "Title", and a table with the columns "Actions", "Title", "Number of objects", and "Number of users". The only row is the tenant Default with 256 objects and 1 user.](../img/admin/tenants.png)

The table has the columns **Title**, **Number of objects**, and **Number of users**.
In the column **Actions**, the arrow icon opens the tenant and the trash icon deletes it.
Use the filter **Title** to find a tenant.

### Create a tenant

1. Click **New tenant**.
    The dialog **Create new tenant** opens.
2. Enter a **Title** (required).
3. Optionally select the **Users** who get access to the tenant.
4. Click **Save**.

![The dialog "Create new tenant" with the required field "Title", the selection field "Users", and the buttons "Save" and "Cancel".](../img/admin/tenants-new.png)

i-doit up confirms with _Tenant {title} created_.
The new tenant is empty.

<!-- REVIEW (`cpm358`, 2026-12-10): not checked whether a new tenant gets its own copies of classes, categories, or reports, or shares the configuration of the instance. The code scopes objects, permissions, and IP address checks per tenant; Martin/development to confirm what else is per tenant. -->

<a id="assign-users-to-a-tenant"></a>

### Rename a tenant and manage its users

Click the arrow icon in the row of the tenant.
The page **{title} details** shows the field **Name** and the table **Assigned users** with the columns **Name**, **Username**, **Email address**, **Role**, **User Group**, and **Status**.

![The page "Default details" with the field Name (Default) and the table "Assigned users" with the buttons "Assign" and "Unassign" and the user Admin.](../img/admin/tenants-details.png)

- To rename the tenant, edit the field **Name**: hover over it, click the pencil icon, enter the new name, and confirm.
- To give users access, click **Assign**, select the users in the dialog **Assign users** (search with **Username**, or **Select all**), and click **Save**.
- To take access away, select the users in the table, click **Unassign**, and confirm.
    Unassigned users no longer have access to the tenant.

### Delete a tenant

1. Click the trash icon in the row of the tenant on the **Tenants** page.
2. Confirm the question _Are you sure you want to delete tenant {title}?_.
    The deletion cannot be undone.

A tenant that still contains objects cannot be deleted.
i-doit up then shows _Tenant can't be deleted_: delete all objects of the tenant first and try again.

<!-- REVIEW (`cpm358`, 2026-12-10): the check is in the dialog (`modules/TenantsSettings/containers/Deletion.js:19`, `tenant?.objects !== 0`); whether the backend refuses as well was not checked. What happens to users whose default tenant is deleted is not visible in the code. -->

## Assign tenants to a user

You can also assign tenants on the user's page:

1. Go to **Settings > User management > Users** and open the user.
2. Go to **Tenants**.
3. Click **Assign**, select the tenants in the dialog **Assign tenants**, and save.

See [User management](user-management.md#tenants-of-a-user).

When you create a user in an instance with only one tenant, i-doit up assigns the user to this tenant automatically.
With several tenants, the dialog **Create new user** has the field **Tenants**.

!!! info "User without a tenant"
    A user without a tenant can log in but sees _Your user account is not assigned to any tenant, so you can't access any objects._
    Assign at least one tenant to the user.

## Default tenant

The **Default tenant** of a user is the tenant that is active after the login.
Set it in the field **Default tenant** on the **Tenants** page of the user; only assigned tenants can be selected.
The column **Set as default** in the table **Assigned tenants** shows the current default tenant.

## Switch between tenants

The top bar shows the active tenant next to the logo, with the label **Tenant**.
Click it to open the list of the user's tenants with the number of objects of each tenant, and select another tenant.
i-doit up then shows only the data of the selected tenant.
Users with the tenant right also find the link **Tenants settings** in this list.
See [Switch between tenants](../user/basics/tenant-switcher.md).

## Tenants and permissions

- **Objects** belong to one tenant. Users see only objects of their assigned tenants.
- **Permissions** apply in all tenants of the user unless they are limited to one tenant with the field **Tenant**, see [Permissions](permissions.md#tenants).
- **Rights** are not tenant-specific; a right applies in every tenant.
- Network data, for example the IP address collision check, is evaluated per tenant.

## Further readings

- [Rights and permissions](rights-and-permissions.md)
- [Permissions](permissions.md)
- [User management](user-management.md)
- [Switch between tenants](../user/basics/tenant-switcher.md)
