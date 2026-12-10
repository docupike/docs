# JDisc add-on

<!-- REVIEW (`cpm358`, 2026-12-10): new, written from the add-on repository `addon-jdisc` (branch `rc/v1.0.0`, commit `3f2009e` of 2026-12-02): user documentation `docs/user/USER_DOCUMENTATION.md`, rights `docs/dev/ACCESS-RIGHTS.md`, manifest `apps/backend/src/addon-docupike/queries/get-addon.ts`, UI texts `apps/addon/src/i18n/messages.en.json` and `packages/agent-protocol/src/server-messages.ts`. Not checked on an instance: the add-on is not installed on the documentation instance, so the page has no screenshots. Take screenshots of the bridge list, the setup steps, the Start sync dialog with the estimate, a sync log, the sync profile editor, and the JDisc widget once the add-on runs on the documentation instance with sample data. Bilder folgen: The add-on comes to the documentation instance next week; screenshots will be added then. -->

The JDisc add-on connects i-doit up with JDisc Discovery.
It brings the devices that JDisc has discovered into i-doit up as objects, keeps them up to date, and shows on every object what JDisc knows about it.
This page explains how the add-on works, how you connect it to your JDisc server, and how you control what it writes into i-doit up.

## How the add-on works

Three parts work together:

- **JDisc Discovery** discovers the devices in your network.
- The **i-doit up jdisc bridge** is a small program that runs in your network, ideally on the JDisc server.
    It reads JDisc and passes the data on.
    It opens one outgoing, encrypted WebSocket connection to the add-on; nothing has to reach the bridge from outside.
- The **JDisc add-on** in i-doit up holds the settings, runs the syncs, and writes the objects into i-doit up.

A **sync** reads the devices from JDisc and writes them into i-doit up.
Two profiles control it:

