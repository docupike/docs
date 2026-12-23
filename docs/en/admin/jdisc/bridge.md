# i-doit up jdisc bridge

The i-doit up jdisc bridge is the program that passes the requests of the JDisc add-on to JDisc.
This page describes where to run it, what the JDisc user needs, how to run it as a service, and how to manage bridges in i-doit up.
The first setup is described in [Set up JDisc](setup.md).

## Where to run the bridge

Run the bridge on the JDisc server itself where you can, installed as a Windows service:

-   **Less network traffic.**
    A sync asks JDisc for the details of every device, often thousands of requests.
    On the JDisc server they stay on the machine, with `localhost` as the JDisc host, and only the results travel to i-doit up.
-   **Fewer firewall rules.**
    The bridge always opens the connection to the add-on itself, outgoing only, on the port that the setup shows, usually 443.
    Nothing has to reach the bridge, and the web port of JDisc does not have to be opened to another machine.
-   **One machine to look after.**
    The service starts with the JDisc server and restarts after a crash.

If the bridge cannot run on the JDisc server, use any Windows, Linux, or macOS machine that reaches the web port of JDisc (443 by default) and the WebSocket address of the add-on from the setup.
Keep that machine close to JDisc, in the same network or site: every request of a sync waits for the answer of JDisc, so a slow link makes syncs noticeably slower.
In that case, add the CA certificate of JDisc to the JDisc connection.
Only then does the bridge verify the certificate of JDisc.
Without it, the connection is encrypted but not verified, so a machine that pretends to be JDisc in your network could get the JDisc password.

Several bridges on one machine, for example one per JDisc server, do not get in each other's way.
Each bridge has its own ID and its own registration file, and its service and folders are named after the ID.
Set each one up with **New i-doit up jdisc bridge** and its own registration file.

## What the JDisc user needs

The bridge reads JDisc through the GraphQL API of JDisc with the JDisc user you enter in the setup step **JDisc Server**.
Create a JDisc user for it, or use one that has these JDisc permissions:

| What you want | JDisc permission the user needs |
| --- | --- |
| Check the connection, browse the device list, sync, see **Discovery Info** | Log in to the JDisc API, and **ViewData** |
| **Start discovery** (discovery jobs in **Discovery Info**) | Also **ControlDiscovery** |
| **Discover and sync** on one device (widget of a synced object) | Also **DiscoverSingleDevice** and **ControlDiscovery** |

Without the discovery permissions, the sync still works.
JDisc refuses only the discovery actions, and the add-on shows the refusal of JDisc.
A user that cannot log in to the API fails at **Check connection** with **JDisc refused the login**, see [Troubleshooting JDisc](troubleshooting.md).

## Secure connection to the add-on

The bridge connects to the add-on over an encrypted WebSocket connection.
The bridge checks the certificate of the add-on against the certificates installed on its machine, so nobody in between can read its secret or the JDisc password.
Nothing extra has to be installed on the machine of the bridge.

If the bridge cannot reach the add-on, it keeps trying again, and its log says _The i-doit up jdisc bridge server is temporarily unavailable_.
Check the clock of the machine and its proxy and firewall.
If the problem stays, contact the i-doit support at [help@i-doit.com](mailto:help@i-doit.com).

## Run the bridge as a service

While the bridge is not running, the add-on cannot reach JDisc.
Installed as a service, the bridge runs in the background, starts with the machine, and restarts after a crash: a Windows service, a systemd service on Linux, or a launchd daemon on macOS.

Install it once, in the folder with the program and its registration file:

-   Linux and macOS: `sudo ./i-doit-up-jdisc-bridge-linux-x64 install`, with the name of your file, for example `i-doit-up-jdisc-bridge-macos-arm64`.
-   Windows: open the Command Prompt with **Run as administrator**, change to the folder, and run `.\i-doit-up-jdisc-bridge-windows-x64.exe install`.

