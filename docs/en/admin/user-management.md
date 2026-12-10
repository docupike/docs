# User management

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of `4.0.0-rc.5` (`pages/Settings/UserSettings`, `modules/UserGroupsSettings`, `modules/UserRolesSettings`, `modules/RoleDetailsPage`, routes in `App/config/routes/settings/*.yaml` and `CqrsIntegrationBundle/config/routes/v2/command.yaml`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10). The former page named rights that do not exist (Manage Users, Manage Groups), fields that do not exist (First name, Last name, invitation email), and an Edit button. The documentation instance has only the user admin, so no screenshot shows a second user. -->

Users, user groups, and roles control who can log in to i-doit up and what they are allowed to do.
This page explains how administrators create and maintain users, user groups, and roles.
What a user may do is set with [rights and permissions](rights-and-permissions.md), which you assign to users, groups, or roles.

## Where to find user management

Open **Settings** from the user menu (top right).
The group **User management** in the settings sidebar contains five pages:

| Page | Purpose |
|---|---|
| **Users** | Create, edit, disable, and delete user accounts; assign tenants, roles, and user groups; manage passwords, 2FA, and [app tokens](app-tokens.md). |
| **User groups** | Bundle users. A group passes its roles to all its members. |
| **Roles** | Named sets of rights and permissions. |
| **Rights** | Grant rights to users, roles, or groups, see [Rights and permissions](rights-and-permissions.md). |
| **Permissions** | Grant permissions on objects, see [Permissions](permissions.md). |

## Required rights

The rights for users and user groups are in the method **Users**, the right for roles is in the method **Administration** (both in the topic **i-doit up**):

| Task | Right |
|---|---|
| Open the **Users** page | **Add users**, **Edit users**, or **Remove users** |
| Create a user | **Add users** |
| Change a user, reset the password or 2FA of a user | **Edit users** |
| Delete a user | **Remove users** |
| Open the **User groups** page | **Add user groups**, **Edit user groups**, or **Remove user groups** |
| Create, change, or delete a user group | **Add user groups**, **Edit user groups**, **Remove user groups** |
| Open the **Roles** page, create, change, or delete roles | **Manage Roles** |

