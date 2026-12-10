# Whitelabeling

<!-- REVIEW (`cpm358`, 2026-12-09): new in i-doit up 4.0, written from the code of `4.0.0-rc.5` (`WhitelabelBundle`, `pages/Settings/Whitelabeling`, `routes/settings/index.yaml`). Screenshot from the documentation instance (4.0.0-rc.4, 2026-12-09). -->

With whitelabeling you adapt i-doit up to your brand: the logo in the application header, the login page, and the feedback link in the user menu.
This page explains which settings exist, who may change them, and what the license has to include.

## Requirements

Whitelabeling has two requirements:

- **License:** Your license must include the metric **Whitelabeling**, see [Licenses](licenses.md#metrics-of-i-doit-up).
    Without it, the page shows _Whitelabeling is not part of your license_ instead of the settings, and changes cannot be saved.
    A configuration saved earlier stays in effect.
- **Right:** You need the right **Manage whitelabeling** in the **Administration** rights of i-doit up, see [Rights and permissions](rights-and-permissions.md).

<!-- REVIEW (open with Martin): in which products or plans the metric Whitelabeling is included. The status sheet says "Cloud: not applicable", the code makes it a licensed feature for every instance. -->

## Open the Whitelabeling page

Open **Settings** from the user menu (top right) and go to **Administration > Whitelabeling**.

![The Whitelabeling page in the settings of i-doit up with the default values. The section "Application header" shows the logo with the button "Choose image". The section "Login page" shows the logo and the background image, the switch "Show headline and subline", the fields "Headline" and "Subline" with a color field each, and two links, "Imprint" and "Terms of Service". At the bottom are the buttons "Save" and "Reset to defaults".](../img/admin/whitelabeling.png)

Empty fields and images without an upload use the i-doit up defaults.
The changes apply to all users and all tenants of the instance.

## Settings

### Application header

| Setting | Description |
|---|---|
| **Logo** | Logo at the top left of the application. |

### Login page

| Setting | Description |
|---|---|
| **Logo** | Logo on the login page. |
| **Background image** | Background of the login page. |
| **Show headline and subline** | Shows or hides the two texts on the login page. |
| **Headline** | First text on the login page. |
| **Headline color** | Color of the headline. |
| **Subline** | Second text below the headline. |
| **Subline color** | Color of the subline. |
| **Copyright company** | Company name in the copyright notice. |
| **Links** | Up to eight links with **Link text** and **URL**, for example to your imprint. Use **Add link** and **Remove link** to edit the list, or **Use default links** to go back to the i-doit up links. |

Enter a color value as six hexadecimal digits, for example `1B2A49`, or pick them with **Choose color**.

### User menu

| Setting | Description |
|---|---|
| **Show "Give feedback"** | Shows or hides the entry _Give feedback_ in the user menu. |
| **Text** | Text of the entry. |
| **Link** | Target of the entry. |

The lower part of the page holds the links of the login page, **Copyright company**, and the section **User menu**:

![The lower part of the Whitelabeling page. Under "Links" are the five default links "Imprint", "Terms of Service", "Data Processing Agreement", "Privacy Policy", and "i-doit up", each with a delete icon, followed by "Add link" and "Use default links". Below are the field "Copyright company" with the placeholder "i-doit GmbH" and the section "User menu" with the switch "Show "Give feedback"" and the fields "Text" and "Link". At the bottom are the buttons "Save" and "Reset to defaults".](../img/admin/whitelabeling-user-menu.png)

## Upload images

1. Click **Choose image** next to the setting.
2. Select a PNG, JPEG, WebP, or SVG file of at most 2 MB.

Click **Use default** to go back to the default image.

## Save or reset

- Click **Save** to apply your changes.
    i-doit up confirms with _Whitelabeling saved_.
- Click **Reset to defaults** and confirm the dialog **Reset whitelabeling** to set all logos, texts, and links back to the i-doit up defaults.

## Further readings

- [Licenses](licenses.md)
- [Rights and permissions](rights-and-permissions.md)
- [Login](../user/login.md)
- [User menu](../user/basics/user-menu.md)
