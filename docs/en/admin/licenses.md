# Licenses

<!-- REVIEW (`cpm358`, 2026-12-09): written from the code of i-doit up `4.0.0-rc.5` (`IdoitGroupLicenseBundle`, `docs/framework/licensing.md`). No screenshots yet: the documentation instance has no license so far. Replaces "Subscription, billing, and upgrade" (`admin/subscription.md`), which describes the page removed in 4.0. -->

Starting with i-doit up 4.0, the license of an instance comes from the i-doit license service.
The **Licenses** page shows what your subscription includes, how much of it you use, and whether a limit is exceeded.
This page explains the page, the rights it needs, what happens when a limit is reached, and how to connect a self-hosted instance to the license service.

## How licensing works

i-doit up has no license file of its own.
The instance regularly fetches its license from the i-doit license service and keeps a copy:

- The license is refreshed every 5 minutes.
- The usage of the instance is reported once per hour, for example the number of objects, users, and tenants.
- If the license service cannot be reached, the instance keeps working with the stored copy for up to 72 hours.

A license consists of **metrics**.
A metric is either a limit, for example the number of users, or a feature that is included or not, for example the [mobile UI](../user/mobile.md) or [whitelabeling](whitelabeling.md).

## Required rights

| Right | What it allows |
|---|---|
| **Manage Licenses** | Open the **Licenses** page and see the **Upgrade** button in the top bar. |
| **Shop** | Use the **Open shop** button on the **Licenses** page. |

Both rights belong to the **Administration** rights of i-doit up.
The administrator role holds both rights from the start.
Users without the **Shop** right see the **Open shop** button, but it is disabled.
See [Rights and permissions](rights-and-permissions.md).

## Open the Licenses page

Open **Settings** from the user menu (top right) and go to **Administration > Licenses**.

<!-- REVIEW: screenshot of the Licenses page needs a real license service. The documentation instance runs a license mock (2026-12-09) that shows a demo license name and raw metric keys, so its screenshots are not publishable. -->

<!-- REVIEW (`cpm358`, 2026-12-10): the two screenshots below come from the documentation instance with the license mock (4.0.0-rc.4). The license name is blurred, the metrics show their raw keys, and every limit shows "–/∞" because the mock reports no usage. Take both screenshots again with a real license before publishing. -->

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
| **Open shop** | Opens the i-doit shop for your subscription in a new browser tab. You are logged in to the shop automatically. Disabled without the right **Shop**. |
| **Refresh now** | Fetches the license from the license service. i-doit up confirms with _Request accepted_; the refresh runs a few moments later. |
| **Push usage now** | Reports the current usage to the license service. It also runs a few moments later. |

