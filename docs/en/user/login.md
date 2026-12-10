---
title: First login
description: Overview how-to login the first time
lang: en
---

# First login

This page explains how you log in to i-doit up for the first time, how you reset a forgotten password, and how the login with a second factor works.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`modules/User/containers/LoginForm.js`, `SsoLogin.js`, `providers.ts`, `pages/Login/ForgotPassword`, `pages/Login/Activation`, translations `modules.settings.forgot-password.*`, `mails.login-activation.*`, `mails.forgot-password.*`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10; screenshot of the login page without login, no login with Google or Microsoft configured). -->

## Open i-doit up

You reach your i-doit up cloud instance with this address:

~~~
https://<your_subdomain>.docupike.cloud/
~~~

Your subdomain is chosen when your organization orders i-doit up and usually matches your organization's name.
If you do not know it, ask your administrator or the [i-doit up support][helpdesk].
For a self-hosted instance, use the address your administrator gives you.

<!-- REVIEW (`cpm358`, 2026-12-10): the support address on this page is help@docupike.com, the mails of i-doit up 4.0 name help@i-doit.com and support@i-doit.com (`mails.login-activation.request.questions-text`, `mails.forgot-password.request.ignore-text`). Which address is correct is Martin's decision. -->

Open the address in your web browser to see the login page:

[![The login page of i-doit up with the language selector EN at the top right of the form, the i-doit up logo, the fields Username ("Enter username") and Password ("Enter password") with an eye icon, the link Reset Password and the button Login, and at the bottom the links Imprint, Terms of Service, Data Processing Agreement, Privacy Policy, and i-doit up. On the right the background image with "Welcome to i-doit up. The easy cloud based documentation".](../img/screenshots/login.png)](../img/screenshots/login.png)

[helpdesk]: mailto:help@docupike.com

| Element | Description |
|---|---|
| **EN** / **DE** | Language of the login page. |
| **Username** | Your user name. |
| **Password** | Your password. The eye icon shows or hides what you type. |
| **Reset Password** | Starts the password reset, see [Reset your password](#reset-your-password). |
| **Login** | Logs you in. |
| **Login with Google**, **Login with Microsoft** | Shown below the form under **Or**, only if your instance is set up for it. |

The logo, the background, the texts, and the links can be changed by an administrator, see [Whitelabeling](../admin/whitelabeling.md).

## Your first login

i-doit up has no default login data.
When an instance is set up, i-doit up creates the first user and sends an email _Welcome to i-doit up_ with the user name and a link to set the password.
This user has the admin role with all rights and permissions.

1. Open the link in the email.
2. Under **Set your password.**, enter your new password twice.
3. Log in with your user name and the new password.

Log in within 48 hours after you receive the email; unclaimed accounts are deleted after this time.
If the link has expired, i-doit up shows _This link has expired._; enter your email address to receive a new link.

Users that an administrator adds later receive their own email, see [User management](../admin/user-management.md).

## Log in with Google or Microsoft

If your instance is set up for it, the login page shows **Login with Google** or **Login with Microsoft**.
This works only if your email address is linked to a user in i-doit up.
Click the button; i-doit up shows _Redirecting to Google..._ and returns to i-doit up after the login.

## Reset your password

1. On the login page, click **Reset Password**.
2. Enter your email address under **E-mail** and confirm.
    i-doit up shows _Check your e-mails._
3. Open the link in the email _Reset your password for i-doit up cloud_.
    The link is valid for two hours.
4. Under **Set your new password.**, enter the new password in **New password** and **Repeat password**.
5. Log in with the new password.

The password must have 8 to 64 characters; use at least one number and a mix of upper- and lowercase letters.
Special characters make it stronger.
After the change, i-doit up sends you an email _Password changed for your i-doit up cloud account_.

If you enter a wrong user name or password, i-doit up shows _Your username or password is invalid. Forgot your password?_

## Log in with two-factor authentication

If your administrator has turned on [two-factor authentication](../admin/two-factor-authentication.md) (2FA) and you have set up your second factor, i-doit up asks for a code after your password.

1. Enter your username and password.
2. Enter the six-digit code:
    -   With the authenticator app method, enter the current code from your authenticator app.
    -   With the email method, enter the code from the email that i-doit up sends you.
        Click **Resend code** to receive a new code.
3. Click **Verify**.

If you do not have your second factor at hand, click **Use a recovery code instead** and enter your recovery code.
After the login, i-doit up shows a new recovery code that you must save before you can continue.
If you have no recovery code, contact your administrator, who can reset 2FA for your account.
After five wrong recovery codes, i-doit up blocks further attempts for 15 minutes and shows when you can try again.

If you have not set up 2FA yet, see [Your profile](basics/profile.md#two-factor-authentication).

## Use i-doit up on a phone

When you open i-doit up on a phone, you see the mobile UI, see [Mobile UI](mobile.md).

## Further readings

- [Your profile](basics/profile.md)
- [Two-factor authentication](../admin/two-factor-authentication.md)
- [User management](../admin/user-management.md)
- [Whitelabeling](../admin/whitelabeling.md)