Without administrator rights, the command stops and prints the complete command to run instead.
If macOS blocks the program, allow it in **System Settings → Privacy & Security** and run the command again.
`install` copies the program and the registration to their own folders, starts the service, and tells you whether the bridge is registered.
If it is not registered yet, it says _Waiting for the registration in i-doit up..._ and then _Registration successful._ as soon as the setup in i-doit up has registered it.
Afterwards you can delete the downloaded files.
Running `install` again updates the service of this bridge instead of adding a second one.
The service is named **i-doit up jdisc bridge (<first 8 characters of the bridge ID>)**.

| | Linux | macOS | Windows |
| --- | --- | --- | --- |
| Program | `/opt/jdisc-agent/<agent ID>/` | `/Library/Application Support/jdisc-agent/<agent ID>/` | `C:\Program Files\JDisc Agent\<agent ID>\` |
| Registration and JDisc connection | `/var/lib/jdisc-agent/<agent ID>/` | `/Library/Application Support/jdisc-agent/<agent ID>/data/` | `C:\ProgramData\JDisc Agent\<agent ID>\` |
| Runs as | System user `jdisc-agent` | root | Local System |
| Messages | `journalctl -u jdisc-agent-<agent ID>` | `/Library/Logs/jdisc-agent/<agent ID>.log` | Event Viewer, **Windows Logs → Application**, source "JDisc Agent" |

Only the service account and administrators can read the data folder, so the JDisc password is not readable for other users of the machine.
On Linux and macOS, the program and its folder belong to root, so the service cannot change its own program.

If the window shows _The i-doit up jdisc bridge runs in this window and is not installed as a service_, the program works, but it stops as soon as the window is closed or the machine restarts.
To make it a service, press Ctrl+C in that window and run the `install` command shown there with administrator rights.
The bridge stays registered.

### Check and control the service

-   `status` shows whether the service runs and starts with the machine, where its files and messages are, and whether the bridge is registered.
    Run it with administrator rights and the installed program, for example `sudo /opt/jdisc-agent/<agent ID>/jdisc-agent status`, or `"C:\Program Files\JDisc Agent\<agent ID>\jdisc-agent.exe" status` on Windows.
-   `start`, `stop`, and `restart` control the service.
    The system tools work too: `systemctl`, `launchctl`, or **Services** on Windows.
-   Follow the messages with `journalctl -u jdisc-agent-<agent ID> -f` on Linux or `tail -f /Library/Logs/jdisc-agent/<agent ID>.log` on macOS.
    On Windows, `sc query jdisc-agent-<agent ID>` shows the state.
-   `uninstall` stops and removes the service and its program.
    The registration and the JDisc connection stay, so installing again uses them.
-   `uninstall --purge` removes the registration and the JDisc connection too.
    On Windows, run `uninstall` from the downloaded file, because a running program cannot delete its own folder.

With several bridges on one machine, add `--bridge <bridge ID>` when the command cannot tell which one you mean.
Started without a command, or with `run`, the bridge runs in the console.

### Signed programs

The Windows programs are signed with Authenticode and the macOS programs with a Developer ID and notarized, so Windows SmartScreen and macOS Gatekeeper know the publisher.

## Registration file

**Registration file** in the **i-doit up jdisc bridge settings** downloads `i-doit-up-jdisc-bridge-registration.json` of this bridge again.
Download it again when the file is lost or when the i-doit support asks you to.
It stays the same bridge: its name, sync logs, schedules, and JDisc connection stay.
The file contains the secret of the bridge, so keep it like a password.

Put the file next to the program, replacing the old one, then:

-   As a service: run the install command in that folder again with administrator rights.
    The service takes the new file and starts again.
-   In a terminal or console window: start the program again.

## Use a proxy

The bridge can reach i-doit up through an HTTP proxy, for networks where the machine has no direct way out.
Give the proxy with `--proxy`:

-   As a service, recommended: `sudo ./i-doit-up-jdisc-bridge-linux-x64 install --proxy http://proxy.example.com:3128`.
    On Windows, run `.\i-doit-up-jdisc-bridge-windows-x64.exe install --proxy http://proxy.example.com:3128` in a Command Prompt opened with **Run as administrator**.
