# Sync JDisc devices

<!--alex disable failed-->

A sync brings the devices JDisc has discovered into i-doit up as objects.
This page describes how to start a sync, what the estimate tells you, how to follow and control a running sync, how to schedule syncs, and how to read the sync logs.
The profiles a sync uses are described in [Sync and matching profiles](profiles.md).

## Start a sync

A sync uses a sync profile to decide which devices are synced and into which class, and a matching profile to recognize devices that already exist in i-doit up.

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
The list shows the name, device type, domain, operating system, IP address, serial number, the object in i-doit up (**i-doit up object**), and when JDisc last saw the device.

-   **Filter** searches the name, type, operating system, manufacturer, model, serial number, IP address, object title, and JDisc ID.
-   **Domains** shows only the chosen domains, and **Sync status** shows only devices that are **Not synced** or **Synced**.
-   **OS support** shows only devices whose operating system has one of the chosen support states.
-   Point at a name and click the tab icon to open the device in the JDisc web client.
    You need to be logged in to JDisc.
-   Point at an object and click the tab icon to open the object in i-doit up.
-   **Reload data** reads the list from JDisc again.
    The add-on keeps the list for a minute.

With the right **Start JDisc syncs**, select devices with the checkboxes in the first column.
The selection is kept while you page, sort, or filter.
**Sync selection** opens the same dialog as **Start sync**, without the estimate.
The selection is synced exactly like a full sync, with the same mappings, matching, and safeguards.
Devices the chosen sync profile does not cover are left out and counted in the log.
The play icon at the start of a row syncs this one device.

## Check the estimate

When you choose a sync profile, the dialog shows the estimate under **Expected result**:

-   Three approximate figures: **New objects**, **Existing objects updated**, and **Objects after the sync** against the object limit of your subscription.
-   One line per kind of object, each with new and updated objects: **Devices**, and **Applications**, **Persons**, **Operating systems**, **Networks**, and **VLANs** when the sync profile syncs them.
-   **Not counted** names the kinds of objects the figures leave out: databases, clusters, and Kubernetes objects.
    The sync creates these objects as well, so it adds more objects than the figures show.

The first numbers appear within a few seconds.
Then the dialog matches every device with the chosen matching profile, every application by title, and every person by e-mail and title, exactly as the sync would, and updates the figures.
With software, this takes minutes, but you can already start the sync.

The estimate can show these warnings:

-   **Close to your object limit** appears from 80% of your object limit.
-   **Object limit exceeded** appears when the sync would exceed the limit.
    Reaching the limit does not stop the sync: i-doit up keeps creating objects, starts a grace period, and shows a banner with the date it ends.
    Extend your subscription before then, because after the grace period i-doit up locks its interface for all users behind a license notice.
-   **i-doit up may run out of memory** appears when devices with many installed applications failed on an earlier sync.
    Ask the i-doit up administrator to raise the PHP `memory_limit`, for example to 512M, or leave out applications with the software filter.
-   **Mappings left out** names device types of the sync profile that your JDisc does not know.

Every application becomes an object and counts against your object limit, so a software sync can use it up quickly.
For a smaller first sync, select a few devices in the **Device list** and use **Sync selection**, or use a sync profile without the **Software and software assignments** and **Users** domains.

## What the sync does with each device

| Result | Meaning |
| --- | --- |
| **Created** | No existing object matches, and a new object is created in the class the sync profile names. |
| **Updated** | An existing object matches, also one you created by hand before. It is updated with the JDisc data and keeps its title and class. |
| **Unchanged** | Nothing changed in JDisc since the last sync, and the object is not touched. |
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
Until it has finished, nothing can start another sync, and the start buttons say why when you point at them.

The **Overview** of a running sync shows the time since the start and a progress bar with these buttons:

-   **Pause**: the sync pauses after the current batch of devices and waits.
    A paused sync is stopped automatically after 24 hours.
-   **Resume**: the paused sync continues where it stopped.
-   **Stop**: after you confirm, the sync stops after the current step, usually within two minutes.
    Objects written so far stay.
    A device that was being written is listed as skipped, and the next sync writes it completely.

Leaving the page does not stop the sync.
When it ends, a notification reports the result.

## Scheduled syncs

Syncs can run on their own, for example every night or once a month.
Open **Schedule sync** in the bridge list, or **New schedule** in the **Scheduled syncs** area of the bridge page.
The dialog asks for an optional name, the sync profile, the matching profile, and the repetition:

-   **Repeat**: **Once** with a date and a time, **Daily** with a time, **Weekly** with one or more weekdays and a time, or **Monthly** with a day of the month and a time.
    A monthly sync on a day a month does not have, for example the 31st, runs on the last day of that month.
-   **Time zone**: a schedule runs in the time zone of your browser when you create it.
    Editing keeps it, and the list always shows it with the repetition.
-   **Notifications**: choose i-doit up users with an e-mail address for **Send an e-mail when the sync has finished** and **Send an e-mail when the sync fails**.
    While a field is empty, that e-mail is not sent.
    The add-on sends e-mails only encrypted: the mail server must use TLS or offer STARTTLS.

**Save schedule** stores the schedule.
The **Scheduled syncs** area lists the schedules with their repetition, profiles, next run, last run, and status.
A schedule whose sync profile or matching profile was deleted shows **Can't run** until you choose another profile.

A scheduled sync runs like a sync you start yourself, but it does not wait for a confirmation when the sync would exceed the object limit.
If another sync runs when a schedule is due, the schedule waits and runs as soon as that sync has finished.
Because no one is logged in when it runs, saving a schedule creates an i-doit up API token for you named "JDisc scheduled syncs", and the syncs run as you.
Scheduled syncs need the rights **Manage scheduled syncs** and **Start JDisc syncs**.

## Sync logs

**Sync logs** on the bridge page lists the past syncs, newest first, with their status, start and end, trigger (**Manual**, **Single device**, or the schedule), the user who started them, and the profiles.
Open a log to read the run.
It has three parts:

-   **Overview**: the status of the run and the facts of the run.
    When the sync failed, the banner says **What went wrong** and what you can do.
-   **Synced devices**: the devices of the run with their result, 50 per page, with filters for search, device type, and result.
-   **Log**: the complete log with date and time, severity, and message.
    **Download log** saves it as a text file.

The log names the result of each device and how it was matched, for example `Updated "srv01" (#00000000abc) from "srv01" (JDisc ID 130), matched by serial number`.
For each created or updated device, the next line says what the sync changed in i-doit up, category by category.
The values before and after are in the history of the object in i-doit up.

The status of a log is **Success**, **Completed with errors**, **Error**, or **Stopped**, and **Running** or **Paused** while the sync has not ended.
Why a device failed is described in [Troubleshooting JDisc](troubleshooting.md#a-device-was-not-written).

Sync logs are kept for 30 days and then deleted automatically.
The newest log of every bridge is always kept, and logs of syncs that still run or are paused are never deleted.
In self-hosted i-doit up, the environment variable `IMPORT_LOG_RETENTION_DAYS` of the add-on changes the period, and `0` keeps all logs.
Download a log if you need it for longer.
Deleting a bridge deletes all its logs.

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
