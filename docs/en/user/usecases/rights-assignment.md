---
title: Rights assignment
description: How to assign rights and permissions to user groups
lang: en
---

# Rights assignment

In this use case, we show you how to configure access for different user groups.
Access to information usually needs to be controlled precisely.
With i-doit up, you control access for users, user groups and roles.

We configure three user groups:

**Case 1:** The **accounting department** should see all objects, but only the categories **General**, **Accounting** and **Location**.
It may create and edit entries only in **Accounting**.

**Case 2:** **External service providers** should only see the objects of one location, including its sublocations.
Objects in other locations stay hidden.

**Case 3:** The **application admins** should only see and edit objects of the class **Server**.
All other objects should be neither readable nor editable.

## Rights and permissions

i-doit up distinguishes two kinds of access control.
Both are managed in **Settings** (user menu, avatar at the top right) in the section **User management**:

| Menu item | Controls | Example |
|---|---|---|
| **Rights** | Which **functions** a user, group or role can use. | Open the Report Manager, manage classes, import CSV files. |
| **Permissions** | Which **documentation data** a user, group or role can read, create, edit or delete. | Read all objects, edit the category **Accounting**. |

Rights and permissions are **additive**.
Everything granted directly to a user, to one of the user's groups or to one of the user's roles adds up.
There is no rule that takes access away again.
More background: [Rights and permissions](../../admin/rights-and-permissions.md) and [Permissions](../../admin/permissions.md).

!!! tip "Check the permissions of roles"

    Roles carry permissions, too.
    Because permissions add up, a user receives every permission of the roles assigned to them directly or through a user group.
    Before you assign a role to a restricted group, check the permissions of the role on **Settings > User management > Permissions** with the filter **User / Role / Group**.

After installation, the role **user** holds the permission **Read** on **All Objects**.
A user who has this role, directly or through a user group, can read every object, whatever other permissions restrict.
For the default permissions of a new instance, see [Permissions](../../admin/permissions.md).

### Required rights

To follow this use case, you need these rights (**Settings > User management > Rights > Administration** and **Users**):

| Task | Right |
|---|---|
| Create user groups | **Add user groups** |
| Create users | **Add users** |
| Create permissions | **Manage Permissions** |
| Create rights | **Manage Rights** |

The administrator account of a new installation has **All rights**.

## Case 1: Accounting sees selected categories

### Create the user group

1. Open **Settings > User management > User groups**.
2. Click **New user group**.
3. Enter **Accounting** as **Name**.
    **Role**, **Users** and **Description** are optional.
    Leave **Role** empty, so that the group receives only the permissions of this use case, see the tip above.
4. Click **Save**.

[![Dialog Create new user group with the name Accounting](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-user-group-accounting.png)](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-user-group-accounting.png)

### Create a user

1. Open **Settings > User management > Users**.
2. Click **New user**.
3. Fill in the required fields **Name**, **Username**, **Email address**, **Password**, **Repeat password** and **Status** (**Enabled**).
4. In **User groups**, select **Accounting**.
    Leave **Roles** empty.
5. Click **Save**.

[![Dialog Create new user with name, username and email address filled in](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-user.png)](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-user.png)