-   In a console: `./i-doit-up-jdisc-bridge-linux-x64 run --proxy http://proxy.example.com:3128`.
    A console run also takes the environment variable `JDISC_BRIDGE_PROXY` instead.

With credentials, put them into the address, for example `http://user:password@proxy.example.com:3128`.
Write characters such as `@` or `:` in them as `%40` and `%3A`.
Only HTTP proxies are supported, because the bridge asks them for a tunnel with `CONNECT`.
SOCKS proxies are not supported.

-   The connection to i-doit up goes through the proxy.
    When i-doit up runs over HTTPS, it stays encrypted end to end.
    The proxy must allow `CONNECT` to the host and port of the add-on.
-   The connection to JDisc does not go through the proxy.
    The bridge reaches JDisc directly in your network.
-   The service keeps the proxy in its data folder.
    Updating with `install` keeps it, `install --proxy <other address>` changes it, and `install --proxy none` removes it.
    `status` shows the proxy with the password hidden.
-   If the proxy wants credentials, the bridge says so (_asks for credentials (407)_).
    If the proxy cannot be reached or refuses the tunnel, the bridge names the proxy and keeps trying.

## Manage bridges in i-doit up

**Add-ons > JDisc** in the navigation lists your bridges with their status, version, and the time of the last successful sync.
Search the list with **Search**, sort it by a column header, and page through long lists.
The icons at the front of each row open the bridge, start a sync, schedule a sync, show the device list of the bridge, or delete the bridge.
**New i-doit up jdisc bridge** opens the setup steps for another bridge.

![The JDisc page with the button "New i-doit up jdisc bridge", the search field, and one bridge in the list with the action icons, the status "Online", and the version.](../../img/admin/jdisc/jdisc-bridge-list.png)

The bridge page shows the name and status of the bridge, the buttons **Start sync** and **Start discovery**, and the buttons **Sync profiles** and **Matching profiles**, which open those settings in a new tab.
The sidebar switches between these areas:

