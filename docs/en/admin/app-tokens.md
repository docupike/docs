# App tokens

An app token lets a program authenticate against i-doit up without a username and password.
Clients such as scripts using the [API](../dev/api.md), UPSCAN, and the [MCP add-on](mcp.md) use an app token.
This page describes how to create, copy, rename, and delete app tokens.

## How app tokens work

An app token always belongs to one user account.
A request made with the token runs as that user, so it has exactly the [rights and permissions](rights-and-permissions.md) of that user.
Create the token on the account the client should act as.
Prefer a dedicated user with only the rights the client needs over an administrator account.

In the user interface, each token is listed as an app on the **Apps** tab of its user.
In the [API](../dev/api.md) documentation, app tokens are also called API tokens.

![The Apps tab of the user admin in i-doit up. The list contains one app named "Documentation example", and hovering over its row shows the delete icon and the edit icon to the left of the name. Above the list is the "Add app" button.](../img/admin/app-tokens-apps-tab.png)

- A user account can have several apps, each with its own token.
- An app token is a 32-character string.
- An app token has no expiry date.
    It stays valid until you delete its app.

## Required rights

App tokens are managed in **Settings > User management > Users**.
To open this page you need at least one of the rights **Add users**, **Edit users**, or **Remove users**.
To rename or delete an app you need **Add users** or **Edit users**.
See [Rights and permissions](rights-and-permissions.md).

The number of app tokens is limited by the metric **API tokens** of your license.
When the limit is reached, **Add app** is disabled, see [Licenses](licenses.md#when-a-limit-is-reached).

If [two-factor authentication](two-factor-authentication.md) is active, you have to confirm your second factor before i-doit up creates a token.

The list of apps always shows the column **2FA status**.
It tells whether a token was created in a session verified with 2FA (_Issued in a 2FA-verified session_), without 2FA verification (_Issued without 2FA verification_), or before i-doit up recorded this (_Legacy — verification status unknown_), see [Effect on API tokens](two-factor-authentication.md#effect-on-api-tokens).

![The page "Apps" of a user in i-doit up with the columns "Name" and "2FA status". The app "Flows default actor" has the status "Legacy — verification status unknown".](../img/admin/two-factor-authentication/apps-list-legacy-status.png)

<!-- REVIEW (`cpm358`): screenshot `app-tokens-apps-tab.png` was taken before 3.4.0 and probably lacks the 2FA status column; check on the 4.0 instance. -->
<!-- REVIEW (`cpm358`, 2026-12-10): checked: in 4.0.0-rc.4 the Apps page always has the column "2FA status" (`modules/UserApplications/UserApplications.js:69-74`), so `app-tokens-apps-tab.png` above is outdated. A new screenshot needs an app on the documentation instance, which would mean creating a token (not allowed in this round). Until then the 3.4.0 screenshot `apps-list-legacy-status.png`, which shows the column, is used here as well. Creating a token needs one of the rights in Users (`docu/users/*`, `AdvancedSecurityBundle/config/routes/versions.yaml:26`); renaming and deleting need Add users or Edit users. -->

## Create an app token

1. Open the user menu (avatar at the top right) and choose **Settings**.
2. Go to **User management > Users** and open the user the client should act as.
3. Switch to the **Apps** tab and click **Add app**.
4. Enter a **Name** for the app, for example the name of the client, and click **Save**.

![The "Add app" dialog in i-doit up. The required field "Name" contains "Documentation example", below it are the buttons "Save" and "Cancel".](../img/admin/app-tokens-add-app.png)

The dialog **Copy token** opens and shows the new token.

## Copy the token

Click **Copy token** to copy the token to the clipboard, then click **Close**.

![The "Copy token" dialog in i-doit up. It reads "Your token for app Documentation example was generated", followed by the token (masked in this screenshot) and a note that the token is shown only once. At the bottom are the buttons "Copy token" and "Close".](../img/admin/app-tokens-copy-token.png)

The token is shown only once.
i-doit up stores only a hash of the token, so it cannot display the token again later.
If you lose the token, delete the app and add a new one to get a new token.

## Rename an app

1. Open the **Apps** tab of the user.
2. Hover over the row of the app and click the edit icon.
3. Change the **Name** in the dialog **Edit App** and click **Save**.

Renaming an app does not change its token.

## Delete an app and revoke its token

Delete an app to revoke its token, for example when a client is no longer used or a token may have been disclosed.

1. Open the **Apps** tab of the user.
2. Hover over the row of the app and click the delete icon.
3. Confirm the dialog **Delete Application** with **Yes, delete**.

![The "Delete Application" dialog in i-doit up. It asks "Are you sure you want to delete the application Documentation example?" and offers a "Don't show again" checkbox and the buttons "Yes, delete" and "Cancel".](../img/admin/app-tokens-delete-application.png)

After that, the token can no longer be used to authenticate.
Clients that still use the token need a new one.

## What you need app tokens for

| Client | How it uses the app token |
|---|---|
| [API](../dev/api.md) | Send the token in the HTTP header `X-API-TOKEN` of each request. |
| UPSCAN | Enter the token in the UPSCAN configuration for the export to i-doit up. |
| [Model Context Protocol (MCP)](mcp.md) | Paste the token into the **How to connect** tab, which builds the connection setup for your AI client. |

## Further readings

- [User management](user-management.md), where the user accounts that own app tokens are managed.
- [Rights and permissions](rights-and-permissions.md), control what a client may do with its app token.
- [API](../dev/api.md), the i-doit up REST API.
- [Model Context Protocol (MCP)](mcp.md), connect an AI client with an app token.
