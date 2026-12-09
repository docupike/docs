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

The page contains the following sections:

| Section | Content |
|---|---|
| **Licenses** | The licenses of your subscription with **Active from** and **Active to**. A license without an end date shows _open-ended_. |
| **Purchased products** | The products of your subscription with **Product**, **Variant**, **Validity**, **Amount**, and **Status** (_active_, _upcoming_, _expired_). Only active products are shown; select **Show all** to see upcoming and expired ones as well. |
| **Metrics** | Every metric of your license with its usage and its status **Within limit** or **Limit exceeded**. Features show _included_ or _not included_. Use **Search metrics** to filter the list. |
| **Reported usage** | The usage figures the license service has on record for this instance and for your whole subscription, with the time of the last report. |

Some metrics are calculated from several values, for example objects of several products.
Click the expand button on such a metric row to see how the value is made up.

The page also offers the following buttons:

- **Refresh now** fetches the license from the license service immediately.
- **Push usage now** reports the current usage immediately.
- **Open shop** opens the i-doit shop for your subscription in a new browser tab.
- **Contact sales** opens the contact page of i-doit sales.

## Metrics of i-doit up

The **Metrics** section shows each metric with the name the license service sends.
In tooltips, notifications, and banners, i-doit up uses the following names for its own metrics:

| Metric | Type |
|---|---|
| Objects | Limit |
| Users | Limit |
| Tenants | Limit |
| Custom classes | Limit |
| Custom categories | Limit |
| Custom properties | Limit |
| Reports | Limit |
| API tokens | Limit |
| API calls per day | Limit |
| Rights management | Feature |
| CSV import and export | Feature |
| Required properties | Feature |
| Validation | Feature |
| Mobile UI | Feature |
| Whitelabeling | Feature |

Metrics of add-ons appear under **Other metrics**.

<!-- REVIEW: which metrics are part of which product or plan is decided in the shop/`SFM`, not in i-doit up. Martin: add a link to the price list or the shop? -->

## When a limit is reached

i-doit up checks the license whenever you create something that a metric limits, for example a user, a tenant, a custom class, a report, or an API token.

- When a limit is reached or a feature is not included, the create button is disabled.
    Its tooltip shows _{metric} is not available_ and the current usage, next to it is a **Contact sales** link.
- If you still try to create something, i-doit up shows the notification **License limit reached**.

API tokens, add-ons, and other integrations keep working in every license state.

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
