# Licenses

The **Licenses** page shows the licenses of your instance, the purchased products, and the metrics with their current usage.
This page explains what the page shows, which buttons it offers, and how you license an on-premises installation.

A license consists of **metrics**.
A metric is either a limit, for example the number of users, or a feature that is included or not, for example the CSV import.

## Required rights

To open the **Licenses** page you need the right **Manage Licenses** in the **Administration** rights.
The administrator role holds this right from the start.
To use **Open shop** you also need the right **Shop** in the **Administration** rights.
See [Rights and permissions](rights-and-permissions.md).

## Open the Licenses page

Open **Settings** from the user menu (top right) and go to **Administration > Licenses**.

![The Licenses page in the settings of i-doit up. Next to the heading "Licenses" are the buttons "Open shop", "Refresh now", and "Push usage now". The section "Licenses" lists one license with "Active from" and "Active to" (open-ended); its name is blurred. Below are the section "Purchased products" with one product in the status "active" and the section "Metrics" with the search field "Search metrics", the columns "Metric" and "Status", and metrics such as "i-doit API calls per day" with "0/∞" and "i-doit CSV import/export" with a check mark.](../img/admin/licenses.png)

The page contains the following sections:

| Section | Content |
|---|---|
| **Licenses** | The licenses of your subscription with **License**, **Active from**, and **Active to**. A license without an end date shows _open-ended_. Without a license the section shows _No active licenses._ |
| **Purchased products** | The products of your subscription with **Product**, **Variant**, **Validity**, **Amount**, and **Status** (_active_, _upcoming_, _expired_). Only active products are shown; select **Show all** to see upcoming and expired ones as well. |
| **Metrics** | Every metric of your license with its **Status**, see [Read the metrics table](#read-the-metrics-table). Use **Search metrics** to filter the list. Metrics that do not belong to i-doit up, for example metrics of add-ons, are collected below the table under **Other metrics** (with their number); click **Show** to open the list. |
| **Reported usage** | Collapsed at first; click **Show**. The raw usage figures the license service has on record, in the columns **Current instance** and **Overall usage** (your whole subscription), with **Last reported at**. A figure the license service does not know is marked _not recognized_. Before the first report the section shows _This instance has not reported any usage yet._ |

The page offers the following buttons:

| Button | What it does |
|---|---|
| **Open shop** | Opens the shop in a new browser tab. Without the right **Shop** the button is disabled, and its tooltip shows _You need the Shop right to open the shop._ |
| **Refresh now** | Fetches the license data again. i-doit up confirms with _Request accepted_ and _The license refresh was accepted and will run shortly._ |
| **Push usage now** | Reports the current usage to the license service. i-doit up confirms with _Request accepted_ and _The usage push was accepted and will run shortly._ |

While a limit is exceeded or the license is not valid, a notice at the top of the page shows the status: **License limit exceeded** or **License invalid**.

### Read the metrics table

![The expanded section "Other metrics (43)" on the Licenses page with a search field and the columns "Metric" and "Status". Every row shows the name of a metric, for example "AI Documents Creator documents per month" with a green status icon and "0/∞", and "CMDB Explorer" and "CMDB Explorer: Dynamic view" with a green check mark. Above are the last rows of the object breakdown, for example "Suite+ scopes count".](../img/admin/licenses-metrics.png)

The **Status** column shows each metric depending on its type:

| Display | Meaning |
|---|---|
| Green or red circle icon and `used/limit` | A limit. The icon means **Within limit** (green) or **Limit exceeded** (red), hover over it to see the text. `∞` means unlimited. `–` instead of the usage means that no usage was reported (yet). |
| Green check mark or red cross | A feature that your license includes (_included_) or does not include (_not included_). |
| Expand button in front of the name | A metric that is calculated from several values. Click the button (**Show the breakdown of** and the name of the metric) to see the values: each line shows the usage, and if a value counts more than once, `usage × weight = result`. |

Exceeded metrics are always listed first.
The **Metric** column shows the name of the metric, see [Metrics of i-doit up](#metrics-of-i-doit-up).

## Metrics of i-doit up

The following table explains every metric of i-doit up.
The **Name** column shows the name exactly as the **Metric** column shows it; the names are in English in every interface language.
The **Key** column shows the key under which the section **Reported usage** lists the figure.
Features have no figure there.

| Name | Type | Key | What it means |
|---|---|---|---|
| i-doit API calls per day | Limit | `i-doit:api-calls-per-day` | The number of API calls of the current day (server time); the counter starts again at midnight. |
| i-doit API tokens count | Limit | `i-doit:api-tokens` | The number of [app tokens](app-tokens.md) of all users. |
| i-doit CSV import/export | Feature | | The CSV import. |
| i-doit custom categories count | Limit | `i-doit:categories` | The number of active custom categories. |
| i-doit custom classes count | Limit | `i-doit:classes` | The number of active classes that you created yourself. |
| i-doit custom properties count | Limit | `i-doit:properties` | The number of active attributes, without the internal attribute types for linked entries and dynamic values. |
| i-doit full feature scope | Feature | | A feature that your license includes or does not include. |
| i-doit objects count | Limit | `i-doit:objects` | The number of objects in this instance, in all tenants. Archived and deleted objects that still exist count as well. |
| i-doit reports count | Limit | `i-doit:reports` | The number of active reports. |
| i-doit required properties | Feature | | Marking attributes as required in the [Category Builder](category-builder.md). |
| i-doit rights management | Feature | | The pages **User groups**, **Roles**, **Rights**, **Permissions**, and **Two-Factor Authentication**, and assigning roles, groups, and tenants to users. |
| i-doit tenants count | Limit | `i-doit:tenants` | The number of [tenants](tenants.md). |
| i-doit users count | Limit | `i-doit:users` | The number of user accounts, including system and API users. |
| i-doit validation | Feature | | [Validation rules](attribute-validation.md) for attributes. |
| Objects | Calculated limit | | The objects of i-doit up and the counts of other products together. Click **Show the breakdown of Objects** to see the parts, for example **i-doit objects count** and Suite+ counts such as **Suite+ risks count** with their weight. |

The [mobile UI](../user/mobile.md) and editing on the [Whitelabeling](whitelabeling.md) page also depend on your license.
Their metrics appear in the table only if your license contains them.

Metrics of add-ons and of other products, for example Suite+, appear under **Other metrics**.

## License an on-premises installation

An on-premises installation of i-doit up gets its license from the license service of the i-doit shop.
After your on-premises order has been approved, you receive the license key from your sales contact at i-doit.
Treat it like a password and do not show it in screenshots.
The key starts with `sfm_`.
The on-premises license covers i-doit up itself.
Add-ons are currently not available for on-premises installations.

1. Open the file `.env` in the installation directory, the directory that contains `compose.yaml`.
2. Set the following two values.
   If a line is missing, add it.

    ```
    DOCU_IDOIT_GROUP_LICENSE_SERVER=https://i-doit.shop
    DOCU_IDOIT_GROUP_LICENSE_API_KEY=<your license key>
    ```

3. In the same directory, recreate the containers `app` and `messenger` so that they read the new values:

    ```bash
    docker compose up -d --force-recreate app messenger
    ```

4. Open the **Licenses** page.
   The section **Purchased products** lists the products of your subscription, for example the product _i-doit up_ with the variant _i-doit up SMALL_.
   If the products do not appear yet or the page still shows the previous license, click **Refresh now**.
   The page shows the new license data a moment later.

The license key is not a login for your shop account.
The shop login asks for your email address and your password.

i-doit up no longer reads the variable `DOCU_LICENSE_TOKEN`.
Use the two values above instead.

## Further readings

- [Add-on management](addons.md)
- [Installation guide](../installation/index.md)
- [Rights and permissions](rights-and-permissions.md)
- [Whitelabeling](whitelabeling.md)
- [Mobile UI](../user/mobile.md)
