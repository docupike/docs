# Rights and flow users

<!-- REVIEW (`cpm358`, 2026-12-10): not verifiable in round 2: the Flows add-on is not installed on the documentation instance, and its source is not available on this host. Content unchanged. -->

Two add-on rights control who can use Flows and who can choose the user a flow runs as.
Flow users are the i-doit up users whose permissions the actions of a flow use.
This page describes both.

## Add-on rights

Flows adds two add-on rights:

| Right | Effect |
| --- | --- |
| **Manage Flows** | Access to the add-on. Users without this right do not see **Flows** under **Add-ons**. |
| **Select Flow Operator** | Lets users choose a **Specific flow user** or a **Custom API key** for a flow, and open the **Flow users** page. |

To grant a right, open **Settings → User management → Rights**, choose *Add-on rights → Flows*, and click **New right**.
Granting all rights of the add-on includes both rights.

When Flows is installed, the admin role receives **Manage Flows** and **Select Flow Operator** automatically.
All other roles, groups, and users receive the rights as described here.

Users with **Manage Flows** but without **Select Flow Operator** can build flows.
Their flows keep the current Flow Operator or run as the default flow user.

The rights control access to the add-on interface.
An active flow with an object or category trigger runs whenever its trigger occurs, no matter who changed the object.
A button runs its flow only if the flow is active or in test mode, the button is shown for this object, the conditions of the flow allow the user, and the user can read the object.
Test runs require **Manage Flows**.

[![Add-on rights for Flows](../../img/screenshots/admin/flows/flows_addon_rights.png)](../../img/screenshots/admin/flows/flows_addon_rights.png)

## Flow users

A flow user is an i-doit up user a flow can run as.
The actions of the flow use the API token of this user, so a flow can never do more than this user is allowed to do.
Flows keeps a list of flow users.

### Default flow user

When the add-on is enabled, it creates the service user "Flows" and sets it as the default flow user.
Every flow runs as this user unless another Flow Operator is selected.

The add-on does not grant this user any access to objects.
The first time an administrator with the right **Select Flow Operator** opens Flows, the dialog **Set up permissions for your default flow user** appears:

- **Grant full access**: gives the default flow user access to all objects, classes, and categories.
- **Configure manually**: opens the **Flow users** page.
- **Not now**: the dialog appears again the next time.
- **Don't ask again**: the dialog does not appear again.
    Flows that need access do not work until you set it up.

Choose an option and click **Continue**.
Users who cannot manage permissions do not see the dialog.

[![Permission prompt for the default flow user](../../img/screenshots/admin/flows/flows_permission_prompt.png)](../../img/screenshots/admin/flows/flows_permission_prompt.png)

### Manage flow users

Open **Flow users** in the settings, group **Flows**.
The page needs the right **Select Flow Operator**.

- **Used by default** marks the current default flow user.
    **Set as default** makes another flow user the default.
- **New flow user** adds an existing i-doit up user.
    The add-on creates an API token for this user and stores it encrypted.
    To add users, you need the right to manage users and create API tokens.
- **Remove** takes a user off the list and revokes the token the add-on created.
    The i-doit up user is not deleted.
    You cannot remove the default flow user.
    Flows that used a removed user run as the default flow user.

Tokens are never shown.

[![Flow users](../../img/screenshots/admin/flows/flows_flow_users.png)](../../img/screenshots/admin/flows/flows_flow_users.png)

## Further readings

-   [Flows add-on](../flows.md)
-   [Rights and permissions](../rights-and-permissions.md)
-   [Create and edit flows](../../user/flows/create.md#flow-operator)
