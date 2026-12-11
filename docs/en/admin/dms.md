# DMS add-on

The DMS add-on connects i-doit up to DMS, the document management system of i-doit GmbH.
This page describes what the add-on needs, which rights it uses, how sign-in and roles work, and what to do when something does not work.
How users work with documents is described in [Documents (DMS)](../user/dms.md).

## How the add-on works

The add-on runs as a separate service next to i-doit up and DMS.

-   It adds the menu item **DMS** under **Add-ons**, the widget **Documents** on objects of all classes, and the Island **Documents**.
-   It embeds DMS in these places.
-   It signs i-doit up users in to DMS automatically, see [Sign-in and roles](#sign-in-and-roles).

The add-on has no settings page in i-doit up.

## Requirements

i-doit up 4.0 works with version 2.0 of the DMS add-on.
When the add-on is active, **DMS** appears under **Add-ons**.

### Requirements for users

-   DMS creates the DMS account of a user with the e-mail address of the i-doit up user account.
    In i-doit up, **Email address** is a required field for every user.
    If you clear it, i-doit up shows **The field is required** and keeps the previous address.
-   Every user who works with DMS needs the right **Access DMS**, see [Right Access DMS](#right-access-dms).
-   To open the Island **Documents**, users also need the right **Access all Islands**, see [Rights for Worlds and Islands](rights-and-permissions.md#rights-for-worlds-and-islands).
    Without this right, the group **Islands** does not appear on objects.
    The widget **Documents** and the menu item **DMS** do not depend on this right.
-   You grant the right under **Settings > User management > Rights > Worlds and islands > Islands** with **Create new right**.

![The "Create new right" dialog for the "Islands" rights with the options "All available Rights (Including future updates)" and "Access all Islands".](../img/admin/dms/up-rights-islands-new-right-dialog.png)

## Right Access DMS

The add-on brings one right of its own: **Access DMS**.
You find it under **Settings > User management > Rights** in the section **Add-on rights**, in the entry **DMS Add-on**.
The table lists who has the right, with the columns **User / Role / Group**, **Right**, and **Actions**.

To grant the right:

1.  Click **New right**.
2.  In the dialog **Create new right**, select a user, role, or group under **User / Role / Group**.
3.  Under **Rights**, select **Access DMS**.
4.  Click **Save**.

![The "Create new right" dialog of the "DMS Add-on" with the field "User / Role / Group" and the options "All available Rights (Including future updates)" and "Access DMS".](../img/admin/dms/up-rights-dms-new-right-dialog.png)

-   Users without this right do not see the menu item **DMS**, the widget **Documents**, or the Island **Documents**.
-   The administrator role does not get the right **Access DMS** automatically.
    After installing the add-on, grant it to the administrator role first.
-   Grant the right to all other users, groups, or roles that work with documents, see [Rights and permissions](rights-and-permissions.md).

## Sign-in and roles

When a user opens DMS in i-doit up, the add-on signs the user in to DMS with the i-doit up account.
The first time, DMS creates a DMS account with the name and e-mail address of the user.

-   The rights and permissions of i-doit up are not transferred to DMS.
    Access to documents is managed in DMS.
-   Every i-doit up user receives the DMS role **user**, also i-doit up administrators.
    The administration pages of DMS are not available through i-doit up.
-   The language of a new DMS account is the default language that a DMS administrator sets in DMS.
    Each user can change it in DMS under **Settings**.
-   The button **Manage in DMS** opens the full DMS in a new browser tab.
    The add-on creates the sign-in link when the user clicks the button.
    The link is valid for about 2 minutes.

## Troubleshooting

| Problem | Cause and solution |
| --- | --- |
| The sign-in to DMS fails with **Email ... is already used by a local account; SSO cannot take it over.** The embedded DMS can also show **This embedded session has expired.** | DMS already has a local account with the e-mail address of the user. The add-on does not take over local DMS accounts. Ask a DMS administrator to resolve the conflict, or use another e-mail address in i-doit up. |
| The embedded DMS shows **This embedded session has expired. Please reopen this panel from the host application.** | The session of the embedded view has ended. Click **Try again**, or open the page again in i-doit up. |
| The full DMS does not open after a click on **Manage in DMS**. | The sign-in link is valid for about 2 minutes and is created with each click. Click the button again. If the browser blocks pop-ups, allow them for i-doit up. |
| A click on **Manage in DMS** opens the DMS sign-in page instead of the full DMS. | i-doit up and DMS are reached over HTTP. DMS sets its session cookies for secure connections only, so the browser discards them over HTTP. Run i-doit up and DMS over HTTPS. |
| The widget **Documents** shows **Documents could not be loaded.** | The add-on could not read the documents from DMS. Reload the page. If the problem persists, contact support at [help@i-doit.com](mailto:help@i-doit.com). |
| A document in the widget shows **No access**. | The user has no access to the document in DMS. The owner of the document can grant access in DMS. |
| An administrator cannot open the administration of DMS. | i-doit up users always receive the DMS role **user**. Administration through i-doit up is not available. |
| The menu item **DMS**, the widget **Documents**, and the Island **Documents** are missing. A direct link to a DMS page shows an error page with the code 403. | The user lacks the right **Access DMS**, see [Right Access DMS](#right-access-dms). |
| Island **Documents** is missing on objects, but the widget **Documents** is shown. | The user lacks the right **Access all Islands**. |

## Further readings

-   [Documents (DMS)](../user/dms.md)
-   [Add-ons](addons.md)
-   [Rights and permissions](rights-and-permissions.md)
-   [User management](user-management.md)
