# Rights and permissions

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (right definitions in `AdvancedSecurityBundle/config/default/rights.yaml` and the `rights.yaml` of the other bundles, route requirements `_rights`/`_license`, `Permissions/Acl/AclEntry.php`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10): the list of rights per method was read from the dialog "Create new right" of every method. Corrected: rights are not tenant-specific (the right entity has no tenant); the example rights "Manage Users" and "Edit configuration" do not exist. -->

i-doit up uses two complementary concepts to control what users can do:

- **Rights** decide which functions and settings pages a user can use, for example creating users, managing classes, or exporting data.
    Rights apply to the whole instance, in every tenant.
- **Permissions** decide what a user may do with the objects themselves: read, create, edit, or delete category entries, and create, archive, delete, or restore objects.
    Permissions can be limited to a class, an object, a location, or a tenant.
    See [Permissions](permissions.md).

You grant both to a user directly, to a role, or to a user group.

## Where to manage them

Both live under **Settings > User management** (open **Settings** from the user menu at the top right):

| Page | Purpose |
|---|---|
| **Users** | Create, edit, disable users; assign roles, groups, tenants. See [User management](user-management.md). |
| **User groups** | Bundles of users; a group passes its roles to every member. |
| **Roles** | Named sets of rights and permissions. |
| **Rights** | Grant rights, sorted by topic and method. |
| **Permissions** | Grant permissions on objects, see [Permissions](permissions.md). |