-   **Sync logs**: the past syncs of this bridge, see [Sync devices](syncs.md#sync-logs).
    The bridge page opens here.
-   **Device list**: all devices JDisc has discovered, see [Sync devices](syncs.md#browse-jdisc-and-sync-a-selection).
-   **Scheduled syncs**: the planned syncs of this bridge, see [Sync devices](syncs.md#scheduled-syncs).
-   **Discovery Info**: the state of the discovery on the JDisc server and its discovery jobs.
-   **i-doit up jdisc bridge settings**: the name of the bridge, its JDisc connection, and the registration file.

Each area is shown only with its right, see [JDisc rights](rights.md).

### Bridge status

| Status | Meaning |
| --- | --- |
| **Online** | The bridge is running and connected to JDisc. |
| **No connection to JDisc** | The bridge is running, but its JDisc connection is not set up or fails. |
| **Offline** | The bridge does not respond: it is not running or cannot reach the add-on. |
| **Inactive since** | The bridge has not responded for more than 30 days. |

A bridge that stops responding stays in the list and is not removed automatically.
Delete it when you do not need it anymore.
If it connects again, it is shown as online again and does not have to be registered again.
While the bridge list or a bridge page is open, the status is refreshed every 15 seconds.

### Bridge settings

**i-doit up jdisc bridge settings** has three sections:

-   **General** with the name of the bridge.
-   **JDisc server** with the host address, user name, password, port, and an optional CA certificate.
    **Check connection** in the header of the section tests the saved connection.
-   **Registration file**, see [Registration file](#registration-file).

![The area "i-doit up jdisc bridge settings" of a bridge with the button "Delete i-doit up jdisc bridge", the section "General" with the bridge name, the section "JDisc server" with host address, user name, port, the hidden password, and an empty CA certificate, the button "Check connection", and the start of the section "Registration file".](../../img/admin/jdisc/jdisc-bridge-settings.png)

Each value is edited on its own, like a field of a category: double-click it or click the pencil, change it, and confirm with the check mark or **Enter**.
The value is saved as soon as you confirm it.
The saved password is never shown or sent to your browser.
When you change the host address, **Password** opens below it, so the saved password is never sent to another server.
The connection is stored on the bridge, so it can be changed only while the bridge is online.
The toolbar holds **Delete i-doit up jdisc bridge**.

Deleting a bridge removes it in i-doit up, together with its sync logs and scheduled syncs, and changes nothing in JDisc.
A running bridge is told that it was deleted, stops working, and writes the command that removes it from the machine, for example `sudo /opt/jdisc-agent/<agent ID>/jdisc-agent uninstall --purge`.
A deleted bridge cannot be used again.

### Discovery Info

**Discovery Info** shows what JDisc is doing, read live from the JDisc server of the bridge and refreshed every 10 seconds.
It needs the right **View JDisc discovery info**.

-   Four cards: **Discovered devices**, **Process state**, **Avg scan speed**, and **Last discovery scan**.
-   **Device processing queue**: a banner while a discovery job runs, with its runtime, a progress bar, and **Stop**, then **Scanning now**, **Scheduled queue**, and **On-demand queue**.
-   **Configured discovery jobs**: every job of JDisc with **Job details**, **Status**, **Last execution**, **Duration**, and the **Discovered** and **Seen** devices of its last run.

![The area "Discovery Info" of a bridge with the cards "Discovered devices", "Process state", "Avg scan speed", and "Last discovery scan", the idle "Device processing queue", and the table "Configured discovery jobs" with two jobs and the button "Run now" in each row.](../../img/admin/jdisc/jdisc-discovery-info.png)

With the right **Start JDisc discovery jobs**, the column **Actions** offers **Run now** and **Stop**.
JDisc runs only one discovery job at a time.
While a job runs, the other jobs offer **Queue** instead of **Run now**, and the add-on starts the queued jobs one after the other.
**Remove from queue** takes a job out of the queue again.
If JDisc refuses to start a queued job, the job shows **Refused** with the reason until you remove it from the queue.
A job that is disabled in JDisc cannot be started or queued.
**Start discovery** at the top of the bridge page opens a dialog to select and start a discovery job.

JDisc runs the jobs on its own.
Syncing the result into i-doit up stays a separate step, with **Start sync** or a scheduled sync.
The JDisc user of the bridge needs the permission to control the discovery, see [What the JDisc user needs](#what-the-jdisc-user-needs).

## Update a bridge

The bridge does not update itself.
**Update available** next to the version in the bridge list or on the bridge page marks bridges older than the version the add-on offers.
The bridge stays registered and keeps its name, sync logs, schedules, and JDisc connection.

Click **Update available** to open the dialog **Update i-doit up jdisc bridge**:

1.  Download the new program with **Download the program** and choose the operating system the bridge runs on.
    Keep the registration file the bridge already has.
2.  Choose how the bridge runs: **Service**, or **Terminal or Windows process**.
3.  Run the commands the dialog shows, each with a copy button.
    For a service, the install command already names this bridge with `--bridge <bridge ID>`.

For a service, the install command replaces the program and restarts the service:

-   Linux and macOS: `chmod +x i-doit-up-jdisc-bridge-linux-x64`, then `sudo ./i-doit-up-jdisc-bridge-linux-x64 install`.
-   Windows: `.\i-doit-up-jdisc-bridge-windows-x64.exe install` in a Command Prompt opened with **Run as administrator**.
    If Windows SmartScreen blocks the new program, choose **More info → Run anyway**.

For a bridge that runs in a terminal or console window, stop it, replace the program in the same folder, and start it again from that folder.
After the update, the bridge list shows the new version as soon as the bridge is online again, and **Update available** disappears.

## Further readings

-   [JDisc add-on](../jdisc.md)
-   [Set up JDisc](setup.md)
-   [Sync devices](syncs.md)
-   [Troubleshooting JDisc](troubleshooting.md)
