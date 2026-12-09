# Mobile UI

<!-- REVIEW (`cpm358`, 2026-12-09): new in i-doit up 4.0, written from the code of `4.0.0-rc.5` (mobile/, `docs/frontend/mobile.md`, `MobileController`, `MobileRedirectSubscriber`). Screenshots from the documentation instance (4.0.0-rc.4 with license mock, 2026-12-09). -->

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
i-doit up remembers the choice on this device.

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

![Three screens of the mobile UI on a phone, with the tab bar Finder, Locations, Network, and Account at the bottom. Left: the Finder with the button "Create object", the field "Search by title…", the button "Filters", quick filters for object classes, and the results with their lifecycle status. Middle: Locations with the button "Create object" and the list of locations, each with the number of objects inside. Right: the object page of a server with its class, its status, the General section, and the list of categories.](../img/user/mobile.png)

## Find objects

The **Finder** opens after login.

- Type into **Search by title…** to search objects.
- Tap **Filters** to filter by **Object class**, **Lifecycle status**, or text in title or description, then tap **Show results**.
- Without a search, the Finder shows the objects you opened last under **Recently viewed**.

Tap an object to open it.

## Edit an object

On the object page you see its categories.
You edit one entry at a time:

1. Open the category and the entry you want to change.
2. Change the values and tap **Save**.

You can also create new entries, delete entries with **Delete entry**, upload files, and add or rename the options of dialog fields.

Some fields and categories have a special editor that exists only in the desktop UI.
They are marked _Read only_ or _Not editable in the mobile app_ and offer **Open in desktop version**.
Archived objects cannot be changed in the mobile UI.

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