The user only sees objects of the tenants the user is assigned to.
Check the tenant assignment as described in [Tenants](../../admin/tenants.md#assign-users-to-a-tenant).

<!-- REVIEW (`cpm358`, 2026-12-10): Not checked whether a user created via New user is assigned to the default tenant automatically. The dialog has no tenant field (instance, Settings > Users > New user); a user without tenant sees "No tenant assigned" (translation modules.settings.permissions.no-tenants-page.title). Checking would require creating a user. -->

### Create the permissions

Permissions are created on **Settings > User management > Permissions** with **New permission**.
The dialog **Create new permission** offers two kinds of permission at the top:

| Option | Covers |
|---|---|
| **Category and attribute entries** | Reading, creating, editing and deleting category entries, optionally limited to one category and to single attributes. |
| **Object lifecycle: create, archive, restore and delete** | Creating objects and archiving, deleting and restoring them, optionally limited to one class. |

Below, you select **User / Role / Group**, the **Scope** and, for some scopes, the **Tenant**.
Under **1. Permission** you select **Category**, **Attribute** and the **Permission** values.
**Add** (**Add additional permission**) adds a second permission block for the same subject and scope.

| Scope | Selects | Tenant |
|---|---|---|
| **All Objects** | Every object. | Selectable, default **All tenants**. |
| **Objects in class** | The objects of one class (field **Class**, required). | Selectable, default **All tenants**. |
| **Specific Object** | One object (field **Object**, required). | Fixed to the current tenant. |
| **Objects in location (and Sublocations)** | The objects in one location (field **Location**, required); with **Include sublocations**, also the objects below it. | Fixed to the current tenant. |
| **Own created objects** | The objects the user has created. | Selectable, default **All tenants**. |

The **Permission** values are **Read**, **Create**, **Edit** and **Delete** for category entries.
For **Object lifecycle**, the values are **Create** and **Archive / Delete / Restore**.
For a single attribute, only **Read** and **Edit** are offered.

For the accounting group, create three permissions of the kind **Category and attribute entries**, each with **User / Role / Group** = **Accounting** and **Scope** = **All Objects**:

| Category | Attribute | Permission | Why |
|---|---|---|---|
| **General** | **All attributes** | **Read** | Name and basic data of every object must be visible. |
| **Accounting** | **All attributes** | **Create**, **Read**, **Edit** | Accounting data may be entered and changed, but not deleted. |
| **Location** | **All attributes** | **Read** | Accounting staff need to see where a device is. |

For each row:

1. Click **New permission**.
2. Keep **Category and attribute entries** selected.
3. Select **Accounting** in **User / Role / Group** and **All Objects** in **Scope**.
    **Tenant** is set to **All tenants**; select a tenant if the permission should only apply there.
4. Select the **Category**, the **Attribute** and the **Permission** values from the table.
5. Click **Save**.

You can also create all three in one dialog: click **Add** after the first block and fill in the next block.

[![Dialog Create new permission: scope All Objects, tenant All tenants, category General, all attributes, permission Read; the field User / Role / Group is blurred](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-accounting.png)](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-accounting.png)

[![Dialog Create new permission: scope All Objects, tenant All tenants, category Accounting, all attributes, permissions Create, Read and Edit (shown as "2 more" and Edit); the field User / Role / Group is blurred](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-accounting-2.png)](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-accounting-2.png)

[![Dialog Create new permission: scope All Objects, tenant All tenants, category Location, all attributes, permission Read; the field User / Role / Group is blurred](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-location.png)](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-location.png)

<!-- REVIEW (`cpm358`, 2026-12-10): All permission and dialog screenshots were taken on the read-only documentation instance (4.0.0-rc.4) without saving (closed with Cancel, no write request). The groups Accounting, External, and Application admin do not exist there, and the fields Scope, Category, and Permission stay disabled until a subject is chosen; therefore the existing role "user" was selected as a stand-in and the field User / Role / Group is blurred in the permission screenshots. -->

The new permissions take effect with the next request of the affected users.
A new login is not necessary.

### Test the permissions

The easiest way to test is to log in with the new user in a second browser or a private window.

[![Login with the new user](../../img/screenshots/user/usecases/rights-assignment/c1-test-permissions.png)](../../img/screenshots/user/usecases/rights-assignment/c1-test-permissions.png)

| Test | Result |
|---|---|
| Create an object in any class, or archive or delete one. | The user has no **Object lifecycle** permission. i-doit up shows that the permissions are not sufficient. [![Message about limited permissions](../../img/screenshots/user/usecases/rights-assignment/c1-table-limited-permissions.png)](../../img/screenshots/user/usecases/rights-assignment/c1-table-limited-permissions.png) |
| Open an object. | Only **General**, **Accounting** and **Location** show data. Editing **Location** is refused. [![Message about missing permissions](../../img/screenshots/user/usecases/rights-assignment/c1-table-no-permissions.png)](../../img/screenshots/user/usecases/rights-assignment/c1-table-no-permissions.png) |

Categories without a permission show **No permission** instead of their content.

[![Object view with categories showing No permission](../../img/screenshots/user/usecases/rights-assignment/c1-display-with-no-permission.png)](../../img/screenshots/user/usecases/rights-assignment/c1-display-with-no-permission.png)

<!-- REVIEW (`cpm358`, 2026-12-10): The four test screenshots (c1-test-permissions, c1-table-limited-permissions, c1-table-no-permissions, c1-display-with-no-permission) show an older version (before 4.0). Retaking them needs a restricted user on a writable instance. The texts match 4.0: "No permission" (modules.settings.permissions.denied), "Limited permissions" / "Permissions denied" (modules.object-creation.errors.object-no-permissions, modules.notifications.permission-denied). -->

## Addition: Allow reports

The new user cannot open the Report Manager yet.
The Report Manager needs the right **Manage reports** (rights topic **Reports**), which is a right, not a permission.

1. Open **Settings > User management > Rights**.
2. In the list of rights topics, click **Reports**.
3. Click **New right**.
4. Select **Accounting** in **User / Role / Group**.
5. Select **Manage reports**.
    **All available Rights (Including future updates)** would grant every right of this topic, including rights added by later updates.
6. Click **Save**.

[![Settings > Rights with the rights topic Reports selected and the dialog Create new right: the field User / Role / Group, the option All available Rights (Including future updates) and the check box Manage reports](../../img/screenshots/user/usecases/rights-assignment/c1-rights-reports.png)](../../img/screenshots/user/usecases/rights-assignment/c1-rights-reports.png)

With **Manage reports**, the group can open **Reporting > Report Manager**, run reports and create its own.

<!-- REVIEW (`cpm358`, 2026-12-10): Not verified whether report results are filtered by the permissions of the reading user. The result endpoint GET /api/v2/report/{id}/result has no _rights requirement (ReportBundle/config/routes/v2.yaml); testing needs a restricted user. -->


## Case 2: External service providers see one location

1. Create the user group **External** as in case 1.
2. On **Settings > User management > Permissions**, click **New permission**.
3. Keep **Category and attribute entries** selected.
4. Select **External** in **User / Role / Group**.
5. In **Scope**, select **Objects in location** (shown as _Objects in location (and Sublocations)_ in the permission table).
6. In **Location**, select the location, for example the building **Hauptverwaltung Hamburg**.
7. Turn on **Include sublocations** to include the floors, rooms, racks and devices below it.
    Without it, only the objects placed directly in the selected location are covered.
8. Select **All categories**, **All attributes** and the permission **Read**.
9. Click **Save**.

**Tenant** cannot be changed for this scope; the permission always applies to the current tenant.

[![Dialog Create new permission with the scope Objects in location, the tenant Default (fixed), the location Hauptverwaltung Hamburg, Include sublocations ticked, All categories, All attributes and the permission Read; the field User / Role / Group is blurred](../../img/screenshots/user/usecases/rights-assignment/c2-create-new-permission-group.png)](../../img/screenshots/user/usecases/rights-assignment/c2-create-new-permission-group.png)

[![Dialog Create new user group with the name External](../../img/screenshots/user/usecases/rights-assignment/c2-create-new-user-group.png)](../../img/screenshots/user/usecases/rights-assignment/c2-create-new-user-group.png)

## Case 3: Application admins work only with servers

1. Create the user group **Application admin** as in case 1.
2. Click **New permission** and keep **Category and attribute entries** selected.
3. Select **Application admin** in **User / Role / Group** and **Objects in class** in **Scope**.
4. In **Class**, select **Server**.
5. Select **All categories**, **All attributes** and the permissions **Create**, **Read**, **Edit** and **Delete**. If all four are selected, the field shows **All permissions**.
6. Click **Save**.

[![Dialog Create new permission with the scope Objects in class, the tenant All tenants, the class Server, All categories, All attributes and All permissions; the field User / Role / Group is blurred](../../img/screenshots/user/usecases/rights-assignment/c3-create-new-permission-application-admin.png)](../../img/screenshots/user/usecases/rights-assignment/c3-create-new-permission-application-admin.png)

[![Dialog Create new user group with the name Application admin](../../img/screenshots/user/usecases/rights-assignment/c3-create-new-user-group.png)](../../img/screenshots/user/usecases/rights-assignment/c3-create-new-user-group.png)

This permission covers the category entries of existing servers.
If the group should also create new servers or archive and delete them, add a second permission of the kind **Object lifecycle: create, archive, restore and delete** with the class **Server** and the permissions **Create** and **Archive / Delete / Restore**.

## Pitfalls

- **Additive model:** a single broader permission, for example from a role, overrides every restriction in practice. Check all permissions of a user's groups and roles with the filter **User / Role / Group** on the **Permissions** page.
- **Rights are separate:** permissions do not open functions. Report Manager, CSV import (**Import > Process**) or settings pages need the matching right.
- **Tenants:** permissions with the scope **Specific Object** or **Objects in location** always belong to the current tenant. For several tenants, create one permission per tenant.
- **No edit:** an existing permission cannot be changed. Delete it with the trash icon and create a new one.

## Further readings

- [Rights and permissions](../../admin/rights-and-permissions.md)
- [Permissions](../../admin/permissions.md)
- [User management](../../admin/user-management.md)
- [Tenants](../../admin/tenants.md)
