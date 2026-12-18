# Sync JDisc devices

<!--alex disable failed-->

A sync brings the devices JDisc has discovered into i-doit up as objects.
This page describes how to start a sync, what the estimate tells you, how to follow and control a running sync, how to schedule syncs, and how to read the sync logs.
The profiles a sync uses are described in [Sync and matching profiles](profiles.md).

## Start a sync

A sync uses a sync profile to decide which devices are synced and into which class, and a matching profile to recognize devices that already exist in i-doit up.
Because the sync reads every object of i-doit up, the person who starts it needs the i-doit up right to read all objects.
Without it, **Start sync** is unavailable and says why.

1.  Open the bridge from the bridge list and click **Start sync**.
2.  Choose the **Sync profile** and the **Matching profile**.
    The profiles you chose last are preselected, otherwise the preset profiles.
3.  Check the estimate below the profiles, see [Check the estimate](#check-the-estimate).
4.  Click **Start sync**.
    The sync log of the run opens on its **Overview** and shows the progress.
    You can leave the page, the sync goes on.

Starting a sync needs the right **Start JDisc syncs**.

## Browse JDisc and sync a selection

Open **Device list** in the sidebar of the bridge page, or **Show device list** in the bridge list, to browse all devices JDisc has discovered.
The list shows the name, device type, domain, operating system, the support status of the operating system (**OS support**), IP address, serial number, the object in i-doit up (**i-doit up object**), and when JDisc last saw the device.
If your i-doit up user may not read every object, a notice above the list says so, and the sync actions are unavailable.

-   **Filter** searches the name, type, operating system, manufacturer, model, serial number, IP address, object title, and JDisc ID.
-   **Domains** shows only the chosen domains, and **Sync status** shows only devices that are **Not synced** or **Synced**.
-   **OS support** shows only devices whose operating system has one of the chosen support states.
-   Point at a name and click the tab icon to open the device in the JDisc web client.
    You need to be logged in to JDisc.
-   Point at an object and click the tab icon to open the object in i-doit up.
-   **Reload data** reads the list from JDisc again.
    The add-on keeps the list for a minute.

![The "Device list" of a bridge with the filters "Filter", "Domains", "OS support", and "Sync status", the button "Reload data", and the devices with checkbox, play icon, name, device type, domain, operating system, IP address, and the time JDisc last saw them.](../../img/admin/jdisc/jdisc-device-list.png)

With the right **Start JDisc syncs**, select devices with the checkboxes in the first column.
The selection is kept while you page, sort, or filter.
**Sync selection** opens the same dialog as **Start sync**, without the estimate.
The selection is synced exactly like a full sync, with the same mappings, matching, and safeguards.
Devices the chosen sync profile does not cover are left out and counted in the log.
The play icon at the start of a row syncs this one device.
Users and the contacts of the primary users are synced only by a sync of all devices, not by a sync of a selection.

## Check the estimate

When you choose a sync profile, the dialog shows the estimate under **Expected result**:

-   The approximate figures **New objects** and **Existing objects updated**.
    The dialog can also show **Objects after the sync** against the object limit of your i-doit up.
-   One line per kind of object, each with new and updated objects: **Devices**, and **Applications**, **Persons**, **Operating systems**, **Networks**, and **VLANs** when the sync profile syncs them.
-   **Not counted** names the kinds of objects the figures leave out: databases, clusters, and Kubernetes objects.
    The sync creates these objects as well, so it adds more objects than the figures show.

The first numbers appear within a few seconds.
Then the dialog matches every device with the chosen matching profile, every application by title, and every person by e-mail and title, exactly as the sync would, and updates the figures.
Until the matching is done, the dialog says so, and the figures count the devices without matching, so existing objects can appear as new objects.
With software, this takes minutes, but you can already start the sync.

![The dialog "Start sync" with the preset sync and matching profiles and the expected result with the new and updated objects, and one line each for devices, applications, persons, operating systems, networks, and VLANs.](../../img/admin/jdisc/jdisc-start-sync.png)

The estimate can show these warnings:

-   **Close to your object limit** appears from 80% of your object limit.
-   **Object limit exceeded** appears when the sync would exceed the limit.
-   **i-doit up may run out of memory** appears when devices with many installed applications failed on an earlier sync.
    Ask the i-doit up administrator to raise the PHP `memory_limit`, for example to 512M, or leave out applications with the software filter.
-   **Mappings left out** names device types of the sync profile that your JDisc does not know.

Every application becomes an object and counts against your object limit, so a software sync can use it up quickly.
For a smaller first sync, select a few devices in the **Device list** and use **Sync selection**, or use a sync profile without the **Software and software assignments** and **Users** domains.

## What the sync does with each device

| Result | Meaning |
| --- | --- |
| **Created** | No existing object matches, and a new object is created in the class the sync profile names. |
| **Updated** | An existing object matches, also one you created by hand before. It is updated with the JDisc data and keeps its title and class. If the sync profile names another class, the log says so (**Class differs**). |
| **Unchanged** | Nothing changed in JDisc since the last sync, and the object is not touched and gets no logbook entries. |
| **Skipped** | The match is not safe: the device matches several objects, or another device of the same sync matches the same object. Nothing is changed, so check these objects yourself. |
| **Failed** | Writing the device failed. The log says why, and the next sync tries again. |

A new object gets the device name from JDisc as its title.
If JDisc has no name for a device, the title is built from the computer name, then from manufacturer and model, then from the serial number.
The sync fills the categories the sync profile chooses, as far as the class of the object has these categories.
On objects you documented by hand, the sync does not add CPUs, memory, or host names if the object already has some, and does not add IP addresses the object already has.

With the information domain **Software and software assignments**, the sync also creates an **Application** object per installed application and fills **Installed software** on the synced devices.
The add-on does not merge different spellings of one product: each name JDisc reports is an application of its own.
Use the software filter of the sync profile to leave out what you do not want.
Applications a device no longer has are removed from its **Installed software**, but only the entries the sync wrote.

If a sync would create many new objects while most devices of earlier syncs no longer exist in JDisc, for example after the JDisc database was rebuilt, it stops before changing anything and says why.
Check the result with **Preview** in the matching profile first.

## Follow and control a running sync

Only one sync runs at a time in your i-doit up, for all bridges together.
While a sync runs or is paused, the bridge pages and the bridge list show a notice with the bridge, the progress, and who started it.
**Show progress** opens the sync log of that sync.
Until it has finished, nothing can start another sync.

The **Overview** of a running sync shows the time since the start, a progress bar, the current step, and the latest log lines, with these buttons:

-   **Pause**: the sync pauses after the current batch of devices and waits.
    A paused sync is stopped automatically after 24 hours.
-   **Resume**: the paused sync continues where it stopped.
-   **Stop**: after you confirm, the sync stops after the current step, usually within two minutes.
    Objects written so far stay, and the log is saved with the status **Stopped**.
    A device that was being written is listed as skipped, and the next sync writes it completely.

**Synced devices** and **Log** of a running or paused sync are available as soon as the sync has finished.

![The "Overview" of a running sync log with the status "Running", the progress bar, the step "Syncing the applications", the buttons "Pause" and "Stop", the latest log lines, and the facts of the run.](../../img/admin/jdisc/jdisc-sync-running.png)

![The "Overview" of a paused sync log with the status "Paused", the progress bar with "Paused while syncing the applications", the buttons "Resume" and "Stop", the latest log lines starting with "Sync paused by Admin", and the facts of the run.](../../img/admin/jdisc/jdisc-sync-paused.png)

Leaving the page does not stop the sync.
When it ends, a notification reports the result.

## Scheduled syncs

Syncs can run on their own, for example every night or once a month.
Open **Schedule sync** in the bridge list, or **New schedule** in the **Scheduled syncs** area of the bridge page.
The dialog asks for an optional name, the sync profile, the matching profile, and the repetition.
Without a name, the schedule gets a name such as _Weekly sync (Monday 02:00)_.

-   **Repeat**: **Once** with a date and a time, **Daily** with a time, **Weekly** with one or more weekdays and a time, or **Monthly** with a day of the month and a time.
    A monthly sync on a day a month does not have, for example the 31st, runs on the last day of that month.
-   **Time zone**: a schedule runs in the time zone of your browser when you create it.
    Editing keeps it, and the list always shows it with the repetition.
-   **Notifications**: choose i-doit up users with an e-mail address for **Send an e-mail when the sync has finished** and **Send an e-mail when the sync fails**.
    While a field is empty, that e-mail is not sent.

**Save schedule** stores the schedule.
The **Scheduled syncs** area lists the schedules with their repetition, profiles, **Next run**, **Last run**, and **Status**: **Active**, **Running**, **Can't run**, **Inactive**, or **Completed**.
The icons in a row edit, deactivate or activate, or delete the schedule, or open the sync log of its last run.
A schedule whose sync profile or matching profile was deleted shows **Can't run** until you choose another profile.

A scheduled sync runs like a sync you start yourself, but it does not wait for a confirmation when the sync would exceed the object limit.
If another sync runs when a schedule is due, the schedule waits, **Next run** shows **After the running sync**, and the schedule starts within a minute after that sync has finished.
Missed times, for example while the add-on was not running, are not caught up.

Because no one is logged in when it runs, saving a schedule creates an i-doit up API token for you named "JDisc scheduled syncs", and the syncs run as you.
Creating the token needs the i-doit up right to manage users, so usually an administrator saves schedules.
When someone else edits a schedule, it runs as that person from then on.
Scheduled syncs need the rights **Manage scheduled syncs**, **Start JDisc syncs**, and **Manage JDisc settings**.
If the user the schedule runs as may not read all objects in i-doit up, the run fails, and its log says so.

## Sync logs

**Sync logs** on the bridge page lists the past syncs, newest first, with their status, start and end, trigger (**Manual**, **Single device**, or the schedule), the user who started them, the profiles, and the numbers of devices **Created**, **Updated**, **Skipped**, and **Failed**.
Unchanged devices are not counted.
The icons at the start of a row open the log (**Open log**) or save it as a text file (**Download log**).
Click the tab icon next to a number to open the devices with that result.

![The area "Sync logs" of a bridge with one log in the list: status "Success", start and end, trigger "Manual", the user who started it, the profiles, and the numbers of created, updated, and skipped devices.](../../img/admin/jdisc/jdisc-sync-logs.png)

Open a log to read the run.
It has three parts:

-   **Overview**: the status of the run and the facts of the run: trigger, who started it, profiles, start and end, the time needed, and the numbers of created, updated, and skipped devices with **Show devices**.
    When the sync failed, the banner says **What went wrong** and what you can do, and offers the next step as a button, for example **Open JDisc server settings** or **Start sync again**.
    **Performance** shows where the sync spent its time.
-   **Synced devices**: the devices of the run with their result, their JDisc device and type, the i-doit up object and class, and the reason, for example how the device was matched or why it was skipped.
    50 devices are shown per page, with filters for search, device type, and result.
-   **Log**: the complete log with date and time, severity (**Error**, **Warning**, **Info**), and message, with filters for search, severity, and time.
    **Download log** saves it as a text file.

![The "Overview" of a finished sync log with the status "Success", the facts of the run, the numbers of created, updated, and skipped devices with "Show devices", and the section "Performance" with a ring chart and the table "Parts of the sync".](../../img/admin/jdisc/jdisc-sync-log-overview.png)

The log names the result of each device and how it was matched, for example `Updated "srv01" (#00000000abc) from "srv01" (JDisc ID 130), matched by serial number`.
For each created or updated device, the next line says what the sync changed in i-doit up, category by category.
The values before and after are in the history of the object in i-doit up.

The status of a log is **Success**, **Completed with errors**, **Error**, or **Stopped**, and **Running** or **Paused** while the sync has not ended.
Why a device failed is described in [Troubleshooting JDisc](troubleshooting.md#a-device-was-not-written).

Sync logs are kept for 30 days and then deleted automatically.
The newest log of every bridge is always kept, and logs of syncs that still run or are paused are never deleted.
Download a log if you need it for longer.
Deleting a bridge deletes all its logs and scheduled syncs.

## Large JDisc installations

The sync reads the device details from JDisc in small batches, so it also works for thousands of devices.
If a batch is too large to transfer, it is split automatically.
A single device whose JDisc data is too large on its own is reported as failed in the log.

A bridge accepts JDisc answers up to 8 MB.
To change this, set the environment variable `JDISC_MAX_RESPONSE_BYTES`, in bytes, before starting the bridge.

## Further readings

-   [JDisc add-on](../jdisc.md)
-   [Sync and matching profiles](profiles.md)
-   [JDisc objects and widget](objects.md)
-   [Troubleshooting JDisc](troubleshooting.md)
