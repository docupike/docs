# Logs and history

<!-- REVIEW (`cpm358`, 2026-12-10): Checked on the documentation instance with two sample flows, their runs, and their changes (2026-12-10): lists, filters, the log entry panel, and the details of a change match. Not checked: the status Skipped, a deleted flow in a log entry, and delayed runs. -->

Flows records every run of a flow in the **Logs** and every change to a flow in the **History**.
This page describes both views.

## Logs

**Logs** in the left panel lists the runs of all flows, newest first.
Each run shows when it was triggered, the flow and its groups, the status, the action, who triggered it, the trigger, and details of what happened.

The status of a run is one of:

- **Success**: the actions ran.
- **Skipped**: a condition was not met.
- **Error**: an action returned an error.

Runs in test mode describe what would have happened, for example "Would create object …".

The filter bar offers a search field and filters for **Status**, **Action**, **Triggered at** (**All time**, **Today**, **This week**, **This month**, or **Custom range**), **Flow**, **Triggered by**, **Trigger**, and **Details**.
As long as no flow has run, the list shows "No executions yet. Flows will record their runs here.".
Filters in the logs are reset when you leave the view.

**Open log entry** (→) in a row opens the panel **Log entry** on the right.
It shows the flow with a link to open it, the **Status**, **Ran as (Flow Operator)**, and under **Trigger** the fields **Triggered at**, **Triggered by**, **Type**, **Object title**, and **Object class**.
The icon next to the flow name in the list (**Open flow**) opens the flow itself.
If a flow has been deleted, its name is marked as **Deleted**.

To see the runs of a single flow, open the flow and select the **Logs** tab.

[![Logs of all flows with three runs, two successful test runs and one error, and the open log entry of a test run on the right](../../img/screenshots/user/flows/flows_log_entry_panel.png)](../../img/screenshots/user/flows/flows_log_entry_panel.png)

## Delayed runs

When a large number of runs is triggered at once, for example by a bulk import that causes many event triggers, Flows queues the extra runs and carries them out shortly afterwards.
The runs are not lost, they appear in the logs a little later.

Button clicks are not delayed.
If a very large number of button clicks arrives within a minute, Flows shows a message and you can click again a moment later.

## History

**History** in the left panel lists all changes to flows, newest first.
It shows changes of these kinds: **Created**, **Imported**, **Edited**, **Deleted**, **Activated**, **Deactivated**, and **Switched to test mode**.
Every save creates its own entry.

Each entry shows the date and time, the kind of change, the flow, **Changed by**, the flow groups, and the Flow Operator after the change.

**Open log entry** (→) in a row opens the panel **Flow modification** with the flow, the **Action**, **Date and time**, **Changed by**, and under **Details** the change:

- for a created flow, its first configuration,
- for an edited flow, the changed fields with their values under **Before** and **After**,
- for a deleted flow, its last configuration.

The history is kept after a flow is deleted.

The filter bar offers a search field and filters for **Action** (the kind of change), **Date**, **Flow**, **Changed by**, **Flow group**, and **Flow Operator**.

To see the changes of a single flow, open the flow and select the **History** tab.

[![History with the changes of two flows and the open entry of an edited flow, which shows the condition before and after the change](../../img/screenshots/user/flows/flows_history.png)](../../img/screenshots/user/flows/flows_history.png)

## Further readings

-   [Flows](../flows.md)
-   [Create and edit flows](create.md)
