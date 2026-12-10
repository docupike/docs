---
title: Location documentation
description: How to build a location tree from country to rack and place objects in it
lang: en
---

# Locations

The location of hardware and other components is an essential part of an IT documentation.
In i-doit up you build a location tree from objects such as a country, a city, a building, floors, and rooms, and place every other object in it.
This use case shows how you set up such a tree and how you check the result in the **Locations** view.

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of `4.0.0-rc.5` (classification form `app/js/src/modules/CmdbConfiguration/containers/LocationClass.js`, translations `modules.settings.cmdb-configuration.classifications.is-location`, `categories.LOCATION.*`) and checked on the documentation instance with its sample data (Hauptverwaltung Hamburg). Screenshots were taken read-only: no object was created or moved and no class setting was changed. -->

The Locations view itself (tree, table, **Move**, drag and drop) is described in detail in [Locations](../basics/locations.md).

## Location classes

Only objects of a **location class** can contain other objects.
The default installation of i-doit up supplies these location classes:

| Class | Typical use |
|---|---|
| **Country** | Top level, for example _Deutschland_ |
| **City** | City or district, for example _Hamburg-Mitte_ |
| **Building** | Building or site, for example _Hauptverwaltung Hamburg_ |
| **Floor** | Floor of a building, for example _HQ - EG_ |
| **Area** | Part of a floor or a site |
| **Room** | Office, server room, storage room |
| **Rack** | Rack in a server room |
| **Position** | Position inside a room or rack |
| **Blade chassis** | Holds blade servers |
| **Rack mount** | Mounting unit in a rack |

All other classes, for example **Client**, **Printer**, **Server**, or **Workplace**, can be _placed_ in a location, but cannot contain other objects.

### Use another class as a location

You can turn any class into a location class, for example if you want to place devices at a **Workplace** or in a **Vehicle**.

1. Open **Settings > CMDB Configuration > Classes** (avatar menu at the top right > **Settings**).
2. Select the class in the list.
3. In the **Details** tab, click the value below **Location Class**.
4. Select **Is used as location** and confirm with the check mark.

To revoke this, select **Disable** in the same field.

![The class Room in Settings > CMDB Configuration > Classes. The Details tab shows the field Location Class with the value "Is used as location", below it Collections, the table columns, and the list of containing categories.](../../img/screenshots/user/usecases/locations/location-class-setting.png)

!!! note "Location class and the Location category"
    The setting **Location Class** decides whether objects of the class can be selected as a location.
    Whether an object of the class can itself be placed somewhere depends on the category **Location**: the class needs this category (see **Containing categories** in the same view).

## The Location category

Every object that should appear in the location tree needs the category **Location**.

| Field | Description |
|---|---|
| **Location** | The parent location. Only objects of a location class can be selected. The icon next to the field opens the parent object. |
| **Latitude** | Geographical latitude, for example `53.5511`. |
| **Longitude** | Geographical longitude, for example `9.9937`. |

![The category Location of the client PC-GF-001. The field Location shows "Büro GF 01" with an icon to open the room, below it the empty fields Latitude and Longitude.](../../img/screenshots/user/usecases/locations/location-category.png)

Location objects additionally show the category **Location (linked objects)**: it lists all objects placed directly in this location.

## Build a location tree

The example builds the tree of the sample data:

    Deutschland (Country) → Hamburg-Mitte (City) → Hauptverwaltung Hamburg (Building) → HQ - EG (Floor) → Büro GF 01 (Room) → PC-GF-001 (Client)

**Requirements:** You need the permission to create objects in the classes you use and to edit the category **Location**, see [Rights assignment](rights-assignment.md).

1. Create the top-level object, for example the country: open **Inventory > Finder**, select the class **Country**, click **New object**, enter the name, and save.
2. Create the next level, for example the city _Hamburg-Mitte_ in the class **City**.
3. Open the new object, select the category **Location**, and select the parent object (here _Deutschland_) in the field **Location**.
4. Repeat steps 2 and 3 for every level down to the rooms.
5. Place the devices: open a device, for example the client _PC-GF-001_, select the category **Location**, and select the room.

!!! tip "Faster ways"
    - **Add existing objects to a location:** In **Inventory > Locations**, select the location, click **Add object**, tick the objects, and click **Move**.
    - **Place many objects at once:** In the Finder, select several objects and use **Edit** to set the category **Location** for all of them, see [Bulk actions](../finder/bulk-actions.md).
    - **Move objects:** In **Inventory > Locations**, use **Move** or drag and drop, see [Locations](../basics/locations.md).
    - **Import a whole tree:** Import the objects with a column for the location, see [Import data](import-data.md).

## Check the result

Open **Inventory > Locations**.
The tree starts with **Root location**; below it are all objects that have no parent location.
Open the levels with the arrows and select a location to list its objects.

![The Locations view with the building Hauptverwaltung Hamburg selected. The tree on the left shows Root location with BC-RZS-01, Deutschland, Hamburg-Mitte, and RM-RZS-01-U01; Hamburg-Mitte is opened down to Hauptverwaltung Hamburg and its floors. On the right the table lists the objects placed in the building.](../../img/screenshots/user/usecases/locations/location-tree.png)

!!! info "Objects without a location"
    Objects without a parent location appear directly below **Root location**.
    In the sample data these are, for example, the blade chassis _BC-RZS-01_ and the rack mount _RM-RZS-01-U01_: they still have to be placed in a rack or room.

## Tips and limits

- An object can only have **one** parent location. To show other relationships (for example "used by"), use the category **Contacts** or relations.
- Keep the levels consistent: for example, always Building → Floor → Room, so that the tree, reports, and permissions work the same everywhere.
- Permissions can be restricted to a location and its sublocations (scope **Objects in location (and Sublocations)**), see [Rights assignment](rights-assignment.md#case-2-external-service-providers-see-one-location).
- Store **Latitude** and **Longitude** at the building level; the rooms and devices are found via the tree.

## Further readings

- [Locations view](../basics/locations.md)
- [Workplace documentation](workplace-documentation.md)
- [Import data](import-data.md)