The pages **User groups** and **Roles**, the button **New user**, and assigning roles, groups, and tenants to a user also need the license metric **Rights management**.
Every license includes it unless it excludes it explicitly, see [Licenses](licenses.md#metrics-of-i-doit-up).
The number of users is limited by the metric **Users** of your license.

## Users

### The user list

Go to **Settings > User management > Users**.

![The page Users in the settings of i-doit up. Above the list are the filters "Name", "User group", and "Role", and, after a click on "More", "Tenants", "Username", "E-Mail", and "Status". The list has the columns "Actions", "Name", "Username", "Email address", "Role", "User group", "Status", and "Tenants" and shows the user Admin with the role admin, the status Enabled, and the tenant Default.](../img/admin/users-list.png)

The list has the columns **Name**, **Username**, **Email address**, **Role**, **User group**, **Status**, and **Tenants**.
In the column **Actions**, the arrow icon opens the user and the trash icon deletes the user.

Use the filters above the list to find users by **Name**, **User group**, or **Role**.
Click **More** to show the filters **Tenants**, **Username**, **E-Mail**, and **Status**; **Less** hides them again.

### Create a user

1. Go to **Settings > User management > Users**.
2. Click **New user**.
    The dialog **Create new user** opens.
3. Fill in the fields, see the table below.
4. Click **Save**.

![The dialog "Create new user" with the required fields "Name", "Username", "Email address", "Password", "Repeat password", and "Status" (preset to "Enabled"), the optional fields "Roles" and "User groups", and the buttons "Save" and "Cancel".](../img/admin/users-new-user.png)

| Field | Description |
|---|---|
| **Name** | Display name of the user, required. |
| **Username** | Name for the login, required. |
| **Email address** | Required. The email address is used for the email method of [two-factor authentication](two-factor-authentication.md) and for resetting a forgotten password. |
| **Password** and **Repeat password** | The initial password, see [Password rules](#password-rules). The eye icon shows the password. |
| **Status** | **Enabled** or **Disabled**. A disabled user cannot log in. |
| **Roles** | One or more [roles](#roles). |
| **User groups** | One or more [user groups](#user-groups). |
| **Tenants** | Only shown if the instance has more than one tenant: the tenants the user may access. |

If the instance has only one tenant, i-doit up assigns the new user to this tenant automatically.
If there are several tenants and you select none, the user has no tenant and cannot access any objects; assign one on the **Tenants** page of the user.

i-doit up confirms with _User {name} created_.
The user logs in with the username and the password you set.

!!! info "No invitation email"
    i-doit up does not send an invitation email.
    Tell the new user the username and the initial password yourself.

<!-- REVIEW (`cpm358`, 2026-12-10): no hint in the code that new users have to change the initial password at their first login (`CqrsIntegrationBundle/Domain/User/Command/Create.php`). Martin: is that intended, should the page recommend a procedure? -->

### Open and edit a user

Click the arrow icon in the row of the user.
The user page has the sections **Account**, **Tenants**, **Roles**, **Groups**, **Security**, and **Apps** in the sidebar.
The arrow next to **Users** in the breadcrumb takes you back to the list.

![The page of the user admin with the section Account. The sidebar contains Account, Tenants, Roles, Groups, Security, and Apps. The section shows the fields Name, Username, Email address, Roles (admin), User groups, Status (Enabled), and Time zone (UTC). At the top right is the button Delete.](../img/admin/users-account.png)

You edit every field directly on the page: hover over the field, click the pencil icon, change the value, and confirm.
i-doit up saves the change immediately and confirms with _Changes saved._

| Section | Content |
|---|---|
| **Account** | **Name**, **Username**, **Email address**, **Roles**, **User groups**, **Status**, and **Time zone**. |
| **Tenants** | **Default tenant** and the table **Assigned tenants**, see [Tenants of a user](#tenants-of-a-user). |
| **Roles** | The table **Assigned roles** with **Role** and **Number of users**. Use **Assign** and **Unassign** to change the roles. |
| **Groups** | The table **Assigned groups** with **Group name** and **Number of users**. Use **Assign** and **Unassign** to change the groups. |
| **Security** | The **Password** of the user and the section **Two-factor authentication**, see [Set or change a password](#set-or-change-a-password) and [Reset two-factor authentication](#reset-two-factor-authentication). |
| **Apps** | The app tokens of the user with the column **2FA status**, see [App tokens](app-tokens.md). |

When you unassign a role, i-doit up asks for confirmation, because the user loses the rights and permissions of that role.

### Tenants of a user

![The section Tenants of the user admin. At the top is the field "Default tenant" with the value Default. Below is the table "Assigned tenants" with the buttons "Assign" and "Unassign" and the columns "Tenant name", "Number of objects", "Number of users", and "Set as default"; the tenant Default has 256 objects, 1 user, and "Yes" in "Set as default".](../img/admin/users-tenants.png)

- **Default tenant** is the tenant that is active after the login.
- **Assign** opens the dialog **Assign tenants**; select one or more tenants and save.
- The column **Set as default** shows which assigned tenant is the default tenant (_Yes_).
    To change it, edit the field **Default tenant** and select another assigned tenant.
- To remove tenants, select them and click **Unassign**, then confirm with **Yes, unassign**.

A user without a tenant sees _Your user account is not assigned to any tenant, so you can't access any objects._ after the login.
See [Tenants](tenants.md).

### Disable a user

Set **Status** on the **Account** page to **Disabled**.
A disabled user can no longer log in; the account, its assignments, and its app tokens are kept.
Set the status back to **Enabled** to allow the login again.

<!-- REVIEW (`cpm358`, 2026-12-10): login refusal from `App/Security/UserChecker.php` (`AccountDisabledException`). Whether app tokens of a disabled user still authenticate API calls was not checked. -->

### Delete a user

1. Click the trash icon in the row of the user, or open the user and click **Delete** at the top right.
2. Confirm the question _Are you sure you want to delete user {name}?_.

If you delete your own account, i-doit up warns _This will delete your account._ and logs you out.

<!-- REVIEW (`cpm358`, 2026-12-10): what happens to objects, history entries, and app tokens of a deleted user is not described in the UI; not checked in the code. -->

### Set or change a password

Open the user and go to **Security**.
Click the pencil icon in the field **Password**.
The dialog **Change password** opens; enter the **New Password** twice and confirm.
i-doit up confirms with _Password changed for user {username}_.

#### Password rules

A password must have at least 8 and at most 64 characters, contain at least one number, and use a mix of upper- and lowercase letters.
Special characters make the password stronger.

Users change their own password in their [profile](../user/basics/profile.md).

### Reset two-factor authentication

If a user has lost the second factor and the recovery code, you can reset the [two-factor authentication](two-factor-authentication.md) (2FA) of the user.
Open the user, go to **Security**, and click **Reset two-factor authentication** in the section **Two-factor authentication**.
Confirm the question _Reset two-factor authentication for this user?_.

The reset removes the authenticator, the email verification, and the recovery code of the user.
The user must set up 2FA again at the next login.
The section is shown only to users with the right **Edit users**.

## User groups

A user group bundles users.
The roles of a group apply to all its members, so you assign roles once for many users.

### Create a user group

1. Go to **Settings > User management > User groups**.
2. Click **New user group**.
3. Fill in the dialog **Create new user group**:
    - **Name** (required)
    - **Role**: the roles of the group
    - **Users**: the members
    - **Description**
4. Click **Save**.

![The dialog "Create new user group" with the required field "Name", the fields "Role" and "Users" as selection lists, the field "Description", and the buttons "Save" and "Cancel".](../img/admin/user-groups-new.png)

i-doit up confirms with _User group {name} created_.

### Edit a user group

The list on the **User groups** page has the columns **User group**, **Role**, **Number of users**, and **Description**, and the filters **User group** and **Role**.
Click the arrow icon in the row of a group to open the page **{group} details**, where you edit the group and assign or unassign users with **Assign** and **Unassign**.
You can also add a user to groups on the **Groups** page of the user.

To delete a group, click the trash icon in its row and confirm with **Yes, delete**.
The members lose the roles of the group, their accounts are kept.

## Roles

A role is a named set of rights and permissions.
You do not add rights to a role on the role itself: you select the role as **User / Role / Group** when you grant a right on the **Rights** page or a permission on the **Permissions** page.

![The page Roles with the filter "Role" and the list of the two roles admin (1 user) and user (0 users) in the columns "Role", "Description", and "Number of users".](../img/admin/roles-list.png)

A new instance has two roles:

| Role | Rights and permissions |
|---|---|
| **admin** | **All rights** in every rights method, the permission **All permissions** on **All Objects**, and **Create, Archive / Delete / Restore** in **Object lifecycle**. |
| **user** | The permission **Read** on **All Objects**, no rights. |

<!-- REVIEW (`cpm358`, 2026-12-10): role contents read on the documentation instance (Rights page, method Administration and Users: admin = "All rights"; Permissions page: admin and user rows). Not checked whether the two roles are protected against deletion; the code has no visible protection. -->

### Create a role

1. Go to **Settings > User management > Roles**.
2. Click **New role**.
3. Enter a **Name** (required) and a **Description**, and select the **Users** who get the role.
4. Click **Save**.
5. Grant rights to the role on the **Rights** page and permissions on the **Permissions** page.

![The dialog "Create new role" with the required field "Name", the fields "Description" and "Users", and the buttons "Save" and "Cancel".](../img/admin/roles-new.png)

### Edit a role

Click the arrow icon in the row of the role.
The page **Edit role {name}** shows **Name**, **Description**, and the table **Assigned users**.
Use **Assign** to give the role to more users and **Unassign** to take it away.

![The page "Edit role admin" with the fields Name (admin) and Description and the table "Assigned users" with the buttons "Assign" and "Unassign" and the user Admin.](../img/admin/roles-details.png)

### Delete a role

Click the trash icon in the row of the role and confirm the dialog **Delete Role**.
Users and groups that had the role lose its rights and permissions immediately.

## How users get their rights

A user gets rights and permissions from three sources:

- assigned **directly** to the user,
- from the user's **roles**,
- from the roles of the user's **user groups**.

All sources are added up; there is no rule that denies something.
**Example:** User *Jane* is in the group *Network engineers*, which has the role *admin*.
Jane gets all rights of the role *admin* through the group.

## Further readings

- [Rights and permissions](rights-and-permissions.md)
- [Permissions](permissions.md)
- [Tenants](tenants.md)
- [Two-factor authentication](two-factor-authentication.md)
- [App tokens](app-tokens.md)
