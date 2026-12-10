# Empty states

An **empty state** is what i-doit up shows instead of content when there is nothing to display: a search without results, a category without entries, a page that does not exist.
Most empty states explain why the area is empty and offer a button that gets you further.

This page lists the empty states you meet in normal use.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`components/EmptyObjectsTable`, `modules/Errors`, `pages/Network/components/MissingNetworkBanner`, `modules/ObjectDetails/containers/Multivalue/CreateNewOnboarding.js`, `modules/TenantsSelect`) and the documentation instance (4.0.0-rc.4, 10.12.2026). Removed because they do not exist in the code or the translations: "No saved searches yet", "No reports yet" and "You do not have access to this page" with their texts. The texts of the 404 page were corrected. -->

## No objects found (Finder and other object tables)

Shown in the [Finder](../finder/finder.md), in [Locations](locations.md) and in other object tables when the search or the filters return no object.

- **Heading:** *No objects found*
- **Text:** *Check your search terms or clear your search to try again.*
- **Button:** **Clear filters** resets the search and the [filters](../finder/set-filter.md) of the table.

![The Finder after a search for a term without results: the class list shows "All objects 0", the table area shows an illustration with a magnifying glass, the heading "No objects found", the text "Check your search terms or clear your search to try again." and the button "Clear filters".](../../img/user/basics/empty-no-objects.png)

## Multi-value category without entries

Shown on the [object details page](object-details.md) when a multi-value category has no entry yet, for example **DHCP scopes**, **Contracts** or **Memory**.

- **Heading:** *Define …* with the name of the category, for example *Define DHCP scopes*
- **Text:** *There are no … for this object defined yet. Let's create one.*
- **Button:** **New entry** opens the dialog for the first entry.

The [DHCP scopes](dhcp-scopes.md) page shows this empty state in its screenshot.

## Missing network definition

Shown on a Network object in the tabs and categories that need a network definition, for example **IP addresses**, as long as the **Network definition** category is empty.
See [IP address management](ipam.md#network-definition-is-a-prerequisite).

- **Heading:** *Missing network definition*
- **Text:** *Please enter network definition first to be able to create IP addresses.* (with the name of the respective category)
- **Button:** **Add** opens the network definition.

## Tables without data

Some tables show only a line of text instead of rows:

| Text | Where |
|---|---|
| *No results found* | Report Manager without reports, multi-value tables after a search. |
| *Sorry, no data available* | Tables on the Networks page, for example a network without subnetworks. |
| *No data available* | Widgets of a world without data, for example in the [License world](../license-world-and-island.md). |
| *No results found for "…". Try adjusting your search.* | Search within an object (**Search in …** on the object details page). |

## Page not found (404)

Shown when an address does not lead to a page, for example a mistyped URL or an object that no longer exists.

- **Heading:** *Sorry, we could not find your page*
- **Text:** *The page you requested is not available. Please check your URL and try again. (Code: 404)*
- **Button:** **Back to Finder**

![The 404 page: below the top bar an illustration of a detective with a magnifying glass, the heading "Sorry, we could not find your page", the text "The page you requested is not available. Please check your URL and try again. (Code: 404)" and the button "Back to Finder".](../../img/user/basics/empty-404.png)

## No permission (403)

Shown when you open a page or an object you have no right or permission for.
See [Rights and permissions](../../admin/rights-and-permissions.md).

- **Heading:** *You shall not see!*
- **Text:** *You don't have the permission to access this URL. Contact your administrator to request extended permissions. (Code: 403)*
- **Button:** **Back to Finder**

## No tenant assigned

Shown when your user account is not assigned to any tenant.
See [Switch between tenants](tenant-switcher.md#no-tenant-assigned).

- **Heading:** *No tenant assigned*
- **Text:** *Your user account is not assigned to any tenant, so you can't access any objects.*
- If you have administrative rights: *Go to the settings or contact your admin for further support.* and the link **Go to application settings**.
- Otherwise: *Contact your admin for further support.*

## Unexpected error

Shown as a red banner when part of the page fails with an unexpected error.

- **Heading:** *Seems like something went wrong*
- **Text:** *i-doit up encountered an unexpected error. Please try to reload the page*
- **Button:** **Reload page**

Some areas show their own heading and text in this banner instead of the default texts.

## Further readings

- [Finder overview](../finder/finder.md)
- [IP address management](ipam.md)
- [Report Manager](../reporting/report-manager.md)
- [Notifications](notifications.md), for short messages after an action
