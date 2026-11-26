---
title: First login
description: Overview how-to login the first time
lang: en
---

# First login

This gives you an oversight how-to login for the first time. You can access your i-doit up instance with the following URL schema:

~~~
https://<your_subdomain>.docupike.cloud/
~~~

Your subdomain is initially requested by your administrator when ordering a i-doit up instance and usually matches your organization's name. If you don't know your organization's subdomain contact your administrator or the [i-doit up support][helpdesk].

Point your Web browser to the Web UI of i-doit up to see the login screen:

[![Login screen](../img/screenshots/login.png)](../img/screenshots/login.png)

[helpdesk]: mailto:help@docupike.com

!!! info "Login with"
    Login with Google or Microsoft is available when your E-Mail address is linked to a user

!!! info "No default login"
    i-doit up has no default login data. Instead, during the installation the first individual user will be created automatically. You will receive a E-Mail with a link to create a password. This user has the admin role with all rights and permissions.

!!! info "Reset password"
    If you forgot your password or simply need to change it, you can use the `Reset Password` button on the login screen.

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
