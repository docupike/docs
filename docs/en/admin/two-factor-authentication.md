# Two-factor authentication

<!--alex disable actor-actress-->

Two-factor authentication (2FA) asks users for a second factor in addition to their password when they log in.
This page describes how administrators turn on 2FA, choose the method, set the grace period, and help users who have lost their second factor.
For the steps users take themselves, see [Your profile](../user/basics/profile.md#two-factor-authentication) and [First login](../user/login.md#log-in-with-two-factor-authentication).

## How 2FA works

When 2FA is active, every user needs a second factor in addition to the password.
The second factor is one of two methods, and the method applies to the whole system:

-   **Authenticator app**: The user scans a QR code with an authenticator app on a phone or another device.
    The app shows a six-digit code that changes regularly.
-   **Email**: i-doit up sends a six-digit code to the email address of the user.
    The user needs an email address in the user account to use this method.

Each user also receives one recovery code in the format `XXXXX-XXXXX`.
The recovery code lets a user log in once without the second factor, for example after losing the phone with the authenticator app.

Users set up their second factor themselves on their profile page.
After that, i-doit up asks for a code after the password at every login.

## Required right

To configure 2FA you need the right **Manage two-factor authentication**.
To grant it, open **Settings** from the user menu (top right), go to **User management > Rights**, select **Administration** under **i-doit up**, and click **New right**.

![The dialog "Create new right" for the "Administration" rights of i-doit up. The field "User / Role / Group" is empty. Below are the option "All available Rights (Including future updates)" and the checkboxes "Manage Licenses", "Shop", "Manage Permissions", "Manage Rights", "Manage Roles", "Manage two-factor authentication", and "Manage whitelabeling".](../img/admin/two-factor-authentication/right-manage-2fa-dialog.png)

To reset the 2FA of a user you need the right **Edit users**, see [Reset 2FA for a user](#reset-2fa-for-a-user).

The page **Two-Factor Authentication** also requires the license metric **Rights management**, which every license includes unless it excludes it explicitly, see [Licenses](licenses.md#metrics-of-i-doit-up).

## Configure 2FA

Open **Settings** from the user menu and go to **Administration > Two-Factor Authentication**.
The page contains the following settings:

| Setting | Description | Default |
|---|---|---|
| **Two-factor authentication** | Turns 2FA on (**Active**) or off (**Inactive**) for all users. | **Inactive** |
| **Authentication method** | The second factor for all users: **Authenticator app** or **Email**. | **Authenticator app** |
| **Grace period (days)** | The number of days users have to set up the second factor. | 14 |

![The settings page "Two-Factor Authentication" in i-doit up, opened from the group "Administration" in the settings sidebar. "Two-factor authentication" is set to "Inactive", "Authentication method" to "Authenticator app", and "Grace period (days)" to 14.](../img/admin/two-factor-authentication/settings-page.png)

You edit each setting directly in its field.
When you confirm the change, i-doit up saves the setting and shows a confirmation.
2FA stays inactive after an upgrade to i-doit up 3.4.0 until an administrator turns it on.

### Turn 2FA on

1. Open **Settings > Administration > Two-Factor Authentication**.
2. Select the **Authentication method**.
3. Enter the number of days for the **Grace period (days)**.
4. Set **Two-factor authentication** to **Active**.

Turning 2FA on starts the grace period for all users.

### Turn 2FA off

Set **Two-factor authentication** to **Inactive**.
Users then log in with their password only.
If you turn 2FA on again later, a new grace period starts and all users have to set up their second factor again.

## Grace period

The grace period gives users time to set up their second factor.
It starts for the whole system when you turn 2FA on or change the method, not separately for each user.
Its end is the start date plus the configured number of days.

During the grace period:

-   Users who have not set up their second factor yet log in with their password.
-   After the login, they see the **Set-up 2FA** dialog with the date by which they must set up 2FA.
-   They can set up 2FA right away or click **Remind me later**.

After the grace period:

-   Users who have not set up their second factor see the **Enrollment required** screen after the login.
-   They can only continue after they have set up the second factor on this screen, or they click **Log out**.

A user counts as set up when the second factor was set up after the start of the current grace period and the recovery code was confirmed as saved.
Users who are created after the grace period has ended set up 2FA at their first login.

## Change the method

Select a different **Authentication method** while 2FA is active.
The change has the following effects:

-   The existing 2FA setups of all users are no longer valid.
-   A new grace period starts.
-   All users have to set up the new method, including users who had already set up the previous one.

Plan a method change in advance and inform your users, because everybody has to set up 2FA again.

## Reset 2FA for a user

Reset the 2FA of a user if the user has lost the second factor and the recovery code, or no longer has access to the email address.

1. Go to **Settings > User management > Users** and open the user.
2. Open **Security**.
3. In the **Two-factor authentication** section, click **Reset two-factor authentication**.
4. Confirm with **Reset two-factor authentication**.

![The page "Security" of a user in i-doit up with the masked field "Password" and the section "Two-factor authentication" with the button "Reset two-factor authentication".](../img/admin/two-factor-authentication/user-security-section.png)

The reset removes the authenticator, the email verification, and the recovery code of the user.
The user must set up 2FA again at the next login.
The section is only visible to users who are allowed to edit users.

## Recovery when a user lost the second factor

A user who no longer has the second factor has two options:

-   Log in with the recovery code: On the code prompt, the user clicks **Use a recovery code instead** and enters the recovery code.
    After the login, i-doit up shows a new recovery code that the user must save before continuing.
-   Ask an administrator: If the user has no recovery code anymore, an administrator resets the 2FA of the user, see [Reset 2FA for a user](#reset-2fa-for-a-user).

After five wrong recovery codes, i-doit up blocks further attempts with a recovery code for 15 minutes.

## Effect on API tokens

API tokens are created under **Settings > User management > Users > (user) > Apps**, see [API](../dev/api.md#authentication).
While 2FA is active, creating an API token requires a 2FA verification:

-   The user must have set up the second factor.
    Otherwise, i-doit up shows a notice and a button **Set up two-factor authentication**.
-   The user enters a current code in **Two-factor code (2fa)** when adding the app.
    With the **Email** method, **Send code** sends the code to the registered email address.

The list of apps always shows the column **2FA status**, also while 2FA is inactive:

| Status | Meaning |
|---|---|
| **Issued in a 2FA-verified session** | The token was created with a 2FA verification. |
| **Issued without 2FA verification** | The token was created while 2FA was not required. |
| **Legacy — verification status unknown** | The token was created before i-doit up recorded the 2FA status of tokens. |

![The page "Apps" of a user in i-doit up with the columns "Name" and "2FA status". The app "Flows default actor" has the status "Legacy" with "verification status unknown".](../img/admin/two-factor-authentication/apps-list-legacy-status.png)

Use the status to find tokens that were created without 2FA and replace them if your security policy requires it.

The column exists only on the **Apps** page of each user.
i-doit up has no list that shows the 2FA status of all tokens at once, and no list that shows which users have set up their second factor.
The user list in **Settings > User management > Users** has no 2FA column, also not under **More**.

<!-- REVIEW (`cpm358`, 2026-12-10): checked on the documentation instance and in the code of 4.0.0-rc.5: the only 2FA status column is `modules/UserApplications/UserApplications.js:69-74` (`twoFactorVerified`); the user list columns (`pages/Settings/UserSettings/constants/Columns.js`) and filters have none. Martin asked for a screenshot of a list with the column "2FA status": the screenshot above (from 3.4.0, app "Flows default actor") still matches 4.0. A new 4.0 screenshot with an app would need a new app token on the documentation instance (write access, not allowed in this round); the Apps page of the user admin shows the column header only ("No results found"). An overview of the 2FA enrollment per user is reported as a suggestion for development. -->

## Further readings

-   [User management](user-management.md)
-   [Rights and permissions](rights-and-permissions.md)
-   [Your profile](../user/basics/profile.md)
-   [First login](../user/login.md)
-   [API](../dev/api.md)
