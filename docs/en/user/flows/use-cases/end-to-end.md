---
title: End-to-end example
description: A complete Flows example from creation through a test run to activation
lang: en
render_macros: false
---

# End-to-end example

<!-- REVIEW (`cpm358`, 2026-12-10): Walked through on the documentation instance with the sample flow "Stadtwerke Musterstadt – Wartungshinweis Server" (2026-12-10): steps 1 to 6 and both screenshots. Not checked: the live run in step 6, because the flow user "Flows" has no rights on objects on the instance. -->

This chapter walks through a complete flow, from creation through a test run to activation.

**Scenario:** the IT department of Stadtwerke Musterstadt announces maintenance windows for its servers.
A **Wartungshinweis setzen** button on the server SRV-RZ01-U01 writes a maintenance note into the description of the server.
The flow only acts while the server is in operation, and it asks for confirmation before it runs.

## Step 1: create the flow

1. In the overview, click **Add flow**.
2. Enter the **Name** "Stadtwerke Musterstadt – Wartungshinweis Server" and a **Description**.
3. Under **Flow groups**, type "Rechenzentrum" and choose **Create "Rechenzentrum"**.

## Step 2: configure the trigger

1. Click **Add trigger** and choose **Button**.
2. Enter the **Button name** "Wartungshinweis setzen".
3. Under **Button groups**, create the group "Wartung".
4. Under **Add button to**, choose **Only selected objects** and select SRV-RZ01-U01 in **Objects**.
5. Switch on **Show a confirmation when the button is clicked** and click **Save**.

## Step 3: configure the condition

1. Click **Add condition** and choose **Object-based**.
2. In the filter row, choose the attribute **Lifecycle stage (General)**, keep the operator **in list**, and select the value **In operation**.
3. Click **Save**.

The flow now only runs while the lifecycle stage of the object is **In operation**.

## Step 4: configure the action

1. Click **Add action** and choose **Update object**.
2. Keep **Apply action to** at **Object referred to in trigger**.
3. Click **Add attributes**, select **General** → **Description**, and click **Save**.
4. Enter the text for **Description**, for example "Wartungshinweis: Nächstes Wartungsfenster Samstag, 22:00 bis 02:00 Uhr.", and click **Save**.

The flow screen shows the chain **Trigger → Conditions → Action → End**.
Click the header of a card to see its details.

## Step 5: save and test

1. Click **Save** at the top.
    The dialog **Flow saved — what next?** opens.
2. Click **Test** and confirm **Switch flow to test mode?** with **Yes, switch to test mode**.
3. Open SRV-RZ01-U01.
    In the **Flows** widget, the button **Wartungshinweis setzen** appears below the heading **Test flows**.
4. Click the button and confirm the dialog **Confirm** with **OK**.
    A message at the bottom left shows what the flow would do: "Would update object “SRV-RZ01-U01”".
    The description of the server does not change.
5. In the flow, select the **Logs** tab.
    The run appears with the status **Success** and the trigger "Button "Wartungshinweis setzen" (test)".
    **Open log entry** (→) shows who triggered the run and on which object.

[![The Logs tab of the flow, filtered on the status Success, with the open log entry of the test run on the right](../../../img/screenshots/flows/end-to-end-logs.png)](../../../img/screenshots/flows/end-to-end-logs.png)
**Logged test run:** the run triggered by the button in test mode, with the triggering user and the trigger object.

## Step 6: activate

1. On the flow screen, click **Activate** and confirm **Activate flow?** with **Yes, activate**.
    The status changes to **Active**.
2. On SRV-RZ01-U01, the button now appears in the upper part of the **Flows** widget.
    A click, confirmed with **OK**, writes the maintenance note into the description of the server.

[![The activated flow on the Configuration tab with the expanded cards of the button trigger, the object condition, and the Update object action](../../../img/screenshots/flows/end-to-end-flow.png)](../../../img/screenshots/flows/end-to-end-flow.png)
**Activated flow:** the flow with a button trigger, an object-based condition, and an Update object action.

!!! note
    Actions that change the CMDB (create, update, or rank an object) run as the Flow Operator, by default the flow user "Flows".
    For them to take effect, this user needs rights on the objects, see [Rights and flow users](../../../admin/flows/rights.md).
    Without these rights, the run ends with the status **Error**.

## Further readings

- [Flows overview](../../flows.md)
- [Create and edit flows](../create.md)
- [Action use cases](actions.md)