- The [sync profile](#sync-profiles) decides which JDisc devices are synced, into which i-doit up class, and which categories are written.
- The [matching profile](#matching-profiles) decides whether a JDisc device is an object that already exists in i-doit up.
    If it is, the object is updated; otherwise a new object is created.

When the add-on is set up, it creates the **Preset Sync Profile** and the **Preset Matching Profile**, so the first sync works without further settings.

!!! note "Menu entries and rights in English"
    i-doit up shows the menu entries of the add-on (**JDisc**, **Sync Profile**, **Matching Profile**) and the names of its rights in English, also when i-doit up is set to German.
    The pages of the add-on itself follow the language of i-doit up (English or German).

## Requirements

- **JDisc version:** JDisc Discovery 5.0 (build 5276) or later.
- **JDisc data:** JDisc has already discovered devices.
- **JDisc user:** The bridge reads JDisc with a JDisc user that may log in to the JDisc API.
    Its permissions decide what you can do:

    | What you want to do | JDisc permission |
    |---|---|
    | Check the connection, browse the device list, sync, see **Discovery Info** | Log in to the API and **ViewData** |
    | **Start discovery** and the actions in **Discovery Info** | also **ControlDiscovery** |
    | **Discover and sync** on one object | also **DiscoverSingleDevice** and **ControlDiscovery** |

    Without the discovery permissions, syncs still work; JDisc only refuses the discovery actions.

- **Network:** The machine of the bridge reaches JDisc's web port (443 by default) and opens an outgoing WebSocket connection to the add-on (usually port 443).
    The setup shows the address and port, so you can ask your firewall team to allow the connection before you install the bridge.
    An HTTP proxy that allows `CONNECT` works as well, see [Use a proxy](#use-a-proxy).
- **Rights in i-doit up:** see [Rights](#rights).
    A sync writes with the i-doit up rights of the user who starts it, see [The add-on acts as you](#the-add-on-acts-as-you).

## Where to find the add-on

| Place | What you find there |
|---|---|
| **Add-ons > JDisc** in the main menu | The list of bridges, the setup of a new bridge, and per bridge its sync logs, device list, scheduled syncs, Discovery Info, and settings. |
| **Settings > JDisc > Sync Profile** | The sync profiles. Open **Settings** from the user menu at the top right; the group **JDisc** is at the bottom of the left sidebar. |
| **Settings > JDisc > Matching Profile** | The matching profiles. |
| Widget **JDisc** on the object page | What JDisc knows about the object, and the actions **Sync now** and **Discover and sync**. |

You only see the entries you have the rights for.
Without any of the profile rights, the group **JDisc** is not shown in the settings.

## Rights

The add-on brings nine rights.
You find them on the **Rights** page under **Add-on rights > JDisc Add-on**, see [Rights and permissions](rights-and-permissions.md).
When the add-on is set up for the first time, the administrator role receives **All rights** of the add-on.

| Right | Allows |
|---|---|
| **Manage JDisc settings** | Opening **Add-ons > JDisc**: the bridge list and the bridge pages with sync logs, device list, and the estimate before a sync. Required for all other actions on the bridge pages. |
| **Manage i-doit up jdisc bridges** | Setting up new bridges and downloading their registration files, setting the JDisc connection, renaming and deleting bridges. With **Manage JDisc settings** also the area **i-doit up jdisc bridge settings**. |
| **Start JDisc syncs** | Starting syncs (**Start sync**, **Sync selection**) and pausing, resuming, or stopping a running sync. Together with **Manage JDisc settings**. |
| **Manage scheduled syncs** | The area **Scheduled syncs**. Together with **Start JDisc syncs** and **Manage JDisc settings**. |
| **View JDisc discovery info** | The area **Discovery Info**. Together with **Manage JDisc settings**. |
| **Start JDisc discovery jobs** | Starting, queueing, and stopping discovery jobs. Together with **View JDisc discovery info** and **Manage JDisc settings**. |
| **Start JDisc syncs on objects** | **Sync now** and **Discover and sync** in the widget **JDisc**. Together with **Start JDisc syncs**. |
| **Manage sync profiles** | **Settings > JDisc > Sync Profile**, including export and import of sync profiles. |
| **Manage matching profiles** | **Settings > JDisc > Matching Profile**, including the matching preview. |

Buttons for actions you do not have the right for are hidden, and the add-on refuses the action.
What the widget **JDisc** shows (managed by JDisc, last sync, result, bridge) needs no right of the add-on; everyone who may open the object sees it.
The widget link **Open sync log** needs **Manage JDisc settings**.

### The add-on acts as you

A sync, the widget actions, and the device list read and write i-doit up with the i-doit up rights of the user who started them.
Besides the rights of the add-on, this user therefore needs the permission to read all objects and to create and change the objects and categories that the sync writes, see [Permissions](permissions.md).

- If i-doit up refuses only some objects, the sync goes on with the others and the sync log names each refused object.
- If i-doit up refuses writes on three different objects in a row and accepts nothing in between, the sync stops and fails with one line that names the user, for example _Sync failed: Anna Admin may not create or change objects in i-doit up, so the sync stopped._
- If the user may read only part of the objects, the sync stops before it writes anything, so that no object is created twice.
- Scheduled syncs run as the user who saved the schedule, see [Scheduled syncs](#scheduled-syncs).

## Connect an i-doit up jdisc bridge

Open **Add-ons > JDisc**.
As long as no bridge exists, the page shows **Set up an i-doit up jdisc bridge**.
With bridges, **New i-doit up jdisc bridge** above the bridge list opens the same steps in a dialog.
Setting up a bridge needs the right **Manage i-doit up jdisc bridges**.

The setup has four steps, shown at the top: **Downloads**, **Setup & Connect**, **JDisc Server**, and **Finish**.
Each step consists of numbered parts that you do one after the other.
A blue part marked _Current step_ is the one to do now, a green part marked _Done_ is finished, and a yellow, pulsing part marked _Waiting_ waits for the bridge.
**Next** becomes available when all parts of the step are done; its tooltip says what is missing.
The address of the page keeps the step, so a reload continues where you were.

1. **Downloads**
    1. **Name the i-doit up jdisc bridge:** enter the name the bridge gets in i-doit up.
        You can change it later.
    2. **Download the i-doit up jdisc bridge:** click **Download the program** and choose the platform: Linux, Windows, or macOS, each for x64 or arm64.
        The part names the address and port the bridge connects to.
    3. **Download the registration file:** click **Download registration file**.
        This creates the bridge in i-doit up and saves the file `i-doit-up-jdisc-bridge-registration.json`, which tells the program which bridge it is.
        The file contains the credentials of the bridge; keep it like a password.
        **Download it again** gives the file of the same bridge, not a new bridge.
2. **Setup & Connect**
    1. **Set up the bridge:** choose the **Operating system**.
        The part lists the commands for it, each with a copy button: put the program and the registration file into one folder, make the program executable (Linux and macOS), and install it as a service, see [Run the bridge as a service](#run-the-bridge-as-a-service).
    2. **Connect the bridge:** the part waits until the bridge runs.
        As soon as it runs, the add-on connects it to i-doit up by itself; you do not enter a token.
3. **JDisc Server**
    1. **Configure the connection:** enter how the bridge reaches JDisc: host, user name, password, port, and optionally the CA certificate of JDisc.
        If the bridge runs on the JDisc server, enter `localhost` as the host.
    2. **Check the connection parameters:** click **Check connection**.
        **Next** saves the checked connection; after a change, check again.
4. **Finish:** under **What’s next?**, choose one of the cards **Go to the bridge**, **Browse JDisc devices**, **Synchronize data**, or **Run discovery**, then click **Finish**.
    **Synchronize data** opens the dialog **Start sync** with the preset profiles.
    A card is grey if you lack its rights.

A bridge whose registration file you downloaded must connect within 60 minutes; otherwise it is removed and the setup starts again with **Downloads**.
If you closed the setup before the bridge ran, the running bridge is listed at the top of the bridge list as _i-doit up jdisc bridge … is running and waits for registration_, with the button **Register i-doit up jdisc bridge**.

### Where to run the bridge

Run the bridge on the JDisc server itself where you can:

- A sync asks JDisc for the details of every device; on the JDisc server these requests stay on the machine.
- The bridge only opens an outgoing connection; JDisc's web port does not have to be opened to another machine.
- The service starts with the JDisc server and restarts after a failure.

Otherwise use any Windows, Linux, or macOS machine in the same network or site that reaches JDisc's web port and the add-on.
Add JDisc's CA certificate in the step **JDisc Server**; only then does the bridge verify JDisc's certificate.

Several bridges can run on one machine, for example one per JDisc server.
Each bridge has its own ID, registration file, service, and JDisc connection.

### Run the bridge as a service

Installed as a service, the bridge runs in the background, starts with the machine, and restarts after a failure.
Run the commands in the folder with the program and its registration file; replace the file name with the one of your platform.

| Task | Linux and macOS | Windows (Command Prompt with **Run as administrator**) |
|---|---|---|
| Install or update | `sudo ./i-doit-up-jdisc-bridge-linux-x64 install` | `.\i-doit-up-jdisc-bridge-windows-x64.exe install` |
| Show the state | `sudo /opt/jdisc-agent/<agent ID>/jdisc-agent status` | `"C:\Program Files\JDisc Agent\<agent ID>\jdisc-agent.exe" status` |
| Control | `start`, `stop`, `restart` | `start`, `stop`, `restart` |
| Remove | `uninstall` (keeps registration and JDisc connection), `uninstall --purge` (removes them too) | the same |

- The service is named **i-doit up jdisc bridge (<first 8 characters of the bridge ID>)**.
    Running `install` again updates this service instead of adding a second one.
- `status` shows whether the service runs and whether the bridge is registered.
- With several bridges on one machine, add `--bridge <bridge ID>`.
- The service keeps its registration and its JDisc connection in its own data folder, readable only by the service account and administrators.
- On Linux the service needs systemd; its messages are in `journalctl -u jdisc-agent-<agent ID>`.
    On Windows they are in the Event Viewer under **Windows Logs > Application**, source **JDisc Agent**.

The bridge also runs in a console window when you start it without a command; it then stops when the window is closed.

### Use a proxy

If the machine of the bridge reaches i-doit up only through an HTTP proxy, add the proxy to the install command:

```bash
sudo ./i-doit-up-jdisc-bridge-linux-x64 install --proxy http://proxy.example.com:3128
```

- Only HTTP proxies that allow `CONNECT` are supported, no SOCKS proxies.
- Credentials go into the address: `http://user:password@proxy.example.com:3128`.
- Only the connection to i-doit up goes through the proxy; the connection to JDisc does not.
- `install --proxy <other address>` changes the proxy, `install --proxy none` removes it.

### Update a bridge

The **Version** column of the bridge list shows the version of each bridge.
**Update available** marks bridges older than the version the add-on offers.
Click the badge to open the dialog **Update i-doit up jdisc bridge**:

1. **Download the new program** for the operating system of the bridge.
    The registration file stays the same.
2. Choose how the bridge runs: **Service** or **Terminal or Windows process**.
3. Run the commands the dialog shows.
    For a service, `install` replaces the program and starts the service again; the bridge keeps its name, sync logs, schedules, and JDisc connection.

## Bridges

**Add-ons > JDisc** lists the bridges with their status, the time of the last sync, and their version.
Search the list with **Search**, sort it by a column header, and page through long lists.
The icons at the start of a row open the bridge, start a sync, schedule a sync, show the device list, or delete the bridge.

| Status | Meaning |
|---|---|
| **Online** | The bridge runs and is connected to JDisc. |
| **No connection to JDisc** | The bridge runs, but its JDisc connection is not set up or fails. |
| **Offline** | The bridge does not respond: it does not run or cannot reach the add-on. |
| **Inactive since …** | The bridge has not responded for more than 30 days. It is not removed automatically. |

### The bridge page

The bridge page shows the name and status of the bridge at the top, followed by **Start sync** and **Start discovery** and the buttons **Sync profiles** and **Matching profiles**, which open the profiles in a new tab.
The sidebar switches between the areas of the bridge:

| Area | Content |
|---|---|
| **Sync logs** | The past syncs of the bridge, see [Sync logs](#sync-logs). The page opens here. |
| **Device list** | All devices JDisc has discovered, see [Browse JDisc and sync a selection](#browse-jdisc-and-sync-a-selection). |
| **Scheduled syncs** | The planned syncs, see [Scheduled syncs](#scheduled-syncs). |
| **Discovery Info** | What JDisc is doing, see [Discovery Info](#discovery-info). |
| **i-doit up jdisc bridge settings** | The sections **General** (name), **JDisc server** (host address, user name, password, port, CA certificate, with **Check connection**), and **Registration file** (download the file again), and **Delete i-doit up jdisc bridge**. |

In **i-doit up jdisc bridge settings**, each value is edited on its own like a field of a category: double-click it or click the pencil, change it, and confirm with the check mark or **Enter**.
Confirming saves the value at once.
The saved password is never shown.
When you change the host address, **Password** opens below it; enter the JDisc password again and confirm, so the saved password is never sent to another server.
The JDisc connection is stored on the bridge, so it can be shown and changed only while the bridge is online.

Deleting a bridge removes it in i-doit up, together with its sync logs and schedules; nothing changes in JDisc.
A running bridge learns that it was deleted, stops working, and names the command that removes it from its machine.

## Sync devices

1. Open the bridge and click **Start sync**.
2. Choose the **Sync profile** and the **Matching profile**.
    The profiles you chose last in this browser are preselected; otherwise the preset profiles.
3. Check the estimate under **Expected result** (see below).
4. Click **Start sync**.
    The sync log of the run opens on its **Overview** and shows the progress.
    You can leave the page; the sync goes on.

Only one sync runs at a time in your i-doit up, for all bridges together.
While a sync runs or is paused, every bridge page shows a notice with the bridge, the progress, and who started it; **Show progress** opens its sync log.
The buttons that would start another sync are unavailable until it has finished; their tooltip says why.

### Estimate before the sync

When you choose a sync profile, the dialog shows the estimate under **Expected result**:

- **New objects**, **Existing objects updated**, and **Objects after the sync**, each approximate (for example _~38_).
    **Objects after the sync** is compared with the object limit of the instance.
- One line per kind with new and updated objects: **Devices**, and depending on the sync profile **Applications**, **Persons**, **Operating systems**, **Networks**, and **VLANs**.
- **Not counted: …** names the kinds the sync creates that the figures leave out: databases, clusters, and Kubernetes objects.

The first numbers appear within seconds.
Then the dialog matches every device with the chosen matching profile, as the sync would, and updates the numbers; you can start the sync meanwhile.

Warnings below the figures:

- **Close to your object limit** from 80 % of the object limit; **Object limit exceeded** when the sync would exceed it.
    Both suggest a smaller first sync: a few devices with **Sync selection**, or a sync profile without the domains **Software and software assignments** and **Users**.
- **i-doit up may run out of memory** when earlier syncs failed on devices with many installed applications.
    Raise PHP's `memory_limit` or leave out applications with the software filter.
- **Mappings left out** names mapped device types your JDisc does not know.

Every application and every person is an object of its own.
A software sync can create many objects; check the **Applications** line and use the [software filter](#software-filter).

### What the sync does with each device

| Result | Meaning |
|---|---|
| **Created** | No object matches; a new object is created in the class the sync profile names. |
| **Updated** | An existing object matches, also one created by hand. It keeps its title and class; if the sync profile names another class, the log says so (**Class differs**). |
| **Unchanged** | Nothing changed in JDisc since the last sync; the object is not touched and gets no logbook entries. |
| **Skipped** | The match is not safe: the device matches several objects, or another device of the same sync matches the same object. Nothing is changed. |
| **Failed** | Writing failed; the log says why, and the next sync tries again. |

- A new object gets the device name from JDisc as its title; without a name, the computer name, then manufacturer and model, then the serial number.
- The sync writes the categories the sync profile selects, as far as the class of the object has them.
    On objects documented by hand, it does not add CPUs, memory, or host names if the object already has some.
- Every object the sync creates or updates gets the tag **JDisc**; your own tags stay.
- If a sync would create many new objects while most objects of earlier syncs no longer exist in JDisc (for example after the JDisc database was rebuilt), it stops before changing anything and says why.

**Starting over:** filter the objects in i-doit up by the tag **JDisc** and delete them there.
Objects that existed before and were updated by a sync carry the tag too, so check the list first.
Classes, categories, and profiles created by the add-on stay.

### Browse JDisc and sync a selection

**Device list** on the bridge page lists all devices JDisc has discovered: name, device type, domain, operating system, IP address, serial number, the object in i-doit up (**i-doit up object**), and when JDisc last saw the device.

- **Filter** searches name, type, operating system, manufacturer, model, serial number, IP address, object title, and JDisc ID.
- **Domains**, **Sync status** (**Not synced**, **Synced**), and **OS support** narrow the list.
- Point at a name and click the tab icon to open the device in the JDisc web client; point at an object to open it in i-doit up.
- The add-on keeps the list for a minute; **Reload data** reads it again.

With the right **Start JDisc syncs**, select devices with the checkboxes and click **Sync selection**, or click **Sync “<name>”** in the row of one device.
The dialog asks for the sync profile and the matching profile and starts the sync.
The selection is synced exactly like a full sync; devices the sync profile does not cover are left out.
Users are synced only by a full sync.

### Follow and control a running sync

While a sync runs, the **Overview** of its sync log shows the time since the start, a progress bar, the current step, and the latest log lines.
With the right **Start JDisc syncs**:

- **Pause** pauses the sync after the current batch of devices.
    A paused sync is stopped automatically after 24 hours.
- **Resume** continues a paused sync where it stopped.
- **Stop** ends the sync after the current step, after you confirm.
    Objects written so far stay; the log is saved with the status **Stopped**.

Leaving the page does not stop the sync.

## Scheduled syncs

Syncs can run on their own, for example every night.
Click **Schedule sync** in the bridge list, or **New schedule** in the area **Scheduled syncs** of the bridge.
The area needs the rights **Manage scheduled syncs**, **Start JDisc syncs**, and **Manage JDisc settings**.

The dialog **Schedule sync** has these fields:

| Field | Content |
|---|---|
| **Name** | Optional. Empty gives a name such as _Weekly sync (Monday 02:00)_. |
| **Sync profile**, **Matching profile** | As for **Start sync**. |
| **Repeat** | **Once** (date and time), **Daily** (time), **Weekly** (weekdays and time), or **Monthly** (day of the month and time). A monthly sync on a day the month does not have runs on its last day. |
| **Time** | The time in the time zone of your browser when you create the schedule (_Time zone: Europe/Berlin_). The schedule keeps this time zone. |
| **Notifications** | **Send an e-mail when the sync has finished** and **Send an e-mail when the sync fails**: choose i-doit up users with an e-mail address. An empty field sends no e-mail. |

**Save schedule** stores the schedule.
Because nobody is logged in when it runs, saving creates an i-doit up API token for you named _JDisc scheduled syncs_; the syncs run as you.
Creating the token needs the i-doit up right to manage users, so usually an administrator saves schedules.
When someone else edits the schedule, it runs as that person from then on.

The list shows each schedule with its repetition, profiles, **Next run**, **Last run**, and **Status** (**Active**, **Running**, **Can’t run**, **Inactive**, **Completed**).
The icons in a row edit, deactivate or activate, or delete the schedule, or show the sync log of the last run.

- If another sync runs when a schedule is due, the schedule waits (**After the running sync**) and starts within a minute after that sync.
- A schedule whose profile was deleted shows **Can’t run**; edit it and choose another profile.
- Missed times, for example while the add-on was stopped, are not caught up.
- The e-mails need a mail server set up by the operator of the add-on; without one, the dialog says so.

## Sync logs

**Sync logs** lists the past syncs of the bridge, newest first, with **Status**, **Start**, **End**, **Trigger** (**Manual**, **Single device**, **Scheduled: <name>**), **Started by**, the profiles, and the numbers of devices **Created**, **Updated**, **Skipped**, and **Failed**.
The icons at the start of a row open the log (**Open log**) or save it as a text file (**Download log**).
Click the tab icon next to a number to open the devices with that result.

| Status | Meaning |
|---|---|
| **Success** | The sync finished without errors. |
| **Completed with errors** | The sync finished, but some devices or other data could not be written. |
| **Error** | The sync failed. |
| **Stopped** | Someone stopped the sync. |
| **Running**, **Paused** | The sync has not ended yet. |

An opened log has three parts:

- **Overview:** the status of the run, the trigger, who started it, the profiles, start and end, the time needed, and the numbers of created, updated, and skipped devices with **Show devices**.
    When the sync failed, the overview says **What went wrong** and **What you can do** and offers the next step as a button, for example **Open JDisc server settings** or **Start sync again**.
    **Performance** shows where the sync spent its time.
- **Synced devices:** each device with its result, its JDisc device and type, the i-doit up object and class, and the reason, for example _Matched by serial number_ or why it was skipped.
    Filter with **Search**, **Device type**, and **Result**.
- **Log:** all log lines with **Date and time**, **Severity** (**Error**, **Warning**, **Info**), and **Message**.
    Filter with **Search**, **Severity**, **From**, and **To**.

For each created or updated device, the log says category by category what the sync changed, for example _CPU: 1 entry updated_.
The values before and after are in the history of the object in i-doit up.

Sync logs are kept for 30 days; the newest log of every bridge is always kept.
Download a log if you need it longer.

## Discovery Info

**Discovery Info** on the bridge page shows what JDisc is doing, read live from JDisc and refreshed every 10 seconds.
It needs the right **View JDisc discovery info**.

- Four cards: **Discovered devices**, **Process state**, **Avg scan speed**, and **Last discovery scan**.
- **Device processing queue:** a banner while a discovery job runs, with its runtime, a progress bar, and **Stop**; **Scanning now**, **Scheduled queue**, and **On-demand queue**.
- **Configured discovery jobs:** every JDisc job with **Job details**, **Status**, **Last execution**, **Duration**, and the **Discovered** and **Seen** devices of the last run.

With the right **Start JDisc discovery jobs**:

- **Run now** starts a job when no job runs.
- **Stop** stops a running job.
- JDisc runs one job at a time.
    While a job runs, the other jobs offer **Queue**; the add-on starts queued jobs one after the other.
    **Remove from queue** takes a job out of the queue.
- **Start discovery** at the top of the bridge page opens a dialog to choose and start a job.

A discovery job only updates JDisc.
To bring the results into i-doit up, start a sync or use a scheduled sync.

## Sync profiles

Open **Settings > JDisc > Sync Profile**.
You need the right **Manage sync profiles**.
The list shows the sync profiles with description, information domains, and number of mappings; the preset profile is marked **Preset**.

- **New profile** creates a profile; the icons in a row edit, duplicate, export, or delete it.
- When you delete a profile that scheduled syncs use, the question names them; they cannot run until you choose another profile in them.
- **Name** searches the profile names, **Information domains** filters the list.

The editor has these tabs:

| Tab | Content |
|---|---|
| **General** | **Name** (required, unique) and **Description**. At the top, **Preview data from** says which bridge the previews read from and how old the data is; **Reload data** reads it again. |
| **Information domains** | The domains to sync, one card each. |
| **Device mapping** | Which i-doit up class each JDisc device type is synced into, with **Add mapping**, **Reset to suggested mapping**, and **Check CMDB structure**. |
| **Categories** | Which categories the sync writes for each device. |
| **Software filter** | Only with the domain **Software and software assignments**. |
| **Users** | Only with the domain **Users**. |

A tab that needs attention shows a warning sign with the number of problems.
**Save** stores the profile and stays in the editor; it is unavailable until all problems are fixed.
**Close** (or **Cancel** with unsaved changes) returns to the list.
If you leave the editor through the menu, your changes are kept for this browser tab; when you open the profile again, **Restore changes** or **Discard** decides.

### The preset profiles

The **Preset Sync Profile** syncs every available information domain with its suggested mappings, every category, every user type, and the 100 applications installed on the most devices.
The **Preset Matching Profile** compares the serial number, the MAC addresses, and the object title with class, in this order, with the IP addresses deciding between candidates.

Both are ordinary profiles: edit, duplicate, or delete them.
When a list has no profile left, **Create preset profile** creates the preset again.

### Information domains

Click a card to select a domain, click again to clear it.
A badge says how many mappings the domain adds and how many devices JDisc has of these types, for example _335 devices in JDisc_.
**Show mappings** lists the device types of the domain and the class each one gets.

| Domain | Synced as (examples) |
|---|---|
| **Servers and clients** | Server, Blade server, Client, Blade chassis |
| **Virtualization** | Virtual machine, Virtualization host, clusters |
| **Network devices** | Switch, Router, Firewall, Wireless access point, Stack, Patch panel |
| **Storage systems** | Storage, Tape library, FC switch |
| **Printers and peripherals** | Printer, multifunction devices, scanners, UPS, Keyboard, Mouse, Appliance |
| **Mobile devices** | Cellular phone, the add-on's class Tablet, Client |
| **Telephony** | VoIP phone, Phone, Telephone system |
| **Power and facility** | Power distribution unit, Power source, Air conditioning system, Rack |
| **Audio, video and surveillance** | Video surveillance system, Display, TV, Projector, Speaker |
| **Appliances** | Appliance, Firewall |
| **Industrial and building automation** | Appliance |
| **Cloud**, **Containerization** | The cloud and container classes of the add-on, see [Classes and categories of the add-on](#classes-and-categories-of-the-add-on) |
| **Software and software assignments** | An **Application** object per installed application, assigned to the devices in **Installed software**. Also selects **Servers and clients** and **Virtualization**. |
| **Users** | A **Person** object per directory or cloud user of the chosen user types. |
| **Cabling and ports** | No objects: selects the categories **Network ports** and **Cable connections**. |

Containers and Kubernetes pods are not synced as objects; they are entries of the categories **Containers** and **Kubernetes**.
Devices that JDisc could not identify (_Unidentified Device_, _Unknown SNMP Device_, _Unassigned Device_) have no suggested mapping; give JDisc credentials for them, then the next sync creates them with their real class.

### Device mapping

Each mapping assigns a JDisc device type to an i-doit up class, optionally with an operating system filter, a location, and a lifecycle stage.

- **Suggested** mappings come from the selected domains.
    They cannot be edited or removed; **Duplicate as own mapping** creates an editable copy above them, and the suggested mapping is marked **Replaced**.
- Own mappings can be changed in the table (pencil or double-click), in a dialog (**Edit mapping**), duplicated, moved, and removed.
- The list is checked from top to bottom, and the first matching mapping decides the class.
    Put mappings with a filter above the mapping without a filter of the same device type, for example:
    - Desktop, filter `^Linux.*` → Server
    - Desktop, filter `^Windows.*` → Client
    - Desktop, no filter → Client
- The **Operating system filter** is a regular expression compared with the operating system name from JDisc, without regard to upper and lower case.
    **Operating systems found in JDisc** suggests the names JDisc reports for the device type.
- **Location** and **Lifecycle stage** are set when the sync creates an object.
    With **Also overwrite on existing objects at every sync**, they are written to existing objects too.
- **Add mapping** maps any device type JDisc knows, also outside the selected domains (domain **Other device types**).

Marks in the column **Notes**:

| Mark | Meaning |
|---|---|
| **Fallback class** | No i-doit up class fits; the mapping uses Client. Check it. |
| **Unknown to JDisc** | JDisc does not know the device type. Syncs leave the mapping out. |
| **Never matches** | A mapping above it has the same device type and the same or no filter. |
| **Replaced** | An own mapping above takes the devices of this suggested mapping. |
| **No software** | The class has no category **Installed software**; the devices are synced without software. |

**Check CMDB structure** lists the classes the profile writes, together with the categories they lack.
**Assign** adds the missing categories to a class, **Assign all** to every class.
Assigning only adds categories.
It needs the i-doit up right to manage classes; see [Create custom classes](custom-classes.md).

### Categories

The tab **Categories** chooses what the sync writes for each device; each category is a card with an info icon that says what it takes from JDisc.
**General** (title, lifecycle stage, tag **JDisc**) is always written; **Installed software** follows the software domain.

| Category | From JDisc |
|---|---|
| **Model** | Vendor, model, serial number, firmware |
| **CPU** | Vendor, model, clock speed, cores, threads of each processor |
| **Memory** | Vendor, model, size of each module |
| **Host address** | IP addresses with subnet and MAC address |
| **Host name** | The computer name |
| **Graphics card** | The graphics controller with the most memory; all cards in **Graphics adapters** |
| **Storage devices** | The physical disks; their partitions in **Disk partitions** |
| **Volumes** | Name, mount point, file system, size |
| **Warranty** | Start and period of the support entitlements |
| **Accounting** | The asset tag as inventory number |
| **Network ports** | The interfaces with MAC address, type, speed, status, and VLANs |
| **Cable connections** | Which port is connected to which port of which device, with the protocol (LLDP, CDP, and others) |
| **Operating system** | An object of class Operating system per family and version, in **Installed OS** with install date, patch level, and kernel |
| **Networks** | The IPv4 and IPv6 networks as objects of class Network |
| **Wi-Fi networks** | SSID and encryption |
| **User accounts** | The local and system accounts of the device |
| **Services**, **Processes**, **Listening ports** | What runs on the device |
| **Security posture** | TPM, Secure Boot, boot mode |
| **Installed patches**, **Certificates**, **Scheduled tasks** | As JDisc reports them |
| **Mobile broadband** | Modems with IMEI and SIM card |
| **Virtual machine host and hosted VMs** | Links between virtual machines and their hosts |
| **Device relations** | Attached devices such as management controllers, and stack members |
| **Database instances**, **Databases** | Database instances, and each database as an object of class Database schema |
| **Contacts (primary user)** | The primary users of the device as contacts with the role _User_ (needs the domain **Users**) |
| **Cloud resource**, **Kubernetes**, **Containers**, **Clusters**, **VLANs** | Cloud resources, Kubernetes clusters with namespaces, workloads, and pods, containers, clusters, and VLANs |

- The **Preset Sync Profile** has every category.
    New profiles start with **Model**, **CPU**, **Memory**, **Host address**, and **Host name**.
- A category is written only on objects whose class has it; the sync log counts the devices left out.
    Use **Check CMDB structure** to add missing categories.
- If the end-of-life lookup is switched on in JDisc, **Installed OS** and **Installed software** get the fields _End of active support_, _End of security support_, _End of extended support_, and _Support status_ (**Supported**, **Security only**, **End of life**, **Unknown**), computed on the day of the sync.
- Clearing a category does not delete what is already in i-doit up; the sync just stops writing it.
- Several lists (for example CPU, Memory, Network ports, Installed software) are kept in step: entries the device no longer has are removed, but only entries the sync wrote.

### Software filter

With the domain **Software and software assignments**, three filters limit the applications:

| Filter | Effect |
|---|---|
| **Whitelist** | Keeps only matching names; `*` matches any text, for example `Microsoft *`. Empty keeps all. |
| **Blacklist** | Removes matching names, for example `lib*` or `*-dev`. |
| **Software objects limit** | Keeps only the given number of applications, those installed on the most devices first (1 to 10,000; empty for no limit). |

The filters apply in this order.
Applications left out are neither created nor assigned.
An existing Application object with the same title is used instead of a new one.

### Users

With the domain **Users**, the tab **Users** chooses which kinds of JDisc users become **Person** objects, for example **Microsoft Entra ID users**, **Directory users (Active Directory, LDAP)**, or the users of single cloud services.
Each card shows how many enabled users JDisc has of the type.
**Preview users** lists the users the sync would write.

- A user is recognized as an existing person by e-mail address, then by name.
- Disabled users are not created; a user written earlier gets the status Disabled.
- Local and system accounts are not persons; they are entries of the category **User accounts** on their device.

### Export and import sync profiles

- **Export:** select profiles with the checkboxes and click **Export selected (n)**, or use the export icon of a row.
    The file holds the profile settings only.
- **Import:** click **Import** and choose the file (`.json`, up to 1 MB).
    Before anything is saved, the dialog lists every profile with what the import does: **New**, a new name, **Replaces existing**, or **Can't be imported** with the reason.
    For names that already exist, choose **Import as new profiles** or **Replace the existing profiles**.

Matching profiles cannot be exported or imported.

## Matching profiles

Open **Settings > JDisc > Matching Profile**.
You need the right **Manage matching profiles**.
The list shows the profiles with the column **Matching**, which lists the attributes in the order they are checked.

The editor is one page with these sections:

| Section | Content |
|---|---|
| **General** | **Name** (required, unique) and **Description**. |
| **Matching attributes** | **Serial number**, **MAC address**, **Object title + object class**, and **IP address**. Switch each on or off and change the order with the arrow buttons or by dragging. At least one must be on. |
| **Device families** | **Match cloud resources by their JDisc resource ID** and **Match Kubernetes services by their JDisc resource ID**, both on by default. |
| **Blacklist** | **Serial number blacklist** and **MAC address blacklist**: values that many devices share and that must never be used for matching. |
| **Additional options** | **Ignore private IP addresses**, for sites that use the same private ranges. |

How matching decides:

1. The switched-on attributes are checked from top to bottom; the first attribute that finds exactly one object decides.
2. If an attribute finds several objects, the next attributes narrow them down.
3. **IP address** never matches on its own; it only decides between candidates.
4. If no attribute decides, the object the add-on recorded for the device in an earlier sync is used.
    Without such a record, the device is ambiguous and skipped, so that no wrong object is overwritten.

Placeholder serial numbers such as "To be filled by O.E.M.", incomplete or multicast MAC addresses, and loopback addresses are always ignored.
A short name matches its full name (`srv01` = `srv01.example.com`).

### Preview matching

**Preview** next to the title of the profile opens **Preview matching**.
Choose a sync profile (and a bridge, if several are online) and click **Run preview**.
The preview uses the current settings, also unsaved ones, and changes nothing in i-doit up.

- **Outcome** shows per device **Update**, **Create**, or **Ambiguous**.
- **Matched by** and **Matching value** show which attribute and value found the object.
- **Only what needs attention** keeps the ambiguous devices and those whose object has another class (**Class differs**).
    **Reason** says what to change.
- For an ambiguous device, **Show 2 in Finder** opens the matching objects in the Finder.

## Classes and categories of the add-on

i-doit up has no classes for tablets, cloud resources, containers, and Kubernetes namespaces and workloads.
The add-on creates them, together with categories for the data JDisc delivers, when it is set up and at the start of every sync if one is missing:

| Class | Domain |
|---|---|
| Tablet | Mobile devices |
| Cloud virtual machine, Cloud service, Cloud storage, Cloud Kubernetes service | Cloud |
| Container, Kubernetes service, Kubernetes namespace, Kubernetes workload | Containerization |

- A class with the same name that already exists in i-doit up is used instead.
- The add-on never changes the categories of a class that exists.
    Missing categories are added with **Check CMDB structure** or in the class settings, see [Create custom classes](custom-classes.md).
- Person is a class of i-doit up; the add-on creates its categories **Directory account** and **Used devices**, and **Check CMDB structure** proposes to assign them.
- The add-on keeps a collection named **JDisc** with all classes the syncs use, see [Manage classes and collections](class-collection-management.md).
- Classes and categories that the add-on created stay when you no longer use them; remove them in the CMDB configuration if needed.

## The widget JDisc

On the object page, the widget **JDisc** shows what JDisc knows about the object.
To show or hide widgets, see [Object details page](../user/basics/object-details.md#widgets).

- The header says **Managed by JDisc** or **Not linked to JDisc**.
    The info icon names the JDisc device ID and the categories the sync writes for the object.
- **Last sync:** when the last sync of the device ended, or **Not synced yet**.
- **Result:** **Successful**, **Not synced**, or **Failed**, and what happened to the object.
- **Bridge:** the bridge that reaches the device, with its status.
- **OS support:** the support status of the operating system.

You can still edit the object.
The next sync replaces the data that JDisc writes; everything else stays as you set it.

Above the list are the actions:

- **Open in JDisc** opens the device in the JDisc web client in a new tab.
- **Open sync log** opens the sync log of the last sync.
- **Sync now** syncs only this object with the data JDisc has now.
- **Discover and sync** (in the menu **More sync options** next to **Sync now**) first asks JDisc to discover the device again and then syncs the object.
    It needs the JDisc permissions **DiscoverSingleDevice** and **ControlDiscovery**.

**Sync now** and **Discover and sync** need the rights **Start JDisc syncs on objects** and **Start JDisc syncs**.
A dialog asks for the sync profile and the matching profile first.
If the matching profile ties the JDisc device to another object or would create a new one, the device is skipped.
For an object that was never synced, the widget searches the JDisc of every online bridge by title, computer name, MAC, and IP address; if it finds several devices, choose the right one.

## When JDisc cannot be reached

When the add-on cannot read JDisc through the bridge, it says what went wrong and offers **Open JDisc server settings** and **Try again**:

| Message | Cause | What to do |
|---|---|---|
| **JDisc refused the login** | Wrong user name or password, or the JDisc user is locked or may not use the API. | Correct the values in **JDisc server**, click **Check connection**. |
| **The JDisc server's certificate isn't trusted** | The bridge does not trust JDisc's certificate. | Add JDisc's CA certificate, or use the host name the certificate is issued for. |
| **The JDisc server can't be reached** | Wrong host or port, JDisc does not run, or a firewall blocks the connection. | Check host and port and that JDisc is reachable from the machine of the bridge. |
| **No JDisc server is set up** | The bridge has no JDisc connection yet. | Enter the JDisc server and check the connection. |
| **JDisc rejected the request** | JDisc did not accept the request. | Check the JDisc version and the permissions of the JDisc user. |
| **The i-doit up jdisc bridge doesn't answer** | The bridge does not run or cannot reach i-doit up. | Start the bridge or its service. |

## Limits

- Only one sync runs at a time, for all bridges.
- Syncs of selected devices and from the widget do not sync users or contacts.
- A sync never changes the class of an existing object.
    To move an object, change its class in i-doit up.
- Users that disappear from JDisc stay in i-doit up.
- The add-on does not merge different spellings of one application; each name JDisc reports is an application of its own.

<!-- REVIEW (`cpm358`, 2026-12-10): JDisc device URLs, bridge download, mail server for schedule e-mails, and the add-on's environment variables are operator settings of the add-on service and not described here. Whether a separate page for operators of a self-hosted add-on is wanted is open. -->

## Further readings

- [Add-on management](addons.md)
- [Rights and permissions](rights-and-permissions.md)
- [Create custom classes](custom-classes.md)
- [Manage classes and collections](class-collection-management.md)
- [Object details page](../user/basics/object-details.md)
