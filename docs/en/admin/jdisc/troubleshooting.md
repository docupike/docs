# Troubleshooting JDisc

<!--alex disable failed-->

When the JDisc add-on cannot do what you asked, it says what went wrong and what you can do.
This page lists the messages of the add-on, the reasons a device was not written, and how to collect a debug log for the i-doit support.

## When JDisc cannot be reached

The device list, **Discovery Info**, the estimate, and the matching preview read their data from JDisc through the bridge.
When that fails, the page shows the problem, **What went wrong**, and **What you can do**, with the buttons **Open JDisc server settings** and **Try again**.
If a sync or a discovery cannot start because of such a problem, an error notification says how to solve it and offers a button to the place to solve it, mostly **Open JDisc server settings**.
This notification stays open for 30 seconds.

| Shown | What it means | What to do |
| --- | --- | --- |
| **JDisc refused the login** | The user name or the password of the JDisc connection is wrong, or the JDisc user is locked or may not use the JDisc API. | Correct them in **JDisc server** of the bridge settings, click **Check connection**, then **Try again**. |
| **The JDisc server's certificate isn't trusted** | The bridge does not trust the certificate of the JDisc server. | Add the CA certificate of the JDisc server in the settings, or use the host name the certificate is issued for. |
| **The JDisc server can't be reached** | The host address or port is wrong, JDisc is not running, or a firewall blocks the connection. | Check host address and port, and that JDisc runs and is reachable from the machine of the bridge. |
| **No JDisc server is set up** | The bridge has no JDisc connection yet. | Enter the JDisc server in the settings and check the connection. |
| **JDisc rejected the request** | The bridge reached JDisc, but JDisc did not accept the request. | Check the connection in the settings, then the version of JDisc and the rights of the JDisc user. |
| **The i-doit up jdisc bridge doesn't answer** | The bridge is not running or cannot reach i-doit up. | Start the bridge or its service. |

Opening the bridge settings needs the rights **Manage i-doit up jdisc bridges** and **Manage JDisc settings**.

## When the matching preview cannot compare

If i-doit up returns fewer objects than it has, the matching preview says so, for example _i-doit up returned 527 of 528 objects, so the preview can't compare reliably_.
Either i-doit up was busy, for example during a sync, or your i-doit up user may not read every object.
Start the preview again later, or ask an i-doit up administrator for the right to read all objects.

## When a settings page cannot load

If a settings page takes longer than 10 seconds, it says **Loading takes longer than usual** and offers **Try again**.
After 30 seconds without an answer, it stops waiting and names what went wrong:

| Shown | What it means | What to do |
| --- | --- | --- |
| **The JDisc add-on doesn't answer** | The add-on did not answer in time, for example while it starts after an update. | Wait a minute and click **Try again**. If it still does not answer, contact the i-doit support at [help@i-doit.com](mailto:help@i-doit.com). |
| **You can't open this page** | You lack the right named in the message. | Ask an administrator for that right, then reload the page. |
| **The i-doit up jdisc bridge doesn't answer** | The page needed a bridge that is offline or does not respond. | Check on the machine of the bridge that it runs and can reach i-doit up. |
| **JDisc rejected the request** | The bridge reached JDisc, but JDisc refused the request. | Check the JDisc connection of the bridge and that the JDisc server runs. |
| **The page couldn't be loaded** | Another error. | Try again and reload the page. If it stays, give the message to your administrator. |

When a bridge runs an older version than the add-on, the message also says so, because an outdated bridge can answer in a way the add-on does not expect.
Update the bridge, see [Update a bridge](bridge.md#update-a-bridge).

Other requests of the add-on stop waiting after 150 seconds at the latest and then say that the add-on did not answer in time.

## A sync failed

When a sync failed, the **Overview** of its sync log says **What went wrong** and what you can do:

-   JDisc refused the login, does not trust the certificate, or cannot be reached: correct the JDisc connection in the bridge settings and start the sync again.
-   The bridge did not answer: start the bridge or its service.
-   i-doit up did not answer in time: start the sync again later.
-   The user who started the sync may not create or change objects in i-doit up: ask an i-doit up administrator for the CMDB rights, or start the sync as a user who has them, see [JDisc rights](rights.md#the-add-on-acts-as-you).
-   The user of a schedule may not read all objects in i-doit up: ask an i-doit up administrator for that right, or let a user who has it save the schedule.
-   An internal error of the add-on or any other error: start the sync again.
    If it fails again, send the downloaded log to the i-doit support at [help@i-doit.com](mailto:help@i-doit.com).

## A device was not written

A device that could not be written is listed as **Failed** in the sync log, with the reason and what happens next:

| Reason in the log | What it means |
| --- | --- |
| _i-doit up refused the change (no right for this object)_ | Your user may not change this object or category in i-doit up. |
| _i-doit up refused the change: no right to create objects of class Server_ | Your user may not create objects of that class. |
| _i-doit up refused the change_ | i-doit up did not accept the data for another reason. |
| _i-doit up stopped processing the request; its PHP worker probably ran out of memory or time. The next sync tries again_ | i-doit up ran out of memory or time for this device. |
| _i-doit up didn't answer in time. The next sync tries again_ | i-doit up was too slow. |
| _i-doit up couldn't be reached. The next sync tries again_ | There was no connection to i-doit up. |
| _i-doit up couldn't process the request. The next sync tries again_ | Another error occurred inside i-doit up. |

When i-doit up does not answer a request, the add-on sends it again twice before it logs the device as failed.
For devices with many installed applications, ask the i-doit up administrator to raise the PHP memory limit, or leave out applications with the software filter of the sync profile.
Other devices are not affected, and the next sync tries the device again.

## Debug logging for support

If the i-doit support asks for a debug log of the bridge, start the bridge with debug logging:

-   In a console, `run --debug` prints the debug lines, marked `[debug]`, for example `./i-doit-up-jdisc-bridge-linux-x64 run --debug`.
    Add `--debug-file <file>` to write them to a file too.
    The environment variable `JDISC_AGENT_DEBUG=1` does the same as `--debug`.
-   As a service, install the bridge with `install --debug`.
    The service then writes `i-doit-up-jdisc-bridge-debug.log` to the data folder of the bridge.
    At 10 MB, the file is renamed to `i-doit-up-jdisc-bridge-debug.log.1` and a new file starts.
-   `status` says whether debug logging is on and where the file is.

Passwords and tokens are replaced by `***` in the debug log.
Use `--debug bodies` only when the i-doit support asks for it, because it also writes the replies of JDisc, which contain your inventory data.

## Further readings

-   [JDisc add-on](../jdisc.md)
-   [i-doit up jdisc bridge](bridge.md)
-   [Sync JDisc devices](syncs.md)
-   [JDisc rights](rights.md)
