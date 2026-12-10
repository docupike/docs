# Mobile UI

<!-- REVIEW (`cpm358`, 2026-12-09): new in i-doit up 4.0, written from the code of `4.0.0-rc.5` (mobile/, `docs/frontend/mobile.md`, `MobileController`, `MobileRedirectSubscriber`). Screenshots from the documentation instance (4.0.0-rc.4 with license mock, 2026-12-09). Checked again and extended on 2026-12-10 (menu Object groups, Filters, multi-value categories, Network, Account; second screenshot with a 390 × 844 phone viewport). The sources of the mobile frontend (`mobile/`) are not part of the rc.5 export used on 2026-12-10; the additions come from the instance. -->

i-doit up has its own user interface for phones and tablets.
With the mobile UI you search and open objects, browse locations and networks, edit entries, and create objects on the go.
This page explains how to open the mobile UI, what you can do with it, and where its limits are.

## Requirements

- Your license must include the metric **Mobile UI**, see [Licenses](../admin/licenses.md#metrics-of-i-doit-up).
    Without it, the mobile UI shows _The mobile UI is not part of your license_ and a link **Open the desktop UI**.
- The mobile UI needs a connection to i-doit up.
    You cannot edit data offline.

<!-- REVIEW (open with Martin): in which products or plans the metric Mobile UI is included. The status sheet says "Cloud: not applicable", the code makes it a licensed feature for every instance. -->

The mobile UI has no rights of its own.
You see and change exactly what your rights allow in the desktop UI.

## Open the mobile UI

When you open i-doit up on a phone, it switches to the mobile UI automatically.
You can also open it directly by adding `/m/` to the address of your instance, for example `https://up.example.com/m/`.

To choose the interface yourself, add `?ui=mobile` or `?ui=desktop` to the address.
i-doit up remembers the choice on this device for one year (cookie `docu_ui`).

!!! note "iPad"
    iPads report themselves as desktop computers, so i-doit up does not switch to the mobile UI automatically.
    Open `/m/` or add `?ui=mobile` once.

The desktop UI has no link to the mobile UI.

## Navigation

The mobile UI has four areas, on phones as tabs at the bottom of the screen:

| Area | What you do there |
|---|---|
| **Finder** | Search objects by title, filter them, and open them. |
| **Locations** | Browse the location tree and the objects in each location. |
| **Network** | Browse your networks and create new ones with **Create network**. |
| **Account** | Choose the **Language**, the **Colour scheme**, and the **Display density**, switch to the desktop UI with **Switch to desktop version**, and log out with **Log out**. |

The menu icon at the top left opens **Object groups**: your [collections](basics/collections.md) with the number of objects in each.
The avatar at the top right shows your initials.

![Three screens of the mobile UI on a phone, with the tab bar Finder, Locations, Network, and Account at the bottom. Left: the Finder with the button "Create object", the field "Search by title…", the button "Filters", quick filters for object classes, and the results with their lifecycle status. Middle: Locations with the button "Create object" and the list of locations, each with the number of objects inside. Right: the object page of a server with its class, its status, the General section, and the list of categories.](../img/user/mobile.png)

![Four screens of the mobile UI on a phone. First: the menu "Object groups" with the collections Contact, Display Device, End user system, Hardware, Information, Infrastructure, Input output device, Location, Network, Network device, Protection system, Software, and Supply and their number of objects. Second: the panel Filters with the sections "Object class" and "Lifecycle status" and the buttons "Clear all" and "Show results". Third: the multi-value category CPU of the server SRV-RZ01-U01 with "Showing 2 of 2", the button "New entry", and two entries with Model, Clock speed, and Cores, each with an arrow, a pencil, and a menu icon. Fourth: Account with the user, the fields Language, Colour scheme, and Display density, and the buttons "Switch to desktop version" and "Log out".](../img/user/mobile-more.png)

## Find objects

The **Finder** opens after login.

- Type into **Search by title…** to search objects.
- Tap a class below the search field to show only objects of this class.
- Tap **Filters** to filter by **Object class**, **Lifecycle status**, or **Title or description contains**, then tap **Show results**. **Clear all** removes the filters.
- Without a search, the Finder shows the objects you opened last under **Recently viewed**.
- The list shows 25 objects at a time; tap **Load more** for the next ones.

Each result shows the name, the class, and the lifecycle status of the object.

Tap an object to open it.

## Edit an object

On the object page you see its categories.
You edit one entry at a time:

1. Open the category and the entry you want to change.
2. Change the values and tap **Save**.

In a multi-value category, such as **CPU**, the page shows _Showing 2 of 2_ (with the actual numbers) and one card per entry.
Tap the arrow to open an entry, the pencil to edit it, or the menu icon for more actions.
Tap **New entry** to add an entry.

You can also delete entries with **Delete entry**, upload files, and add or rename the options of dialog fields.

Some fields and categories have a special editor that exists only in the desktop UI.
They are marked _Read only_ or _Not editable in the mobile app_ and offer **Open in desktop version**.
Archived objects cannot be changed in the mobile UI.

## Browse locations

**Locations** lists the locations at the top level, each with the number of objects inside (_3 objects inside_).
Tap a location to see the locations and objects in it.

## Networks

**Network** shows the page **Networks** with

- **Create network**, which creates a network,
- **Sections**, the network sections,
- **All networks**, the networks with their address range, for example _Clients Arbeitsplätze (10.0.16.0/22)_,
- **Usage of IP addresses**: **Total**, **In DHCP scopes**, and **Not in DHCP scopes**, each with used and free addresses.

Tap a network to open it.
For the desktop view of networks, see [IP address management](basics/ipam.md).

## Account settings

| Setting | Values | Description |
|---|---|---|
| **Language** | **English**, **German** | Language of the mobile UI. |
| **Colour scheme** | **Auto**, **Light**, **Dark** | **Auto** follows your device's light or dark setting. |
| **Display density** | **Standard**, **High** | **High** fits each attribute on one line: name on the left, value on the right. |

**Switch to desktop version** opens the desktop UI; **Log out** logs you out.

## Create an object

1. Tap **Create object** in the **Finder** or in **Locations**, or tap **Create here** in a location to create the object directly there.
2. Step 1: choose the object type.
3. Step 2: enter a **Title** and, if needed, choose a **Location**.
4. Tap **Create object**.

## Limits

The mobile UI does not cover everything the desktop UI offers:

- No bulk editing of several objects or categories.
- No offline editing.
- Pages that do not exist in the mobile UI yet show _This page isn't available in the mobile app yet_ and offer to open the desktop version.

## For administrators of self-hosted instances

The automatic switch to the mobile UI can be turned off with `DOCU_MOBILE_REDIRECT=0` in the `.env` file.
The mobile UI then stays reachable at `/m/`.

## Further readings

- [Licenses](../admin/licenses.md)
- [Objects](basics/objects.md)
- [Locations](basics/locations.md)
- [Rights and permissions](../admin/rights-and-permissions.md)
