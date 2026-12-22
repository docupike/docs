# JDisc objects and widget

<!--alex disable failed-->

The objects a sync writes are ordinary i-doit up objects that are marked as coming from JDisc.
This page describes the tag and the widget of these objects, the classes and categories the add-on creates, and the collection **JDisc**.

## Objects from JDisc

Every object the sync creates or updates gets the tag **JDisc**, so you can find and filter JDisc objects in i-doit up.
This includes the **Application** and **Person** objects of the information domains, and the operating system, network, and VLAN objects the sync writes.
Your own tags stay.

### Start over

To start over, filter the objects in i-doit up by the tag **JDisc** and delete them there.
Before you delete by tag, keep in mind:

-   Objects that existed before and that the sync matched and updated carry the tag too.
    Check the list and leave out the objects you want to keep.
-   The tag also marks the **Application** and **Person** objects of the information domains, and the operating system, network, and VLAN objects.
-   Classes, categories, and profiles the add-on created stay.
    The next sync creates the objects again.

## The JDisc widget

On the object page, open **Widgets** and expand **JDisc**, see [Object details page](../../user/basics/object-details.md#widget-area).
The widget shows:

-   **Managed by JDisc** or **Not linked to JDisc** in the header, also while the widget is collapsed.
    The info icon names the JDisc device ID and explains that the next sync overwrites the data it writes for this object.
-   **Last sync**: when the last sync of this device ended.
    Before the first sync, it says **Not synced yet**.
-   **Result**: **Successful**, **Not synced** when the device was skipped, or **Failed**, and what happened to the object: **Created**, **Updated**, or **Unchanged**.
    The info icon gives the reason or the details.
-   **Bridge**: the bridge that reaches the device, with its status.
-   **OS support**: the support status of the operating system, once a sync with the category Operating system has run and JDisc has end-of-life data.

![The widget "JDisc" of the object "SW-DIST-01" with the badge "Managed by JDisc", the icons to open the device in JDisc and to open the sync log, the button "Sync now" with "More sync options", the last sync, the result "Successful" and "Unchanged", and the bridge with the status "Online".](../../img/admin/jdisc/jdisc-widget-linked.png)

The widget has these actions:

-   **Open in JDisc** opens the device in the JDisc web client in a new tab.
    You need to be logged in to JDisc, and the bridge that synced the object must be online.
-   **Open sync log** opens the sync log of the last sync.
    It needs the right **Manage JDisc settings**.
-   **Sync now** syncs this one device with the chosen profiles.
-   **More sync options**, then **Discover and sync**, lets JDisc scan the device again first and then syncs it.
    The JDisc user of the bridge needs the JDisc permissions **DiscoverSingleDevice** and **ControlDiscovery**, see [What the JDisc user needs](bridge.md#what-the-jdisc-user-needs).

**Sync now** and **Discover and sync** need the rights **Start JDisc syncs on objects** and **Start JDisc syncs**.
A dialog asks for the sync profile and the matching profile first.
If the matching profile ties the JDisc device to another object or would create a new one, the device is skipped.
For an object that was never synced, the widget searches the JDisc of every online bridge by title, computer name, MAC address, and IP address; if it finds several devices, choose the right one.
The last sync and its result come from the newest sync log of the bridge, so syncs started from a schedule, with **Start sync**, or from the widget all count.

Objects that are not linked to JDisc show the badge **Not linked to JDisc** and the text "This object was not found in JDisc".
Without an online bridge, **Sync now** and **More sync options** are unavailable on these objects.

![The widget "JDisc" of the object "srv-app-03" with the badge "Not linked to JDisc", the unavailable button "Sync now", and the text "This object was not found in JDisc".](../../img/admin/jdisc/jdisc-widget-not-linked.png)

You can still edit an object that comes from JDisc.
The next sync replaces the data that JDisc writes; everything else stays as you set it.

## Classes and categories

i-doit up has no classes for tablets, cloud resources, containers, and Kubernetes namespaces and workloads.
The add-on creates them, together with categories for the data JDisc documents about them and about users, without a step of yours:

-   When the add-on is set up, before it creates the preset profiles.
-   At the start of every sync, if one is missing.
    The sync log names the classes and categories it created.

| Class | Domain | JDisc device types |
| --- | --- | --- |
| Tablet | Mobile devices | Tablets |
| Cloud virtual machine | Cloud | Cloud virtual machines, Amazon EC2 and Google Cloud instances, Amazon WorkSpaces clients |
| Cloud service | Cloud | Cloud services such as functions, gateways, load balancers, databases, and Redis caches |
| Cloud storage | Cloud | Cloud storage services and Amazon S3 buckets |
| Cloud Kubernetes service | Cloud | Managed Kubernetes services |
| Container | Containerization | Cloud container instances |
| Kubernetes service | Containerization | Kubernetes services |
| Kubernetes namespace | Containerization | Kubernetes namespaces |
| Kubernetes workload | Containerization | Kubernetes workloads |

A class with the same name that already exists in i-doit up is used instead.

Users become objects of the built-in class **Person**, which the add-on never creates.
The add-on creates the categories **Directory account** and **Used devices** but does not assign them to **Person**.
**Check CMDB structure** in the sync profile proposes them, or assign them in the class settings of i-doit up.

Which categories a class has is up to you.
The add-on never changes the categories of a class that exists, neither when it is set up nor at the start of a sync.
Only classes the add-on creates get its categories assigned.
The standard device classes of i-doit up, such as Virtual machine, Server, Switch, and Printer, are never created or changed.

Creating classes and categories needs no right of its own.
If something cannot be created, the sync log says why, and the sync continues.
Classes and categories the add-on created can only be changed or removed in the CMDB settings of i-doit up, see [Create custom classes](../custom-classes.md).
They stay when you no longer use them.
If you delete a class or category that a sync still needs, the next sync creates it again.

### JDisc collection

The add-on keeps a collection named **JDisc** in i-doit up, so you find all classes the JDisc sync uses in one place, see [Manage classes and collections](../class-collection-management.md).
It contains:

-   The classes the add-on created or reused.
-   Every class a sync profile maps devices to.
-   **Application**, if a profile syncs software, and **Person**, if a profile syncs users.

The collection is updated when a sync creates classes and when you save a sync profile.
The add-on only adds classes: classes you removed come back with the next update if the sync still uses them, and classes you added yourself stay.

## Further readings

-   [JDisc add-on](../jdisc.md)
-   [Sync and matching profiles](profiles.md)
-   [Sync JDisc devices](syncs.md)
-   [JDisc rights](rights.md)
