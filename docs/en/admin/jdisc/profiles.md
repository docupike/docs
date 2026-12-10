# JDisc sync and matching profiles

<!--alex disable blacklist whitelist-->

Every JDisc sync uses two profiles: a sync profile and a matching profile.
This page describes the preset profiles, how to edit sync profiles and matching profiles, and how to export and import sync profiles.
How to start a sync with them is described in [Sync JDisc devices](syncs.md).

## Where to find the profiles

The JDisc settings are part of the i-doit up settings.
Open the user menu, select **Settings**, and find the group **JDisc** at the bottom of the left sidebar:

-   **Sync Profile** decides which JDisc devices are synced and into which i-doit up class.
    It needs the right **Manage sync profiles**.
-   **Matching Profile** decides how a JDisc device is recognized as an object that already exists in i-doit up.
    It needs the right **Manage matching profiles**.

You only see the areas you have the right for.
The buttons **Sync profiles** and **Matching profiles** on a bridge page open the same areas in a new tab.

## Preset profiles

When the add-on is registered, it creates two profiles, so the first sync works without setting anything up: **Preset Sync Profile** and **Preset Matching Profile**.
Both are marked **Preset** in their lists.
They are ordinary profiles: edit, duplicate, or delete them like any other.
When a list has no profile left, it shows **Create preset profile**, which creates the profile again.

The **Preset Sync Profile** has every setting switched on:

-   Every available information domain, with the suggested mappings of these domains.
-   Every category.
-   Every user type on the **Users** tab.
-   The software filter **Software objects limit** with 100.

What an update of the add-on brings, such as new categories or new suggested mappings, is added to the **Preset Sync Profile** once.
A category you switch off or a domain you clear afterwards stays off.

The **Preset Matching Profile** compares the serial number, the MAC addresses, and the object title with class, in this order, with the IP addresses deciding between candidates.

Software and users create many objects, so check the estimate before the first sync, or clear those domains in the profile.

### Which profile is preselected

The start sync dialog, the matching preview, and **Sync now** in the object widget preselect the profile you chose last in this browser.
If it was deleted or you never chose one, the preset profile is preselected, and if there is none, the first profile.
Scheduled syncs keep the profiles they were saved with.

## Sync profiles

A sync profile decides which JDisc devices are synced and into which i-doit up class each of them ends up.
You can have several, for example one for all devices and one for servers only.
The **Sync Profile** area lists your sync profiles.
Click **New profile** to create one, the pencil to edit one, or the copy icon to duplicate one.

The editor shows one area at a time, chosen with the tabs at the top:

-   **General**: the name, which must be unique, and an optional description.
-   **Information domains**: the information domains, one card each.
-   **Device mapping**: which i-doit up class each JDisc device type is synced into.
-   **Categories**: which categories the sync writes for each device.
-   **Software filter**: only shown while the software domain is selected.
-   **Users**: only shown while the users domain is selected.

For most profiles, you only need **General** and **Information domains**: the selected domains bring suggested mappings that fit most cases.
**Save** stores the profile, and you stay in the editor.

The device types, counts, and users the editor shows are read from JDisc through an online bridge every 6 hours.
With several online bridges, **Preview data from** chooses which bridge the previews read from, and **Reload data** reads them again.

### Information domains

Each information domain is a fixed set of rules for a group of JDisc device types, for example **Servers and clients**, **Virtualization**, **Network devices**, **Storage systems**, **Printers and peripherals**, **Mobile devices**, **Telephony**, **Power and facility**, **Audio, video and surveillance**, **Appliances**, and **Industrial and building automation**.
Click a card to select it and again to remove it.

Some domains do more than map devices:

-   **Software and software assignments** syncs the installed applications as **Application** objects and assigns them to the devices.
    Selecting it also selects **Servers and clients** and **Virtualization**.
