# JDisc add-on

The JDisc add-on connects i-doit up to JDisc Discovery and brings the devices JDisc has discovered into your CMDB.
This page describes how the add-on works, what it needs, and where it appears in i-doit up.
The other pages of this section describe the setup, the syncs, the profiles, and the rights in detail.

## How the add-on works

The add-on runs as a separate service next to i-doit up.
A small program, the **i-doit up jdisc bridge**, runs in your network next to JDisc and passes the requests of the add-on to JDisc.

-   The bridge opens one outgoing, encrypted WebSocket connection to the add-on, usually on port 443.
    Nothing has to reach the bridge from outside, and JDisc does not have to be reachable from the internet.
-   The bridge reads JDisc through the GraphQL API of JDisc with a JDisc user that you enter during the setup.
-   A sync reads the devices from JDisc through the bridge and writes them to i-doit up as objects.
    A sync profile decides which devices are synced into which class.
    A matching profile decides whether a device already exists as an object.
-   For every object a sync writes, the add-on records which JDisc device, person, or application it belongs to.
    These records are kept per tenant, bridge, and JDisc ID, so two bridges for two JDisc servers never mix up their devices.

You can run several bridges, for example one per JDisc server.
Deleting a bridge in i-doit up changes nothing in JDisc.

## Requirements

-   i-doit up with a license that contains the JDisc add-on, see [License](#license).
-   A JDisc Discovery server.
-   JDisc has discovered devices already.
    With an empty JDisc there is nothing to sync.
-   A JDisc user that may use the JDisc API, see [What the JDisc user needs](jdisc/bridge.md#what-the-jdisc-user-needs).
-   A Windows, Linux, or macOS machine for the bridge, ideally the JDisc server itself, see [Where to run the bridge](jdisc/bridge.md#where-to-run-the-bridge).
    On Linux, the bridge needs glibc 2.28 or later (for example RHEL 8, Debian 10, Ubuntu 20.04) and systemd to run as a service.
-   An outgoing connection from the machine of the bridge to the WebSocket address that the setup shows, usually on port 443.
    Ask your firewall team to allow it before you set up the bridge, or use an HTTP proxy, see [Use a proxy](jdisc/bridge.md#use-a-proxy).
-   Enough room in the object limit of your subscription.
    Every synced device is an object, and so are applications, operating systems, networks, persons, databases, VLANs, clusters, and Kubernetes namespaces and workloads.

## License

The license of your i-doit up must contain the JDisc add-on.
The add-on works only while the license contains it.
The add-on checks the license with every request from i-doit up.

Without the license:

-   Every page of the add-on shows **The JDisc add-on isn't licensed** with a button **Open licenses**.
    The JDisc widget on objects shows the same in one line.
-   Scheduled syncs do not run.
    Each due run is recorded as not run, without an e-mail.
-   No bridge can connect.

Nothing is deleted: bridges, profiles, schedules, sync logs, and the synced objects stay.
As soon as the license contains the add-on again, everything works again.
The bridges reconnect by themselves, and schedules run at their next time.

## Where JDisc appears in i-doit up

After the add-on is installed:

-   **JDisc** appears in the i-doit up menu.
    It opens the list of bridges, or the setup of the first bridge.
-   The group **JDisc** appears at the bottom of the settings sidebar with **Sync Profile** and **Matching Profile**.
-   Nine add-on rights appear, see [JDisc rights](jdisc/rights.md).
-   The **JDisc** widget appears on objects, see [JDisc objects and widget](jdisc/objects.md).

The add-on follows the language of i-doit up, English or German.
The JDisc entries in the menu, in the settings sidebar, and in the rights settings stay English, also on a German user interface.
Names from JDisc and i-doit up, such as device types, classes, and categories, are not translated.

## Before users start

1.  Install the add-on, see [Install and set up JDisc](jdisc/setup.md).
2.  Set up the first bridge with the setup wizard.
3.  Grant the JDisc rights to the users who work with the add-on.
    The admin role receives all rights of the add-on automatically.
4.  Check the estimate before the first sync, see [Sync devices](jdisc/syncs.md).

The preset profiles work without any settings, see [Sync and matching profiles](jdisc/profiles.md).

## Further readings

-   [Install and set up JDisc](jdisc/setup.md)
-   [i-doit up jdisc bridge](jdisc/bridge.md)
-   [Sync devices](jdisc/syncs.md)
-   [Sync and matching profiles](jdisc/profiles.md)
-   [JDisc objects and widget](jdisc/objects.md)
-   [JDisc rights](jdisc/rights.md)
-   [Troubleshooting JDisc](jdisc/troubleshooting.md)
-   [Add-ons](addons.md)
