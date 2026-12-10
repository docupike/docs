# Export and import

<!-- REVIEW (`cpm358`, 2026-12-10): Not verified against i-doit up 4.0: the Flows add-on is not installed on the 4.0 documentation instance (GET /api/v2/addon lists only the DMS add-on) and its source is not part of the up 4.0.0-rc.5 code. Only the touchpoints with the core UI were checked (Add-ons menu in the top bar, widgets panel on the object page, Settings > Rights > Add-on rights) and match 4.0. Text, field names and screenshots are from the 3.3 release of the add-on; please confirm with the current add-on version. -->

You can export flows to a JSON file and import them again, for example to move flows to another i-doit up instance or to keep a backup.
This page describes both steps.

## Export flows

1. In the overview, select the flows with the check boxes.
2. Click **Export**.

i-doit up downloads the selected flows as a JSON file.

## Import flows

1. In the overview, click **Import**.
2. Select a JSON file that was exported from Flows.

Imported flows:

- are **Inactive**, so you can check them before you activate them,
- run as the **Default flow user**, because the Flow Operator of the source instance is not imported,
- appear in the [History](logs-history.md#history) as **Imported**.

A message at the bottom left shows the result.
For several flows, it shows the progress and then how many flows were imported.
**View details** lists every flow with **Open**, and flows with errors with **Retry**.

## Further readings

-   [Flows](../flows.md)
-   [Create and edit flows](create.md#flow-operator)