-   **Users** syncs the users JDisc knows as persons.
-   **Cloud** and **Containerization** need classes that the add-on creates, see [JDisc objects and widget](objects.md#classes-and-categories).
-   **Cabling and ports** syncs the network ports of the devices and the cable connections between them.

i-doit up has no class for many small devices and accessories, so several of them get the general class **Appliance**.
Change the class of such a mapping if you have a better one, or clear the domain if you do not want these devices in i-doit up.

### Device mapping

For every device type of a selected domain, a mapping to the best-fitting i-doit up class appears, for example Server to Server or Printer to Printer.
Each mapping shows the JDisc device type, its information domain, the operating system filter, the i-doit up class, the location, and the lifecycle stage.

-   **Suggested** mappings come from the selected information domains.
    They cannot be edited or removed, but **Duplicate as own mapping** creates an editable copy above them.
-   Own mappings are the ones you add or duplicate, and you can change and remove them freely.
-   **Add mapping** maps any JDisc device type, not only the suggested ones.
-   **Reset to suggested mapping** replaces all mappings with the suggestions for the selected domains.

The list is checked from top to bottom, and the first matching mapping decides the class.
Put mappings without a filter below the filtered ones of the same device type, for example:

-   Desktop, filter `^Linux.*`, to Server.
-   Desktop, filter `^Windows.*`, to Client.
-   Desktop, no filter, to Client for all other desktops.

The operating system filter is a regular expression that is compared with the operating system name JDisc reports, without regard to upper and lower case.
An empty filter matches every operating system.
Device types without a mapping are not synced.

The **Notes** column marks mappings that need attention:

-   **Fallback class**: no i-doit up class fits, so the mapping uses Client.
    Check these mappings.
-   **Unknown to JDisc**: no bridge knows the device type of the mapping, for example because it was renamed in a JDisc update.
-   **Location missing** or **Lifecycle stage missing**: the chosen location or lifecycle stage no longer exists in i-doit up.

A mapping can also set the **Location** and the **Lifecycle stage** of the objects it syncs.
Both are set when the sync creates an object, and existing objects keep what you set in i-doit up.
Select **Also overwrite on existing objects at every sync** to write the value to existing objects too.

JDisc lists containers and pods as device types of their own.
The add-on does not sync them as objects: containers become entries of the category **Containers** on their host, and pods become entries of the category **Pods** on their Kubernetes workload.
Devices JDisc could not identify get no suggested mapping.
Give JDisc the credentials for these devices, so that they get their real device type after the next discovery.

### Check CMDB structure

The sync writes a category only on objects whose class has it.
**Check CMDB structure** on the **Device mapping** tab lists the classes the profile writes, with the categories they lack, so you can assign them.
The add-on never changes the categories of an existing class by itself.

### Categories

The tab **Categories** chooses which categories the sync writes for each device, for example Model, CPU, Memory, Host address, Host name, Network ports, and Operating system.
The info icon of each category card says what it takes from JDisc.
Some categories create objects of their own:

-   **Operating system** creates one object of class Operating system per family and version.
-   **Networks** creates one object of class Network per network JDisc knows.
-   **Kubernetes** creates objects for the Kubernetes clusters, namespaces, and workloads JDisc knows, in syncs of all devices.
-   **Contacts (primary user)** writes the primary users of a device as contacts with the role User.
    It needs the users domain.
-   **User accounts** writes the local and system accounts of a device as entries on the device itself.

When the lookup is switched on in JDisc, JDisc finds end-of-life data for operating systems and applications.
The sync writes the dates and a support status (Supported, Security only, End of life, or Unknown) into **Installed OS** and **Installed software**.
The status is computed for the day of the sync.

### Software filter

When the software domain is selected, three filters on the tab **Software filter** limit the applications:

1.  **Whitelist** keeps the matching names, for example `Microsoft *`.
    An empty list keeps all applications.
2.  **Blacklist** removes the matching names, for example `lib*` or `*-dev` to leave out Linux libraries and development packages.
3.  **Software objects limit** keeps only the given number of the remaining applications, those installed on the most devices first.
    Leave it empty for no limit, or enter 1 to 10,000.

Applications left out are neither created as **Application** objects nor assigned to any device.
To add many values at once, click the arrow of **Add**, then **Add multiple**, and paste the values one per line.

### Users

When the users domain is selected, the tab **Users** chooses which kinds of JDisc users the sync writes as persons, for example Microsoft Entra ID users, directory users (Active Directory, LDAP), or the users of a cloud service such as Amazon Web Services.
A badge on each card says how many enabled users JDisc has of that type.
A user is recognized as an existing person by the e-mail address, then by the name.
Disabled users are not created, and users are only synced by a sync of all devices.

## Export and import sync profiles

Sync profiles can be saved to a file and read into the same or another i-doit up, for example to move them from a test to a production system.
You need the right **Manage sync profiles**.

-   **Export**: select the profiles in the **Sync Profile** list and click **Export selected**.
-   **Import**: click **Import** and choose the file, a `.json` file of up to 1 MB.
    Before anything is saved, the dialog lists every profile of the file with what the import will do.

When a profile with the same name exists, choose **Import as new profiles** or **Replace the existing profiles**.
Replacing keeps the name of the existing profile, whether it is the preset, and its scheduled syncs.
Classes are found again by their ID or title, locations and lifecycle stages by their title.
An imported profile never becomes the preset.
Up to 200 profiles fit into a list.

## Matching profiles

A matching profile decides whether a JDisc device is an object that already exists in i-doit up.
If it is, the existing object is updated, otherwise a new object is created.
This prevents duplicates.

The editor has these sections: **General**, **Matching attributes**, **Device families**, **Blacklist**, and **Additional options**.

### Matching attributes

The switched-on attributes are checked from top to bottom:

| Attribute | Good to know |
| --- | --- |
| Serial number | Very reliable for physical hardware, often missing or unstable on virtual machines. |
| MAC address | Reliable for physical network cards. Virtual, VPN, Docker, and Hyper-V adapters are ignored. |
| Object title + object class | The device name and its i-doit up class must both match. A short name matches its full name, for example `srv01` and `srv01.example.com`. |
| IP address | Changes over time and is reused, so it is only used to break ties and never matches on its own. |

The first attribute that finds exactly one object decides.
If it finds several objects, the next attributes narrow them down.
If several objects are still left, the object the add-on recorded for the device decides.
Without a record, the device is **Ambiguous** and is skipped.
Change the order with the arrow buttons or by dragging, and switch attributes on or off with the checkbox.
At least one attribute must be on.

### Device families

-   **Hardware and virtual machines** are matched by the order of the matching attributes, then by the object the add-on recorded for the device.
-   **Cloud resources** are matched by the ID the cloud provider gives them while **Match cloud resources by their JDisc resource ID** is on, which is the default.
-   **Kubernetes services** are matched by their Kubernetes UID while **Match Kubernetes services by their JDisc resource ID** is on, which is the default.

### Blacklist and additional options

Placeholder values such as "To be filled by O.E.M." or "N/A" are always ignored.
Add values that many of your devices share, because they would wrongly merge different devices:

-   **Serial number blacklist**: up to 500 serial numbers.
-   **MAC address blacklist**: up to 500 MAC addresses in any common notation.

Under **Additional options**, switch on **Ignore private IP addresses** when the same private ranges (10.x, 172.16 to 31.x, 192.168.x) are used at several sites.

### Preview matching

**Preview** next to the title of the profile shows what a sync would do with the current settings, including unsaved changes, without changing anything in i-doit up.
Choose an online bridge and a sync profile.
**Outcome** shows per device whether the sync would **Update** an existing object, **Create** a new one, or skip it as **Ambiguous**.
**Matched by** names the attribute that found the object, and **Only what needs attention** keeps the devices whose class differs and the ambiguous ones.

## Further readings

-   [JDisc add-on](../jdisc.md)
-   [Sync JDisc devices](syncs.md)
-   [JDisc objects and widget](objects.md)
-   [JDisc rights](rights.md)
