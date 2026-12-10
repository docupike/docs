# Permissions

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of `4.0.0-rc.5` (`modules/PermissionsSettings`, `AdvancedSecurityBundle/config/default/permissions.yaml`, `Permissions/Definition/Scope/*.php`, `Permissions/Acl/AclEntry.php`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10). Corrected: the scope list, the two permission types of the dialog, the field Tenant, and the statement that permissions belong to the active tenant. The lifecycle variant of the dialog was not opened on the instance (the radio button did not react to the automated click); it is described from `NewPermissionsPopup.js` and `CreationParameterType.php`. -->

Permissions decide what a user may do with objects: read, create, edit, or delete category entries, and create, archive, delete, or restore objects.
[Rights](rights-and-permissions.md) decide which functions a user can use; permissions decide on which objects.
This page explains the **Permissions** page, the scopes, and how to grant and remove permissions.

## Required right

You need the right **Manage Permissions** in the method **Administration** and the license metric **Rights management**, see [Licenses](licenses.md#metrics-of-i-doit-up).

## Open the Permissions page

Open **Settings** from the user menu (top right) and go to **User management > Permissions**.

![The Permissions page with the button "New permission", the filters "User / Role / Group", "Scope", "Permission", and "More", and a table with the columns "Actions", "User / Role / Group", "Scope", "Scope Details", "Permission", "Category", and "Attribute". The three rows are: admin, All Objects, All permissions; admin, Object lifecycle, Create, Archive / Delete / Restore; user, All Objects, Read.](../img/admin/permissions.png)

The table lists every permission with these columns:

| Column | Content |
|---|---|
| **Actions** | Trash icon to delete the permission. |
| **User / Role / Group** | Who receives the permission. |
| **Scope** | Which objects the permission covers, see [Scopes](#scopes). |
| **Scope Details** | The class, object, or location of the scope; _n / a_ if the scope has none. |
| **Permission** | The allowed actions, for example _Read_, _Create, Archive / Delete / Restore_, or _All permissions_. |
| **Category** | The categories the permission is limited to; _n / a_ for all categories. |
| **Attribute** | The attributes the permission is limited to; _n / a_ for all attributes. |
| **Tenant** | The tenant the permission is limited to, see [Tenants](#tenants). |

Filter the table with **User / Role / Group**, **Scope**, and **Permission**.
Click **More** to show the filters **Scope Details**, **Category**, and **Attribute**; **Less** hides them.

A new instance has three permissions: the role **admin** has **All permissions** on **All Objects** and **Create, Archive / Delete / Restore** in **Object lifecycle**; the role **user** has **Read** on **All Objects**.

## Two kinds of permissions

The dialog **Create new permission** offers two kinds:

| Kind | What it controls | Actions |
|---|---|---|
| **Category and attribute entries** | Working with the category entries of objects, optionally limited to categories and attributes. | **Create**, **Read**, **Edit**, **Delete**, or **All permissions** |
| **Object lifecycle: create, archive, restore and delete** | Creating objects and changing their status, optionally limited to one class. | **Create**, **Archive / Delete / Restore** |

A user needs both: to create a server and fill in its categories, the user needs **Create** in **Object lifecycle** for the class and **Create** or **Edit** on category entries.

<!-- REVIEW (`cpm358`, 2026-12-10): the combination is derived from the code (`CreationScope::createAcl` grants on the category `cmdb.general` per class, category scopes on category entries); not tested with a restricted user, because the documentation instance has only the user admin. -->

## Scopes

For **Category and attribute entries**, the scope says which objects the permission covers:

| Scope | Covers | Scope details |
|---|---|---|
| **All Objects** | Every object. | – |
| **Objects in class** | Every object of one class, for example _Server_. | The class (required). |
| **Specific Object** | One object. | The object (required). |
| **Objects in location** | A location object and the objects located directly in it. With **Include sublocations**, also all objects in its sublocations. | The location (required). |
| **Own created objects** | The objects that the user created. | – |

For **Object lifecycle**, the scope is **Object lifecycle** with an optional class.
Without a class, the permission applies to all classes.

## Grant a permission

1. Click **New permission**.
    The dialog **Create new permission** opens.
2. Select the kind: **Category and attribute entries** or **Object lifecycle: create, archive, restore and delete**.
3. Select one or more users, roles, or groups in **User / Role / Group**.
    The next fields become active only after this selection.
4. Select the **Scope** and, if the scope requires it, the class, object, or location.
5. Check the **Tenant**, see [Tenants](#tenants).
6. Under **1. Permission**, optionally limit the permission to a **Category** and to **Attribute**s, and select the actions under **Permission**.
7. To grant further combinations in the same step, click **Add** (**Add additional permission**); each block is numbered (**2. Permission**, …).
8. Click **Save**.

![The dialog "Create new permission" with the kind "Category and attribute entries" selected, the role user selected in "User / Role / Group", and the opened list "Scope" with the entries "All Objects", "Objects in class", "Specific Object", "Objects in location", and "Own created objects". Below are the fields "Tenant", "Category", "Attribute", and "Permission", the button "Add" with "Add additional permission", and the buttons "Save" and "Cancel".](../img/admin/permissions-new-permission.png)

i-doit up confirms with _Permissions created_.
Click **Show** in the notification to filter the table to the new permissions.

Which actions are offered depends on the selection: if you limit a permission to attributes, not every action may be available, and **All permissions** is offered only if all actions are possible.

The new permission applies with the next request of the affected user; a new login is not necessary.

## Delete a permission

Click the trash icon in the row of the permission.
Confirm the question _Are your sure you want to delete the permission {permission} for {name}?_ with **Yes, delete**.

## Tenants

Objects belong to a tenant, and a user only sees objects of the tenants assigned to the user.
In addition, a permission can be limited to one tenant with the field **Tenant**:

- For **All Objects**, **Objects in class**, and **Own created objects**, **Tenant** is preset to **All tenants**.
    The permission then applies in every tenant the user is assigned to.
    Select a tenant to limit the permission to it.
- For **Specific Object** and **Objects in location**, **Tenant** is set to the tenant that is currently active and cannot be changed.
- For **Object lifecycle**, the field is not available; the permission applies in all tenants of the user.

See [Tenants](tenants.md).

## How permissions combine

Permissions add up: every permission that covers a user, directly, through a role, or through a group, contributes.
A user may do something with an object if at least one permission allows the action on a scope that includes the object.
There is no permission that denies.

On the object details page, **Permissions** in the section **Tools** shows the permissions that apply to the object, see [Object Tools](../user/basics/object-tools.md).

## Further readings

- [Rights and permissions](rights-and-permissions.md)
- [User management](user-management.md)
- [Tenants](tenants.md)
- [Object Tools, Permissions tab](../user/basics/object-tools.md)
