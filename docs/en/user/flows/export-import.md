# Export and import

<!-- REVIEW (`cpm358`, 2026-12-10): Checked on the documentation instance with the Flows add-on (2026-12-10, no flows exist there): the buttons Export and Import exist in the overview. Not verifiable without a flow: the export file, the import, and the result message. -->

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