The pages **Rights** and **Permissions** need the rights **Manage Rights** and **Manage Permissions** and the license metric **Rights management**, see [Licenses](licenses.md#metrics-of-i-doit-up).

## How they combine

A user may do something if both apply:

1. The user has the **right** for the function, for example **Manage Categories** to open the Category Builder.
2. A **permission** allows the action on the affected objects, for example **Read** on **All Objects** or on the specific object.

Rights and permissions are additive: they add up from direct assignments, roles, and the roles of user groups.
There is nothing that denies a right or a permission.

**Example:** User *Jane* is a member of the group *Network engineers*, which has the role *admin*.
Jane gets every right of *admin* through *Network engineers*; a direct assignment is not needed.

## The Rights page

Go to **Settings > User management > Rights**.
The left column lists the rights by topic and method: the topic **i-doit up**, the topic **Worlds and Islands**, and under **Add-on rights** one entry per installed add-on.
Use **Search in rights** at the bottom of the column to find a method.
Click a method to see who holds which of its rights.

![The Rights page with the method Administration selected. The left column lists the topics "i-doit up" (Automation, Administration, CMDB, Users, Views and themes, Reports, Tenants, Export, Import, Relations, Addons), "Worlds and Islands" (Worlds, Islands), and "Add-on rights" (DMS Add-on). On the right, the table for Administration has the filters "User / Role / Group" and "Right" and one row: admin with "All rights". Above the table is the button "New right".](../img/admin/rights.png)

The table of a method has the columns **User / Role / Group** and **Right** and the filters **User / Role / Group** and **Right**.
**All rights** means that the entry holds every right of the method, including rights that later versions add.

### Grant a right

1. Click the method, for example **Administration**.
2. Click **New right**.
    The dialog **Create new right** opens.
3. Select one or more users, roles, or groups in **User / Role / Group**.
4. Select the rights under **Rights**, or select **All available Rights (Including future updates)**.
5. Click **Save**.

![The dialog "Create new right" for the method Administration with the empty field "User / Role / Group", the option "All available Rights (Including future updates)", and the checkboxes "Manage Licenses", "Shop", "Manage Permissions", "Manage Rights", "Manage Roles", "Manage two-factor authentication", and "Manage whitelabeling".](../img/admin/rights-new-right.png)

### Remove a right

Click the trash icon in the row and confirm with **Yes, delete**.
The change applies when the user loads the next page.

## All rights

The following rights exist in i-doit up 4.0, grouped by topic and method as on the **Rights** page:

| Method | Right | What it allows |
|---|---|---|
| **Automation** | **Manage** | Create, edit, and delete automations. |
| | **View** | View automations. |
| **Administration** | **Manage Licenses** | Open the [Licenses](licenses.md) page; see the **Upgrade** button. |
| | **Shop** | Open the i-doit shop from i-doit up. |
| | **Manage Permissions** | Open the **Permissions** page and grant or remove permissions. |
| | **Manage Rights** | Open the **Rights** page and grant or remove rights. |
| | **Manage Roles** | Open the **Roles** page; create, edit, and delete roles. |
| | **Manage two-factor authentication** | Configure [two-factor authentication](two-factor-authentication.md). |
| | **Manage whitelabeling** | Open the [Whitelabeling](whitelabeling.md) page. |
| **CMDB** | **Manage Collections** | Manage collections. |
| | **Manage Classes** | Manage classes. |
| | **Manage Categories** | Manage categories and their attributes in the [Category Builder](category-builder.md). |
| **Users** | **Add users** | Create users and app tokens. |
| | **Edit users** | Change users, reset passwords and 2FA, rename and delete app tokens. |
| | **Remove users** | Delete users. |
| | **Add user groups** | Create user groups. |
| | **Edit user groups** | Change user groups. |
| | **Remove user groups** | Delete user groups. |
| **Views and themes** | **Manage** | See the REVIEW note below. |
| **Reports** | **Manage reports** | Create, edit, and delete reports. |
| **Tenants** | **Manage** | Open the [Tenants](tenants.md) page; create, rename, and delete tenants and assign users. |
| **Export** | **Export data** | Use [Export data](export-data.md). |
| **Import** | **Process** | Run imports. |
| **Relations** | **Manage relations** | Create, edit, and delete relations. |
| | **Read relations** | View relations. |
| **Addons** | **Manage** | Open the [Add-on management](addons.md) page. |
| **Worlds** | **Access all Worlds** | See [Rights for Worlds and Islands](#rights-for-worlds-and-islands). |
| **Islands** | **Access all Islands** | See [Rights for Worlds and Islands](#rights-for-worlds-and-islands). |

Add-ons add their own rights under **Add-on rights**, for example **DMS Add-on** with the right **Access DMS**, see [Add-on management](addons.md#add-on-rights).

<!-- REVIEW (`cpm358`, 2026-12-10): "Views and themes > Manage" (`docu/views/manage`) is defined (`AdvancedSecurityBundle/config/default/rights.yaml`), but no route, component, or PHP class of 4.0.0-rc.5 checks it (grep for `docu/views`). Reported to development; Martin: describe it as "currently without effect" or leave it out? The short descriptions of Automation, CMDB collections/classes, Reports, Import, and Relations are derived from the route requirements, not checked in the UI one by one. -->

## Tenant scope

Rights apply in every tenant: a right that a user holds is valid in all tenants the user is assigned to.
Permissions can be limited to one tenant with the field **Tenant**, see [Permissions](permissions.md#tenants).
A user only sees objects of the tenants assigned to the user, see [Tenants](tenants.md) and [Switch between tenants](../user/basics/tenant-switcher.md).

## Rights for Worlds and Islands

[Worlds and Islands](../user/worlds-and-islands.md) are protected by two rights in the topic **Worlds and Islands**:

| Method | Right | Grants |
|---|---|---|
| Worlds | Access all Worlds | The menu item **Worlds** and every World, for example the License World. |
| Islands | Access all Islands | The group **Islands** in the object sidebar and every Island, for example the License Island. |

There are no rights for single Worlds or single Islands.
A user with **Access all Islands** sees every Island that belongs to the class of the opened object, including Islands of add-ons.

!!! info "Only the admin role has the rights by default"
    Since i-doit up 3.3.0, the admin role receives all rights for Worlds and Islands automatically.
    The list of rights shows **All rights** for the role.
    This applies to new installations and to updates.
    Grant the rights to every other role, group, or user that works with Worlds and Islands.

To grant a right:

1. Open **Settings** from the user menu and go to **User management** > **Rights**.
2. Under **Worlds and Islands**, click **Worlds** or **Islands**.
3. Click **New right**.
    The dialog **Create new right** opens.
4. Select the user, role, or group in **User / Role / Group**.
5. Under **Rights**, select the check box **Access all Worlds** or **Access all Islands**.
    Alternatively, select **All available Rights (Including future updates)**.
    This option also covers rights that later versions add to the method.
6. Click **Save**.

[![Dialog Create new right of the method Worlds with the option All available Rights and the check box Access all Worlds](../img/screenshots/admin/worlds-and-islands/rights_worlds_new_right.png)](../img/screenshots/admin/worlds-and-islands/rights_worlds_new_right.png)

[![Dialog Create new right of the method Islands with the option All available Rights and the check box Access all Islands](../img/screenshots/admin/worlds-and-islands/rights_islands_new_right.png)](../img/screenshots/admin/worlds-and-islands/rights_islands_new_right.png)

Granting and removing these rights takes effect when the user reloads the page.
A new login is not necessary.
Without **Access all Worlds**, the menu item **Worlds** disappears and a World page shows a message that starts with "You shall not see!".
Without **Access all Islands**, the group **Islands** disappears from the object sidebar.

## Further readings

- [User management](user-management.md)
- [Permissions](permissions.md)
- [Tenants](tenants.md)
- [Switch between tenants](../user/basics/tenant-switcher.md)
- [Worlds and Islands](../user/worlds-and-islands.md)