While a limit is exceeded or the license is not valid, a notice appears at the top of the page, see [When a limit is reached](#when-a-limit-is-reached).
The notice has the buttons **Contact sales** and **Open shop**.
**Contact sales** opens the contact page of i-doit sales in a new browser tab; it is only shown if a sales address is configured.

### Read the metrics table

![The metrics table on the Licenses page. Every row shows the key of a metric, for example "api-calls-per-day", "objects", "users", or "white-labeling". Limits show a green status icon and "–/∞", features show a green check mark. Below the table is the collapsed section "Reported usage" with the button "Hide".](../img/admin/licenses-metrics.png)

The **Status** column shows each metric depending on its type:

| Display | Meaning |
|---|---|
| Green or red circle icon and `used/limit` | A limit. The icon means **Within limit** (green) or **Limit exceeded** (red), hover over it to see the text. `∞` means unlimited. `–` instead of the usage means that no usage was reported (yet). |
| Green check mark or red cross | A feature that your license includes (_included_) or does not include (_not included_). |
| Expand button in front of the name | A metric that is calculated from several values. Click the button to see the values: each line shows the usage, and if a value counts more than once, `usage × weight = result`. |

Exceeded metrics are always listed first.
The **Metric** column shows the name that the license service sends.
If the license service sends no name, the column shows the key of the metric, for example `api-calls-per-day`.

<!-- REVIEW (`cpm358`, 2026-12-10): the metrics table falls back to the raw key (`build-metric-rows.ts:102`, `title: metric.title || raw?.title || key`), although i-doit up has translated names for its metrics (`modules.license.metric-titles.*`, used in tooltips and banners via `licenseMetricTitle()`). Reported as a finding for development. Whether the real license service sends titles is not known; with the mock all metrics show their keys. -->

## Metrics of i-doit up

The following table explains every metric of i-doit up: the key shown in the metrics table, the name i-doit up uses in tooltips, notifications, and banners, and what is counted or unlocked.

| Key | Name | Type | What it means |
|---|---|---|---|
| `objects` | Objects | Limit | The number of objects in this instance, in all tenants. Archived and deleted objects that still exist count as well. The value is reported to the license service; creating objects is not blocked by i-doit up. |
| `object-bucket` | Objects | Calculated limit | The object allowance of your whole subscription. The license service calculates it from the objects of several products, for example several instances. Expand the row to see the parts. i-doit up does not block anything because of it. |
| `users` | Users | Limit | The number of user accounts, including system and API users. Checked when you create a user. |
| `tenants` | Tenants | Limit | The number of [tenants](tenants.md). Checked when you create a tenant. |
| `classes` | Custom classes | Limit | The number of active classes that you created yourself (classes without a system constant). Checked when you create a class. |
| `categories` | Custom categories | Limit | The number of active custom categories. Checked when you create a category. |
| `properties` | Custom properties | Limit | The number of active attributes, without the internal attribute types for linked entries and dynamic values. Checked when you create an attribute. |
| `reports` | Reports | Limit | The number of active reports. Checked when you create a report. |
| `api-tokens` | API tokens | Limit | The number of [app tokens](app-tokens.md) of all users. Checked when you add an app. |
| `api-calls-per-day` | API calls per day | Limit | The number of API calls of the current day (server time); the counter starts again at midnight. When the limit is reached, i-doit up refuses further API calls with the HTTP status 403 until the next day. |
| `rights` | Rights management | Feature | The pages **User groups**, **Roles**, **Rights**, **Permissions**, and **Two-Factor Authentication**, and assigning roles, groups, and tenants to users. Included unless your license excludes it explicitly. |
| `csv` | CSV import and export | Feature | The CSV import. |
| `required-properties` | Required properties | Feature | Marking attributes as required in the [Category Builder](category-builder.md). Included unless your license excludes it explicitly. |
| `validation` | Validation | Feature | [Validation rules](attribute-validation.md) for attributes. Included unless your license excludes it explicitly. |
| `mobile-ui` | Mobile UI | Feature | The [mobile UI](../user/mobile.md). |
| `white-labeling` | Whitelabeling | Feature | The [Whitelabeling](whitelabeling.md) page. |

Metrics of add-ons appear under **Other metrics**.

<!-- REVIEW (`cpm358`, 2026-12-10): table derived from the code of 4.0.0-rc.5: counters in `IdoitGroupLicenseBundle/Usage/UsageChecker/*.php` and `IdoitGroupLicenseBundle/README.md` ("Usage: the 13 keys"), default features `rights`, `required-properties`, `validation` (README "Enforcement"), `object-bucket` in `AnalyticsBundle/MetricType/LicensedType.php`, enforcement of `api-calls-per-day` in `ApiBundle/Listener/ApiCallsCounterEventSubscriber.php`. Whether `csv` also covers the CSV export is not visible in the code (only the import button checks `i-doit:csv`, `pages/Import/components/Trigger.js:46`). -->

<!-- REVIEW: which metrics are part of which product or plan is decided in the shop/`SFM`, not in i-doit up. Martin: add a link to the price list or the shop? -->

## When a limit is reached

i-doit up checks the license whenever you create something that a metric limits, for example a user, a tenant, a custom class, a report, or an API token.

- When a limit is reached or a feature is not included, the create button is disabled.
    Its tooltip shows _{metric} is not available_ and the current usage, next to it is a **Contact sales** link.
- If you still try to create something, i-doit up shows the notification **License limit reached**.

API tokens, add-ons, and other integrations keep working in every license state.
The only exception is the metric **API calls per day**: when its limit is reached, API calls are refused until the next day.

### Grace period

If the usage of your subscription exceeds a limit, the license service can grant a grace period.
During the grace period, all users see a banner in the top bar with the end date and the exceeded metrics, for example _License limit exceeded — grace period ends on …_.
Users with the right **Manage Licenses** get the button **Manage license** in the banner, all other users get **Contact sales**.

If the stored license is older than the 72 hours mentioned above, users with the right **Manage Licenses** see a banner with the time of the last refresh and the last error.

When the grace period has ended, i-doit up shows a full-screen notice instead of the application:

| Notice | Meaning |
|---|---|
| **License limit exceeded** | The grace period has ended and the usage still exceeds the license. |
| **License invalid** | The subscription has no active license. |
| **No license configured** | The instance has no usable license information yet. |

Administrators can open the **Licenses** page from the notice with **Manage license**.
Other users see _Please contact your administrator_.

## The Upgrade button

For a free or evaluation subscription, the top bar shows the **Upgrade** button.
It opens the **Licenses** page.
The button is shown only to users with the right **Manage Licenses**, and it is hidden while the grace period banner is shown.

## Connect a self-hosted instance

<!-- REVIEW: environment variables taken from `docker/.env.dist` of `4.0.0-rc.5`. The values for customers (shop URL, where to get the API key) are not in the code; Martin/TechOps to provide. -->

A self-hosted instance needs two settings in its `.env` file to reach the license service:

```
DOCU_IDOIT_GROUP_LICENSE_SERVER=<URL of the license service>
DOCU_IDOIT_GROUP_LICENSE_API_KEY=<API key of this instance>
```

If one of the two values is empty, the instance has no license and shows **No license configured**.

!!! warning "Update from i-doit up 3.x"
    The variables `DOCU_LICENSE_TOKEN`, `DOCU_SFM_SERVER`, and `DOCU_DEFAULT_LIMITS_*` of earlier versions are no longer read.
    Remove them and set the two variables above instead.

The following optional settings exist:

| Variable | Default | Meaning |
|---|---|---|
| `DOCU_LICENSE_REFRESH_INTERVAL` | `300` | Seconds between two license refreshes, at least `60`. |
| `DOCU_LICENSE_USAGE_INTERVAL` | `3600` | Seconds between two usage reports, at least `60`. |
| `DOCU_LICENSE_OFFLINE_TOLERANCE_SECONDS` | `259200` | How long the stored license stays valid while the license service cannot be reached (72 hours). |
| `DOCU_LICENSE_SALES_URL` | `https://i-doit.com` | Target of the **Contact sales** links. Empty hides the links. |

Two console commands run the refresh and the usage report immediately:

```bash
php bin/console docu:license:refresh
php bin/console docu:license:usage:push --dry-run
```

With `--dry-run` the usage is only collected and printed, nothing is sent.

## Further readings

- [Add-on management](addons.md)
- [Rights and permissions](rights-and-permissions.md)
- [Whitelabeling](whitelabeling.md)
- [Mobile UI](../user/mobile.md)
- [Installation guide](../installation/index.md)
