# Zammad integration

<!-- REVIEW (`cpm358`, 2026-12-10): written from the add-on repository `i-doit-up-zammad` at tag `v1.0.0-rc.1` (commit `3ba09f2`, manifest reports `1.0.0`), its user guide, and a read-only look at the QA instance (i-doit up 4.0.0-rc.3, 2026-12-09). Fact sheet with sources: `fakten-up/zammad.md`. -->

The add-on **Zammad Interface** connects i-doit up with the Zammad help desk.
With it, you create Zammad tickets directly from an object, see on every object which tickets concern it, and see in Zammad which objects a ticket concerns.
This page explains the setup for administrators and the daily work with tickets.

## Requirements

- **Zammad with the i-doit up integration:** The add-on needs a Zammad that includes the i-doit up integration.
    A standard Zammad does not include it.
- **Add-on enabled:** The add-on **Zammad Interface** is listed as _Enabled_ on the [Add-on management](addons.md) page.
- **Right:** To set up the connection, you need the right **Manage Zammad settings**, see [Rights for the add-on](#rights-for-the-add-on).
- **Zammad administrator:** Someone with administrator access to Zammad creates the API token.
- **Same e-mail address:** A person needs the same e-mail address in i-doit up and in Zammad.
    The add-on matches users by e-mail address, both for tickets created on their behalf and for single sign-on.

<!-- REVIEW (`cpm358`, 2026-12-10): open: which Zammad variants are supported and under which public name the i-doit up integration of Zammad is offered. The add-on README names the Zammad fork `docupike/zammad`; whether that name is public is not known, so the page does not mention it. -->

## What the add-on sets up in i-doit up

When the add-on is installed, it creates the following in i-doit up:

- the user group **Zammad users**, which receives the users that the add-on creates for Zammad users,
- the user **Zammad integration** with the administrator role and an API token for it.

About ten seconds after the installation, the add-on assigns its rights to the administrator role.

!!! note
    Do not delete the user **Zammad integration**.
    The add-on needs it to look up objects and users for Zammad.

## Rights for the add-on

The add-on brings two rights.
You find them on the **Rights** page in the group **Add-on rights**, see [Rights and permissions](rights-and-permissions.md).

| Right | Allows |
|---|---|
| **Create Zammad tickets** | Seeing the **Zammad** widget on objects, creating tickets, opening the ticket overview under **Add-ons > Zammad**, and opening tickets in Zammad. |
| **Manage Zammad settings** | Opening and changing the settings of the add-on. |

Users without **Create Zammad tickets** do not see the **Zammad** widget.
The add-on respects the object permissions of i-doit up: users only see and link objects they may read.

## Create an API token in Zammad

The add-on talks to Zammad with an API token.
Create the token for a dedicated Zammad account with the **Admin** role, so the connection does not depend on a person's account.

1. Sign in to Zammad as an administrator.
2. Open **Admin > System > API** and switch on **Token Access (HTTP Token Authentication)** on the **Token access** tab.
3. Sign in with the account the add-on should use and open **Profile > Token Access**.
4. Click **Create** and enter a **Name**, for example `i-doit up add-on`.
    Leave **Expires** empty, because an expired token ends the connection.
5. Select these four permissions:
    - **Users** (`admin.user`): finds the Zammad user for an i-doit up user and creates missing users.
    - **Agent tickets** (`ticket.agent`): creates tickets and lists the tickets of an object.
    - **Objects** (`admin.object`): only needed if tickets are linked through a Zammad ticket field instead of the i-doit up integration.
    - **Integrations** (`admin.integration`): connects and switches on the i-doit up integration of Zammad.
6. Click **Create** and copy the token.
    Zammad shows it only once.

<!-- REVIEW (`cpm358`, 2026-12-09): the Zammad labels come from the user guide of the add-on (`docs/user/USER_GUIDE.en.md`, `v1.0.0-rc.1`) and its screenshot of the token dialog; the Zammad UI was not re-checked for this page. -->

## Connect Zammad in i-doit up

Open **Settings** from the user menu (top right) and go to **Zammad > Settings**.
The page **Zammad Connection Settings** has two tabs, **Connection** and **Ticket behaviour**.

To change a field, click the pencil icon next to it, enter the value, and confirm with the check mark.

![The page "Zammad Connection Settings" in the settings of i-doit up before the first setup. The tab "Connection" is open. The section "Connection details" shows the fields "Zammad URL" and "API Token", both marked as required, and the button "Test connection" with the hint "Save the Zammad URL and API token first". The section "Extra" shows the fields "Default Group" with the value "Users" and "Zammad ticket creator email".](../img/admin/zammad-settings-connection.png)

### Connection tab

| Field | Description |
|---|---|
| **Zammad URL** | Address of your Zammad including `https://` and without a slash at the end, for example `https://helpdesk.example.com`. Required. |
| **API Token** | The token from Zammad. Required. After saving, the field only shows _(already configured — enter new value to replace)_. |
| **Default Group** | Zammad group that new tickets are assigned to. The list fills as soon as URL and token are saved. Default: `Users`. |
| **Zammad ticket creator email** | Optional. E-mail address of an existing Zammad user. If set, every ticket is created with this person as customer. If empty, the i-doit up user who creates the ticket is the customer. |

As soon as **Zammad URL** and **API Token** are saved, the add-on connects the i-doit up integration of Zammad with itself and switches it on.
i-doit up confirms with _Zammad connected_.
If this fails, i-doit up shows _Zammad could not be connected_.

### Test the connection

Click **Test connection** below the API token.
The test checks the saved URL and token and shows one line per check:

| Check | Passed when |
|---|---|
| **Zammad URL** | Zammad answers at this address. |
| **API token** | Zammad accepts the token. The line names the account the token belongs to. |
| **Permission "Users"** and **Permission "Agent tickets"** | The token has these permissions. |
| **i-doit up integration in Zammad** | The integration is available, and the token may set it up. |
| **Connection from Zammad to this add-on** | The integration is switched on and connected to this add-on. |
| **Permission "Objects"** | The token has this permission. If not, the line reads _Not granted. Only needed to link tickets through a ticket field._ |

Each problem comes with a hint what to do, for example:

| Message | What to do |
|---|---|
| _Zammad cannot be reached at this address. Check the URL and that Zammad is running._ | Correct the **Zammad URL** or start Zammad. |
| _Zammad forwards to another address. Enter … as the Zammad URL._ | Enter the address named in the message. |
| _Something answers at this address, but it is not Zammad. Check the URL._ | Correct the **Zammad URL**. |
| _The secure connection failed because Zammad's certificate is not trusted._ | Give Zammad a trusted certificate. |
| _Zammad does not accept the token. …_ | The token is mistyped, deleted, or expired, or token access is switched off in Zammad (**Admin > System > API**). |
| _This Zammad does not include the i-doit up integration. …_ | Contact whoever runs your Zammad. |
| _Not connected to this add-on yet. Save the API token again to connect it._ | Save the **API Token** again. |

Permissions belong to the token: if one is missing, create a new token in Zammad and enter it in **API Token**.

### Ticket behaviour tab

**Object Class Filter** limits the integration to the selected object classes.
The **Zammad** widget then appears only on objects of these classes.
Without a selection, the field shows _All classes (no filter)_ and all classes are included.

<!-- REVIEW (`cpm358`, 2026-12-10): open: besides the default linking through the i-doit up integration of Zammad (`native`), the add-on knows the link modes `tag`, `field`, and `both`, which can only be set through the settings API (README). In `field`/`both` this tab also shows **Register / update i-doit up search field**. Decide whether these modes are documented. -->

## Work with tickets

### Create a ticket from an object

1. Open the object.
    The **Zammad** widget is in the **Widgets** pane on the right.
2. Click **Create ticket**.
    If the object has no tickets yet, the widget shows _No tickets yet_ with this button.
3. Enter a **Title** and, optionally, a **Description** (up to 2000 characters).
4. Check **Affected object(s)**.
    The current object is already selected.
    Type part of an object name to add more objects, remove an object with **×** on its tag, or click **Open object browser** next to the field.
5. Click **Create ticket**.

![The dialog "Create ticket" over a server object. It has the field "Title" (required), the field "Description" with a counter "0 / 2000", and the field "Affected object(s)" with the current object as a tag and the object browser button next to it. At the bottom are the buttons "Create ticket" and "Cancel".](../img/admin/zammad-create-ticket.png)

i-doit up confirms the ticket with its number.
The ticket is created on your behalf.
If you have no Zammad account yet, the add-on creates one with your e-mail address in the default group.

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: in rc.1 the add-on creates the missing account as a Zammad agent with full access to the default group (product question F19 of the QA report: agent seats, visibility of all tickets of the group). Describe the account type once decided. -->

### Tickets of an object

The **Zammad** widget lists the tickets of the object with number, title, and state.
New tickets can take a few seconds to appear.
The search field filters the list by title, and the line below the list shows the number of tickets, for example _3 tickets_ or, while searching, _1 of 3 tickets_.
The button next to a ticket opens it in Zammad, and you are signed in to Zammad automatically.

![The Widgets pane of a server object with the Zammad widget. The widget shows a search field, the button "Create ticket", one ticket "#46002" with the state "new" and an open-in-new-tab button, and the line "1 ticket". At the bottom left is the notification "Ticket created: Zammad ticket #46002 has been created successfully."](../img/admin/zammad-widget.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Bild mit neutralen Testdaten neu aufnehmen: the screenshot comes from the QA instance and shows a QA ticket title. The Zammad add-on is not installed on the documentation instance. -->

### All tickets at a glance

Open **Add-ons > Zammad** in the top bar.
The page **Zammad tickets** lists all tickets that are linked to i-doit up objects, with the columns **ID**, **Title**, **Affected objects**, **Status**, and **Updated**.

- **Search tickets** finds tickets by title, ticket number, or the name of an affected object.
- The status filter limits the list to one or more states.
    Without a selection it shows _All statuses_.
- **Copy ID** next to the ticket number copies it.
- With several affected objects, the column shows the first object and _(+N more)_.
    Click it to see all objects.
    An object that no longer exists in i-doit up is shown as _Deleted object_.
- **Create ticket** creates a ticket for objects of your choice.
- If nothing matches the search or the filter, the page shows _No tickets found_; **Clear search and filters** shows all tickets again.

![The page "Zammad tickets" with the button "Create ticket", the status filter "All statuses", and the field "Search tickets". The table has the columns "ID", "Title", "Affected objects", "Status", and "Updated" and shows one ticket. Below the table are the ticket count and the page navigation.](../img/admin/zammad-ticket-overview.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Bild mit neutralen Testdaten neu aufnehmen: the screenshot comes from the QA instance and shows a QA ticket title. The Zammad add-on is not installed on the documentation instance. -->

### In Zammad

- The **i-doit up** sidebar of a ticket shows its objects.
    Agents search, link, and unlink objects there, and a click on an object opens it in i-doit up without signing in again.
    The search respects the rights and object permissions of the agent's i-doit up account.
- On the i-doit up login page, **Login with Zammad** signs you in to i-doit up with your Zammad session.

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: which Zammad users may use "Login with Zammad" and whether i-doit up accounts are created for them automatically (QA finding F13 recommends agents only or an allow list). Describe the rule once decided. -->

## Troubleshooting

| Problem | Solution |
|---|---|
| You do not know why something does not work. | Start with **Test connection** on the **Connection** tab. |
| _Zammad could not be connected_ after saving URL or token | The token lacks **Integrations** (`admin.integration`), or the Zammad has no i-doit up integration. |
| **Default Group** shows no groups. | URL or token is wrong or not saved yet. |
| Widget: _Zammad is not connected yet, so there are no tickets to show here._ | Zammad URL or API token is missing. Set up the connection. |
| Widget: _Zammad is taking longer than usual to respond …_ or _The tickets from Zammad cannot be loaded right now._ | Zammad did not answer in time or is not reachable. Try again later and check that the token is still valid. |
| Widget: _The Zammad add-on cannot be reached right now._ | The add-on itself is not reachable from i-doit up. Contact the operator of your instance. |
| The token stopped working. | It was deleted or has expired in Zammad. Create a new token and enter it in **API Token**. |

## Further readings

- [Add-on management](addons.md)
- [Rights and permissions](rights-and-permissions.md)
- [Object details page](../user/basics/object-details.md)
- [Login](../user/login.md)
- [Zammad documentation](https://docs.zammad.org/)
