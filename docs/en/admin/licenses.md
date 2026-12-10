# Licenses

The **Licenses** page shows the licenses of your instance, the purchased products, and the metrics with their current usage.
This page explains what the page shows and which buttons it offers.

A license consists of **metrics**.
A metric is either a limit, for example the number of users, or a feature that is included or not, for example the [mobile UI](../user/mobile.md) or [whitelabeling](whitelabeling.md).

## Required rights

To open the **Licenses** page you need the right **Manage Licenses** in the **Administration** rights.
The administrator role holds this right from the start.
See [Rights and permissions](rights-and-permissions.md).

## Open the Licenses page

Open **Settings** from the user menu (top right) and go to **Administration > Licenses**.

<!-- REVIEW (`cpm358`, 2026-12-10): the two screenshots below come from the documentation instance with a mock license (4.0.0-rc.4). The license name is blurred, and every limit shows "–/∞" because the mock reports no usage. Take both screenshots again with a real license before publishing. -->

![The Licenses page in the settings of i-doit up. Next to the heading "Licenses" are the buttons "Open shop", "Refresh now", and "Push usage now". The section "Licenses" lists one license with "Active from" and "Active to" (open-ended); its name is blurred. Below are the section "Purchased products" with the text "No products purchased under this subscription yet." and the section "Metrics" with a search field and the columns "Metric" and "Status".](../img/admin/licenses.png)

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
| **Refresh now** | Fetches the license data again. i-doit up confirms with _Request accepted_; the refresh runs a few moments later. |
| **Push usage now** | Reports the current usage. It also runs a few moments later. |

While a limit is exceeded or the license is not valid, a notice at the top of the page shows the status: **License limit exceeded** or **License invalid**.

### Read the metrics table

![The metrics table on the Licenses page. Every row shows the key of a metric, for example "api-calls-per-day", "objects", "users", or "white-labeling". Limits show a green status icon and "–/∞", features show a green check mark. Below the table is the collapsed section "Reported usage" with the button "Hide".](../img/admin/licenses-metrics.png)

The **Status** column shows each metric depending on its type:

| Display | Meaning |
|---|---|
| Green or red circle icon and `used/limit` | A limit. The icon means **Within limit** (green) or **Limit exceeded** (red), hover over it to see the text. `∞` means unlimited. `–` instead of the usage means that no usage was reported (yet). |
| Green check mark or red cross | A feature that your license includes (_included_) or does not include (_not included_). |
| Expand button in front of the name | A metric that is calculated from several values. Click the button to see the values: each line shows the usage, and if a value counts more than once, `usage × weight = result`. |

Exceeded metrics are always listed first.
The **Metric** column shows the name of the metric, see [Metrics of i-doit up](#metrics-of-i-doit-up).

## Metrics of i-doit up

The following table explains every metric of i-doit up: its key, the name i-doit up shows for it, and what is counted or covered.

| Key | Name | Type | What it means |
|---|---|---|---|
| `objects` | Objects | Limit | The number of objects in this instance, in all tenants. Archived and deleted objects that still exist count as well. |
| `object-bucket` | Objects | Calculated limit | The objects of several products together, for example of several instances. Expand the row to see the parts. |
| `users` | Users | Limit | The number of user accounts, including system and API users. |
| `tenants` | Tenants | Limit | The number of [tenants](tenants.md). |
| `classes` | Custom classes | Limit | The number of active classes that you created yourself. |
| `categories` | Custom categories | Limit | The number of active custom categories. |
| `properties` | Custom properties | Limit | The number of active attributes, without the internal attribute types for linked entries and dynamic values. |
| `reports` | Reports | Limit | The number of active reports. |
| `api-tokens` | API tokens | Limit | The number of [app tokens](app-tokens.md) of all users. |
| `api-calls-per-day` | API calls per day | Limit | The number of API calls of the current day (server time); the counter starts again at midnight. |
| `rights` | Rights management | Feature | The pages **User groups**, **Roles**, **Rights**, **Permissions**, and **Two-Factor Authentication**, and assigning roles, groups, and tenants to users. |
| `csv` | CSV import and export | Feature | The CSV import. |
| `required-properties` | Required properties | Feature | Marking attributes as required in the [Category Builder](category-builder.md). |
| `validation` | Validation | Feature | [Validation rules](attribute-validation.md) for attributes. |
| `mobile-ui` | Mobile UI | Feature | The [mobile UI](../user/mobile.md). |
| `white-labeling` | Whitelabeling | Feature | The [Whitelabeling](whitelabeling.md) page. |

Metrics of add-ons appear under **Other metrics**.

<!-- REVIEW (`cpm358`, 2026-12-10): table derived from the code of 4.0.0-rc.5 (`IdoitGroupLicenseBundle/Usage/UsageChecker/*.php`, `IdoitGroupLicenseBundle/README.md`, `AnalyticsBundle/MetricType/LicensedType.php`). Whether `csv` also covers the CSV export is not visible in the code (only the import button checks `i-doit:csv`, `pages/Import/components/Trigger.js:46`). -->

## Further readings

- [Add-on management](addons.md)
- [Rights and permissions](rights-and-permissions.md)
- [Whitelabeling](whitelabeling.md)
- [Mobile UI](../user/mobile.md)
