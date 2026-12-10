# Your profile

The **Profile** page holds your personal display settings: time zone, language, and the formats for dates, times, and numbers.
If two-factor authentication is switched on, you also set up your second factor here.
The settings apply to your user account in every tenant and on every device.

<!-- REVIEW (`cpm358`, 2026-12-10): section "Language and region" extended for i-doit up 4.0 from the code of `4.0.0-rc.5` (`pages/Settings/Profile/components/UserProfilePage.tsx`, `modules/SettingsPage/definitions/Setting.js`, `SettingsBundle/config/default/definitions.yaml`, `DateFormatSelectDefinition.php`, `TimeFormatSelectDefinition.php`) and the documentation instance (4.0.0-rc.4, 10.12.2026; nothing saved). -->

## Open the page

Open the [user menu](user-menu.md) (avatar at the top right), choose **Settings**, and then **Profile** in the group **Settings** of the sidebar.
Every user can open the page; it needs no right.

## Language and region

The card **Language and region** shows these settings:

| Setting | Options | Default |
| --- | --- | --- |
| **Time zone** | All time zones, for example *Europe/Berlin*. Dates and times are shown in this time zone. | The time zone of the server, set with `DOCU_DEFAULT_TIMEZONE` (default *UTC*). |
| **Language** | **Browser default**, **English**, **Deutsch**. With **Browser default**, i-doit up uses the language of your browser. | The default language of the installation. |
| **Date format** | `dd.MM.yy`, `dd/MM/yyyy`, `d/M/yyyy`, `M/d/yyyy`, `dd.MM.yyyy`, `dd-MM-yyyy`, `yyyy/M/d`, `yyyy.MM.dd`, `yyyy-MM-dd`. Each option shows today's date as an example, for example *2026-12-10 - yyyy-MM-dd*. | `yyyy-MM-dd` |
| **Time format** | `HH:mm` (24 hours) or `hh:mm a` (12 hours with am/pm). | `HH:mm` |
| **Number format** | *100.000,00*, *100,000.00*, *100 000.00*, *100 000,00* (thousands separator and decimal separator). | *100.000,00* |

![The Profile page in the i-doit up settings: the settings sidebar on the left with Profile selected; on the right the card "Language and region" with Time zone UTC, Language English, Date format "2026-12-10 - yyyy-MM-dd", Time format "09:36 - HH:mm" and Number format "100.000,00".](../../img/user/basics/profile-page.png)

### Change a setting

1. Point at the setting; an **Edit** button (pencil) appears next to it.
2. Click **Edit**.
3. Select the new value in the list.
4. Click the check mark to save, or the **×** to discard the change.

![The setting "Date format" in edit mode: the opened list with the date formats, each with today's date as an example, the current value "2026-12-10 - yyyy-MM-dd" highlighted, and next to the field the buttons check mark (save) and × (discard).](../../img/user/basics/profile-edit.png)

The language can also be changed with the language selection in the [top bar](top-bar.md#language); both change the same setting.

!!! note "Edit only with the right Edit users"
    In i-doit up 4.0, the **Edit** buttons on the Profile page are shown only to users with the right **Edit users** (user management).
    Users without this right see their settings but cannot change them here.
    The language selection in the top bar works for every user.

<!-- REVIEW (`cpm358`, 2026-12-10): `Setting.js` sets `canEdit = useHasRight('docu/users/edit-users')` for all profile settings, while `onChangeLanguage` (top bar) writes the setting `locale` without this check. Reported to development as a finding; Martin to decide whether the note stays in the documentation or the behavior is changed before the release. -->

## Name, e-mail address, and password

Your name, e-mail address, and password are not part of the **Profile** page.
A user with rights for the user management changes them under **Settings > User management > Users**: name and e-mail address on the tab **Account**, the password on the tab **Security**.
See [User management](../../admin/user-management.md).

## Two-factor authentication

If your administrator has turned on [two-factor authentication](../../admin/two-factor-authentication.md) (2FA), you set up your second factor on the **Profile** page.
The page shows a card for the method your administrator has chosen.
Until the date shown in the **Set-up 2FA** dialog, you can still log in with your password only.
After that date, you must set up 2FA before you can continue.

### Set up an authenticator app

1. On the **Authenticator app** card, click **Set up now**.
2. Scan the QR code with an authenticator app.
    If you cannot scan the code, enter the setup key shown below the QR code in the app manually.
3. Enter the current six-digit code from the app and click **Verify**.
4. Save your recovery code, see [Save your recovery code](#save-your-recovery-code).

### Set up email

1. On the **Email two-factor authentication** card, click **Set up now**.
2. Click **Send verification code**.
    i-doit up sends a six-digit code to the email address of your account.
    The code expires after 10 minutes.
3. Enter the code and click **Verify email**.
4. Save your recovery code, see [Save your recovery code](#save-your-recovery-code).

If no email address is configured for your account, ask an administrator to add one.

### Save your recovery code

After the setup, i-doit up shows one recovery code in the format `XXXXX-XXXXX`.
The code is shown only once.
It lets you log in if you lose your second factor.

1. Click **Copy**, **Download**, or **Print** and keep the code in a safe place.
2. Click **I have saved the code**.

2FA counts as set up only after you have confirmed that you saved the code.
Each recovery code works once.
After you have logged in with it, i-doit up shows a new code that you must save before you can continue.

To replace your recovery code, click **Generate a new recovery code** on the **Profile** page.
The previous code is no longer valid as soon as you generate a new one.

## Sessions and logout

Use **Logout** in the user menu to end the current session immediately.

## Further readings

- [Switch between tenants](tenant-switcher.md)
- [User management](../../admin/user-management.md), admin-side management of users and roles.
- [Two-factor authentication](../../admin/two-factor-authentication.md), admin-side configuration of 2FA.
